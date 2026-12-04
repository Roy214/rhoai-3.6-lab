# 03 – PostgreSQL database for MaaS

MaaS stores API keys in PostgreSQL (version 14 or later). OpenShift AI does not provide the database.

> **Lab only.** This uses `emptyDir` storage (data is lost when the pod restarts) and a fixed password. For anything beyond testing, use a managed PostgreSQL with persistent storage and a strong password.

The database and its secret go in the MaaS infrastructure namespace, `redhat-ai-gateway-infra` by default.

## 1. Create the infrastructure namespace

```bash
oc get ns redhat-ai-gateway-infra || oc create ns redhat-ai-gateway-infra
```

## 2. Deploy PostgreSQL and the `maas-db-config` secret

Create `maas-db-config` **before** enabling MaaS (step 04).

```bash
oc apply -f - <<'EOF'
apiVersion: v1
kind: Secret
metadata:
  name: postgres-creds
  namespace: redhat-ai-gateway-infra
  labels: {app: postgres, purpose: poc}
stringData:
  POSTGRES_USER: "maas"
  POSTGRES_PASSWORD: "redhat"
  POSTGRES_DB: "maas"
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres
  namespace: redhat-ai-gateway-infra
  labels: {app: postgres, purpose: poc}
spec:
  replicas: 1
  selector: {matchLabels: {app: postgres}}
  template:
    metadata: {labels: {app: postgres}}
    spec:
      containers:
      - name: postgres
        image: registry.redhat.io/rhel9/postgresql-16:latest@sha256:680b42d2c51b76d23cd5b68dd774af456b1e4c98c4aaeb49d0de0948dc933716
        env:
        - {name: POSTGRESQL_USER,     valueFrom: {secretKeyRef: {name: postgres-creds, key: POSTGRES_USER}}}
        - {name: POSTGRESQL_PASSWORD, valueFrom: {secretKeyRef: {name: postgres-creds, key: POSTGRES_PASSWORD}}}
        - {name: POSTGRESQL_DATABASE, valueFrom: {secretKeyRef: {name: postgres-creds, key: POSTGRES_DB}}}
        ports: [{containerPort: 5432}]
        volumeMounts: [{name: data, mountPath: /var/lib/pgsql/data}]
        resources:
          requests: {memory: "256Mi", cpu: "100m"}
          limits:   {memory: "512Mi", cpu: "500m"}
        readinessProbe:
          exec: {command: ["/usr/libexec/check-container"]}
          initialDelaySeconds: 5
          periodSeconds: 5
      volumes: [{name: data, emptyDir: {}}]
---
apiVersion: v1
kind: Service
metadata:
  name: postgres
  namespace: redhat-ai-gateway-infra
  labels: {app: postgres, purpose: poc}
spec:
  selector: {app: postgres}
  ports: [{port: 5432, targetPort: 5432}]
---
apiVersion: v1
kind: Secret
metadata:
  name: maas-db-config
  namespace: redhat-ai-gateway-infra
stringData:
  DB_CONNECTION_URL: "postgresql://maas:redhat@postgres.redhat-ai-gateway-infra.svc.cluster.local:5432/maas?sslmode=disable"
EOF
```

**Fresh install: skip this** — `maas-api` is only created in step 04. Restart it only if MaaS was already enabled before this secret existed:

```bash
oc rollout restart deployment/maas-api -n redhat-ai-gateway-infra
```

## 3. Verify

```bash
oc get pods,svc,secret -n redhat-ai-gateway-infra -l app=postgres
oc get secret maas-db-config -n redhat-ai-gateway-infra
```

Expected: the `postgres` pod is `1/1 Running`, and `maas-db-config` exists.
