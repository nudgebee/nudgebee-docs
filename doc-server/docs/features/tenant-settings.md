---
sidebar_position: 15
sidebar_label: Tenant Settings
---

# Tenant Settings

**Admin → Tenant Settings**

Tenant-wide configuration: who may join, how NudgeBee reads your telemetry labels, and which features are switched on. Everything here applies to every account in the tenant.

Editing requires `tenants:Write`. Without it the page is readable and the controls are disabled, with a banner naming the missing permission.

<!-- ![Tenant Settings General tab](./img/tenant-settings-general.png) -->

## General

Two sections, **Tenant Identity** (**Tenant Name**) and **Self-Onboarding**. General and each Label Mapping sub-tab show a **Save** button, and any of them saves pending edits from all of those tabs at once. Toggles on the Features tab apply as soon as you change them. **Allowed Domains** is required when self-onboarding is on.

| Setting | What it controls |
|---|---|
| **Tenant Name** | The display name for the tenant. |
| **Allow self-onboarding via domain login** | Whether someone signing in with a matching email domain gets an account automatically, instead of needing an invite. |
| **Allowed Domains** | The email domains self-onboarding accepts. Only meaningful when self-onboarding is on. |
| **Default Auth Role** | The role a self-onboarded user receives — **tenant_admin** or **tenant_admin_readonly**. |

:::caution Self-onboarding is a membership decision
Turning it on means anyone who can obtain an email address at an allowed domain can enter the tenant at the default role. Self-onboarded users can only receive a tenant-wide role, so use **tenant_admin_readonly** unless you have a reason not to, and give narrower access afterwards with [groups and roles](./user-management.md).
:::

## Label Mapping

NudgeBee has to know which of your labels mean what. Three sub-tabs, one per signal type.

The **Logs** and **Traces** mappings here are the lowest tier you set yourself. An account's own mapping and the integration's **Advanced Settings** both override them. See [Advanced Settings: which mapping wins](../integrations/Observability/advanced-settings.md#which-mapping-wins).

### Logs

Map the field names your logs backend uses for **Pod**, **Namespace** and **App**. To keep one account's logs to one cluster or environment, use **Default Log Filters** on the log integration instead.

### Traces

The same mapping for your tracing backend: **Service name**, **Workload name**, **Span name**, **Duration (ns)** and **Status code**, with the remaining canonical fields under **advanced trace fields**.

### Webhook alerts

For alerts arriving by webhook, name the labels that carry:

- **Subject Name Labels** — what the alert is about (the workload, host or resource).
- **Namespace Labels** — where it lives.
- **Severity Labels** — how bad it is.

Each accepts several keys, because different alert sources name the same thing differently. NudgeBee takes the first one present.

Getting these wrong is the usual reason a webhook alert arrives with no subject, lands in the wrong account, or shows an unexpected severity. If alerts are arriving but look empty, this is the first place to check.

<!-- ![Tenant Settings Label Mapping tab with webhook alert label fields](./img/tenant-settings-labels.png) -->

## Features

Per-tenant feature switches. Tabs group them by category (with a count) plus **All**; **Search feature flags…** finds one by name. Each row shows **Feature**, **When to turn it on**, **Why / notes** and the switch. When a feature is on, a link icon opens the screen it enables. A feature you have never changed shows its default. **Show flag ids** reveals the underlying ids, useful when comparing a tenant's setup with a support request.

Some product surfaces are gated by a feature here rather than by a permission — the AI usage and cost tab is one — so a feature that seems missing for everyone is worth checking here first.

| Category | Feature | Default |
|---|---|---|
| AI investigation & events | **Automatic event analysis** — investigate events as they arrive | On |
| | **Investigate events without service labels** — analyze events that carry no service label | Off |
| | **Auto-raise fix PRs** — open draft pull requests for fixes NuBi finds; nothing merges automatically | Off |
| | **Post event analysis to chat** — post each analysis to the incident's Slack channel | Off |
| | **AI alert prioritisation** — set P0–P3 priority by classifying each alert | On for new tenants |
| | **Alert remediation loop** — a fix plan in the alert's Slack thread, run step by step. See [Automatic Event Analysis](./ai/event-analysis.md) | Off |
| AI assistant | **Memory across conversations** — enables b-Cortex memory | Off |
| | **Assistant can run automations** | Off |
| | **Follow chat channels** — NuBi watches chosen Slack channels | Off |
| | **Answer confidence on investigations** — a confidence chip on investigation answers ([what it shows](./ai/nubi-chat.md#reading-an-answer)) | Off |
| | **Worker Bees** | Off |
| Cost & optimisation | **AI usage and cost tab** (LLM Analyser) | Off |
| | **Daily AI cost digest** | Off |
| | **Kubernetes upgrade planner** | Off |
| | **Optimisation** | Included in your plan |
| Monitoring & detection | **Anomaly detection** | Off |
| | **Identify what a webhook alert is about** | Off |
| | **Connect Azure Monitor logs for AKS clusters automatically** (checks every 6 hours) — see [Azure Monitor Logs for AKS](../integrations/Observability/azure_monitor_aks_logs.md) | Off |
| | **Connect Cloud Logging logs for GKE clusters automatically** (checks every 6 hours) — see [Google Cloud Logging for GKE](../integrations/Observability/google_cloud_logging_gke_logs.md) | Off |
| | **Connect CloudWatch logs for EKS clusters automatically** (checks every 6 hours) — see [CloudWatch Logs for EKS](../integrations/Observability/cloudwatch_eks_logs.md) | Off |
| Access & platform | **Custom roles** <Enterprise/> — enables Admin → Access & Users → Roles. Only a tenant admin can change it. See [Custom Roles](./custom-roles.md) | Off |

The **When to turn it on** column in the product explains each feature in more detail.

## Related

- [Access & Users](./user-management.md)
- [Security](./security.md) — authentication and the role model behind Default Auth Role
- [Missing Alerts & Pipeline Triage](./troubleshooting/alert-pipeline-troubleshooting.md) — when label mapping is the reason an alert looks wrong
