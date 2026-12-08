---
sidebar_position: 1
---
# Datadog

NudgeBee connects to **Datadog** to read the **logs**, **metrics** and **traces** your Datadog organization already holds, and uses them during investigations, on event evidence cards and in nubi's answers.

To connect, you need three values from Datadog: an **API key**, an **Application key**, and your **site**. This page shows where to find each one, then how to enter them in NudgeBee.

NudgeBee only reads from Datadog. The one exception is optional: managing Datadog monitors from NudgeBee needs write access to monitors (see [Permissions](#permissions)).

---

## Before you start

- A Datadog user who can create an **API key**. In most organizations that means the **Datadog Admin Role**. Ask your Datadog admin if **New Key** is greyed out for you.
- A Datadog user, or a **service account**, with at least the **Datadog Read Only Role** to own the **Application key**. The key can never do more than its owner can.
- About five minutes.

:::tip Use a service account for production
An Application key belongs to a user. If that person leaves and their user is disabled, the key stops working and NudgeBee loses access. To avoid that, create the key under **Organization Settings** > **Service Accounts**.
:::

---

## Step 1: Open Organization Settings in Datadog

1. Sign in to Datadog.
2. Hover over your avatar in the top-right corner and click **Organization Settings**.

![The Datadog account menu with Organization Settings highlighted](../../../static/img/integrations/datadog-org-settings-menu.png)

Steps 2 and 3 both use the **Access** section of the left-hand menu.

---

## Step 2: Create an API key

1. In the left-hand menu, under **Access**, click **API Keys**.
2. Click **New Key** in the top-right corner.

![The Datadog API Keys page, with API Keys and New Key highlighted](../../../static/img/integrations/datadog-api-keys.png)

3. Enter a name that says who uses the key, for example `NudgeBee`, and click **Create Key**.

![The New API Key dialog in Datadog](../../../static/img/integrations/datadog-new-api-key.png)

4. Copy the key value. You will paste it into the **API Key** field in NudgeBee.

You can also reuse an existing API key. Using a separate one means you can revoke NudgeBee's access later without affecting your Datadog Agents.

---

## Step 3: Create an Application key

1. In the left-hand menu, under **Access**, click **Application Keys**.
2. Click **New Key**.

![The Datadog Application Keys page, with Application Keys and New Key highlighted](../../../static/img/integrations/datadog-application-keys.png)

3. Enter a name, for example `NudgeBee`, and click **Select Scopes**.

![The New Key dialog for an Application key in Datadog](../../../static/img/integrations/datadog-new-application-key.png)

Datadog suggests a *Personal Access Token* in this dialog. NudgeBee needs an **Application key**, so ignore that suggestion.

4. Choose the key's scopes:
    - **Simplest:** click **Select All Read**. That covers everything NudgeBee reads.
    - **Least privilege:** use **Filter Scopes** to tick only the scopes listed under [Permissions](#permissions).

![The Select Key Scopes dialog, with Filter Scopes, Select All Read and Create Key](../../../static/img/integrations/datadog-application-key-scopes.png)

5. Click **Create Key**, then copy the key value from the dialog that appears. You will paste it into the **App Key** field in NudgeBee.

:::caution Copy the Application key right away
If your organization has **One Time Read Mode** turned on, Datadog shows the key only once. If you lose it, create a new one.
:::

---

## Step 4: Find your Datadog site

Your site is the host name your Datadog organization lives on. You can find it in two places:

- **The Organization Settings header.** It reads **Site:** followed by the value to copy.

  ![The Datadog header showing Site: us5.datadoghq.com](../../../static/img/integrations/datadog-site-label.png)

- **Your browser's address bar.** Copy the host part only, for example `us5.datadoghq.com` from `https://us5.datadoghq.com/dashboard/lists`.

| Datadog region | Enter in **Site** |
|---|---|
| US1 | `app.datadoghq.com` |
| US3 | `us3.datadoghq.com` |
| US5 | `us5.datadoghq.com` |
| EU1 | `app.datadoghq.eu` |
| AP1 | `ap1.datadoghq.com` |
| AP2 | `ap2.datadoghq.com` |
| US1-FED | `app.ddog-gov.com` |

NudgeBee tidies the value for you. It removes `https://`, `www.` and a trailing `/`. It also corrects a bare `datadoghq.com`, `datadoghq.eu` or `ddog-gov.com` to its `app.` host. A value with a path, such as `us5.datadoghq.com/dashboard`, is rejected.

The keys only work on their own site. A valid key entered with the wrong site fails as an **invalid API key**.

---

## Step 5: Add the integration in NudgeBee

Go to **Admin** > **Integrations** > **Observability**, select **Datadog**, and click **Add Datadog Account**.

![The Datadog tile in the Observability tab of the integrations catalog](../../../static/img/integrations/obs-datadog-card.png)

![The Add Datadog Account form](../../../static/img/integrations/obs-datadog.png)

### Fields

| Field | What to enter |
|---|---|
| **Connection Mode** | **Direct** (default): NudgeBee calls Datadog's API itself. **Proxy Agent**: choose this if your network does not let NudgeBee reach Datadog directly. The call goes through a [Proxy Agent](../../installation/proxy-agent/index.md) inside your network. Both modes have the same fields, but Test Connection checks less in this mode (see [Test and save](#test-and-save)). |
| **Site \*** | The value from [Step 4](#step-4-find-your-datadog-site), for example `us5.datadoghq.com`. |
| **API Key \*** | The API key from [Step 2](#step-2-create-an-api-key). It is stored encrypted. |
| **App Key \*** | The Application key from [Step 3](#step-3-create-an-application-key). It is stored encrypted. |
| **Integration Config Name \*** | A name you will recognize later, for example `Datadog Production`. |
| **Accounts \*** | The NudgeBee account or accounts whose workloads Datadog monitors. |
| **Environments** | Optional. Groups this integration with the accounts and tools of the same environment. |
| **Default Log / Traces / Metrics Provider** | If an account has more than one source for a signal, investigations use the one marked default. Tick the signals Datadog should own. These checkboxes become available after you select an account. |

### Test and save

1. Click **Test Connection**. What it checks depends on the connection mode:
    - **Direct:** first the **API key**, with Datadog's `/api/v1/validate` endpoint. Then it uses both keys to read one recent **log**, the **metrics** list and one recent **span**. This confirms that the Application key can read all three.
    - **Proxy Agent:** the agent calls Datadog's `/api/v2/validate_keys` once. That confirms both keys are valid, but not what they can read, so a key without the right scopes still passes. Errors start with `connection test failed:`.
2. *(Optional)* Expand **Advanced Settings** to scope this integration to one cluster or environment, or to map field names your pipeline spells differently. See [Advanced Settings](./advanced-settings.md).
3. Click **Save**. It stays disabled until a test succeeds.

---

## Permissions

The Application key can only do what its owner's role allows. The **Datadog Read Only Role** is enough for everything except managing monitors.

If you scope the key instead of using **Select All Read**, tick these scopes:

| Scope | What NudgeBee uses it for | Checked by Test Connection |
|---|---|---|
| `logs_read_data` | Searching and counting logs | Yes |
| `metrics_read` | Listing metrics | Yes |
| `apm_read` | Searching traces and spans | Yes |
| `timeseries_query` | Metric graphs and metric queries | No |
| `apm_service_catalog_read` | Service catalog lookups | No |
| `monitors_read` | Reading monitors and their state | No |
| `events_read` | Datadog events in investigations | No |
| `hosts_read` | Host details in investigations | No |
| `incident_read` | Datadog incidents in investigations | No |
| `monitors_write` | *Optional.* Creating, editing and deleting Datadog monitors from NudgeBee | No |

The last column applies to **Direct** mode. In **Proxy Agent** mode Test Connection checks no scopes at all. Either way, a key without `timeseries_query` passes the test, but metric graphs then come back empty or with an error. If you scope the key yourself, check that the whole list is ticked.

A few nubi lookups (containers, Real User Monitoring errors on Datadog alert events, and the APM service map) call other Datadog APIs. **Select All Read** covers those too. A key scoped to the list above can leave them empty.

---

## Troubleshooting

Each heading below is an error Test Connection shows in **Direct** mode. NudgeBee puts `datadog config validation failed:` in front of it.

### `invalid API key, verify your Datadog API key is correct and active`

- The **Site** is wrong. Keys from one site are rejected by every other site. Copy the site again from the **Site:** label ([Step 4](#step-4-find-your-datadog-site)).
- The API key was revoked, or the API key and Application key were pasted into each other's fields. An API key is 32 characters and an Application key is 40.

To check the API key outside NudgeBee, replace the site and key in this command and run it:

```bash
curl "https://<your-site>/api/v1/validate" -H "DD-API-KEY: <your-api-key>"
```

`{"valid":true}` means the key and site are right.

### `invalid application key or insufficient permissions…`

None of the three test reads (logs, metrics and traces) succeeded, and Datadog refused at least one. Either the Application key is wrong or revoked, or its owner has no read role. Make sure the owner has at least the **Datadog Read Only Role**, or create a new key.

### `application key is missing permissions for: Logs, Traces`

The key works, but its scopes leave out the data types named in the error. Edit the key's scopes in Datadog under **Organization Settings** > **Application Keys** and add the missing ones: `logs_read_data` for Logs, `metrics_read` for Metrics, `apm_read` for Traces.

### `could not connect to Datadog at "…"` or `… is not a valid Datadog API endpoint`

The **Site** is not a Datadog host. Common mistakes are typos and a company SSO URL. Use a value from the table in [Step 4](#step-4-find-your-datadog-site). If NudgeBee cannot reach the internet from your network, switch **Connection Mode** to **Proxy Agent**.

### `datadog site must be the base host only — remove the path`

You pasted a full URL. Keep the host only, for example `us5.datadoghq.com`.

### Connected, but evidence cards show no logs or metrics for a workload

NudgeBee finds a workload's data by the standard Kubernetes tags the Datadog Agent adds. Check in Datadog that the workload's data carries them:

- **Metrics:** `kube_namespace`, `kube_deployment` (or `kube_stateful_set` / `kube_daemon_set`), `pod_name` and `kube_container_name`.
- **Logs and traces:** `kube_namespace`, `kube_deployment`, `pod_name`, `kube_node` and `container_name`.

If your logs or traces use different names, map them under [Advanced Settings](./advanced-settings.md). Metric tag names are fixed and cannot be remapped.

---

## Related

- [Datadog Webhook](../Webhooks/datadog_webhook.md): send Datadog monitor alerts to NudgeBee as events. With this integration in place, each alert event gets related logs, traces and metrics attached automatically.
- [Advanced Settings: default filters and field mapping](./advanced-settings.md)
- Datadog's own guide: [API and Application Keys](https://docs.datadoghq.com/account_management/api-app-keys/)
