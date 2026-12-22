# Agentic Monitoring

Agentic Monitoring checks connected telemetry and starts automatic investigations for eligible findings. It works alongside investigations triggered by Alertmanager or Datadog alerts.

The [values example](../examples/values.yaml) enables `runner.detection.enabled: true` and the required runner. The shared [investigation limits](alert-investigations.md#pause-automatic-investigations) can pause automatic investigations from both monitoring findings and incoming alerts while monitoring checks continue. Detectors are saved monitoring checks. Setup activates checks that pass validation. Inactive or degraded checks leave gaps in coverage.

Monitoring discovery currently uses Kubernetes clusters and namespaces. Choose a Kubernetes scope; it can differ from the cluster hosting Tokonoma. In a mixed Kubernetes and ECS environment, ECS workloads may be absent from discovery and monitoring coverage. Treat that as a known coverage gap, not evidence that those workloads are healthy. [Datadog alert investigations](datadog-alerts.md) can still receive alerts from both environments.

## Prepare the inputs

Use the same `values.yaml` as the rest of the installation. For an existing deployment, edit its saved file and preserve the current integrations and credentials.

| Input | What to configure |
| --- | --- |
| Telemetry access | Use the selected telemetry platform's native tools, connect [Datadog, Axiom, or another compatible MCP server](integrations.md#mcp-connections), run the [CloudWatch server](cloudwatch.md), or enable the chart's [Sumo Logic server](sumo-logic.md) or [Grafana adapter](alert-investigations.md#install-with-oss-grafana-mcp). Use `kind: telemetry` for external monitoring connections and permit the required read-only query tools. Monitoring runs unattended and can call every tool a connection lists, so [list read-only tools only](integrations.md#1-choose-the-connection-and-tools). Alert webhooks alone do not provide query access. |
| Model credentials | Keep the selected [model credentials](credentials.md): Anthropic API or Amazon Bedrock. One credential serves analysis and the runner. |
| Cluster | Set `runner.detection.scope.cluster` to the cluster name in your telemetry source. It may differ from the Kubernetes context name. Ask the source owner when unsure; a source containing multiple clusters needs an explicit choice. |
| Namespaces | Set `runner.detection.scope.namespaces` to exact namespace names. An empty list watches all namespaces, including system namespaces. Choose that scope deliberately. |
| Alert source (optional) | Monitoring does not require an alert receiver. To investigate incoming Alertmanager or Datadog alerts too, configure that receiver's credential using [runner setup](alert-investigations.md#before-you-start). |

Check existing telemetry access with the source owner before deploying. For a new telemetry platform, connect [application collection](customer-telemetry.md) after Tokonoma setup; monitoring coverage stays pending until it has data. Configure required [Slack](slack-app.md) for setup reports, status commands, investigation results, and feedback.

Setup and investigations can make model calls and query your integrations. Review the chosen scope and [data flows](data-flows.md) before enabling them.

For a new release, finish preparation and use the [installation command](install.md#3-install). For an existing release, [apply the configuration change](upgrading.md#before-changing-configuration).

## Choose the monitored cluster

Choose the cluster **before applying the monitoring configuration**. Ask the telemetry owner which cluster identity and exact namespace names the query source uses; do not copy the installation's kubeconfig context by default. Merge the choice into the existing runner configuration:

```yaml
runner:
  detection:
    scope:
      cluster: REPLACE_WITH_MONITORED_CLUSTER
      namespaces:
        - REPLACE_WITH_MONITORED_NAMESPACE
```

Use `namespaces: []` only when you intend to include every namespace, including system namespaces. This setting selects one monitoring cluster, not every cluster reachable through a shared telemetry backend. It is a monitoring scope, not a replacement for provider-side access controls.

If setup discovers multiple clusters without a configured choice, it stops and asks for `runner.detection.scope.cluster` rather than guessing. Confirm the choice, save and apply it, then use the setup checks below.

## Check setup and scope

Monitoring starts setup automatically when first enabled. Operators can check it with these commands in a channel where Tokonoma is invited:

```text
@Tokonoma admin status
@Tokonoma admin get plan
```

The status response reports progress, missing access, scope questions, or failures. Confirm that the reported cluster, namespaces, and services match your chosen scope. The plan lists checks and their IDs as a saved setup or refresh snapshot. Use `@Tokonoma detectors list` to see current statuses after enabling or disabling detectors. Report any coverage gaps you find. `@Tokonoma admin` lists the operator commands.

If setup stopped, correct the reported configuration or access problem. To request setup again:

```text
@Tokonoma admin replan
```

## Read the monitoring views

In Slack, `@Tokonoma monitoring summary` requests a fresh report for the last 24 hours in the investigations channel. Operators can retrieve the saved plan with `@Tokonoma admin get plan`. See [Slack commands](slack-app.md#use-tokonoma-in-a-channel).

For a brief in your coding agent, use [`list_daily_summaries`](using-tokonoma.md#review-monitoring-in-your-coding-agent) when your connected server lists it. It reads stored reports and their source investigation IDs without starting a new report or evaluation.

Use `@Tokonoma detectors list disabled` to find explicitly disabled detectors. For unwanted or unhelpful monitoring, use `@Tokonoma detectors disable REPLACE_WITH_DETECTOR_ID` with an ID from the list, report, or plan. It stops future evaluations. An evaluation already running may finish. Use `detectors enable` with the same ID to resume checks. Useful or not useful feedback on a result rates that investigation and is separate from disabling a detector.

When your connected MCP server lists `manage_detectors`, sign in over HTTP and use these arguments:

- `{"action": "list"}` lists non-retired detectors on the newest current monitoring plan, with their saved statuses.
- `{"action": "list", "status": "disabled"}` lists only explicitly disabled detectors on that plan. Their saved status is `rejected`.
- `{"action": "list", "include_history": true}` also includes retained retired detectors and detectors on other plans. You can combine it with `"status": "disabled"`.
- `{"action": "disable", "detector_id": "REPLACE_WITH_DETECTOR_ID"}` disables a detector from the default list. Use `enable` with the same ID to resume checks.

Each list page returns up to 100 detectors. Pass `next_after_id` as `after_id` with the same filters until it is `null`.

Use the local connection from [installation](install.md#4-verify), then open [the local UI](http://localhost:8000/ui/) and choose **Agentic Monitoring**:

- **Coverage** shows the monitored entities, saved detector configuration, and status. Expand a row to read its purpose, query, and available evidence.
- **Significant Findings** shows recorded findings and their associated investigations. Open the investigation record to read the result.

Keep these views on the direct localhost connection. Opening a view does not start setup or activate checks. Use Slack for finding feedback.

## Verify monitoring

A ready runner pod does not prove monitoring is working. When Agentic Monitoring is enabled, confirm that setup completed for the intended scope and detector evaluations are running. Report missing telemetry access, incomplete setup, and inactive or degraded checks as coverage limitations.

To check ongoing evaluations, use the runner port-forward in [runner verification](alert-investigations.md#check-the-deployment). From another terminal:

```sh
curl --fail --show-error --silent http://localhost:8080/metrics | grep runner_detector_evaluations_total
```

Compare the counters across the configured evaluation interval. Investigate repeated degraded or insufficient evaluations; a static coverage list is not evidence of current execution.

When a finding occurs, confirm its investigation completes and open the saved record. Check its result in the required Slack channel for the standard installation. An empty findings view does not prove the monitored systems are healthy. Do not force a production anomaly to test setup; any controlled test needs the system owner's approval.

Verify external alert delivery separately with the [runner checks](alert-investigations.md#check-it-works).
