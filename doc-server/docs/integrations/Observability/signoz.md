---
sidebar_position: 14
---
# SigNoz

NudgeBee connects to [SigNoz](https://signoz.io/) to read the **logs** and **metrics** it already holds, and to create and sync **alert rules** in it. It works with SigNoz Cloud and with your own self-hosted SigNoz, either directly or through a [Proxy Agent](../../installation/proxy-agent/index.md) running in your network. No Kubernetes agent is needed, so this also works for a SigNoz that runs outside your clusters.

To connect, you need two things from SigNoz: its **URL**, and a way to sign in. You can sign in with an **API key** (recommended) or a user's **email and password**. This page shows where to find each one, then how to enter them in NudgeBee.

Both SigNoz generations are supported. NudgeBee detects which login API your instance exposes, so current releases and older self-hosted ones (the v0.51 era) connect with the same settings.

:::note What this integration covers
Logs, metrics and alert rules. SigNoz alert notifications come in through the separate [SigNoz Webhook](../Webhooks/signoz_webhook.md). Traces are not read from SigNoz yet. See [Limitations](#limitations).
:::

:::tip Agent-based SigNoz is a separate path
If your SigNoz is in the same cluster as the NudgeBee Kubernetes Agent, you can connect it through the agent instead. See [Connect SigNoz via the agent](../../installation/agent/connect/logging/signoz.md). Use that page's Helm settings, not this page's form.
:::

---

## Before you start

- A SigNoz user with the **Admin** role, to create a service account and its key. On older releases, any user can create an access token for themselves.
- The address of your SigNoz:
  - **SigNoz Cloud:** `https://<tenant>.signoz.cloud`
  - **Self-hosted:** the address you open SigNoz on, for example `https://signoz.example.com`. From inside the same cluster, you can use the Service address instead, for example `http://signoz.signoz.svc.cluster.local:8080`.
- If NudgeBee cannot reach your self-hosted SigNoz, a [Proxy Agent](../../installation/proxy-agent/index.md) running in a network that can.
- About five minutes.

:::tip Use an API key for production
A password login belongs to a person. If that user leaves or their password changes, NudgeBee loses access. An API key on a service account doesn't depend on anyone's login, and it is the only option if your organization is SSO-only.
:::

---

## Step 1: Create a service account in SigNoz

Skip to [Step 3](#step-3-add-the-integration-in-nudgebee) if you will sign in with an email and password.

1. In SigNoz, open **Settings** (the gear icon at the bottom of the left-hand bar).
2. Under **Identity & Access**, click **Service Accounts**.
3. Click **New Service Account**.

![The SigNoz Service Accounts page, with New Service Account at the top right](../../../static/img/integrations/signoz-service-accounts.png)

4. Enter a name that says who uses it, for example `nudgebee`, and click **Create Service Account**.

![The New Service Account dialog in SigNoz](../../../static/img/integrations/signoz-new-service-account.png)

5. In the **Service Account Details** panel that opens, choose a role under **Roles**:
    - **signoz-viewer** is enough to read logs and metrics.
    - **signoz-editor** is needed if NudgeBee should also create and manage alert rules (see [Alert rules](#alert-rules)).
6. Click **Save Changes**.

![The Service Account Details panel with the signoz-viewer role selected](../../../static/img/integrations/signoz-service-account-role.png)

:::info Older SigNoz releases
Releases without a **Service Accounts** page use personal access tokens instead. Open **Settings** > **Access Tokens**, create a token, and use it as the API key in Step 3. The token has the role of the user who created it.
:::

---

## Step 2: Create an API key

1. In the same **Service Account Details** panel, open the **Keys** tab and click **Add Key**.
2. Enter a name, for example `nudgebee`. Leave **Expiration** on **No Expiration**, or set a date and plan to rotate the key before it.
3. Click **Create Key**.

![The Add a New Key dialog in SigNoz](../../../static/img/integrations/signoz-add-key.png)

4. Copy the key. You will paste it into the **Signoz API Key** field in NudgeBee.

![The Key Created Successfully dialog, with the key value hidden](../../../static/img/integrations/signoz-key-created.png)

:::caution Copy the key right away
SigNoz shows the key only once. If you lose it, delete it and add a new one.
:::

---

## Step 3: Add the integration in NudgeBee

1. In NudgeBee, go to **Admin** > **Integrations** > **Observability** and select **SigNoz**.

![The SigNoz tile in the Observability tab of the integrations catalog](../../../static/img/integrations/obs-signoz-card.png)

2. Click **Add Signoz Account**.
3. Fill in the form. The fields are described below.

With an API key, the form looks like this:

![The Add Signoz Account form with Signoz Auth Type set to API Key](../../../static/img/integrations/obs-signoz-api-key.png)

With a password, **Signoz API Key** is replaced by **Signoz Username** and **Signoz Password**:

![The Add Signoz Account form with Signoz Auth Type set to Password](../../../static/img/integrations/obs-signoz.png)

### Fields

| Field | What to enter |
|---|---|
| **Connection Mode** | **Direct** (the default): NudgeBee calls SigNoz itself. **Proxy Agent**: calls go through a Proxy Agent in your network, for a self-hosted SigNoz NudgeBee cannot reach. SigNoz Cloud must use **Direct**. |
| **Signoz Mode** \* | **Self Hosted** (the default) for your own SigNoz, or **Cloud** for a `*.signoz.cloud` tenant. |
| **Signoz URL** \* | The base address only, for example `https://signoz.example.com` or `https://<tenant>.signoz.cloud`. See the rules below. |
| **Signoz Auth Type** | **API Key** or **Password** (the default). The form shows only the fields the type needs. |
| **Signoz API Key** \* | The key from Step 2. Shown for **API Key**. Stored encrypted. |
| **Signoz Username** \* | The email address of a SigNoz user that can read logs. Shown for **Password**. |
| **Signoz Password** \* | That user's password. Shown for **Password**. Stored encrypted. |
| **Integration Config Name** \* | A name you will recognize, for example `Production SigNoz`. It can't be changed after saving. |
| **Accounts** \* | The NudgeBee accounts whose workloads this SigNoz holds data for. |
| **Environments** | Optional. Groups this integration with the accounts and tools of the same environment. |
| **Default Log Provider** | Tick it so the accounts' Logs pages and nubi read logs from SigNoz. |
| **Default Metrics Provider** | Tick it so the accounts' metrics pages, workload charts and nubi read metrics from SigNoz, and so alert rules created for the accounts go to SigNoz. SigNoz serves metrics **only** when this is ticked. |

**Rules for Signoz URL:**

- Start it with `https://` or `http://`.
- Enter the host, and the port if it has one, and nothing else. A path such as `/home`, a query string or a trailing `/` is rejected, and the message shows the address to use instead.
- For an in-cluster SigNoz, current charts expose one Service named after the Helm release on port `8080`, for example `http://signoz.signoz.svc.cluster.local:8080`. Older charts expose `<release>-query-service` on `8080` and `<release>-frontend` on `3301`. Either works.

### Which authentication should I choose?

| Situation | Use |
|---|---|
| Your SigNoz organization allows email and password login | Either. A password is quickest to set up |
| Your organization is **SSO-only** | **API key.** A password login is refused |
| You would rather not store a person's password | **API key** |
| Your SigNoz is older and has no **Service Accounts** page | An access token from **Settings** > **Access Tokens**, or a password |

:::info How the password login works
NudgeBee signs in to SigNoz and caches the resulting token in memory, refreshing it before it expires. It does not log in on every query. Current releases use SigNoz's session API and older ones its legacy login endpoint. With **Self Hosted**, NudgeBee detects which one your SigNoz has.
:::

---

## Step 4: Test and save

1. Click **Test Connection**.
    - With an **API key**, NudgeBee reads SigNoz's list of log attributes, the same call the Logs page makes first. A key that can't read logs fails here rather than on your first search.
    - With a **password**, NudgeBee performs a real sign-in, skipping any cached token, so the test always proves the credentials.
    - With **Proxy Agent**, the test checks that the Proxy Agent can reach the SigNoz URL. It doesn't check the credentials. The first log search does.
2. *(Optional)* Expand **Advanced Settings** to set **Default Log Filters** and **Log Label Mapping**. See [Advanced Settings](./advanced-settings.md).
3. Click **Save**.

If the test fails, the message tells you what to fix:

| Message | Cause | Fix |
|---|---|---|
| `invalid SigNoz API key` | The key is wrong, revoked or expired | Add a new key in SigNoz (Step 2) |
| `the SigNoz API key is valid but not allowed to read logs …` | The service account has no role, or one that is too narrow | Give it at least **signoz-viewer** (Step 1) |
| `invalid SigNoz credentials for <email>` | Wrong email or password | Re-enter them. Check for trailing spaces |
| `SigNoz at <url> has no user <email>` | No such user in that SigNoz | Use an existing SigNoz user's email |
| `the SigNoz organization of <email> allows SSO login only …` | Password login is turned off for the organization | Switch **Signoz Auth Type** to **API Key** |
| `SigNoz rejected the login request: <message>` | SigNoz refused the request itself | Read the quoted SigNoz message |
| `signoz_url must be the base URL only …` or `signoz_url must not end with a trailing slash …` | The URL has a path or ends in `/` | Use the address the message suggests |
| `URL did not answer like the SigNoz query API …` (API key), `SigNoz exposes neither /api/v2/sessions nor /api/v1/login at <url>` (password), or `… SigNoz Cloud must answer /api/v2/sessions/context …` (Cloud) | The URL points at something else, or a login page or proxy sits in front of SigNoz | Use SigNoz's own address |
| `failed to connect to SigNoz at <url>: …` | NudgeBee can't reach that address | Check the host, port and any firewall. For a private SigNoz, use **Proxy Agent** |
| `SigNoz is not reachable (HTTP 502/503/504) …` | SigNoz, or a proxy in front of it, is down | Check that SigNoz is running |
| `a forager is for a SigNoz Nudgebee cannot reach; SigNoz Cloud is public …` | **Cloud** was combined with **Proxy Agent** | Set **Connection Mode** to **Direct** |

With **Proxy Agent**, the URL messages and the Cloud message appear when you click **Save**, not on **Test Connection**.

---

## What Gets Connected

### Logs

Once SigNoz is the account's log provider, these read from it:

- **Monitoring → Logs → Query Log**, in **Builder**, **Code** and **AI** modes
- **Log Groups**, which cluster error-level records into patterns with counts
- A workload's **Logs** tab
- **nubi**, for log questions
- Log evidence on events, through the SigNoz logs enricher

**Filters.** The builder offers 18 operators: `=`, `!=`, `in`, `not in`, `LIKE`, `NOT LIKE`, `ILIKE`, `contains`, `icontains`, `not icontains`, `=~` (regex), `!~` (not regex), `exists`, `is null`, `>`, `>=`, `<` and `<=`.

**OR and NOT** are supported. SigNoz's own query builder can't express OR, so NudgeBee runs one query per branch in a single request and merges the results. A filter that would expand beyond 25 queries is refused with a message asking you to simplify it.

**Log field mappings.** NudgeBee's field names map onto SigNoz's OpenTelemetry attribute names. Override them per account in **Log Label Mapping**.

| NudgeBee Field | SigNoz Field |
|----------------|--------------|
| `message` | `body` |
| `namespace` | `k8s.namespace.name` |
| `pod` | `k8s.pod.name` |
| `container` | `k8s.container.name` |
| `node` | `k8s.node.name` |
| `workload`, `app` | `k8s.deployment.name`, `k8s.statefulset.name`, `k8s.daemonset.name`, `k8s.job.name`, `k8s.cronjob.name` |
| `cluster` | `k8s.cluster.name` |
| `host`, `hostname` | `host.name` |
| `service` | `service.name` |
| `severity`, `level` | `severity_text` |

A filter on `app` or `workload` matches a workload of **any** kind, so a StatefulSet, DaemonSet, Job or CronJob is found as readily as a Deployment. Filtering on the native attribute instead, for example `k8s.deployment.name`, still matches Deployments only.

**Log levels ignore case.** `level = error` matches records stored as `ERROR`, and `warn` also matches `WARNING`.

### Metrics

Once SigNoz is the account's **default metrics provider**, these read from it:

- **Monitoring → Metrics → Query Metrics**, in **Builder** and **Code** modes. The builder lists SigNoz's metric names, labels and label values.
- The cluster **Summary** utilization (CPU and memory usage, totals, p50/p90 and peak)
- A workload's CPU and memory columns and its **Utilization Trends** charts, against its requests and limits
- Node CPU and memory against allocatable capacity
- **nubi**, for metric questions
- Metric evidence on events that uses the same charts

**Query language.** SigNoz runs PromQL. Metrics sent by SigNoz's OpenTelemetry collectors keep their dotted names, which PromQL writes in quoted form:

```
sum by ("k8s.deployment.name") ({"k8s.pod.memory.working_set", "k8s.namespace.name"="shop"})
```

You can also type the names bare, for example `sum by (k8s.deployment.name) (k8s.pod.memory.working_set{k8s.namespace.name="shop"})`. NudgeBee quotes dotted names before sending the query.

**Charts need SigNoz's Kubernetes collector.** The workload, node and cluster charts are built on the metrics that SigNoz's `k8s-infra` collector publishes, such as `container.cpu.usage`, `container.memory.working_set`, `k8s.container.cpu_request` and `k8s.node.allocatable_cpu`. These are gauges already in cores and bytes. If SigNoz holds none of them, the charts say so instead of drawing empty lines.

> **Reference:** [SigNoz Kubernetes infrastructure monitoring](https://signoz.io/docs/infrastructure-monitoring/k8s-metrics/)

### Alert rules

When SigNoz is the account's default metrics provider, an alert rule created in NudgeBee (for example from a workload's **Create Alert**) is created in SigNoz. NudgeBee can also update, disable and delete those rules, and sync the rules that already exist in SigNoz into NudgeBee.

- **PromQL rules.** Write the condition the Prometheus way, for example `max by ("k8s.pod.name") ({"k8s.container.restarts"}) > 5`. Every series the expression returns fires, as on Prometheus. A **duration** means the condition must hold for that whole window.
- **Log rules** (SigNoz v0.118 and later) count the log lines that match a filter expression.
- **Notifications go to NudgeBee.** Every rule NudgeBee creates notifies the SigNoz channels whose URL carries this account's [SigNoz Webhook](../Webhooks/signoz_webhook.md) token, so firing alerts come back as NudgeBee events. Set that webhook and channel up first. Otherwise rule creation fails with a message saying which one is missing.
- **SigNoz versions.** NudgeBee reads your SigNoz release and writes the rule format it accepts: the current format from v0.118, the older one before.
- **Credentials.** Rule management uses the same login as logs and metrics. An API key needs the **signoz-editor** role.
- **Not through a Proxy Agent.** Alert rules can't be managed for a SigNoz connected with **Proxy Agent**.

---

## Verify the Integration

1. Click **Test Connection** on the saved integration, from its row menu. Confirm it succeeds.
2. Go to **Monitoring** > **Logs** > **Query Log** and filter on `namespace`. Confirm records appear.
3. Open the **Log Groups** tab. Confirm error groups appear with counts and a recent **Last Time**.
4. Ask nubi a log question, for example "show error logs from the last hour", and confirm the answer cites SigNoz records.
5. If SigNoz is the default metrics provider: open **Monitoring** > **Metrics** > **Query Metrics**, confirm the provider shows **SigNoz**, and run a query. Then open a workload's **Utilization Trends** and confirm CPU and memory charts render.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| Test succeeds but no logs appear | The account's default log provider is still another integration | Tick **Default Log Provider**, or set the default on the Integrations grid |
| A filter on a NudgeBee field name returns nothing | Your pipeline names fields differently from the OpenTelemetry defaults | Map them in **Log Label Mapping**. See [Advanced Settings](./advanced-settings.md) |
| `this filter needs N SigNoz queries …` | An OR filter expands past the limit of 25 queries | Simplify the OR conditions, or split the search |
| `sorting by "<column>" is not supported with an OR filter` | A non-time sort can't be applied across OR branches | Sort by time, or remove the OR |
| Logs from other clusters appear | One SigNoz holds several clusters | Add a **Default Log Filter** on `k8s.cluster.name`. See [Advanced Settings](./advanced-settings.md) |
| Password login worked before and now fails | The organization switched to SSO-only | Switch **Signoz Auth Type** to **API Key** |
| An API key stopped working | The key expired, was deleted, or its service account was deleted | Add a new key (Step 2) and update the integration |
| Metrics pages still show another provider | SigNoz is not the account's default metrics provider | Tick **Default Metrics Provider** |
| Charts say SigNoz has no Kubernetes metrics | SigNoz's `k8s-infra` collector is not installed on the cluster | Install it, or query the metrics you do have from **Query Metrics** |
| A query with a classic name such as `container_cpu_usage_seconds_total` returns nothing | Current SigNoz stores the dotted OpenTelemetry names | Use the dotted name, for example `container.cpu.usage` |
| Creating an alert rule fails with `SigNoz needs a notification channel on every alert rule …` | The account has no SigNoz Webhook integration | Add a [SigNoz Webhook](../Webhooks/signoz_webhook.md) for the account |
| Creating an alert rule fails with `no SigNoz notification channel posts to this account's Nudgebee SigNoz webhook …` | No SigNoz channel URL carries this account's webhook token | Add the webhook URL, `?token=` included, as a Webhook channel in SigNoz |

---

## Limitations

- **No traces yet.** Traces are not read from SigNoz. Connect another trace provider; see the [Observability integrations overview](./index.md).
- **Some workload panels stay empty.** Disk I/O and HTTP panels are not built from SigNoz metrics yet.
- **Metrics only as the marked default.** SigNoz serves metrics only when **Default Metrics Provider** is ticked.
- **The agent path is configured separately.** Connecting SigNoz here doesn't change an agent that has its own `runner.signoz` settings.

---

## Helpful Links

- [SigNoz documentation](https://signoz.io/docs/)
- [SigNoz Webhook](../Webhooks/signoz_webhook.md)
- [Connect SigNoz via the NudgeBee agent](../../installation/agent/connect/logging/signoz.md)
- [Default filters and field mapping](./advanced-settings.md)
- [Observability integrations overview](./index.md)
