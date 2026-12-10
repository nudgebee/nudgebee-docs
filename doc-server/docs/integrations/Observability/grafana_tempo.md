---
sidebar_position: 17
---
# Grafana Tempo

NudgeBee connects to [Grafana Tempo](https://grafana.com/oss/tempo/) to read the **traces** it already holds, and uses them during investigations, on event evidence and in nubi's answers. It works with a Tempo you run yourself and with Grafana Cloud Traces.

To connect, you need the **address of Tempo's query API**, plus a username and password, a token or a tenant ID if your Tempo asks for them. This page shows where to find each one, then how to enter them in NudgeBee.

NudgeBee only reads your traces. It doesn't install anything in Tempo. Tempo holds only traces, so logs and metrics need an integration of their own.

---

## Before you start

- You need the **Admin** role in NudgeBee.
- You need **Tempo 2.8 or later**, or Grafana Cloud. With an older Tempo the connection test passes, but no traces appear.
- NudgeBee must be able to reach Tempo's query API, usually on port `3200`. If it can't, use a [Proxy Agent](../../installation/proxy-agent/index.md) running in a network that can, such as [inside your cluster](../../installation/proxy-agent/installation.md#option-5-helm).
- Your services must already send OpenTelemetry traces to Tempo.
- About ten minutes.

---

## Step 1: Find your Tempo address

Use the part that matches how you run Tempo.

### If you run Tempo yourself

The quickest place to look is Grafana:

1. In Grafana, go to **Connections** > **Data sources** and select your Tempo data source.
2. Copy the **URL** under **Connection**, and note the **Authentication method**.

![The Tempo data source in Grafana, showing the URL http://tempo:3200 and No Authentication](../../../static/img/integrations/tempo-grafana-data-source.png)

That's the address Grafana uses. The one NudgeBee needs depends on where NudgeBee runs:

| Where NudgeBee runs | Address to use |
|---|---|
| In the cloud, or in a different cluster from Tempo | The address of your ingress or gateway, for example `https://tempo.example.com`. If Tempo has none, use a Proxy Agent in Tempo's cluster with the address below |
| In the same cluster as Tempo | The service name with its namespace, for example `http://tempo.monitoring:3200` |

The NudgeBee agent in your cluster can't stand in for the Proxy Agent here.

No Grafana? List the Tempo services in your cluster:

```bash
kubectl get svc -A | grep -i tempo
```

| How Tempo was installed | Use the service named | Usual port |
|---|---|---|
| `tempo` Helm chart | `tempo` | `3200`, or `3100` on older charts |
| `tempo-distributed` Helm chart | Ends in `query-frontend` | `3200`, or `3100` on older charts |
| `tempo-distributed`, with its gateway turned on | Ends in `gateway` | `80` |

Use the **query** address, not the one your services send traces to on port `4317` or `4318`.

To check the address, run this from a machine that can reach Tempo. It should print `echo`:

```bash
curl http://tempo.monitoring:3200/api/echo
```

### If you use Grafana Cloud

1. Sign in to the [Grafana Cloud portal](https://grafana.com/auth/sign-in/) and open your stack.
2. In the **Tempo** section, click **Details**.
3. Copy the **URL**, which looks like `https://tempo-prod-01-eu-west-0.grafana.net/tempo`. Keep the `/tempo` at the end.
4. Copy the **User**, which is a number.
5. Next to **Password**, click **Generate now**, name the token and copy it.

In NudgeBee you'll choose **Basic** as the auth type, with the number as the username and the token as the password. Your Grafana login won't work here.

---

## Step 2: Check what sign-in Tempo needs

Tempo has no sign-in of its own, so most self-run Tempos need nothing here. Add what applies to yours:

| Your setup | What to enter in NudgeBee |
|---|---|
| Nothing in front of Tempo | **Tempo Auth Type**: **None** |
| A gateway or ingress asks for a username and password, or you use Grafana Cloud | **Tempo Auth Type**: **Basic** |
| A gateway asks for a token | **Tempo Auth Type**: **Bearer** |
| Tempo has `multitenancy_enabled: true` | **Tempo Tenant ID**: the tenant your traces are stored under |

The tenant ID is the `X-Scope-OrgID` header in your collector's configuration. You may need both an auth type and a tenant ID.

---

## Step 3: Turn on grouped traces (Tempo 2 only)

NudgeBee's **Trace Group** tab shows counts, errors and latency for each operation. In Tempo 2 this needs a feature called **TraceQL metrics**, which is off by default. Everything else works without it. Skip this step if you don't need that tab, or if you use Tempo 3 or Grafana Cloud.

Add this to your Tempo configuration and restart Tempo:

```yaml
metrics_generator:
  processor:
    local_blocks:
      filter_server_spans: false  # count every span, not only server spans
      flush_to_storage: true      # keep older data searchable
  storage:
    path: /var/tempo/generator/wal
  traces_storage:
    path: /var/tempo/generator/traces

overrides:
  defaults:
    metrics_generator:
      processors: [local-blocks]

query_frontend:
  metrics:
    max_duration: 24h             # the default is 3h
```

If your configuration already has some of these sections, add only the missing lines. With the `tempo-distributed` Helm chart, put the block under `tempo.structuredConfig` and set `metricsGenerator.enabled` to `true`.

Grouped traces cover only data that arrives after the restart.

---

## Step 4: Add the integration in NudgeBee

1. In NudgeBee, go to **Admin** > **Integrations** > **Observability** and select **Grafana Tempo**.

![The Grafana Tempo tile in the Observability tab of the integrations catalog](../../../static/img/integrations/obs-grafana-tempo-card.png)

2. Click **Add Grafana Tempo Account** and fill in the form.

![The Add Grafana Tempo Account form](../../../static/img/integrations/obs-grafana-tempo.png)

### Fields

| Field | What to enter |
|---|---|
| **Connection Mode** | **Direct** (the default): NudgeBee calls Tempo itself. **Proxy Agent**: calls go through a Proxy Agent in your network, for a Tempo NudgeBee can't reach. Every account you link needs exactly one connected Proxy Agent. |
| **Tempo URL** \* | The address from Step 1, for example `http://tempo.monitoring:3200`. Keep any path, such as `/tempo`, but leave out `/api`. |
| **Tempo Auth Type** \* | **None** (the default), **Basic** or **Bearer**, from Step 2. |
| **Tempo Username**, **Tempo Password** \* | Only with **Basic**. The password is stored encrypted. |
| **Tempo Token** \* | Only with **Bearer**. Stored encrypted. |
| **Tempo Tenant ID** | Only if your Tempo is multi-tenant, from Step 2. Otherwise leave it empty. |
| **Tempo Insecure Skip Verify** | Tick it only if Tempo's address uses a self-signed certificate. |
| **Integration Config Name** \* | A name you will recognize, for example `tempo-prod`. |
| **Accounts** \* | The NudgeBee accounts whose workloads send traces to this Tempo. |
| **Environments** | Optional. Groups this integration with the accounts and tools of the same environment. |
| **Default Traces Provider** | Tick it if the account has another trace source and NudgeBee should read from Tempo instead. A cluster with the NudgeBee agent often has one already. |

---

## Step 5: Test and save

1. Click **Test Connection**. NudgeBee checks that Tempo answers and accepts the sign-in.
2. *(Optional)* Expand **Advanced Settings** to set default filters and field mappings. See [Advanced Settings](./advanced-settings.md).
3. Click **Save**. It stays disabled until a test succeeds.

:::note What the test doesn't check
A test that passes doesn't prove there are traces to show. It won't notice a mistyped tenant ID or a Tempo that's too old. Follow [Verify the Integration](#verify-the-integration) after saving.
:::

If the test fails, the message tells you what to fix. With **Proxy Agent**, failures start with `connection test failed:` followed by the agent's error, rather than the messages below.

| Message contains | Cause | Fix |
|---|---|---|
| `failed to connect to Tempo at …` | Nothing answers at that address, or NudgeBee can't reach it | Check the host, port and firewall. For a private Tempo, use **Proxy Agent** |
| `no such host` | The name doesn't exist where NudgeBee runs | If NudgeBee runs outside Tempo's cluster, use an ingress address or **Proxy Agent**. Otherwise add the namespace to the name, as in Step 1 |
| `server gave HTTP response to HTTPS client` | The URL starts with `https://`, but Tempo doesn't use TLS | Change it to `http://` |
| `TLS verification failed for Tempo at …` | Tempo's address uses a self-signed certificate | Install a trusted certificate, or tick **Tempo Insecure Skip Verify** |
| `/api/echo not found - tempo_url is not a Tempo query endpoint` | The URL has the wrong path, or it's the port that receives traces | Use the query address and port, as in Step 1 |
| `tempo rejected the credentials` | The gateway in front of Tempo wants a sign-in, or it's wrong | Check **Tempo Auth Type** and the username, password or token |
| `tempo is multi-tenant and needs a tenant` | **Tempo Tenant ID** is empty | Enter your tenant, as in Step 2 |
| `tempo tag search returned HTTP 503`, or `502` or `504` | Tempo, or the gateway in front of it, is down or overloaded | Wait, then check Tempo's health |
| `tempo_url must start with http:// or https://` | The scheme is missing | Add `http://` or `https://` |

---

## What Gets Connected

Open the Kubernetes cluster's page and choose **Monitoring** > **Traces**.

| Tab | With Grafana Tempo |
|---|---|
| **Traces** | Lists spans from the last 15 minutes, newest first. Click one to see the whole trace as a timeline. |
| **Service Map** | Draws which service calls which, with errors in red. |
| **Trace Group** | Counts spans and errors and shows latency for each operation. Tempo 2 needs [Step 3](#step-3-turn-on-grouped-traces-tempo-2-only). |
| **Cross-Zone Communication** | Not available. |

![The Traces tab in NudgeBee, listing spans read from Grafana Tempo](../../../static/img/integrations/tempo-traces.png)

![The Service Map tab in NudgeBee, drawn from Grafana Tempo traces](../../../static/img/integrations/tempo-service-map.png)

Each workload's own page also has a **Traces** tab. It shows spans whose `service.name` is the workload's name and whose `k8s.namespace.name` is its namespace, so both must match. The simplest way to line up the name is to set `OTEL_SERVICE_NAME` on the workload.

### Which span attributes NudgeBee reads

| NudgeBee Field | Tempo attribute |
|---|---|
| Service and workload | `service.name` |
| Namespace | `k8s.namespace.name` |
| Destination | `net.peer.name`, or `peer.service` |
| HTTP status | `http.status_code` |
| Resource | `http.target`, or `url.path` |

Where a row lists two, filters use only the first. The newer names `http.response.status_code` and `server.address` aren't read yet.

If your spans don't carry `k8s.namespace.name`, add it with the OpenTelemetry Collector's [`k8sattributes`](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/processor/k8sattributesprocessor) processor.

---

## Verify the Integration

1. Open the cluster's **Monitoring** > **Traces** and confirm the **Trace Provider** is **Grafana Tempo**.
2. Confirm spans appear for a service you know is getting traffic, and click one to see its timeline.
3. Open **Service Map** and confirm your services appear.
4. If you did Step 3, open **Trace Group** and confirm it has rows.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| The test passes, but there are no traces | No traces arrived in the last 15 minutes | Pick a longer time range |
| There are still no traces over a longer time range | The tenant ID is wrong | Compare it with your collector's `X-Scope-OrgID` header |
| There are still no traces, and the tenant ID is right | Tempo is older than 2.8 | Upgrade Tempo |
| The **Trace Provider** is something else, or the page says `multiple traces providers are configured` | The account has another trace source | Edit this integration and tick **Default Traces Provider** |
| **Trace Group** says **No Data Available**, but **Traces** has spans | Tempo 2 doesn't have grouped traces turned on | Do [Step 3](#step-3-turn-on-grouped-traces-tempo-2-only) |
| **Trace Group** works for the last hour, but not for a longer range | Tempo 2 refuses grouped queries over 3 hours | Set `query_frontend.metrics.max_duration` to `24h`, as in [Step 3](#step-3-turn-on-grouped-traces-tempo-2-only) |
| A workload's own **Traces** tab is empty | Its spans have a different `service.name`, or no `k8s.namespace.name` | Fix them as in [What Gets Connected](#what-gets-connected) |
| The **Status Code** column shows only `-`, or **Destination** is empty | Your services send the newer names, `http.response.status_code` and `server.address` | Use the **Error/Unset** filter to find failed requests |
| `response too large for the proxy agent` | The search returned too much data | Pick a shorter time range, or filter by service |
| `only one 'grafana_tempo' integration per account` | The account already has a Grafana Tempo integration | Edit the existing one, or remove it first |

---

## Notes

- **Time range.** NudgeBee searches at most 7 days at a time, so a longer range shows only its newest 7 days. **Trace Group** covers the newest 24 hours.
- **Busy clusters.** **Service Map** is drawn from the newest 500 spans, so it may miss some services.
- **Long lists.** You can page through the newest 1,000 spans, with up to 100 from any one trace. Sorting by **Duration** sorts the newest spans, not every span in the range. To find a slow or older request, filter by service or shorten the time range.
- **Trace Group.** P95 and P99 are estimates, and **Avg Duration** shows the P99 value. **Status Code** and **Resource** are always empty.
- **One per account.** Each NudgeBee account can link one Grafana Tempo integration. One integration can serve several accounts.
- **Several clusters in one Tempo.** NudgeBee doesn't add a cluster filter, so every account sees every cluster's traces. To keep them apart, store each cluster's traces under its own Tempo tenant and give each account its own integration. If a cluster's services all run in one namespace, a [default trace filter](./advanced-settings.md#default-trace-filters) on `workload_namespace` works too.

---

## Helpful Links

- [Advanced Settings: default filters and field mapping](./advanced-settings.md)
- [Tempo: HTTP API](https://grafana.com/docs/tempo/latest/api_docs/)
- [Tempo: Enable multi-tenancy](https://grafana.com/docs/tempo/latest/operations/manage-advanced-systems/multitenancy/)
- [Tempo: Configure TraceQL metrics](https://grafana.com/docs/tempo/v2.10.x/metrics-from-traces/metrics-queries/configure-traceql-metrics/)
- [Grafana Cloud: Create a token for traces](https://grafana.com/docs/grafana-cloud/send-data/traces/set-up/add-access-policy/)
- [Observability integrations overview](./index.md)
