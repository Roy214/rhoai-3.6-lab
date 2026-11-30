# 05 – Verify MaaS on RHOAI 3.6 EA2

## Summary

| Check | Result |
|---|---|
| `ModelsAsAServiceReady` (DataScienceCluster) | ✅ `True` |
| MaaS CRDs installed | ✅ |
| `MaasTenantConfig` `default-tenant` | ✅ `Ready / Reconciled` |
| `Tenant` (deprecated) | CRD present, **no instances** (expected) |

**Finding:** in 3.6 EA2 the `tenants.maas.opendatahub.io` CRD still exists, but no `Tenant` resource is created. `MaasTenantConfig` replaces it.

## 1. MaaS CRDs

```bash
oc get crd | grep -E 'maas.opendatahub.io|aitenants'
```

Expected: `aitenants`, `configs`, `externalmodels`, `maasauthpolicies`, `maasmodelrefs`, `maassubscriptions`, `maastenantconfigs`, `tenants` (all `.maas.opendatahub.io`).

## 2. `Tenant` (deprecated)

```bash
oc get tenants.maas.opendatahub.io -A
```

Expected: `No resources found`.

## 3. `MaasTenantConfig`

```bash
oc get maastenantconfigs.maas.opendatahub.io -A
```

Expected: `default-tenant` in `models-as-a-service`, `READY True`, `REASON Reconciled`.

## 4. DataScienceCluster

```bash
oc get dsc default-dsc -o jsonpath='{.status.conditions[?(@.type=="ModelsAsAServiceReady")].status}{"\n"}'
```

Expected: `True`.
