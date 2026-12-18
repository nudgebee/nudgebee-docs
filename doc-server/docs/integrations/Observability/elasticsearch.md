---
sidebar_position: 17
---
# Elasticsearch

NudgeBee connects to [Elasticsearch](https://www.elastic.co/elasticsearch) or OpenSearch to read the **logs**, **metrics** and **traces** your cluster already holds, and uses them during investigations, on event evidence and in nubi's answers.

- **Logs**: searches on your log index, in a filter builder, Query DSL or KQL
- **Metrics**: Kubernetes metrics from Elastic Agent, Metricbeat or OpenTelemetry
- **Traces**: spans from Elastic APM, the OpenTelemetry Collector or Data Prepper

To connect, you need three things from Elasticsearch: its **URL**, an **API key** (or a username and password), and the names of the **indices** that hold your data. This page shows where to find each one, then how to enter them in NudgeBee.

NudgeBee only reads your data. The one exception is creating an alert in NudgeBee on Elasticsearch metrics, which adds a Watcher watch. The API key in this guide doesn't allow that. To receive Kibana alerts as NudgeBee events, set up the [Elasticsearch Webhook](../Webhooks/elasticsearch_webhook.md).

:::note Already connected through the agent?
The NudgeBee agent can also read **logs** from an Elasticsearch inside your Kubernetes cluster, set up in its Helm values. See [Elasticsearch & OpenSearch (ELK)](../../installation/agent/connect/logging/elk.md). The integration on this page also covers metrics and traces, and needs no Helm change.
:::

---

## Before you start

- You need the **Admin** role in NudgeBee.
- In Kibana, you need a user who can create API keys and who can read the indices NudgeBee will use.
- The address of your **Elasticsearch** endpoint, not Kibana's. For example `https://my-cluster.es.us-east-1.aws.found.io` or, from inside the same cluster, `https://elasticsearch-es-http.elastic.svc:9200`.
- If NudgeBee can't reach your Elasticsearch, use a [Proxy Agent](../../installation/proxy-agent/index.md) running in a network that can.
- About five minutes.

The Kibana screenshots are from version 8.19. Other 8.x releases look much the same.

---

## Step 1: Find your index names

1. In Kibana, open **Stack Management** > **Index Management** and choose the **Data Streams** tab.
2. Note the names that hold your logs, metrics and traces. If yours aren't listed, look on the **Indices** tab.

![The Data Streams tab of Index Management in Kibana, listing log, metric and trace data streams](../../../static/img/integrations/kibana-data-streams.png)

You can enter an exact name or a pattern with `*`. Typical values:

| Signal | Written by | Index to enter |
|---|---|---|
| Logs | Elastic Agent | `logs-*`, or narrower: `logs-kubernetes.container_logs-*` |
| Logs | OpenTelemetry Collector | `logs-*.otel-*` |
| Logs | Filebeat, Fluent Bit | The name your shipper uses, such as `filebeat-*` |
| Metrics | Elastic Agent, OpenTelemetry Collector | `metrics-*` |
| Metrics | Metricbeat | `metricbeat-*` |
| Traces | Elastic APM Server | `traces-apm*` |
| Traces | OpenTelemetry Collector | `traces-*.otel-*` |
| Traces | Data Prepper | `otel-v1-apm-span-*` |

---

## Step 2: Create an API key

An API key gives NudgeBee its own login, limited to reading the indices you choose. Skip this step if you'd rather use a username and password.

1. In Kibana, open **Stack Management** > **API keys** and click **Create API key**.
2. Enter a **Name**, for example `nudgebee`, and leave **Type** on **User API key**.
3. Turn on **Control security privileges** and replace the contents of the box with:

   ```json
   {
     "nudgebee": {
       "cluster": ["monitor"],
       "indices": [{
         "names": ["logs-*", "metrics-*", "traces-*"],
         "privileges": ["read", "view_index_metadata"]
       }]
     }
   }
   ```

   Change `names` to cover every index from Step 1.

   ![Kibana's Create API key form, with Control security privileges turned on and the NudgeBee role pasted in](../../../static/img/integrations/kibana-api-key.png)

4. Click **Create API key**. Kibana shows the key with **Encoded** selected. Copy that value. NudgeBee needs the encoded form.

   ![The new API key in Kibana, in the Encoded format, with the key hidden](../../../static/img/integrations/kibana-api-key-created.png)

:::caution Copy the key right away
Kibana shows the key only once. If you lose it, create a new one and update the integration in NudgeBee.
:::

What each privilege is for:

| Privilege | Without it |
|---|---|
| `monitor` on the cluster | **Test Connection** fails with HTTP 403 |
| `read` on the indices | Searches fail with HTTP 403 |
| `view_index_metadata` on the indices | The index and field lists in NudgeBee are empty |

Two limits to know about:

- A key can never do more than the user who created it.
- The index lists in NudgeBee show data streams. To list plain indices too, such as a dated `my-logs-2026.01.01`, add `monitor` to the index privileges. You can type an unlisted name in most index fields, but **Per-Account Index** accepts only listed ones.

---

## Step 3: Add the integration in NudgeBee

1. In NudgeBee, go to **Admin** > **Integrations** > **Observability** and select **Elasticsearch**.

![The Elasticsearch tile in the Observability tab of the integrations catalog](../../../static/img/integrations/obs-elasticsearch-card.png)

2. Click **Add Elasticsearch Account** and fill in the form.

![The Add Elasticsearch Account form](../../../static/img/integrations/obs-elasticsearch.png)

### Fields

| Field | What to enter |
|---|---|
| **Connection Mode** | **Direct** (the default): NudgeBee calls Elasticsearch itself. **Proxy Agent**: calls go through a Proxy Agent in your network, for an Elasticsearch NudgeBee can't reach. |
| **Auth Type** \* | **API key** for the key from Step 2. See [Authentication types](#authentication-types) for the others. |
| **URL** \* | The base address only, for example `https://my-cluster.example.com:9200`. A path after the host is rejected. |
| **Kibana URL** | Leave it empty. Logs, metrics and traces don't use it, and Kibana alerts reach NudgeBee through the [webhook](../Webhooks/elasticsearch_webhook.md). |
| **API Key** \* | The encoded key from Step 2. Stored encrypted. |
| **ES TLS Skip Verify** | Tick it only if Elasticsearch uses a self-signed certificate. |
| **Integration Config Name** \* | A name you will recognize, for example `Production Elasticsearch`. |
| **Accounts** \* | The NudgeBee accounts whose workloads this Elasticsearch holds data for. |
| **Environments** | Optional. Groups this integration with the accounts and tools of the same environment. |

### Choose what NudgeBee reads

Once you pick an account, you can tick the boxes under **Use as the default source**. Each one adds its index field to the **Connection** section above.

| Tick | Then fill in | If you leave it empty |
|---|---|---|
| **Default Log Provider** | **Log Index**: the log index from Step 1 | **Fill it in.** There is no default, and log searches fail with `index is required …` |
| **Default Metrics Provider** | **Metrics Index** | `metrics-*` is used |
| **Default Traces Provider** | **Trace Index**, and the **Trace Schema** that matches it | **Fill in both.** The **Traces** tab stays empty until you pick an index there, and an empty schema means Data Prepper |

The form's own hint says a blank **Trace Index** uses the schema's default. Fill it in anyway: the **Traces** tab needs it.

**Trace Schema** tells NudgeBee how the spans are laid out. The three layouts share no field names, so the wrong one finds nothing, with no error.

| Your traces come from | Trace Index | Trace Schema |
|---|---|---|
| Elastic APM Server | `traces-apm*` | **Elastic APM Server** |
| OpenTelemetry Collector | `traces-*.otel-*` | **OpenTelemetry native** |
| Data Prepper | `otel-v1-apm-span-*` | **Data Prepper** |

### Authentication types

| Auth Type | Fields | Notes |
|---|---|---|
| **API key** | **API Key** | Recommended. The encoded value from Step 2 |
| **Basic** | **Username**, **Password** | The default. Use a user whose role has the privileges in Step 2 |
| **Bearer token** | **Bearer Token** | An OAuth2 or service account token |
| **Cognito** | **Username**, **Password**, **Region**, **User Pool ID**, **Identity Pool ID**, **App Client ID** | For Amazon OpenSearch behind Cognito. **Direct** mode only |

---

## Step 4: Test and save

1. Click **Test Connection**. NudgeBee calls `GET /_cluster/health` with a 15-second timeout. With **Proxy Agent**, the agent makes that call. On success you see **ES connection successful**.
2. *(Optional)* Expand **Advanced Settings**. See [Advanced Settings](./advanced-settings.md) for the filters and label mappings. Elasticsearch also has **Per-Account Index**, for one cluster that holds several accounts' data: give each account its own log, metrics and trace index and trace schema, which override the ones above.
3. Click **Save**. It stays disabled until a test succeeds.

With **Cognito**, the test only checks that every field is filled in, so a wrong password isn't noticed until the first search.

If the test fails, the message tells you what to fix. With **Proxy Agent**, failures start with `connection test failed:` followed by the agent's error, rather than the messages below.

| Message contains | Cause | Fix |
|---|---|---|
| `invalid Elasticsearch credentials (HTTP 401)` | Wrong API key, username or password | Copy the **encoded** API key again, or re-enter the password |
| `insufficient permissions for Elasticsearch (HTTP 403)` | The key or user lacks the `monitor` cluster privilege | Add it, as in Step 2 |
| `server gave HTTP response to HTTPS client` | The URL says `https://`, but Elasticsearch serves plain HTTP | Change the URL to `http://` |
| `certificate signed by unknown authority` | Elasticsearch uses a self-signed certificate | Tick **ES TLS Skip Verify** |
| `failed to connect to Elasticsearch at …` with a timeout | Nothing answers at that address, or NudgeBee can't reach it | Check the host, port and firewall. For a private Elasticsearch, use **Proxy Agent** |
| `url must be the base URL only …` | The URL includes a path, such as `/app/home` copied from Kibana | Use the address the message suggests |
| `url must start with http:// or https://` | The scheme is missing | Add `https://` or `http://` |
| `Elasticsearch /_cluster/health not found at …` | The URL isn't Elasticsearch. Often it is Kibana's | Use the Elasticsearch endpoint |
| `cognito auth cannot be used through the proxy agent` | **Cognito** with **Proxy Agent** | Use another auth type, or **Direct** mode |

---

## What Gets Connected

### Logs

To search logs yourself, open the Kubernetes cluster's page and choose **Monitoring** > **Query Log**:

- **Builder** mode: pick an index, then add filters. The field list comes from the index.
- **Code** mode: write Elasticsearch **DSL**, or switch to **KQL**. [Default Log Filters](./advanced-settings.md#default-log-filters) are not added to queries you type.

The time range applies to `@timestamp`, and the newest rows come first.

KQL covers `field:value`, quoted phrases, `and` / `or` / `not`, ranges, value lists and nested fields. Two limits give wrong or empty results, with no error:

- A `*` wildcard works only after a field name: `message:time*` works, `time*` on its own doesn't.
- Fuzzy (`~`), proximity and regular-expression searches aren't supported.

A workload's own **Logs** tab needs no query. NudgeBee finds the workload's logs by trying the field names that common shippers use:

| NudgeBee Field | Elasticsearch fields tried |
|---|---|
| `namespace` | `namespace`, `kubernetes.namespace`, `kubernetes.namespace_name`, `k8s.namespace.name`, `resource.attributes.k8s.namespace.name` |
| `app` | `app`, `kubernetes.labels.app`, `kubernetes.deployment.name`, `kubernetes.statefulset.name`, `kubernetes.daemonset.name`, `k8s.deployment.name`, `resource.attributes.k8s.deployment.name` |
| `message` | `message`, `log`, `msg`, `body`, `content` |

`pod` and `container` work the same way. If your fields have other names, set them in [Log Label Mapping](./advanced-settings.md#log-and-trace-label-mapping).

**Log Groups** are supported. They group similar error-level logs.

### Metrics

Choose **Monitoring** > **Query Metrics** to chart a metric. The workload and node utilization charts need Kubernetes metrics, and what they can show depends on which collector writes them:

| Collector | What the charts show |
|---|---|
| **Elastic Agent** with the Kubernetes integration, or **Metricbeat** with its `kubernetes` module | CPU, memory, network, disk and volumes. Requests, limits, node capacity and Deployment replicas also need its `state_*` metrics, which come from kube-state-metrics |
| **OpenTelemetry Collector** | CPU, memory, requests, limits and node capacity |

### Traces

The trace list, the grouped view and the service map work with all three schemas. The **By Traces** view works with **Elastic APM Server** and **OpenTelemetry native**.

**A workload's own Traces tab** shows only spans whose workload field matches the workload's name:

- With Elastic APM Server, the APM service name must be the same as the Kubernetes workload name.
- With the other two, the spans must carry the Deployment name, so StatefulSets and DaemonSets show no spans there.

If that tab is empty, look in the cluster's full trace list instead. To match on another field, set `workload_name` in [Trace Label Mapping](./advanced-settings.md#log-and-trace-label-mapping).

NudgeBee reads these fields:

| NudgeBee Filter | Elastic APM Server | OpenTelemetry native | Data Prepper |
|---|---|---|---|
| Service | `service.name` | `resource.attributes.service.name` | `serviceName` |
| Workload | `service.name` | `resource.attributes.k8s.deployment.name` | `resource.attributes.k8s@deployment@name` |
| Namespace | `kubernetes.namespace` | `resource.attributes.k8s.namespace.name` | `resource.attributes.k8s@namespace@name` |
| Destination | `span.destination.service.resource` | `attributes.net.peer.name` | `span.attributes.net@peer@name` |
| Status | `event.outcome` | `status.code` | `status.code` |

With Elastic APM Server you can't filter by the destination's namespace, because its spans don't record it.

---

## Verify the Integration

1. Open a **Kubernetes workload** in NudgeBee and go to its **Logs** tab. Confirm the workload's logs appear.
2. On the cluster's page, choose **Monitoring** > **Query Log** and confirm your index is selected and a search returns rows.
3. If you connected traces, open the cluster's **Monitoring** > **Traces** and confirm spans appear.
4. If you connected metrics, choose **Monitoring** > **Query Metrics** and confirm a chart appears.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| `index is required for dsl query` or `… kql query` | **Log Index** is empty | Edit the integration and fill in **Log Index** |
| The test passes, but searches fail with HTTP 403 | The key can't read that index | Add the index to `names` in the key's role, as in Step 2 |
| The index or field list is empty | The key lacks `view_index_metadata` | Add it to the key's role |
| Your index isn't in the list, but searches on it work | It's a plain index, not a data stream | Type its name, or add the `monitor` index privilege |
| A workload's **Logs** tab is empty, but its logs are in Elasticsearch | Your pipeline uses other field names | Set `namespace` and `app` in **Advanced Settings** > **Log Label Mapping** |
| The **Traces** tab is empty | **Trace Index** is empty, or **Trace Schema** doesn't match it | Set both, as in [Choose what NudgeBee reads](#choose-what-nudgebee-reads) |
| Only one workload's **Traces** tab is empty | Its spans don't carry the workload's name | See [Traces](#traces) |
| A StatefulSet's or DaemonSet's **Logs** tab is empty, with OpenTelemetry logs | OpenTelemetry logs are matched on the Deployment name | Search by `namespace` and `pod` in **Monitoring** > **Query Log**, or map `app` in **Log Label Mapping** |
| `elasticsearch stopped the log search at its … time budget` | The search was too slow | Narrow the time range, or avoid leading wildcards |
| Utilization charts are empty | No Kubernetes metrics in **Metrics Index** | Check that Elastic Agent, Metricbeat or the OpenTelemetry Collector sends Kubernetes metrics to that index |
| `account '…' already has a 'ES' integration` | The account already has an Elasticsearch integration | Edit the existing one, or remove it first |

---

## Notes

- **One per account.** Each NudgeBee account can link one Elasticsearch integration. One integration can serve several accounts.
- **Self-signed certificates.** **ES TLS Skip Verify** turns certificate checking off, which leaves the credentials open to interception. Use a trusted certificate where you can.
---

## Helpful Links

- [Elasticsearch Webhook](../Webhooks/elasticsearch_webhook.md)
- [Connect Elasticsearch through the agent](../../installation/agent/connect/logging/elk.md)
- [Advanced Settings: default filters and field mapping](./advanced-settings.md)
- [Elastic: Elasticsearch API keys in Kibana](https://www.elastic.co/guide/en/kibana/current/api-keys.html)
- [Elastic: Security privileges](https://www.elastic.co/guide/en/elasticsearch/reference/current/security-privileges.html)
- [Observability integrations overview](./index.md)
