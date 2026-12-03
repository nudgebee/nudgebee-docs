---
sidebar_position: 1
---
# Webhooks

NudgeBee supports **inbound webhooks** that allow external monitoring, alerting and automation tools to push events directly into NudgeBee. When an alert fires, NudgeBee automatically creates an enriched event.

---

## Supported Webhook Integrations

Create any of these from **Admin** > **Integrations** > **Webhooks**.

### Documented

| Integration | Description |
|-------------|-------------|
| [Datadog Webhook](./datadog_webhook.md) | Receive Datadog monitor alert notifications enriched with related telemetry data. |
| [Dynatrace Webhook](./dynatrace_webhook.md) | Receive Dynatrace problem notifications enriched with related logs and traces. |
| [New Relic Webhook](./newrelic_webhook.md) | Receive New Relic alert notifications enriched with logs, traces, and entity details. |
| [SolarWinds Webhook](./solarwinds_webhook.md) | Receive SolarWinds alert notifications into NudgeBee. |
| [PagerDuty Webhook](./pagerduty_webhook.md) | Receive PagerDuty incident notifications and trigger NudgeBee troubleshooting workflows. |
| [ServiceNow Webhook](./servicenow_webhook.md) | Receive ServiceNow incident notifications into NudgeBee. |
| [GCP Cloud Monitoring Webhook](./gcp_monitoring_webhook.md) | Receive GCP Cloud Monitoring alert notifications with metric details and resource context. |
| [Automation Webhook](./automation_webhook.md) | Trigger a NudgeBee workflow from any system that can send an HTTP request. |
| [ZenDuty Webhook](./zenduty_webhook.md) | Receive ZenDuty incident notifications into NudgeBee. |
| [Azure Monitor Webhook](./azure_monitor_webhook.md) | Receive Azure Monitor alert notifications with resource and metric context. |
| [Elasticsearch Webhook](./elasticsearch_webhook.md) | Receive alerts raised by Elasticsearch/Kibana rules and watchers. |
| [OpenObserve Webhook](./openobserve_webhook.md) | Receive OpenObserve alert notifications into NudgeBee. |
| [CubeAPM Webhook](./cubeapm_webhook.md) | Receive CubeAPM alert notifications, and close the event when the alert resolves. |
| [SigNoz Webhook](./signoz_webhook.md) | Receive SigNoz alert notifications, attached to the workload the alert names. |
| [Prometheus Alertmanager Webhook](./prometheus_alertmanager_webhook.md) | Receive alerts from an Alertmanager outside the agent's cluster, attached to the workload the alert names. |
| [Grafana Webhook](./grafana_webhook.md) | Receive Grafana Alerting notifications, attached to the workload the alert names. |
| [Event Webhook](./event_webhook.md) | Send alerts from any tool that can POST JSON, using NudgeBee's documented format. |
| [SolarWinds Platform (Orion) Webhook](./orion_webhook.md) | Receive alerts from self-hosted SolarWinds Platform or Orion Platform, and close the event when the alert resets. |
| [ScienceLogic SL1 Webhook](./sciencelogic_webhook.md) | Receive ScienceLogic SL1 events from a Run Book action, routed to each customer's account by SL1 organization. |
| [Site24x7 Webhook](./site24x7_webhook.md) | Receive Site24x7 monitor alerts, closed when the monitor is Up, and linked to the VM or Kubernetes workload they name. |

### Currently Unavailable

The [Splunk Webhook](./splunk_webhook.md) card is greyed out on the Webhooks screen, so new Splunk webhooks can't be created.

---

## How It Works

1. **Create the webhook integration** in NudgeBee under **Admin** > **Integrations** > **Webhooks**.
2. **Copy the generated webhook URL** and configure it in your external tool.
3. When your external tool fires an alert, it sends a payload to the NudgeBee webhook URL.
4. NudgeBee parses the payload, creates an event, and enriches it with related telemetry data.
