---
sidebar_position: 11
---
# CubeAPM

NudgeBee connects to **CubeAPM** to read its **logs**, **metrics** and **traces**. It uses the APIs CubeAPM serves on its query port:

- **Logs**: LogsQL
- **Metrics**: PromQL, through the Prometheus-compatible HTTP API
- **Traces**: LogsQL trace search, plus a Jaeger-compatible API for the span waterfall

If CubeAPM's **admin** port is open to NudgeBee, NudgeBee can also create and manage alert rules in CubeAPM.

This page sets up the data connection. To receive **CubeAPM alerts** as NudgeBee events, also set up the [CubeAPM Webhook](../Webhooks/cubeapm_webhook.md).

---

## Before you start

- You need the **Admin** role in NudgeBee to add an integration.
- You need access to CubeAPM's configuration (its `config.properties` file, the `CUBE_*` environment variables, or its Helm values). CubeAPM has no screen for tokens or ports, so everything in Step 1 comes from its configuration.
- NudgeBee must be able to reach CubeAPM's **query port**, `3140` by default. If it can't, because CubeAPM is in a private network, use **Proxy Agent** in Step 2. The Proxy Agent must already be installed and connected for each account you select.

:::caution Use the query port, not the web UI
CubeAPM's web UI (port `3125`) and its query API (port `3140`) are different ports. Point NudgeBee at the query port. The web UI answers API calls with `401 Unauthorized`, so a UI address looks like a token problem even when no token is needed.
:::

---

## Step 1: Find CubeAPM's addresses and tokens

CubeAPM listens on these ports. The setting names are from CubeAPM's configuration reference:

| Port | Setting | What NudgeBee uses it for |
|---|---|---|
| `3140` | `http-port-private` | **Queries**: logs, metrics and traces. This is the **Cubeapm URL** |
| `3199` | `http-port-admin` | **Alert rules**. This is the **Cubeapm Admin URL**. Optional |
| `3125` | `http-port` | The web UI. Not used by NudgeBee |

1. **Find the query address.** For CubeAPM in Kubernetes, list the service's ports:

   ```bash
   kubectl get svc -n <cubeapm-namespace> cubeapm
   ```

   Use the port named `http-private`. From inside the same cluster the address looks like `http://cubeapm.<cubeapm-namespace>.svc.cluster.local:3140`.

2. **Check whether the query port needs a token.** In-cluster deployments usually leave it open. If yours sits behind a proxy that requires a bearer token, note that token for **Cubeapm Token**.

3. *(Optional, for alert rules)* **Check the admin server.** CubeAPM turns its admin server off unless `http-host-admin` is set (`CUBE_HTTP_HOST_ADMIN` as an environment variable). Set it to `0.0.0.0` so NudgeBee can reach port `3199`.

4. *(Optional, for alert rules)* **Find the admin token.** If `http-token-admin` (`CUBE_HTTP_TOKEN_ADMIN`) is set, every call to the admin port must carry it as a bearer token. Note its value for **Cubeapm Admin Token**.

5. *(Optional)* **Find the environment name.** If your collectors tag telemetry with an `env` and you want NudgeBee to read only one environment, note its name for **Cubeapm Env**.

:::info Setting names as environment variables
CubeAPM reads each setting from `config.properties`, or from an environment variable: add the `CUBE_` prefix and turn dashes and dots into underscores. For example, `http-token-admin` becomes `CUBE_HTTP_TOKEN_ADMIN`.
:::

---

## Step 2: Add the integration in NudgeBee

1. Go to **Admin** > **Integrations** > **Observability** and select **CubeAPM**.

   ![The CubeAPM tile in the Observability tab of the integrations catalog](../../../static/img/integrations/obs-cubeapm-card.png)

2. Click **Add Cubeapm Account** and fill in the form.

   ![The Add Cubeapm Account form](../../../static/img/integrations/obs-cubeapm.png)

| Field | What to enter |
|---|---|
| **Connection Mode** | **Direct** (the default): NudgeBee calls CubeAPM itself. **Proxy Agent**: calls go through the Proxy Agent in your network. Use it when NudgeBee can't reach CubeAPM directly. Credentials are stored encrypted and sent to the Proxy Agent over TLS |
| **Cubeapm URL** \* | The query address from Step 1, for example `http://cubeapm.observability.svc:3140`. An `http://` address without a port uses `3140`. An `https://` address is used as entered. Enter the host and port only: an address with a path is rejected |
| **Cubeapm Token** | The bearer token for the query port, if it needs one. Leave it empty when the port is open. Stored encrypted |
| **Cubeapm Admin URL** | The admin address, for example `http://cubeapm.observability.svc:3199`. Leave it empty to derive it from **Cubeapm URL** by changing port `3140` to `3199`. That works when **Cubeapm URL** is on port `3140`, or is an `http://` address with no port. For any other port, or an `https://` address without a port, enter the admin address yourself. The same rules apply as for **Cubeapm URL**: `http://` without a port uses `3199`, and a path is rejected |
| **Cubeapm Admin Token** | The value of `http-token-admin`, if it is set. Stored encrypted |
| **Cubeapm Env** | The environment to read. **Leave it empty to read every environment.** When set, logs and traces are filtered to that `env`. Metrics are never filtered by it: filter on the `env` label in the query instead |
| **Integration Config Name** \* | A name you will recognize, for example `cubeapm-prod`. It can't be changed after saving |
| **Accounts** \* | The NudgeBee accounts whose workloads this CubeAPM holds data for |
| **Environments** | Optional. Groups this integration with the accounts and tools of the same environment |
| **Default Log Provider**, **Default Traces Provider**, **Default Metrics Provider** | Tick these to make CubeAPM the source investigations read when an account has more than one |

:::note Older releases show an out-of-date hint for Cubeapm Env
In older NudgeBee releases, the hint under **Cubeapm Env** says an empty value searches `UNSET` and that traces need an environment. That is no longer true: an empty value applies no environment filter, to logs or to traces.
:::

---

## Step 3: Test and save

1. Click **Test Connection**. In **Direct** mode, NudgeBee:
    - runs the PromQL query `1` against `/api/metrics/api/v1/query`;
    - checks that the trace search API, `/api/traces/select/logsql/query`, exists;
    - checks the admin API, if it has an admin address, by listing alert rules. A problem there doesn't fail the test. It shows as a note after **Cubeapm connection successful** (see the second table below).

   With **Proxy Agent**, the Proxy Agent checks that it can read `/api/metrics/api/v1/labels`. Trace search and the admin API are not checked.
2. *(Optional)* Expand **Advanced Settings** to set **Default Log Filters**, **Default Trace Filters**, **Log Label Mapping** and **Trace Label Mapping**. See [Advanced Settings](./advanced-settings.md). These cards unlock after a successful test.
3. Click **Save**. It stays disabled until a test succeeds.

If the test fails, the message tells you what to fix. With **Proxy Agent** the messages differ:

- A failure starts with `connection test failed:` followed by the agent's error.
- `failed to build datasource config: proxy agent for account …` means the selected account has no connected Proxy Agent. Install one first.
- The address format checks (the last three rows below) run when you click **Save** instead of on **Test Connection**.

| Message starts with | Cause | Fix |
|---|---|---|
| `failed to connect to CubeAPM at …` | Nothing answers, or the port is not the query port | Check the host, and use port `3140` |
| `CubeAPM rejected the request at … (HTTP 401)` | The token is wrong, **or** the address is the web UI | Use the query port. If it already is, check **Cubeapm Token** |
| `insufficient permissions for CubeAPM (HTTP 403)` | The token can't query | Use a token that can |
| `CubeAPM /api/metrics/api/v1/query not found …` | The address is not the query port | Point **Cubeapm URL** at port `3140` |
| `CubeAPM at … could not be reached (HTTP 404) — response did not come from CubeAPM …` | Something else, such as an ingress or web server, answered | Use CubeAPM's own address |
| `CubeAPM at … does not serve the trace query API …` | This CubeAPM version has no LogsQL trace search | Upgrade CubeAPM. Logs and metrics would work, but traces can't be shown |
| `cubeapm_url must be the base URL only …` | The address has a path | Use the address the message suggests |
| `CubeAPM API returned unexpected status: HTTP <n>` | Something in front of CubeAPM, such as a proxy, answered with an error | Check that CubeAPM is running, and what sits in front of it |
| `cubeapm_url must start with http:// or https://` | The scheme is missing | Add `http://` or `https://` |
| `cubeapm_url is not a valid URL: …` | The address can't be parsed | Check it for typos and spaces |

The same address checks apply to **Cubeapm Admin URL**, with `cubeapm_admin_url` in the message.

Notes about alert rules, shown after a successful test:

| Note starts with | Meaning | Fix |
|---|---|---|
| `Alert-rule management not verified: the admin URL could not be derived …` | **Cubeapm URL** is not on port `3140`, or is an `https://` address without a port | Set **Cubeapm Admin URL** |
| `Alert-rule management not verified: the admin API at … could not be reached` | Port `3199` is closed to NudgeBee | Expected if you don't need alert rules. Otherwise open the port |
| `Queries work, but alert-rule management is unauthorised …` | The admin token is missing or wrong | Set **Cubeapm Admin Token** to the value of `http-token-admin` |
| `Alert-rule management is unavailable: no admin API at …` | The admin server is off | Set `http-host-admin` in CubeAPM (Step 1) |
| `Queries work, but the CubeAPM admin API refused the request (HTTP 403) …` | The admin token can't manage rules | Check `http-token-admin` and what sits in front of port `3199` |
| `Alert-rule management is not usable: the CubeAPM admin API at … answered HTTP <n> …` | The admin port answered with an error | Check that the admin server is healthy |

---

## What Gets Connected

| Signal | CubeAPM API (query port) | Query language |
|--------|--------------------------|----------------|
| Logs | `/api/logs/select/logsql/query` | LogsQL |
| Metrics | `/api/metrics/api/v1/query`, `/query_range`, `/labels` | PromQL |
| Traces | `/api/traces/select/logsql/query`, plus `/api/traces/api/v1/traces/{traceId}` for the waterfall | LogsQL |
| Alert rules | `/api/alerts/api/v1/rules` (admin port) | — |

### Logs

- The Logs page offers **Builder**, **Code**, and **AI** modes, and opens in **Code** mode. In Code mode you write LogsQL directly, for example: `{env="prod"} k8s.namespace.name:="prod" AND log.level:=error | sort ("_time" desc) | limit 100`
- A Code-mode query is sent exactly as written. **Cubeapm Env** is not added to it.
- Searches cover the last hour unless you choose another time range.
- They return 100 records by default and 10,000 at most.
- **Contains** filters match case-insensitively. Equality on the log level also ignores case, so `error` matches `ERROR`.

**Log field mappings.** Override them per account in **Log Label Mapping**.

| NudgeBee Field | CubeAPM Field |
|----------------|--------------|
| `timestamp` | `_time` |
| `message` | `_msg` |
| `namespace` | `k8s.namespace.name` |
| `pod` | `k8s.pod.name` |
| `container` | `k8s.container.name` |
| `node` | `k8s.node.name` |
| `workload` | `k8s.deployment.name`, or `service` when a record has no deployment name |
| `cluster` | `k8s.cluster.name` |
| `host` | `host.name` |
| `service` | `service` |
| `severity` | `log.level` or `level` |
| `env` | `env` |

**Log Groups** are supported. They cluster error-level records into patterns, and leave out sidecar and proxy containers such as `istio-proxy`, `linkerd-proxy`, and `envoy`.

### Metrics

CubeAPM exposes a Prometheus-compatible API, so NudgeBee treats it like any PromQL provider:

- The metrics query builder, Code-mode PromQL, and AI query generation all work.
- nubi can discover and query metrics.
- Rightsizing and utilization read from it.

:::info Kubernetes metrics must be in CubeAPM
NudgeBee's Kubernetes charts, utilization, and rightsizing read the standard cAdvisor, kube-state-metrics, and node-exporter metric families, such as `container_cpu_usage_seconds_total` and `kube_pod_container_resource_requests`. CubeAPM also generates span-derived metrics named `cube_apm_*`. You can query those in PromQL, but NudgeBee's built-in charts do not use them. If your CubeAPM ingests only traces and logs, the Kubernetes charts will be empty.
:::

- NudgeBee assumes one CubeAPM integration covers one cluster, so metrics queries are not filtered by cluster.
- **Cubeapm Env** is not applied to metrics.

### Traces

NudgeBee searches span records (`event.domain="span"`). When **Cubeapm Env** is set, it also filters on that environment. A Code-mode query is sent exactly as written: neither `event.domain="span"` nor **Cubeapm Env** is added.

| NudgeBee Filter | CubeAPM Field |
|-----------------|--------------|
| Service / workload | `service` |
| Namespace | `k8s.namespace.name` or `service.namespace` (resource attributes) |
| Destination | `peer.service`, `server.address`, `net.peer.name`, `net.sock.peer.addr`, `http.host` |
| Span name | `span_name` |
| Span kind | `span_kind` |
| Status | `status_code` (a `STATUS_CODE_ERROR` filter matches CubeAPM's `ERROR`) |
| HTTP status | `http.response.status_code`, `http.status_code`, `rpc.grpc.status_code` |
| Resource | `http.route`, `http.target`, `url.path`, `url.full`, `http.url`, `db.statement` |

Three limits apply to traces:

- A trace list returns up to 1,000 spans per page.
- Trace counts come from NudgeBee's own query, so they may not match the totals on CubeAPM's search screen.
- In Code mode, a query that contains `|` cannot be shown in the grouped view.

---

## Verify the integration

1. Run **Test Connection** again from the saved integration's row menu and confirm it succeeds.
2. Open a **Kubernetes workload** in NudgeBee and go to the **Logs** tab. Its logs from CubeAPM should appear.
3. Open the **Traces** tab and confirm that spans appear.
4. Open the **Metrics** tab and run a PromQL query, for example `sum(rate(container_cpu_usage_seconds_total[5m])) by (namespace)`. If it returns nothing, your CubeAPM isn't ingesting Kubernetes metrics. See the note under [Metrics](#metrics).

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| Test fails with HTTP 401, but CubeAPM has no query token | **Cubeapm URL** points at the web UI | Change the port to the query port, `3140` |
| Traces are empty, but logs work | **Cubeapm Env** names an environment your spans don't carry | Clear **Cubeapm Env**, or set it to the `env` your collectors write |
| Logs from other environments appear | **Cubeapm Env** is empty, so every environment is read | Set **Cubeapm Env** to the environment you want |
| Kubernetes CPU and memory charts are empty | CubeAPM holds no cAdvisor or kube-state-metrics data | Send those metrics to CubeAPM, or connect another metrics provider |
| `CubeAPM alert-rule management needs the admin API …` | **Cubeapm Admin URL** is empty and the query address is not on port `3140` | Set **Cubeapm Admin URL** |
| `CubeAPM admin API rejected the credentials (HTTP 401)` | **Cubeapm Admin Token** doesn't match `http-token-admin` | Set the admin token to match |
| `CubeAPM admin API not found at …` | The admin server is off | Set `http-host-admin` in CubeAPM, or correct the admin address |
| `cubeapm alert rules are not available through the proxy agent yet` | The integration uses **Proxy Agent** | Manage those alert rules in CubeAPM, or use **Direct** |
| `… only one 'cubeapm' integration per account is supported …` | The account already has a CubeAPM integration | Edit the existing one, or remove it first |

---

## Notes

- **One per account.** Each NudgeBee account can have one **enabled** CubeAPM integration, in either connection mode. To replace it, disable or delete the old one first.
- **No cluster filter.** NudgeBee doesn't filter CubeAPM logs, metrics or traces by cluster. If one CubeAPM holds data from several clusters, workloads with the same namespace and name in different clusters are mixed together.
- **Alert rules and Proxy Agent.** Alert rules can't be managed through a Proxy Agent yet.

---

## Helpful Links

- [CubeAPM: Configure CubeAPM](https://docs.cubeapm.com/configure) (ports and settings)
- [LogsQL reference](https://docs.victoriametrics.com/victorialogs/logsql/)
- [CubeAPM Webhook](../Webhooks/cubeapm_webhook.md)
- [Advanced Settings](./advanced-settings.md)
- [Observability integrations overview](./index.md)
