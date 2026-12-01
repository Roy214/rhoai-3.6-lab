# 01 – OpenAI external model through MaaS

Registers OpenAI `gpt-4o-mini` as an external model in project `llm` and calls it through the MaaS gateway.

## 1. Provider API key secret

```bash
oc create secret generic gpt-api-key -n llm --from-literal=api-key='<OPENAI_KEY>'
oc label secret gpt-api-key -n llm inference.llm-d.ai/ipp-managed=true
```

The label lets the payload processor read the secret.

## 2. ExternalProvider

```bash
cat <<'EOF' | oc apply -f -
apiVersion: inference.opendatahub.io/v1alpha1
kind: ExternalProvider
metadata:
  name: openaimodels
  namespace: llm
spec:
  provider: openai
  endpoint: api.openai.com
  auth:
    type: apikey
    secretRef:
      name: gpt-api-key
EOF
```

`endpoint` is the hostname only, without `https://` or a path.

## 3. ExternalModel

```bash
cat <<'EOF' | oc apply -f -
apiVersion: inference.opendatahub.io/v1alpha1
kind: ExternalModel
metadata:
  name: gpt-4o-mini
  namespace: llm
spec:
  modelName: gpt-4o-mini
  externalProviderRefs:
  - ref:
      name: openaimodels
    targetModel: gpt-4o-mini
    apiFormat: openai-chat
    path: /v1/chat/completions
    weight: 1
EOF
```

Verify:

```bash
oc get externalprovider,externalmodels.inference.opendatahub.io -n llm
oc get maasmodelref -n llm
```

Expected: the provider and model are `Ready`, and `gpt-4o-mini` appears as a `Ready` MaaSModelRef.

## 4. Auth policy and subscription

Both are required: the auth policy grants access through the gateway, and the subscription sets the token limit. Without the policy you get 403; without the subscription, 429.

```bash
cat <<'EOF' | oc apply -f -
apiVersion: maas.opendatahub.io/v1alpha1
kind: MaaSAuthPolicy
metadata:
  name: gpt-4o-mini
  namespace: models-as-a-service
spec:
  modelRefs:
    - name: gpt-4o-mini
      namespace: llm
  subjects:
    groups:
      - name: rhods-admins
---
apiVersion: maas.opendatahub.io/v1alpha1
kind: MaaSSubscription
metadata:
  name: gpt-4o-mini
  namespace: models-as-a-service
spec:
  owner:
    groups:
      - name: rhods-admins
  modelRefs:
    - name: gpt-4o-mini
      namespace: llm
      tokenRateLimits:
        - limit: 10000
          window: 1m
EOF
```

Verify: `oc get maassubscription,maasauthpolicy -n models-as-a-service`. The subscription should be `Active`.

## 5. Create a MaaS API key

In the dashboard: **Gen AI studio → API keys → Create API key**, and select the `gpt-4o-mini` subscription. The key starts with `sk-oai-`.

## 6. Test

```bash
MAAS_URL="https://maas.$(oc get ingresses.config.openshift.io cluster -o jsonpath='{.spec.domain}')"
TOKEN='<MaaS API key>'

curl -sk "$MAAS_URL/v1/chat/completions" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"model":"gpt-4o-mini","messages":[{"role":"user","content":"What is the capital of France?"}]}' \
  -w "\nHTTP: %{http_code}\n"
```

Result on 3.6 EA2: HTTP 200, model `gpt-4o-mini-2024-07-18`, answer "The capital of France is Paris.", 21 tokens used.
