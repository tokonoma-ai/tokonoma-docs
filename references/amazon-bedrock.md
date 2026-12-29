# Amazon Bedrock

Tokonoma can reach Claude through Amazon Bedrock instead of the Anthropic API. The runner and the MCP server both use it, with the same region and authentication mode.

API key setup needs chart 0.42.0 or later and toko-mcp 0.84.0 or later. The chart's default image tag is `latest`; if you pin `mcp.image.tag`, pin 0.84.0 or later. On an older image, the runner uses Bedrock but the [server model features](server-features.md) stay off.

## What you need

| Input | Source |
|---|---|
| Bedrock API key (default) or [IAM role](#iam-role) | Generate a key in the Amazon Bedrock console, in the account that will pay for model use, or configure an IAM role on EKS |
| AWS region | The region you will call Bedrock in, for example `us-west-2` |
| Anthropic model access | In the Bedrock model catalog, select an Anthropic model and submit the use case form, once per AWS account |

## Check the model is available

The chart's default model is `claude-sonnet-5-5`. Confirm the region offers an inference profile for it:

```bash
aws bedrock list-inference-profiles --region REPLACE_WITH_REGION \
  --query "inferenceProfileSummaries[?contains(inferenceProfileId, 'anthropic.claude-sonnet-5-5')].inferenceProfileId"
```

Tokonoma adds the region's prefix itself: `us.` for `us-*`, `eu.` for `eu-*`, `apac.` for `ap-*`, `us-gov.` for `us-gov-*`, and `global.` elsewhere. This has been validated in `us-west-2`; test another region before relying on it.

## Configure

Leave `llm.model` as a bare identifier. The MCP server's features need Claude 4.7 or later on Bedrock.

To pin one profile for the runner, set `runner.engine.model`, for example to `us.anthropic.claude-sonnet-5-5`.

For a new release, follow the [install command](install.md#3-install) and omit `--set-literal 'credentials.anthropicApiKey=...'`. For an existing release, [clear saved credentials](#switch-an-existing-release-to-bedrock) before applying the new values.

### API key (default)

With `llm.bedrockAuth: apiKey` (the default), supply a Bedrock key. If this account has not used the model before, allow the key to access Bedrock Marketplace models when you create it. The first model call may need to set up the subscription.

Note the key's expiry date: when it expires, investigations and server model features stop until you [rotate it](credentials.md#renew-and-rotate).

[Prepare the release namespace](credentials.md#prepare-the-namespace-for-secrets), then create the Secret there. Paste the key at the silent prompt:

```bash
read -rs BEDROCK_KEY
kubectl --context REPLACE_WITH_KUBE_CONTEXT -n tokonoma create secret generic aws-bedrock-api-key \
  --from-literal=token="$BEDROCK_KEY"
unset BEDROCK_KEY
```

Set these values in your Helm configuration:

```yaml
llm:
  provider: bedrock
  region: REPLACE_WITH_REGION
  apiKeySecret:
    name: aws-bedrock-api-key
    key: token
```

The render fails, naming the fix, if `llm.region` or `llm.apiKeySecret.name` is missing, or if an Anthropic key field is still set.

### IAM role

Check that the chart exposes `llm.bedrockAuth` and both images support `BEDROCK_AUTH_MODE=iam`. The API key minimum versions above do not support IAM. The runner inherits `mcp.image.tag` unless you set `runner.image.tag`.

Set `llm.bedrockAuth: iam` and omit `llm.apiKeySecret`. The chart sets `BEDROCK_AUTH_MODE=iam` and `AWS_REGION` on the runner and, when server features are enabled, on both MCP pods. They use the AWS default credential chain through their ServiceAccounts. Leave `AWS_BEARER_TOKEN_BEDROCK` unset. Even an empty value prevents startup.

Before first use, have an administrator complete any required [AWS Marketplace subscription](https://docs.aws.amazon.com/bedrock/latest/userguide/model-access.html) for the model. The invocation policy below cannot subscribe the account.

For [IAM roles for service accounts (IRSA)](https://docs.aws.amazon.com/eks/latest/userguide/associate-service-account-role.html), merge these values into your configuration. Replace the account ID and role name throughout.

```yaml
llm:
  provider: bedrock
  region: us-west-2
  bedrockAuth: iam
runner:
  serviceAccountName: tokonoma-runner
  serviceAccountCreate: true
  serviceAccountAnnotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::111122223333:role/tokonoma-bedrock
objectStorage:
  serviceAccountName: tokonoma-mcp
  serviceAccountCreate: true
  serviceAccountAnnotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::111122223333:role/tokonoma-bedrock
```

Both names default to empty, so pods use the namespace’s `default` ServiceAccount unless configured. For existing ServiceAccounts, set their names, leave `serviceAccountCreate` at `false` and annotate them directly. Both MCP pods use `objectStorage.serviceAccountName` even without object storage. A saved `mcp.storage.s3.serviceAccountName` takes precedence.

With `telemetryPlatform: true`, keep the storage role and match `objectStorage.serviceAccountName` to `quickwit.serviceAccount.name` (default `tokonoma-sa`). Put the example's three `objectStorage` fields under `mcp.storage.s3` instead to give MCP a separate identity. If MCP uses IAM for S3 attachments, preserve its bucket permissions on that identity.

Attach this permissions policy to the role. Match the source region and profile prefix to your setup. The wildcard region covers the foundation models in all [cross-region routing destinations](https://docs.aws.amazon.com/bedrock/latest/userguide/geographic-cross-region-inference.html). The condition limits their use to the specified Claude profiles.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["bedrock:InvokeModel", "bedrock:InvokeModelWithResponseStream"],
      "Resource": "arn:aws:bedrock:us-west-2:111122223333:inference-profile/us.anthropic.claude-*"
    },
    {
      "Effect": "Allow",
      "Action": ["bedrock:InvokeModel", "bedrock:InvokeModelWithResponseStream"],
      "Resource": "arn:aws:bedrock:*::foundation-model/anthropic.claude-*",
      "Condition": {
        "ArnLike": {
          "bedrock:InferenceProfileArn": "arn:aws:bedrock:us-west-2:111122223333:inference-profile/us.anthropic.claude-*"
        }
      }
    }
  ]
}
```

For the IRSA trust policy, replace `<oidc-provider>` throughout with the cluster's registered OIDC issuer without `https://`. Match the namespace and both ServiceAccount names to your release.

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {"Federated": "arn:aws:iam::111122223333:oidc-provider/<oidc-provider>"},
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "<oidc-provider>:aud": "sts.amazonaws.com",
        "<oidc-provider>:sub": [
          "system:serviceaccount:tokonoma:tokonoma-runner",
          "system:serviceaccount:tokonoma:tokonoma-mcp"
        ]
      }
    }
  }]
}
```

**[EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-id-association.html)** is an alternative to IRSA. With the Pod Identity Agent running, omit both annotation blocks. Keep the permissions policy and replace the IRSA trust policy with one allowing the service principal `pods.eks.amazonaws.com` to call `sts:AssumeRole` and `sts:TagSession`. Associate the role with each ServiceAccount before starting the pods. Match the namespace and names to your release.

```bash
for sa in tokonoma-runner tokonoma-mcp; do
  aws eks create-pod-identity-association --cluster-name REPLACE_WITH_CLUSTER \
    --namespace tokonoma --service-account "$sa" \
    --role-arn arn:aws:iam::111122223333:role/tokonoma-bedrock
done
```

When moving from IRSA to Pod Identity, explicitly remove the old role annotations, including any saved in Helm values. IRSA and static AWS environment credentials [take precedence over Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-id-how-it-works.html). Recreate affected pods after changing identity bindings.

## Switch an existing release to Bedrock

Use these steps for a release using the Anthropic API, manual Bedrock settings or a different Bedrock authentication mode. The standard upgrade command preserves saved values. Omitting an old field from your file does not clear it.

1. Merge the clearing values below with the Bedrock `llm` configuration above. For IAM, set `llm.apiKeySecret: null` to clear any saved Secret. For a key, set `llm.bedrockAuth: apiKey` and supply the Secret name and key.
2. Remove `BEDROCK_AUTH_MODE`, `AWS_REGION`, `AWS_BEARER_TOKEN_BEDROCK` and `ANTHROPIC_API_KEY` from both `extraEnv` lists. Remove `CLAUDE_CODE_USE_BEDROCK` from `runner.extraEnv` and `MEMORY_LLM_PROVIDER` from `mcp.extraEnv`. Keep unrelated variables in each list and use `extraEnv: []` when clearing the entire list.
3. Review `llm.model` and any overrides. A saved `mcp.memoryLlm.model` takes precedence for the MCP server and `runner.engine.model` takes precedence for the runner. Keep supported choices. Set an incompatible override to `""` to fall back to `llm.model`, or replace it with a supported model. The MCP server needs Claude 4.7 or later on Bedrock.
4. [Apply the saved configuration](upgrading.md#before-changing-configuration) and verify both callers below.

```yaml
credentials:
  anthropicApiKey: ""
runner:
  engine:
    apiKeySecret: null
mcp:
  memoryLlm:
    apiKeySecret: null
```

## Verify

```bash
kubectl --context REPLACE_WITH_KUBE_CONTEXT -n tokonoma get deploy toko-mcp \
  -o jsonpath='{.spec.template.spec.containers[?(@.name=="mcp")].env[?(@.name=="MEMORY_LLM_PROVIDER")].value}'
```

Expect `bedrock` when [server model features](server-features.md) are enabled.

Then send `@Tokonoma admin status`. With an IAM-capable image or API key mode on toko-mcp 0.85.0 or later, look for **Models: Ready** and confirm the runner and MCP server show the Bedrock models you intended. Each check asks the model for one token. The runner checks hourly and the MCP server checks on each status request. AWS bills these calls.

In API key mode on toko-mcp 0.84.0, the **Models** section says that Bedrock access is unchecked. Use an approved test investigation to verify that the runner can call Bedrock on that version. If the report says model access is unconfigured, check the credential settings.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `Invocation of model ID anthropic.claude-… with on-demand throughput isn't supported` | The `anthropic.` form of a model identifier | Use the bare identifier, or a region-prefixed profile such as `us.anthropic.claude-sonnet-5-5` |
| `The provided model identifier is invalid` | The identifier doesn't exist in this region | Check it with the command above |
| Runner works, Slack questions and duplicate review don't | MCP image without support for the selected Bedrock authentication mode, or a model older than Claude 4.7 | Upgrade the image or choose a newer model |
| Status says Bedrock rejected the credentials | Invalid key or missing role access | Check both ServiceAccount bindings, role trust and permissions, or [rotate the key](credentials.md#renew-and-rotate) |
| Status says Bedrock cannot call or invoke the model | The region doesn't offer it, or the MCP server's model is older than Claude 4.7 | Check it with the command above, or choose a newer model |
| Status says it cannot obtain AWS credentials | IAM credential lookup failed | Check the affected pod's ServiceAccount, role trust and IRSA annotation or Pod Identity association |
| Status says access could not be verified | Throttling, a Bedrock error, or no network path to Bedrock | Check the pod's connectivity to Bedrock and your quota, then check status again |
| Failures start after working for a while | The API key expired or IAM credentials failed to refresh | [Rotate the key](credentials.md#renew-and-rotate) or check IAM credential renewal |
| Throttling errors | Your account's Bedrock quota | Request a quota increase from AWS |

## Data and cost

Model calls go to Amazon Bedrock in your configured AWS region under AWS's terms. Cross-region inference can process requests in other regions covered by the profile. See [data flows](data-flows.md). Slack, connected MCP servers and the optional [TypeSafe Judge](credentials.md#optional-typesafe-judge) connect separately, as they do on any installation.

AWS bills model use. The dollar figures Tokonoma shows are estimates at Anthropic's API prices, so use your AWS bill for actual cost.
