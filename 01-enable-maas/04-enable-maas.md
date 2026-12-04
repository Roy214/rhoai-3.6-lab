# 04 – Enable MaaS in the DataScienceCluster

Since 3.5, MaaS is configured under `aigateway.modelsAsAService` instead of `kserve.modelsAsService`. Both the AI Gateway and the MaaS controller must be `Managed`.

## 1. Enable AI Gateway and MaaS

```bash
oc patch datasciencecluster default-dsc --type=merge -p '
{
  "spec": {
    "components": {
      "aigateway": {
        "managementState": "Managed",
        "modelsAsAService": { "managementState": "Managed" }
      }
    }
  }
}'
```

## 2. Remove the deprecated setting

Only needed on clusters upgraded from 3.3 or 3.4. Once set to `Removed`, it can't be re-enabled.

```bash
oc patch datasciencecluster default-dsc --type=merge \
  -p '{"spec":{"components":{"kserve":{"modelsAsService":{"managementState":"Removed"}}}}}'
```

## 3. Switch to OGX (replaces Llama Stack)

The Gen AI studio playground runs on OGX. Disable Llama Stack first, then enable OGX.

Remove Llama Stack:

```bash
oc patch dsc default-dsc --type=merge -p '{"spec":{"components":{"llamastackoperator":{"managementState":"Removed"}}}}'
```

Wait 1–2 minutes, then enable OGX:

```bash
oc patch dsc default-dsc --type=merge -p '{"spec":{"components":{"ogx":{"managementState":"Managed"}}}}'
```

Wait about 3 minutes, then check:

```bash
oc get ogxs.components.platform.opendatahub.io
oc get dsc default-dsc -o jsonpath='{.status.components.ogx}{"\n"}'
```

Expected: `default-ogx` with `READY True`, and `{"managementState":"Managed"}`.

> **3.6 EA2 issue:** if both components are patched at the same time, the DSC can keep reporting `ogx` as `Removed` even though `default-ogx` is `READY True`, and the Gen AI studio playground stays hidden. Restarting `rhods-operator` doesn't help.
>
> **Workaround:** `oc edit dsc default-dsc`, set `ogx.managementState` to `Removed` and save, then set it back to `Managed` and save.

## 4. Check MaaS is ready

```bash
oc get dsc default-dsc -o jsonpath='{.status.conditions[?(@.type=="ModelsAsAServiceReady")].status}{"\n"}'
```

Expected: `True`.

MaaS takes 2–3 minutes to start. Until then the condition is `False` with the message *"modelsAsAService is Managed but deployments are not yet available"*.

Check that `maas-api` is running:

```bash
oc get deploy maas-api -n redhat-ai-gateway-infra
```

Expected: `1/1` ready.
