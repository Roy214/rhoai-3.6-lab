# 06 – MaaS observability

Enables usage metrics (tokens, requests, rate limits per subscription) and the MaaS observability dashboard.

## 1. Enable User Workload Monitoring

```bash
cat <<'EOF' | oc apply -f -
apiVersion: v1
kind: ConfigMap
metadata:
  name: cluster-monitoring-config
  namespace: openshift-monitoring
data:
  config.yaml: |
    enableUserWorkload: true
EOF
```

Verify:

```bash
oc get configmap cluster-monitoring-config -n openshift-monitoring -o jsonpath='{.data.config\.yaml}'
oc get pods -n openshift-user-workload-monitoring
```

Expected: `prometheus-operator`, `prometheus-user-workload-0` and `thanos-ruler-user-workload-0` are `Running`.

Check that the MaaS controller metrics are scraped:

```bash
oc exec -n openshift-user-workload-monitoring prometheus-user-workload-0 -c prometheus -- \
  curl -s 'http://localhost:9090/api/v1/targets?state=active' \
  | python3 -c "import sys,json; [print(t['labels'].get('job'), t['health']) for t in json.load(sys.stdin)['data']['activeTargets']]" | sort -u
```

Expected: `redhat-ods-applications/maas-controller-metrics up`.

## 2. Enable Kuadrant observability

```bash
oc get kuadrant kuadrant -n kuadrant-system -o jsonpath='{.spec.observability}'; echo
```

Expected: `{"enable":true}`. If it's missing or `false`:

```bash
oc patch kuadrant kuadrant -n kuadrant-system --type=merge -p '{"spec":{"observability":{"enable":true}}}'
```

## 3. Install the Tempo operator

```bash
cat <<'EOF' | oc apply -f -
apiVersion: v1
kind: Namespace
metadata:
  name: openshift-tempo-operator
---
apiVersion: operators.coreos.com/v1
kind: OperatorGroup
metadata:
  name: openshift-tempo-operator
  namespace: openshift-tempo-operator
spec:
  upgradeStrategy: Default
---
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: tempo-product
  namespace: openshift-tempo-operator
spec:
  channel: stable
  name: tempo-product
  source: redhat-operators
  sourceNamespace: openshift-marketplace
  installPlanApproval: Automatic
EOF
```

Verify:

```bash
oc wait csv -n openshift-tempo-operator \
  -l operators.coreos.com/tempo-product.openshift-tempo-operator="" \
  --for=jsonpath='{.status.phase}'=Succeeded --timeout=300s
oc get crd tempostacks.tempo.grafana.com
```

## 4. Install the Cluster Observability Operator 1.4.0

Provides the `OpenTelemetryCollector` CRD.

```bash
cat <<'EOF' | oc apply -f -
apiVersion: v1
kind: Namespace
metadata:
  name: openshift-cluster-observability-operator
---
apiVersion: operators.coreos.com/v1
kind: OperatorGroup
metadata:
  name: openshift-cluster-observability-operator
  namespace: openshift-cluster-observability-operator
spec:
  upgradeStrategy: Default
---
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: cluster-observability-operator
  namespace: openshift-cluster-observability-operator
spec:
  channel: stable
  name: cluster-observability-operator
  source: redhat-operators
  sourceNamespace: openshift-marketplace
  installPlanApproval: Manual
  startingCSV: cluster-observability-operator.v1.4.0
EOF
```

The subscription uses manual approval, so approve the install plan:

```bash
IP=$(oc get installplan -n openshift-cluster-observability-operator -o jsonpath='{.items[?(@.spec.approved==false)].metadata.name}')
oc patch installplan $IP -n openshift-cluster-observability-operator --type=merge -p '{"spec":{"approved":true}}'
```

## 5. Enable DSCI monitoring

```bash
oc patch dsci default-dsci --type=merge -p '{
  "spec": {
    "monitoring": {
      "namespace": "redhat-ods-monitoring",
      "metrics": {
        "replicas": 1,
        "storage": {"size": "5Gi", "retention": "90d"}
      },
      "traces": {
        "sampleRatio": "0.1",
        "storage": {"backend": "pv", "retention": "2160h"}
      }
    }
  }
}'
oc wait --for=jsonpath='{.status.phase}'=Ready dsci/default-dsci --timeout=300s
```

Verify:

```bash
oc get pods -n redhat-ods-monitoring
oc get monitoring default-monitoring -o jsonpath='{range .status.conditions[*]}{.type}{"\t"}{.status}{"\t"}{.reason}{"\n"}{end}'
```

Expected: Prometheus, Thanos querier, Tempo, Perses and the collector pods are `Running`. In this lab, the second Alertmanager replica stayed `Pending` (likely not enough resources), which didn't affect MaaS metrics.

## 6. Apply the MaaS TelemetryPolicy

Adds model, user and subscription labels to the gateway metrics.

```bash
cat <<'EOF' | oc apply -f -
apiVersion: extensions.kuadrant.io/v1alpha1
kind: TelemetryPolicy
metadata:
  name: maas-telemetry
  namespace: openshift-ingress
  labels:
    app.kubernetes.io/part-of: maas-observability
spec:
  metrics:
    default:
      labels:
        model: responseBodyJSON("/model")
        user: auth.identity.userid
        subscription: auth.identity.selected_subscription
        organization_id: auth.identity.subscription_info.organizationId
        cost_center: auth.identity.subscription_info.costCenter
  targetRef:
    group: gateway.networking.k8s.io
    kind: Gateway
    name: maas-default-gateway
EOF
```

Verify:

```bash
oc get telemetrypolicies.extensions.kuadrant.io maas-telemetry -n openshift-ingress \
  -o jsonpath='{range .status.conditions[*]}{.type}{"\t"}{.status}{"\t"}{.reason}{"\n"}{end}'
```

## 7. Apply the Istio Telemetry CR

Adds a subscription label to request latency metrics.

```bash
cat <<'EOF' | oc apply -f -
apiVersion: telemetry.istio.io/v1
kind: Telemetry
metadata:
  name: latency-per-subscription
  namespace: openshift-ingress
spec:
  selector:
    matchLabels:
      gateway.networking.k8s.io/gateway-name: maas-default-gateway
  metrics:
  - providers:
    - name: prometheus
    overrides:
    - match:
        metric: REQUEST_DURATION
        mode: CLIENT_AND_SERVER
      tagOverrides:
        subscription:
          operation: UPSERT
          value: request.headers["x-maas-subscription"]
EOF
```

Verify:

```bash
oc get telemetry.telemetry.istio.io latency-per-subscription -n openshift-ingress
```

## 8. Enable the observability dashboard

```bash
oc patch odhdashboardconfig odh-dashboard-config -n redhat-ods-applications --type=merge \
  -p '{"spec":{"dashboardConfig":{"observabilityDashboard":true}}}'
oc get odhdashboardconfig odh-dashboard-config -n redhat-ods-applications \
  -o jsonpath='{.spec.dashboardConfig.observabilityDashboard}'; echo
```

Expected: `true`. Restart the dashboard:

```bash
oc rollout restart deployment/rhods-dashboard -n redhat-ods-applications
oc rollout status deployment/rhods-dashboard -n redhat-ods-applications --timeout=180s
```
