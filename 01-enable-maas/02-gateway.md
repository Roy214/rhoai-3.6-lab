# 02 – MaaS gateway

MaaS routes all model traffic through a Gateway API gateway named `maas-default-gateway` in `openshift-ingress`.

Upstream reference: https://opendatahub-io.github.io/models-as-a-service/v0.1.1/install/maas-setup/

## 1. Create the GatewayClass

Skip this if `oc get gatewayclass openshift-default` already returns a result.

```bash
oc apply -f - <<EOF
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: openshift-default
spec:
  controllerName: "openshift.io/gateway-controller/v1"
EOF
```

## 2. Set the cluster domain and TLS certificate

```bash
CLUSTER_DOMAIN=$(oc get ingresses.config.openshift.io cluster -o jsonpath='{.spec.domain}')

# Use the default ingress certificate, or set CERT_NAME to your own TLS secret
CERT_NAME=${CERT_NAME:-$(oc get ingresscontroller default -n openshift-ingress-operator -o jsonpath='{.spec.defaultCertificate.name}' 2>/dev/null)}
[[ -z "$CERT_NAME" ]] && CERT_NAME="router-certs-default"

echo "$CLUSTER_DOMAIN  $CERT_NAME"
```

## 3. Create the gateway

```bash
oc apply -f - <<EOF
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: maas-default-gateway
  namespace: openshift-ingress
  annotations:
    opendatahub.io/managed: "false"
    security.opendatahub.io/authorino-tls-bootstrap: "true"
spec:
  gatewayClassName: openshift-default
  listeners:
   - name: http
     hostname: maas.${CLUSTER_DOMAIN}
     port: 80
     protocol: HTTP
     allowedRoutes:
       namespaces:
         from: All
   - name: https
     hostname: maas.${CLUSTER_DOMAIN}
     port: 443
     protocol: HTTPS
     allowedRoutes:
       namespaces:
         from: All
     tls:
       certificateRefs:
       - group: ""
         kind: Secret
         name: ${CERT_NAME}
       mode: Terminate
EOF
```

## 4. Verify

```bash
oc get gateway maas-default-gateway -n openshift-ingress
```

Expected: `PROGRAMMED` is `True`.
