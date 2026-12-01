# 01 – Prerequisites: LeaderWorkerSet and Red Hat Connectivity Link

## 1. Install the LeaderWorkerSet operator

Install the **LeaderWorkerSet** operator from OperatorHub, then wait for it:

```bash
oc wait --for=jsonpath='{.status.state}'=AtLatestKnown subscription/leader-worker-set -n openshift-lws-operator --timeout=300s
```

## 2. Install RHCL 1.4.x or 1.5

MaaS uses Red Hat Connectivity Link (RHCL) for authentication (Authorino) and rate limiting (Limitador).

Install the **Red Hat Connectivity Link** operator (version 1.4.x or 1.5; tested on 1.5.0) from OperatorHub.

## 3. Create the Kuadrant namespace

```bash
oc new-project kuadrant-system
```

## 4. Create the Kuadrant custom resource

```bash
oc apply -f - <<EOF
apiVersion: kuadrant.io/v1beta1
kind: Kuadrant
metadata:
  name: kuadrant
  namespace: kuadrant-system
EOF
```

## 5. Wait for Kuadrant to become ready

```bash
oc wait Kuadrant -n kuadrant-system kuadrant --for=condition=Ready --timeout=5m
```

## 6. Add the serving certificate annotation to the Authorino service

```bash
oc annotate svc/authorino-authorino-authorization \
  service.beta.openshift.io/serving-cert-secret-name=authorino-server-cert \
  -n kuadrant-system
```

Wait for the secret to be created:

```bash
sleep 2
oc get secret authorino-server-cert -n kuadrant-system
```

## 7. Enable TLS on Authorino

```bash
oc apply -f - <<EOF
apiVersion: operator.authorino.kuadrant.io/v1beta1
kind: Authorino
metadata:
  name: authorino
  namespace: kuadrant-system
spec:
  replicas: 1
  clusterWide: true
  listener:
    tls:
      enabled: true
      certSecretRef:
        name: authorino-server-cert
  oidcServer:
    tls:
      enabled: false
EOF
```

## 8. Trust the cluster service CA in Authorino

```bash
oc -n kuadrant-system set env deployment/authorino \
  SSL_CERT_FILE=/etc/ssl/certs/openshift-service-ca/service-ca-bundle.crt \
  REQUESTS_CA_BUNDLE=/etc/ssl/certs/openshift-service-ca/service-ca-bundle.crt
```

## 9. Verify

```bash
# Authorino pods ready
oc wait --for=condition=ready pod -l authorino-resource=authorino -n kuadrant-system --timeout 150s

# Annotation on the Authorino service → authorino-server-cert
oc get service authorino-authorino-authorization -n kuadrant-system \
  -o jsonpath='{.metadata.annotations.service\.beta\.openshift\.io/serving-cert-secret-name}'; echo

# Certificate secret exists → kubernetes.io/tls, DATA 2
oc get secret authorino-server-cert -n kuadrant-system

# TLS listener enabled → true
oc get authorino authorino -n kuadrant-system -o jsonpath='{.spec.listener.tls.enabled}'; echo

# CA bundle env var → /etc/ssl/certs/openshift-service-ca/service-ca-bundle.crt
oc get deployment/authorino -n kuadrant-system \
  -o jsonpath='{.spec.template.spec.containers[0].env[?(@.name=="SSL_CERT_FILE")].value}'; echo
```
