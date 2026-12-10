---
sidebar_position: 12
---
# Splunk Enterprise

NudgeBee connects to [Splunk Enterprise](https://www.splunk.com/en_us/products/splunk-enterprise.html) or **Splunk Cloud Platform** to read the **logs**, **metrics** and **traces** your indexes already hold, and uses them during investigations, on event evidence and in nubi's answers.

- **Logs**: searches on your log index, in a filter builder or in SPL
- **Metrics**: OpenTelemetry metrics from a Splunk metrics index
- **Traces**: OpenTelemetry spans from your trace index

To connect, you need three things from Splunk: the **address of its management port**, a **token** (or a username and password), and the names of the **indexes** that hold your data. This page shows where to find each one, then how to enter them in NudgeBee.

NudgeBee only reads your data. It doesn't install anything in Splunk, and it doesn't turn Splunk alerts into NudgeBee events.

:::note Splunk Enterprise is not Splunk Observability Cloud
**Splunk Observability Cloud** (formerly SignalFx) is a different product, and this integration doesn't connect to it.
:::

---

## Before you start

- You need the **Admin** role in NudgeBee.
- In Splunk Web, you need a user who can create roles, users and tokens.
- NudgeBee must be able to reach Splunk's **management port**, usually `8089`. This is not the port you open in the browser, usually `8000`. If NudgeBee can't reach it, use a [Proxy Agent](../../installation/proxy-agent/index.md) running in a network that can.
- Your Kubernetes logs, metrics or traces must already be in Splunk, sent by the OpenTelemetry Collector.
- About ten minutes.

:::tip Splunk Cloud Platform
Splunk Cloud Platform accepts connections on port `8089` only from addresses on its search-head API allow list. Add NudgeBee's outgoing IP address to that list first.
:::

The Splunk screenshots are from version 10. Version 9 looks much the same.

---

## Step 1: Find your index names

1. In Splunk Web, go to **Settings** > **Indexes**.
2. Note the names that hold your logs, metrics and traces, and check the **Type** column:
   - The logs and traces indexes must be **Events**.
   - The metrics index must be **Metrics**.

![The Indexes page in Splunk Web, listing otel_logs and otel_traces as Events and otel_metrics as Metrics](../../../static/img/integrations/splunk-indexes.png)

If you use the Splunk OpenTelemetry Collector's Helm chart, the names are in its values: `splunkPlatform.index` for logs, `metricsIndex` for metrics and `tracesIndex` for traces.

You can connect only logs, and add metrics or traces later.

---

## Step 2: Create a read-only role

This role lets NudgeBee search the indexes from Step 1 and nothing else.

1. Go to **Settings** > **Roles** and click **New Role**. Enter a **Name**, for example `nudgebee_reader`.
2. On the **Capabilities** tab, tick `search`.

   ![The Capabilities tab of the New Role form in Splunk, with search ticked](../../../static/img/integrations/splunk-role-capabilities.png)

3. On the **Indexes** tab, tick **Included** for each index from Step 1. Leave **Default** empty.

   ![The Indexes tab of the New Role form in Splunk, with Included ticked for the log, metric and trace indexes](../../../static/img/integrations/splunk-role-indexes.png)

4. On the **Resources** tab, under **User search job limit**, change **Standard user search limit** from `3` to `20`.

   ![The Resources tab of the role in Splunk, with the standard user search limit set to 20](../../../static/img/integrations/splunk-role-resources.png)

5. Click **Create Role**.

:::caution Don't skip the search limit
Splunk lets a user run only three searches at a time by default. Some NudgeBee pages run more than that at once, so the **Traces** page, for example, fails with `splunk search failed with status 503 … concurrency limit`.
:::

---

## Step 3: Create a user

1. Go to **Settings** > **Users** and click **New User**.
2. Enter a **Name**, for example `nudgebee`, and a password.
3. Under **Assign roles**, move `nudgebee_reader` to **Selected item(s)**, and move `user` back to **Available item(s)**. Splunk selects `user` for you, and it can read more than NudgeBee needs.
4. Clear **Require password change on next login**.
5. Click **Create**.

![The Create new user form in Splunk, with only nudgebee_reader selected and the password change box cleared](../../../static/img/integrations/splunk-new-user.png)

---

## Step 4: Create a token

Skip this step if you'd rather use the username and password from Step 3.

1. Go to **Settings** > **Tokens**. If token authentication is off, turn it on in **Token Settings**.
2. Click **New Token** and fill in:
   - **User**: the user from Step 3, `nudgebee`
   - **Audience**: any label, for example `NudgeBee`
   - **Expiration**: how long the token should last, for example `+90d` for 90 days. If you leave it empty, Splunk uses its default, usually 30 days.
3. Click **Create**, then copy the value in the **Token** box.

![The New Token window in Splunk after the token is created, with most of the token hidden](../../../static/img/integrations/splunk-new-token.png)

:::caution Copy the token right away
Splunk shows the token only once. When it expires, NudgeBee can't read from Splunk until you create a new one and update the integration.
:::

---

## Step 5: Add the integration in NudgeBee

1. In NudgeBee, go to **Admin** > **Integrations** > **Observability** and select **Splunk Enterprise**.

![The Splunk Enterprise tile in the Observability tab of the integrations catalog](../../../static/img/integrations/obs-splunk-enterprise-card.png)

2. Click **Add Splunk Enterprise Account** and fill in the form.

![The Add Splunk Enterprise Account form](../../../static/img/integrations/obs-splunk-enterprise.png)

### Fields

| Field | What to enter |
|---|---|
| **Connection Mode** | **Direct** (the default): NudgeBee calls Splunk itself. **Proxy Agent**: calls go through a Proxy Agent in your network, for a Splunk NudgeBee can't reach. Every account you link needs its own Proxy Agent. |
| **Splunk URL** \* | The management address with its port, for example `https://splunk.example.com:8089`. A path after the port is rejected. |
| **Splunk Auth Type** \* | **Token** (the default) for the token from Step 4, or **Basic** for a username and password. |
| **Splunk Token** \* | The token from Step 4. Stored encrypted. |
| **Splunk Username**, **Splunk Password** \* | Only with **Basic**: the user from Step 3. The password is stored encrypted. |
| **Splunk Log Index** | The log index from Step 1. Change it unless your logs really are in `main`, the default. |
| **Splunk Metric Index** | The metrics index from Step 1. Leave it empty if you have none. |
| **Splunk Trace Index** | The trace index from Step 1. Leave it empty if you have none. |
| **Splunk App** | Leave it as `search`, unless your field extractions live in another Splunk app. |
| **Splunk Insecure Skip Verify** | Tick it only if Splunk uses a self-signed certificate, as a new Splunk does on port `8089`. |
| **Integration Config Name** \* | A name you will recognize, for example `Production Splunk`. |
| **Accounts** \* | The NudgeBee accounts whose workloads this Splunk holds data for. |
| **Environments** | Optional. Groups this integration with the accounts and tools of the same environment. |
| **Default Log Provider**, **Default Metrics Provider**, **Default Traces Provider** | Tick the ones NudgeBee should read from Splunk when the account has more than one source. See [Choose what NudgeBee reads](#choose-what-nudgebee-reads). |

### Choose what NudgeBee reads

If the cluster runs the NudgeBee agent, the account may already have a source for its logs, metrics and traces. To switch to Splunk, tick the boxes under **Use as the default source**.

| Tick | Needs | What changes |
|---|---|---|
| **Default Log Provider** | **Splunk Log Index** | Logs come from Splunk |
| **Default Metrics Provider** | **Splunk Metric Index** | Charts come from Splunk. Charts that Splunk can't fill, listed under [Metrics](#metrics), stop showing |
| **Default Traces Provider** | **Splunk Trace Index** | Traces come from Splunk. The **Service Map** and **Cross-Zone Communication** tabs stop working |

---

## Step 6: Test and save

1. Click **Test Connection**. NudgeBee calls `GET /services/server/info` with a 15-second timeout. With **Proxy Agent**, the agent makes that call. On success you see **Splunk Enterprise connection successful**.
2. *(Optional)* Expand **Advanced Settings** to set default filters and field mappings. See [Advanced Settings](./advanced-settings.md).
3. Click **Save**. It stays disabled until a test succeeds.

:::note What the test doesn't check
A test that passes doesn't prove the searches will work. It won't notice a mistyped index name, an index missing from the role, or a role without `search`. Follow [Verify the Integration](#verify-the-integration) after saving.
:::

If the test fails, the message tells you what to fix. With **Proxy Agent**, failures start with `connection test failed:` followed by the agent's error, rather than the messages below.

| Message contains | Cause | Fix |
|---|---|---|
| `failed to connect to Splunk at …` | Nothing answers at that address, or NudgeBee can't reach it | Check the host, port and firewall. For a private Splunk, use **Proxy Agent** |
| `server gave HTTP response to HTTPS client` | The URL uses the web port, or Splunk's management port has TLS turned off | Use port `8089`, or change the URL to `http://` |
| `TLS verification failed for Splunk at …` | Splunk uses a self-signed certificate | Install a trusted certificate, or tick **Splunk Insecure Skip Verify** |
| `splunk rejected the token (HTTP 401)` | The token is wrong or expired, or token authentication is off | Create a new token, as in Step 4 |
| `invalid Splunk credentials (HTTP 401)` | Wrong username or password | Correct them |
| `unexpected status: HTTP 500`, with **Basic** | Splunk wants the user to change their password first | Clear **Require password change on next login** for that user, or use a token |
| `insufficient Splunk permissions (HTTP 403)` | Splunk refused the user | Check the user's role |
| `splunk /services/server/info not found …` | The URL isn't Splunk's management port | Use port `8089` |
| `splunk_url must be the base URL only …` | The URL includes a path | Remove everything after the port |
| `splunk_url must start with http:// or https://` | The scheme is missing | Add `https://` |
| `splunk_metric_index "…" is an event index` | **Splunk Metric Index** names an events index | Enter an index whose **Type** is **Metrics** |
| `splunk_log_index "…" is a metrics index`, or the same for `splunk_trace_index` | The field names a metrics index | Enter an index whose **Type** is **Events** |
| `is disabled in Splunk` | The index is turned off | Turn it on in **Settings** > **Indexes** |

---

## What Gets Connected

### Logs

To search logs yourself, open the Kubernetes cluster's page and choose **Monitoring** > **Query Log**:

- **Builder** mode: add at least one filter, and NudgeBee writes the SPL on your log index.
- **Code** mode: write the SPL yourself.

![The Query Log page in NudgeBee, showing error logs from a Splunk index](../../../static/img/integrations/splunk-query-log.png)

A search covers the last hour and returns the newest 100 events, unless you change the time range or the **Limit**, which goes up to 1,000.

Three things to know about **Code** mode:

- Start with `search index="…"`, not with `|`. NudgeBee refuses a query that starts with `|`.
- NudgeBee doesn't add your log index or your [Default Log Filters](./advanced-settings.md#default-log-filters). The query can read any index the Splunk role can read.
- Commands that write, run or send something are refused, such as `delete`, `collect`, `outputlookup`, `sendemail`, `map` and `rest`.

In **Builder** mode, filters ignore case, and a `*` in a value matches anything.

A workload's own **Logs** tab needs no query. NudgeBee finds the workload's logs by `namespace` and `app`, using these field names:

| NudgeBee Field | Splunk Field |
|---|---|
| `message` | `body`, or `message`, `log` or the whole event if there is no `body` |
| `namespace` | `k8s.namespace.name` |
| `app`, `workload` | `k8s.deployment.name` |
| `pod` | `k8s.pod.name` |
| `container` | `k8s.container.name` |
| `node` | `k8s.node.name` |
| `cluster` | `k8s.cluster.name` |
| `service` | `service.name` |
| `host` | `host` |
| `severity` | `severity_text` |

:::caution Check that your logs carry the workload's name
Splunk's Helm chart doesn't add `k8s.deployment.name` to logs, so every workload's **Logs** tab would be empty. It does add the pod's `app` label, if the pod has one.

Open one of the workload's log events in Splunk and find the field that holds its name, for example `k8s.pod.labels.app`. Then map `app` to that field in [Log Label Mapping](./advanced-settings.md#log-and-trace-label-mapping). Choose a field that every workload's logs carry, because the mapping applies to the whole account.

Do the same for any other field in the table whose name differs in your logs.
:::

**Log Groups** are supported. They group similar error-level logs.

### Metrics

Choose **Monitoring** > **Query Metrics** to chart a metric. In **Code** mode, write an SPL query like this one:

```
| mstats avg("k8s.pod.cpu.usage") AS nb_value WHERE index="otel_metrics" span=1m BY "k8s.pod.name"
```

Every query needs three things:

- It starts with `| mstats`.
- It names your metrics index in double quotes, as in `index="otel_metrics"`.
- It calls the value `nb_value`. Without that, the chart is empty.

The workload and node charts show CPU and memory **usage**, **requests** and **limits**, plus **node capacity** if your collector sends `k8s.node.allocatable_cpu` and `k8s.node.allocatable_memory`. Splunk's Helm chart doesn't send those two by default.

These aren't available from Splunk: network, disk, volumes, replicas, out-of-memory kills, CPU throttling and HTTP traffic.

A workload's chart includes every pod whose name starts with the workload's name and a dash. The chart for `checkout` therefore also counts the pods of `checkout-worker`.

### Traces

The trace list, the **By Traces** view, the grouped view and a trace's own timeline all work.

While Splunk is the account's trace source, the **Service Map** and **Cross-Zone Communication** tabs aren't available, and you can't filter by the destination's namespace. A span in Splunk names the service it called, but not that service's namespace.

**A workload's own Traces tab** shows spans whose `service.name` is the same as the workload's name. If yours differ, map `workload_name` to the right field in [Trace Label Mapping](./advanced-settings.md#log-and-trace-label-mapping).

NudgeBee expects spans written by the OpenTelemetry Collector's `splunk_hec` exporter, and can show any of these spellings. Filters use only the first one in each row, so if yours differs, set it in [Trace Label Mapping](./advanced-settings.md#log-and-trace-label-mapping).

| NudgeBee Field | Splunk fields, in order |
|---|---|
| Trace ID | `trace_id`, `traceId`, `traceID` |
| Span ID | `span_id`, `spanId`, `spanID` |
| Parent span | `parent_span_id`, `parentSpanId`, `parent_id` |
| Span name | `name`, `span_name`, `operation_name` |
| Service | `service.name`, `service_name`, `resource.service.name` |
| Namespace | `k8s.namespace.name`, `resource.k8s.namespace.name`, `kubernetes.namespace_name` |
| Status | `status.code`, `status_code`, `otel.status_code` |
| Start and end | `start_time` and `end_time`, or their `…UnixNano` forms |
| HTTP status | `attributes.http.status_code`, `attributes.http.response.status_code` |

---

## Verify the Integration

1. Open a **Deployment** in NudgeBee and go to its **Logs** tab. Confirm its logs appear.
2. On the cluster's page, choose **Monitoring** > **Query Log** and confirm the provider is **Splunk Enterprise** and a search returns rows.
3. If you connected traces, open the cluster's **Monitoring** > **Traces** and confirm spans appear.
4. If you connected metrics, run the query from [Metrics](#metrics) in **Monitoring** > **Query Metrics**, with your own index name.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| The test passes, but there are no logs, metrics or traces | The index name is wrong, or the role can't read that index. Splunk reports neither as an error | Compare the index names with **Settings** > **Indexes**, and check **Included** on the role's **Indexes** tab |
| The test passes, but searches fail with `status 403` | The role lacks the `search` capability | Tick `search`, as in Step 2 |
| `splunk search failed with status 503 … concurrency limit` | The user ran more searches at once than Splunk allows | Raise **Standard user search limit** on the role, as in Step 2. If it still happens, ask your Splunk administrator about the server-wide limit |
| Everything stopped working after a few weeks | The token expired | Create a new token and update the integration |
| Logs appear in **Query Log**, but workloads' own **Logs** tabs are empty | Your logs don't carry `k8s.deployment.name` or `k8s.namespace.name` | Map `app` and `namespace`, as in [Logs](#logs) |
| A StatefulSet's or DaemonSet's **Logs** tab is empty | Logs are matched on the Deployment name | Map `app` to a field that every workload's logs carry, as in [Logs](#logs), or search by `namespace` and `pod` in **Monitoring** > **Query Log** |
| `splunk query may not start with a generating command` | The logs query starts with `\|` | Start it with `search index="…"` |
| `splunk command "…" is not permitted` | The query writes, runs or sends something | Use only commands that read |
| `splunk enterprise metrics are not configured for this account` | **Splunk Metric Index** is empty | Fill it in |
| `splunk metric query must be scoped to the configured metrics index` | The query doesn't name your metrics index in double quotes | Add `index="…"` after `WHERE` |
| `no trace index configured for this account` | **Splunk Trace Index** is empty | Fill it in |
| **Log Groups** time out | There is too much data in the time range | Pick a shorter time range. Choosing one namespace or workload doesn't help |
| `only one 'splunk_enterprise' integration per account` | The account already has a Splunk Enterprise integration | Edit the existing one, or remove it first |

---

## Notes

- **One per account.** Each NudgeBee account can link one Splunk Enterprise integration. One integration can serve several accounts.
- **Several clusters in one Splunk.** NudgeBee doesn't add a cluster filter, so workloads with the same namespace and name in two clusters are mixed together. To keep clusters apart, send each one to its own indexes and give each account its own integration. [Default Log Filters](./advanced-settings.md#default-log-filters) separate log searches only.

---

## Helpful Links

- [Advanced Settings: default filters and field mapping](./advanced-settings.md)
- [Splunk: Create and manage roles](https://docs.splunk.com/Documentation/Splunk/latest/Security/Addandeditroles)
- [Splunk: Create authentication tokens](https://docs.splunk.com/Documentation/Splunk/latest/Security/CreateAuthTokens)
- [Splunk: `mstats`](https://docs.splunk.com/Documentation/Splunk/latest/SearchReference/Mstats)
- [OpenTelemetry Collector `splunk_hec` exporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/exporter/splunkhecexporter)
- [Observability integrations overview](./index.md)
