# 08 – Running components (MaaS and external models)

Snapshot from a working RHOAI 3.6 EA2 cluster. Pod name suffixes are omitted because they change on every restart.

## MaaS infrastructure – `redhat-ai-gateway-infra`

| Pod | Status | Notes |
|---|---|---|
| `maas-api` | 1/1 Running | MaaS API (API keys, subscriptions) |
| `postgres` | 1/1 Running | Lab database for API keys |
| `maas-api-key-cleanup-*` | Completed | Job that runs every 15 minutes (new in 3.6) |

## Gateway – `openshift-ingress`

| Pod | Status | Notes |
|---|---|---|
| `maas-default-gateway-openshift-default` | 1/1 Running | MaaS gateway (Envoy) |
| `payload-pre-processing` | 1/1 Running | New in 3.6 (3.5.1 had only `payload-processing`) |
| `payload-processing` | 1/1 Running | Model resolution, API translation, provider key injection |
| `istiod-openshift-gateway` | 1/1 Running | Gateway control plane |

## Kuadrant – `kuadrant-system`

| Pod | Status | Notes |
|---|---|---|
| `authorino` | 1/1 Running | Authentication (API keys, auth policies) |
| `limitador-limitador` | 1/1 Running | Token rate limits (subscriptions) |

## External models – project `llm`

| Resource | Name | Phase |
|---|---|---|
| ExternalProvider | `openaimodels` (openai, `api.openai.com`) | Ready |
| ExternalModel | `gpt-4o-mini` | Ready |
| MaaSModelRef | `gpt-4o-mini` (gateway `maas-default-gateway`) | Ready |

## Check command

```bash
oc get pods -n redhat-ai-gateway-infra
oc get pods -n openshift-ingress | grep -E 'maas|payload|istiod'
oc get pods -n kuadrant-system
oc get externalprovider,externalmodels.inference.opendatahub.io,maasmodelref -n llm
```
