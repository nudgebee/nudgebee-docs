---
sidebar_position: 13
---
# OpenObserve

NudgeBee connects to [OpenObserve](https://openobserve.ai/) to read the **logs**, **metrics** and **traces** your OpenObserve organization already holds, and uses them during investigations, on event evidence and in nubi's answers.

- **Logs**: SQL over OpenObserve's search API, on your log stream
- **Metrics**: PromQL, through OpenObserve's Prometheus-compatible API
- **Traces**: SQL over the search API, on your trace stream

To connect, you need four values from OpenObserve: its **URL**, your **organization ID**, a **service account email and token** (or a user's email and password), and the names of your **log and trace streams**. This page shows where to find each one, then how to enter them in NudgeBee.

NudgeBee only reads from OpenObserve. It doesn't write to it or create alerts in it. To receive OpenObserve alerts as NudgeBee events, set up the [OpenObserve Webhook](../Webhooks/openobserve_webhook.md).

---

## Before you start

- An OpenObserve user who can open **IAM**, to create a service account. The `root` user and organization admins can.
- The address of your OpenObserve server, for example `https://openobserve.example.com`, `https://cloud.openobserve.ai` or, from inside the same cluster, `http://openobserve.observability.svc:5080`. OpenObserve must be served at the root of its host. One served under a path prefix can't be connected.
- Telemetry from the OpenTelemetry Collector:
  - **Logs** in a log stream
  - *(Optional)* **Traces** in a trace stream
  - *(Optional)* **Kubernetes metrics**, for the metrics features
- If NudgeBee can't reach your OpenObserve, a [Proxy Agent](../../installation/proxy-agent/index.md) running in a network that can.
- About five minutes.

---

## Step 1: Find your organization ID

1. In OpenObserve, open **IAM** in the left-hand bar, then **Organizations**.
2. Note the **Identifier** of the organization that holds your data. Single-organization deployments use `default`.

![The OpenObserve Organizations page, showing each organization's name and identifier](../../../static/img/integrations/openobserve-organizations.png)

The organization picker at the top right shows the same value as `name | identifier`, and the browser address bar shows it as `org_identifier=…`.

![The OpenObserve organization picker, listing organizations as name and identifier](../../../static/img/integrations/openobserve-org-picker.png)

---

## Step 2: Create a service account

A service account gives NudgeBee its own login, with a token instead of a person's password. Skip this step if you'd rather use an existing user's email and password.

1. In **IAM**, open **Service Accounts** and click **New service account**.

![The OpenObserve Service Accounts page, with New service account at the top right](../../../static/img/integrations/openobserve-service-accounts.png)

2. Enter an **Email** for the account, for example `nudgebee@example.com`. It is only a login name; no mail is sent to it. Add a **Description** such as `Read access for NudgeBee`, and click **Save**.

![The New service account dialog in OpenObserve](../../../static/img/integrations/openobserve-new-service-account.png)

3. Copy the token from the **Service Account Token** dialog, or download it.

![The Service Account Token dialog, with the token hidden](../../../static/img/integrations/openobserve-service-account-token.png)

:::caution Copy the token right away
OpenObserve shows the token only once. If you lose it, use the refresh button on the service account's row to issue a new one, then update the integration in NudgeBee.
:::

In NudgeBee you will enter the service account's **email** as the username and the **token** as the password. NudgeBee signs in with HTTP Basic auth.

If your OpenObserve has role-based access control turned on, give the service account permission to read the organization's streams. Without it, **Test Connection** fails with HTTP 403.

---

## Step 3: Find your stream names

1. Open **Streams** in the left-hand bar.
2. On the **Logs** tab, note the stream your collector writes logs to. Many setups use `default`.

![The OpenObserve Streams page on the Logs tab](../../../static/img/integrations/openobserve-streams-logs.png)

3. On the **Traces** tab, note the stream that holds your spans.

![The OpenObserve Streams page on the Traces tab](../../../static/img/integrations/openobserve-streams-traces.png)

Stream names may contain only letters, digits and underscores.

---

## Step 4: Add the integration in NudgeBee

1. In NudgeBee, go to **Admin** > **Integrations** > **Observability** and select **OpenObserve**.

![The OpenObserve tile in the Observability tab of the integrations catalog](../../../static/img/integrations/obs-openobserve-card.png)

2. Click **Add Openobserve Account** and fill in the form.

![The Add Openobserve Account form](../../../static/img/integrations/obs-openobserve.png)

### Fields

| Field | What to enter |
|---|---|
| **Connection Mode** | **Direct** (the default): NudgeBee calls OpenObserve itself. **Proxy Agent**: calls go through a Proxy Agent in your network, for an OpenObserve NudgeBee can't reach. The credentials are stored encrypted and sent to the Proxy Agent over TLS. |
| **Openobserve URL** \* | The base address only, for example `https://openobserve.example.com`. A trailing `/` is ignored. A path, such as `/web/logs` copied from the browser, is rejected. |
| **Openobserve Org ID** \* | The identifier from Step 1. Default: `default`. |
| **Openobserve Username** \* | The service account email from Step 2, or a user's email. |
| **Openobserve Password** \* | The service account token from Step 2, or that user's password. Stored encrypted. |
| **Openobserve Log Stream** | The log stream from Step 3. Default: `default`. |
| **Openobserve Trace Stream** | The trace stream from Step 3. Default: `default`. |
| **Integration Config Name** \* | A name you will recognize, for example `Production OpenObserve`. It can't be changed after saving. |
| **Accounts** \* | The NudgeBee accounts whose workloads this OpenObserve holds data for. |
| **Environments** | Optional. Groups this integration with the accounts and tools of the same environment. |
| **Default Log Provider** | Tick it so the accounts read logs from OpenObserve. |
| **Default Traces Provider** | Tick it so the accounts read traces from OpenObserve. |
| **Default Metrics Provider** | Tick it so the accounts read metrics from OpenObserve. |

---

## Step 5: Test and save

1. Click **Test Connection**. NudgeBee calls `GET /api/<org>/streams` with a 15-second timeout. With **Proxy Agent**, the agent makes that call. On success you see **Openobserve connection successful**.
2. Read any note under the result. If the log or trace stream you entered doesn't exist in the organization, NudgeBee says so and lists the streams that do. The test still passes, but searches on a missing stream come back empty. Correct the stream name before saving. (This check runs in **Direct** mode only.)
3. *(Optional)* Expand **Advanced Settings** to set **Default Log Filters**, **Default Trace Filters**, **Log Label Mapping** and **Trace Label Mapping**. See [Advanced Settings](./advanced-settings.md). These cards unlock after a successful test.
4. Click **Save**. It stays disabled until a test succeeds.

If the test fails, the message tells you what to fix. With **Proxy Agent**, failures start with `connection test failed:` followed by the agent's error, rather than the messages below.

| Message starts with | Cause | Fix |
|---|---|---|
| `invalid OpenObserve credentials (HTTP 401)` | Wrong username, password or token | Re-enter them. For a service account, use its email and token |
| `insufficient permissions for OpenObserve (HTTP 403)` | The user or service account can't list the organization's streams | Give it read access to the organization |
| `OpenObserve /api/<org>/streams not found …` | The URL isn't the OpenObserve API, or the organization ID is wrong | Check **Openobserve URL** and **Openobserve Org ID** |
| `openobserve_url must be the base URL only …` | The URL includes a path | Use the address the message suggests |
| `openobserve_url must start with http:// or https://` | The scheme is missing | Add `https://` or `http://` |
| `failed to connect to OpenObserve at …` | Nothing answers at that address, or NudgeBee can't reach it | Check the host, port and any network policy. For a private OpenObserve, use **Proxy Agent** |
| `… is not a valid OpenObserve stream name …` | A stream name has a character other than letters, digits or `_` | Use the stream's exact name from Step 3 |
| `OpenObserve API returned unexpected status: HTTP <n>` | Something in front of OpenObserve answered | Check for a proxy or login page in front of the API |

---

## What Gets Connected

| Signal | OpenObserve API | Query language |
|--------|-----------------|----------------|
| Logs | `POST /api/<org>/_search` on the log stream | SQL |
| Metrics | `/api/<org>/prometheus/api/v1/query_range` and `/query` | PromQL |
| Traces | `POST /api/<org>/_search?type=traces` on the trace stream | SQL |

### Logs

To search logs yourself, open the Kubernetes cluster's page and choose **Monitoring** > **Query Log**. It opens in **Code** mode, with an SQL example as the placeholder:
- In **Code** mode, your SQL runs as written over the selected time range. Name your stream in `FROM`. [Default Log Filters](./advanced-settings.md#default-log-filters) are not added to SQL you type.
- In **Builder** mode, add at least one filter. NudgeBee writes the SQL and adds any Default Log Filters.

A workload's own **Logs** tab needs no query. It loads that workload's logs automatically, by filtering on its namespace and app.

- Searches cover the last hour unless you choose another time range.
- They return the newest 100 rows by default, and 10,000 at most.
- The Builder's field list shows the stream's own column names, such as `k8s_namespace_name` rather than `namespace`. It is built from the newest 100 rows in the time window, so a field that none of those rows carry is not offered.
- To search the log message, add a filter on `body`, for example `body` **contains** `ERROR`.

**Filter operators**, as the Builder labels them:

| Operator | How it matches |
|---|---|
| `=` / `!=` | Exact value |
| `in` / `not in` | Any value in a comma-separated list |
| `<`, `<=`, `>`, `>=` | Numbers and timestamps |
| `contains` | Case-sensitive substring |
| `LIKE` / `NOT LIKE` | SQL pattern. Add `%` wildcards yourself, as in `%timeout%` |
| `ILIKE` | Case-insensitive SQL pattern. Also needs `%` wildcards |
| `is null` | The field has no value. An empty string is not null. |

Regular-expression filters, and case-insensitive `icontains` filters, are not supported for OpenObserve. Use `ILIKE` with `%` wildcards instead.

**Log field mappings.** The defaults match the OpenTelemetry Collector's field names. Override them per account in [Log Label Mapping](./advanced-settings.md#log-and-trace-label-mapping). A Fluent Bit pipeline writes `kubernetes_namespace_name` and similar names instead, and needs that mapping.

Map each concept to the stream's real column name. A mapping has **no effect** if its target column has one of NudgeBee's own field names, because NudgeBee translates those names a second time. Those names are `timestamp`, `body`, `message`, `namespace`, `pod`, `container`, `node`, `workload`, `app`, `cluster`, `host`, `hostname`, `service`, `severity`, and `level`. For example, mapping `severity` to a column named `level` has no effect, because `level` is translated back to `severity`.

| NudgeBee Field | OpenObserve Field |
|----------------|-------------------|
| `timestamp` | `_timestamp` |
| `message` | `body` |
| `namespace` | `k8s_namespace_name` |
| `pod` | `k8s_pod_name` |
| `container` | `k8s_container_name` |
| `node` | `k8s_node_name` |
| `workload` | `k8s_deployment_name` |
| `app` | `k8s_deployment_name` |
| `cluster` | `k8s_cluster` |
| `host` | `host_name` |
| `service` | `service_name` |
| `severity` | `severity` |

The OpenTelemetry Collector sets `k8s_deployment_name` only for pods owned by a Deployment. For StatefulSet, DaemonSet and Job workloads, NudgeBee also matches records that have no `k8s_deployment_name` by pod name (`<workload>-…`), so their **Logs** tab still fills. Map `app` only if your stream has no `k8s_pod_name` column, or uses other column names.

Depending on how your collector writes logs, `severity` can hold the numeric OpenTelemetry severity instead of a level name. If a filter on a level name such as `ERROR` finds nothing, check which column holds the level name in your stream, often `severity_text`. Then map `severity` to that column in Log Label Mapping.

**Log Groups** are supported. They group error-level logs that have identical message text, and leave out containers named `nudgebee-agent`, `prometheus`, and `grafana`.

### Metrics

OpenObserve serves a Prometheus-compatible API, so NudgeBee treats it like a PromQL provider:

- The metrics query builder, Code-mode PromQL, and nubi's metric discovery all work.
- The **Instant** query option is not offered for OpenObserve.
- The Utilization & Health cards read from it. NudgeBee uses the first metric family it finds:
  - Cluster and node cards try node-exporter and cAdvisor metrics, then OpenTelemetry node metrics (`system_*` and `k8s_node_*`), then NudgeBee's agent metrics.
  - Pod and workload cards try cAdvisor metrics, then the OpenTelemetry collector's `container_*` metrics.

Two limits apply:

- **OpenObserve's PromQL is a subset of Prometheus's.** NudgeBee's built-in cards already work around this, but PromQL you write in **Monitoring** > **Query Metrics** can return nothing where Prometheus would return data:
  - `A or B` returns nothing when `B` is empty.
  - Arithmetic between series, such as `sum(A) - sum(B)`, returns nothing.
  - `quantile()` returns nothing.
  - A subquery that contains `or` fails with HTTP 400.
- **No cluster filter.** NudgeBee treats one OpenObserve organization as one cluster, and does not filter metrics by cluster. If one organization holds several clusters, cluster totals add them together. Keep each cluster in its own organization.

### Traces

| NudgeBee Filter | OpenObserve Field |
|-----------------|-------------------|
| Workload (service) | `service_name` |
| Namespace | `service_k8s_namespace_name` |
| Destination | `net_peer_name` |
| Span name | `operation_name` |
| Status | `status_code` |
| HTTP status | `http_status_code` |
| Resource | `http_target` |
| Trace ID / span ID | `trace_id` / `span_id` |

What the Traces page supports with OpenObserve:

- The trace list, the **By Traces** view, the span waterfall, and the service map are supported.
- **Trace grouping is not supported.** The grouped view shows *Trace Grouping not supported*.
- A trace search returns up to 10,000 spans.
- You cannot filter by the destination workload's namespace, because spans do not record it.

---

## Verify the Integration

1. Click **Test Connection** on the saved integration, from its row menu. Confirm it succeeds.
2. Open a **Kubernetes workload** in NudgeBee and go to its **Logs** tab. Confirm the workload's logs appear.
3. On the cluster's page, choose **Monitoring** > **Query Log**, switch to **Builder**, and add a filter on `k8s_namespace_name`. Confirm matching logs appear.
4. Open the workload's **Traces** tab and confirm spans appear.
5. Choose **Monitoring** > **Query Metrics**, and run a PromQL query your organization holds data for.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| No logs at all, but the test passes | **Openobserve Log Stream** names a stream that doesn't exist | Set it to a stream listed in the test's note, or on the **Streams** page |
| A workload's **Logs** tab is empty, but its logs are in OpenObserve | Your pipeline uses different field names, such as Fluent Bit's `kubernetes_namespace_name` | Map `namespace` and `app` in **Advanced Settings** > **Log Label Mapping** |
| Builder says *Please select at least one label filter* | The Builder needs at least one filter | Add a filter, for example on `k8s_namespace_name` |
| A `LIKE` or `ILIKE` filter finds nothing | The pattern has no `%` wildcards, so it must match the whole value | Write `%value%` |
| A Log Label Mapping has no effect | Its target column has one of NudgeBee's own field names, such as `level` or `service` | Map to a column with any other name. See the list under [Logs](#logs) |
| `invalid openobserve_log_stream …` or `invalid openobserve_trace_stream …` | The stream name has a character other than letters, digits or `_` | Use the stream's exact name from OpenObserve |
| The Traces view shows an error | **Openobserve Trace Stream** names a stream that doesn't exist, or the time range holds no spans | Widen the time range first. If the error persists, set the stream to the one your collector writes spans to |
| Access stopped working after it worked | The service account token was refreshed or the account was deleted | Update **Openobserve Password** with the new token |
| `only one 'openobserve' integration per account is supported` | The account already has an OpenObserve integration | Edit the existing one, or remove it first |

---

## Notes

- **One per account.** Each NudgeBee account can link one OpenObserve integration.
- **TLS.** There are no TLS settings in the form, so a self-signed certificate must be trusted by NudgeBee's backend, or by the Proxy Agent in **Proxy Agent** mode.
- **Alerts are separate.** This integration reads telemetry. To receive OpenObserve alerts as NudgeBee events, set up the [OpenObserve Webhook](../Webhooks/openobserve_webhook.md).

---

## Helpful Links

- [OpenObserve documentation](https://openobserve.ai/docs/)
- [OpenObserve Webhook](../Webhooks/openobserve_webhook.md)
- [Advanced Settings: default filters and field mapping](./advanced-settings.md)
- [Observability integrations overview](./index.md)
