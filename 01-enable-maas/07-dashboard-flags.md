# 07 – Dashboard feature flags

MaaS features in the OpenShift AI dashboard are enabled in `OdhDashboardConfig`.

| Flag | Enables |
|---|---|
| `modelAsService` | MaaS in the dashboard |
| `genAiStudio` | Gen AI studio (playground, API keys) |
| `externalModels` | External models pages |
| `observabilityDashboard` | MaaS usage dashboard |

## 3.6 change: maasAuthPolicies is deprecated

The 3.5 docs say to set `maasAuthPolicies: true`. On 3.6 EA2 the patch is rejected with:

> DEPRECATED: spec.dashboardConfig.maasAuthPolicies must be removed or left unchanged.

The MaaS admin pages (subscriptions, auth policies) work without it. Don't set this flag.

## Enable the flags

```bash
oc patch odhdashboardconfig odh-dashboard-config -n redhat-ods-applications --type=merge \
  -p '{"spec":{"dashboardConfig":{"modelAsService":true,"genAiStudio":true,"externalModels":true,"observabilityDashboard":true}}}'
oc rollout restart deployment/rhods-dashboard -n redhat-ods-applications
```

## Check

```bash
oc get odhdashboardconfig odh-dashboard-config -n redhat-ods-applications -o jsonpath='{.spec.dashboardConfig}' \
  | python3 -m json.tool | grep -E 'modelAsService|genAiStudio|externalModels|observabilityDashboard'
```

All four should be `true`.
