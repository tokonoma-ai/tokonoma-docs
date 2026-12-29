# Connect Sumo Logic

Tokonoma queries Sumo Logic through a read-only MCP server that the chart runs in your cluster. You supply an access key and your account's API address; Helm deploys the server and connects the runner to it. This needs chart 0.50.0 or later and toko-mcp 0.98.2 or later; if you pin `mcp.image.tag`, pin 0.98.2 or later.

This connection supplies telemetry query access for [Agentic Monitoring](agentic-monitoring.md) and [automatic investigations](alert-investigations.md). It does not deliver Sumo Logic alerts to the runner.

## What it covers

- **Logs:** searches and aggregations over the logs the key's role can see.
- **Traces:** spans, searched in the `_trace_spans` index, when you send traces to Sumo Logic.
- **Metrics:** metrics queries.
- **Monitors:** their queries, thresholds, and current status. Sumo Logic's public API has no alert history.

The server refuses search queries that write data or fetch from a URL. It has no public address, and only callers with its internal token can use it.

## Before you start

| Input | Notes |
| --- | --- |
| API address | From the address you sign in at: for `service.us2.sumologic.com` it is `https://api.us2.sumologic.com`, and for `service.sumologic.com` it is `https://api.sumologic.com`. |
| Sumo Logic administrator | Creates the role, service account, and access key below. |
| Cluster and namespace names | As they appear in your Sumo Logic data, for the monitoring scope. |

Monitoring runs its checks about every five minutes. If your Sumo Logic plan charges for the data that searches scan, review the expected cost with the account owner.

## 1. Create a read-only access key

An access key can do no more than its account's role allows, so the role is what makes it read-only. Do not rely on the key's scopes alone.

1. Under **Administration > Users and Roles > Roles**, add a role with only the view and search capabilities it needs, including **View Monitors** and **View Fields**. Use its search filter to limit which logs Tokonoma can read.
2. Under **Administration > Account Security Settings > Service Accounts**, add a service account with only that role.
3. Add an access key to the service account, with these scopes: `runLogSearch`, `runMetricsQuery`, `viewMonitorsV2`, and `viewFields`.

See Sumo Logic's guides to [roles](https://help.sumologic.com/docs/manage/users-roles/roles/create-manage-roles/) and [service accounts](https://help.sumologic.com/docs/manage/security/service-accounts/).

## 2. Create the Secret

Supply the Sumo Logic access key. The chart creates a separate caller token for the runner. To supply your own caller token, set `sumoMcp.authSecretRef.name` and `sumoMcp.authSecretRef.key`.

[Prepare the release namespace](credentials.md#prepare-the-namespace-for-secrets), then replace the credential placeholders locally before running:

```sh
kubectl --context REPLACE_WITH_KUBE_CONTEXT -n tokonoma create secret generic sumo-access-key \
  --from-literal=accessId='REPLACE_WITH_SUMO_ACCESS_ID' \
  --from-literal=accessKey='REPLACE_WITH_SUMO_ACCESS_KEY'
```

## 3. Configure the chart

Add this to your saved values file:

```yaml
sumoMcp:
  enabled: true
  apiUrl: REPLACE_WITH_SUMO_API_URL
  accessKeySecret:
    name: sumo-access-key

runner:
  detection:
    scope:
      cluster: REPLACE_WITH_MONITORED_CLUSTER
      namespaces:
        - REPLACE_WITH_MONITORED_NAMESPACE
      notes: >-
        Trace spans are in Sumo Logic: search them with the sumo server's
        search_logs at _index=_trace_spans. Alert definitions are Sumo Logic
        monitors: read them with the sumo server's list_monitors.
```

Use the `notes` to tell monitoring setup what your data does not show, such as which source categories belong to which services. Remove the sentence about spans if you do not send traces to Sumo Logic. Changing the scope or its notes later starts monitoring setup again.

Do not add your own `sumo` entry to `runner.mcpServers`; the chart adds it with the server's read-only tools.

For a new deployment, use the [installation command](install.md#3-install). For an existing release, [apply the configuration change](upgrading.md#before-changing-configuration).

## 4. Check access

```sh
kubectl --context REPLACE_WITH_KUBE_CONTEXT -n tokonoma rollout status deploy/toko-sumo-mcp
```

`@Tokonoma admin status` should list `sumo` with no missing tools. A ready server has not yet used the access key, so also follow [monitoring verification](agentic-monitoring.md#verify-monitoring): setup should report checks that query Sumo Logic for the chosen cluster and namespaces.

## Troubleshooting

| Error in a query result | What to do |
| --- | --- |
| 401 | Check the access ID and key in the Secret, and that the key is active in Sumo Logic. |
| 403 | The account's role or the key's scopes lack a permission from [step 1](#1-create-a-read-only-access-key), or your Sumo Logic plan does not include that API. |
| `set SUMO_API_URL to ...` | `sumoMcp.apiUrl` is for another Sumo Logic deployment. Set it to the address in the message. |
| The call did not finish | A search ran longer than about 25 seconds. Narrow the monitoring scope, or the logs the role can search. |
| 429 | Sumo Logic is limiting requests. Its limits are shared by everything that uses the same account, so use a service account only for Tokonoma. |

## Rotate or remove

To rotate the key, create a new one in Sumo Logic, replace the `sumo-access-key` Secret, and restart the server:

```sh
kubectl --context REPLACE_WITH_KUBE_CONTEXT -n tokonoma rollout restart deploy/toko-sumo-mcp
```

Then delete the old key in Sumo Logic.

To remove the connection, set `sumoMcp.enabled: false` and apply the configuration. Then delete the access key Secret and revoke the key in Sumo Logic. The [generated caller Secret](uninstall.md#remove-the-release) remains until you delete it.
