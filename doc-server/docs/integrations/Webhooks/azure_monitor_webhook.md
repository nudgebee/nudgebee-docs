---
sidebar_position: 10
---
# Azure Monitor Webhook

The Azure Monitor webhook integration lets Azure Monitor push alerts into NudgeBee. Each alert becomes a NudgeBee event that can be triaged, correlated with cluster telemetry, and used to trigger automations.

---

## Step 1: Create the Webhook in NudgeBee

1. Navigate to **Admin** > **Integrations** > **Webhooks**.
2. Select **Azure Monitor Webhook** and click **Add Azure Monitor Webhook Account**.
3. Fill in the form:
   * **Name of Azure Monitor Webhook \*** (Required) — a descriptive name, e.g. `azure monitor-prod`.
   * **Select Account \*** (Required) — the NudgeBee account that should receive these events.
4. Click **Save**.

NudgeBee generates a unique webhook URL for the integration, in the same form used by the other inbound webhooks:

```
https://<your-nudgebee-domain>/api/webhooks/azure-monitor?token=<generated-token>
```

Copy the URL exactly as the integration shows it. The path segment is the provider name — lowercase, no `_webhook` suffix — and nothing may follow it. `azure_monitor_webhook` is the integration type NudgeBee stores internally, not a URL you can post to; a URL that does not match the route above is answered by the NudgeBee web app with a 404 and never reaches the alert pipeline.

5. **Copy the webhook URL.** You will paste it into Azure Monitor in the next step.

:::caution
The `token` query parameter authenticates the sender. Treat the full URL as a secret — anyone holding it can create events in your tenant. If it leaks, delete the integration and create a new one to rotate the token.
:::

---

![The Azure Monitor Webhook tile in the Webhooks tab of the integrations catalog](../../../static/img/integrations/webhook-azure-monitor-card.png)

![The Azure Monitor Webhook form, which takes only a name and an account](../../../static/img/integrations/webhook-azure-monitor.png)

## Step 2: Point Azure Monitor at the URL

Create a Azure Monitor action group in Azure Monitor and set its destination to the URL from Step 1:

- **Method**: `POST`
- **Content-Type**: `application/json`
- **URL**: the NudgeBee webhook URL, token included

Then attach it to the alert rules whose notifications you want in NudgeBee. Send a test notification if Azure Monitor offers one.

> **Reference:** [Azure Monitor action group documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/action-groups)

---

## Step 3: Verify

1. Trigger a test notification from Azure Monitor, or wait for a real alert to fire.
2. In NudgeBee, open **Troubleshoot** > **All Events**. The event should appear within a few seconds.
3. Open it and confirm the alert name and severity carried across, and that the impacted workload is linked where the payload identifies one.

---

## Optional: Accept Only Azure Secure Webhook Deliveries

With a plain **Webhook** action, the token in the URL is the only proof of who sent an alert. Azure's **Secure Webhook** action also sends a Microsoft Entra token with each alert. Once you save the settings below, NudgeBee accepts a delivery only when that token shows it came from Azure Monitor action groups for your app registration. Anything else gets `401` and creates no event.

You need a Microsoft Entra **Application Administrator** in your tenant for steps 1 and 2.

1. **Register an app for NudgeBee** in Microsoft Entra ID (**App registrations** > **New registration**). Under **Expose an API**, set an **Application ID URI**. The default, `api://<application ID>`, is fine.
2. **Grant Azure Monitor access to the app.** Run the PowerShell script from [Configure authentication for Secure webhook](https://learn.microsoft.com/azure/azure-monitor/alerts/action-groups#configure-authentication-for-secure-webhook) with your tenant ID and the app's object ID. It creates the `ActionGroupsSecureWebhook` role on the app and assigns it to Microsoft's *AzNS AAD Webhook* service principal. NudgeBee requires that role.
3. **In NudgeBee**, edit the Azure Monitor webhook integration and fill in:
   * **Secure Webhook: Entra tenant ID**: the Directory (tenant) ID.
   * **Secure Webhook: application ID**: the app's Application (client) ID.
   * **Secure Webhook: application ID URI**: only if you changed it from `api://<application ID>`.
4. **In the action group**, replace the Webhook action with a **Secure Webhook** action. Select the app from step 1 and paste the same NudgeBee URL. **Keep `?token=` in the URL**: it tells NudgeBee which integration the alert is for.
5. Click **Test action group** in Azure. If it returns `401`, the response names the problem, such as the wrong tenant, the wrong app or a missing role. The same reason appears as a *Rejected* entry in the integration's Activity Log.

:::caution
Azure does not retry a `401`, so alerts sent while a setting is wrong are lost. Run **Test action group** after every change to these settings.
:::

The token shows that the alert was sent by Azure Monitor action groups for your app registration. It does not name the Azure subscription the action group belongs to, so keep the webhook URL secret as well: a delivery needs both.

:::note Self-hosted installs
NudgeBee fetches Microsoft's signing keys from `https://login.microsoftonline.com`, through `HTTPS_PROXY` if one is set. If it cannot reach that host, Secure Webhook deliveries get `503`, which Azure retries, and the API server logs the failure. Webhooks without these settings never contact Microsoft.
:::

To turn the check off, clear the Secure Webhook settings and switch the action back to a plain Webhook.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| No event appears | Azure Monitor cannot reach the NudgeBee URL | Confirm the NudgeBee endpoint is reachable from Azure Monitor's notification sender. Check egress rules on both sides. |
| HTTP `400` with `webhook validation failed` | The `token` parameter is missing or wrong | Re-copy the full URL from the integration — the token is part of the query string, and is easy to drop when pasting. |
| Event appears with no workload linked | The payload carries no identifier NudgeBee can match | Include the resource, host or service name in the alert payload so it can be matched to a workload. |
| Duplicate events for one alert | Two notification rules point at the same URL | Consolidate them in Azure Monitor, or use separate integrations per environment. |
| Alerts never resolve in NudgeBee | Only firing notifications are being sent | Configure Azure Monitor to send resolution notifications to the same destination. |
| HTTP `401` `Authorization: Bearer token missing` | Secure Webhook settings are saved, but the action is a plain Webhook | Use a Secure Webhook action, or clear the Secure Webhook settings. |
| HTTP `401` `token lacks the ActionGroupsSecureWebhook role` | Microsoft's setup script was not run for this app | Run step 2 of the Secure Webhook setup for the app selected in the action. |
| HTTP `401` `token was issued by another Entra tenant` or `token is for another application` | The tenant ID or application ID saved in NudgeBee doesn't match the app selected in the action | Copy both IDs again from the app's **Overview** page in Microsoft Entra ID. |
| HTTP `401` `webhook token missing or unknown` on a Secure Webhook action | `?token=` was dropped from the URL | Paste the full URL from the integration, token included. |
| HTTP `503` on a Secure Webhook action | NudgeBee cannot reach `login.microsoftonline.com` | Allow egress from NudgeBee to that host. |

---

## Helpful Links

- [Webhooks overview](./index.md)
- [Azure Monitor action group documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/action-groups)
- [Configure authentication for Secure webhook](https://learn.microsoft.com/azure/azure-monitor/alerts/action-groups#configure-authentication-for-secure-webhook)
- [Workflow triggers](../../features/workflow-builder/triggers.md)
