---
sidebar_position: 17
---
# Azure Monitor Logs for AKS

If your AKS clusters already send pod logs to Azure Monitor (Container Insights), NudgeBee can read them where they are. There is no log integration to fill in and no new credential: NudgeBee uses the Azure account you already connected, and each query reads only that cluster's logs, even when several clusters share a Log Analytics workspace.

## Prerequisites

- The AKS cluster is connected to NudgeBee through the NudgeBee agent. The agent reports that the cluster runs on AKS, with its subscription and node resource group.
- The Azure subscription the cluster runs in is connected to NudgeBee as an Azure account with the **Reader** role (see [Azure](../../features/Cloud/Azure.md)).
- Container Insights is on for the cluster and sends logs to a Log Analytics workspace in the `ContainerLogV2` schema.
- If the workspace's access mode requires workspace permissions, the Azure account also has **Reader** on the workspace.
- The **Connect Azure Monitor logs for AKS clusters automatically** feature is on in [Tenant Settings → Features](../../features/tenant-settings.md#features).
- You can manage integrations on the cluster and read the Azure account it runs in.

---

## How Clusters Get Connected

With the feature on, NudgeBee checks every 6 hours and connects each AKS cluster that meets the prerequisites, has a connected agent and was added to NudgeBee at least an hour ago. It runs the same checks as **Connect** below:

- A cluster that already has a log source keeps it as the default; Azure Monitor Logs is added beside it. On a cluster with no other log source, Azure Monitor Logs becomes the default. If NudgeBee can't tell the cluster's current log source at that moment, it waits for the next check.
- A connection someone disabled stays disabled.
- When a cluster or its Azure account is removed from NudgeBee, the next check removes the cluster's connection.

Turning the feature off stops new connections. Clusters already connected keep reading their logs.

To connect a cluster right away, use its Logs tab.

## Step 1: Connect from the Logs Tab

1. Open the cluster and go to **Monitoring** > **Query Log**.
2. When the cluster qualifies, a banner says **Azure Monitor has this cluster's pod logs** and names the connected Azure account. Click **Connect**.

   ![The Connect banner on a cluster's Logs tab](../../../static/img/azure_monitor_aks_logs_connect.png)

3. NudgeBee checks that pod logs from this cluster reach Azure Monitor, then adds the connection. If the cluster already has a log source, that source stays the default and Azure Monitor Logs is added beside it. If it has none, Azure Monitor Logs becomes the default.
4. To read the logs, pick **Azure Monitor Logs** in the **Log Provider** menu.

   ![Azure Monitor Logs in the Log Provider menu](../../../static/img/azure_monitor_aks_logs_provider.png)

Connections are listed in **Integrations** under **Azure Monitor Logs**, one per cluster. There you can disable or enable a connection and change whether it is the cluster's default log provider. There is no form to add one, and a connection can't be deleted: disable it instead.

![A cluster's Azure Monitor Logs connection in Integrations](../../../static/img/azure_monitor_aks_logs_integrations.png)

---

## What Gets Connected

Logs only. NudgeBee builds the KQL query from your filters, runs it against the cluster through the Azure account, and shows the query above the results.

![Pod logs from Azure Monitor, filtered by namespace](../../../static/img/azure_monitor_aks_logs_query.png)

| Capability | Supported | Notes |
|---|---|---|
| Builder queries | Yes | The only query mode for this source |
| Filters | Yes | `namespace`, `app` (the workload: Deployment, StatefulSet, DaemonSet or CronJob), `pod`, `container`, `node`, `level`, `stream` (stdout or stderr) and the log message |
| Operators | Yes | equals, not equals, contains, case-insensitive contains, like, regular expression, in, not in |
| Value suggestions | Yes | From the last 24 hours at most |
| Sorting | Yes | By time (newest first by default) or by any filter field |
| Code (KQL) and AI query modes | No | NudgeBee runs only the queries it builds from filters, so a typed query cannot reach other tables or workspaces |
| Filtering by service, cluster or trace ID | No | Container Insights logs have no such columns |
| Filtering by time in the Builder | No | Set the time with the time range picker |
| Legacy `ContainerLog` table | No | Switch Container Insights to `ContainerLogV2` |

Filtering by `app` reads Azure's pod inventory (`KubePodInventory`) to find each pod's workload, so it also finds pods that were replaced during the time range.

---

## Verify the Connection

1. On the cluster's Logs tab, pick **Azure Monitor Logs** in the **Log Provider** menu.
2. Add a filter such as `namespace = <a namespace on the cluster>` and click **Run Query**.
3. Confirm the rows come from that namespace and fall inside the time range, and that the query shown above them names the same filter.

---

## Troubleshooting

### The Connect banner does not appear

The banner appears only when every prerequisite above is met. Check them in order: the feature switch, your permissions, whether the cluster is AKS, whether its subscription is connected in NudgeBee, and whether Container Insights is on. With the feature on, a cluster that qualifies is usually connected by the next 6-hourly check, so it may already be connected. If the logs were connected before and then disabled, the tab says so instead: *Pod logs from Azure Monitor are connected for this cluster but disabled. Someone who manages this cluster's integrations and can read its cloud account can enable them in Integrations.*

### Connect fails

**Could not connect Azure Monitor logs** is shown with one of these reasons:

| Message | What to do |
|---|---|
| `Container Insights sent no pod logs for this cluster in the last hour; check the ama-logs pods and try again` | Check that the `ama-logs` pods in `kube-system` are running, then try again. |
| `no pod logs from this cluster reach Azure Monitor; check that Container Insights is on and sends to a Log Analytics workspace` | Turn on Container Insights for the cluster, or check its data collection rule. |
| `this cluster sends logs to the legacy ContainerLog table, which is not supported yet; switch Container Insights to ContainerLogV2` | Switch the cluster's Container Insights to the `ContainerLogV2` schema. |
| `Container Insights is off on this AKS cluster; turn it on to send pod logs to Azure Monitor` | Turn on Container Insights for the cluster. |
| `the connected Azure account cannot read this cluster's logs; grant it Reader on the cluster and on its Log Analytics workspace (a workspace that requires workspace permissions ignores cluster-level access)` | Grant the NudgeBee app registration **Reader** on the cluster and on its workspace. |
| `you need read access to the cloud account this cluster runs in to connect its logs` | Ask an admin who can read that Azure account to connect, or to give you access. |
| `you need permission to manage integrations on this cluster` | Ask an admin who can manage integrations on the cluster. |
| `cloud logs are available for AKS, GKE and EKS clusters only; this cluster's agent reports none of them` | This source works for AKS clusters only. |
| `this cluster's agent does not report its Azure subscription and node resource group; upgrade the agent` | Upgrade the NudgeBee agent on the cluster. |
| `no AKS cluster matching this agent was found in a connected Azure account for subscription <id>; connect that subscription or wait for the next inventory sync` | Connect the subscription in NudgeBee, or wait for the next inventory sync. |
| `<n> AKS clusters in the connected Azure accounts match this agent's node resource group; the cluster can't be told apart` | Contact NudgeBee support with the cluster name. |
| `Azure Monitor container logs are already connected` | The cluster is already connected; pick **Azure Monitor Logs** in the **Log Provider** menu. |

### Queries fail

| Message | What to do |
|---|---|
| `cloud logs are not connected for this cluster; connect them from the cluster's Logs tab` | Connect the cluster (Step 1), or enable its connection in **Integrations**. |
| `this cluster's agent now reports a different cloud cluster than the one that was connected; someone who can manage integrations and read the cloud account must disable the cloud logs connection in Integrations, then enable it again` | The agent now runs on another AKS cluster. Disable the connection in **Integrations**, then enable it: enabling checks the cluster again and records the one the agent runs on now. |
| `this cloud logs connection does not record which cluster it was made for; someone who can manage integrations and read the cloud account must disable it in Integrations, then enable it again` | The connection was made by an earlier version of NudgeBee. Disable it in **Integrations**, then enable it. |
| `azure container logs: no container logs reach Azure Monitor for this cluster (ContainerLogV2 has no rows for it); check that Container Insights is on and sends logs to a Log Analytics workspace` | Check Container Insights as above. |
| `azure container logs: the connected Azure account cannot read this cluster's logs; grant it Reader on the cluster and on its Log Analytics workspace (a workspace that requires workspace permissions ignores cluster-level access)` | The Azure account's access was removed or reduced after the cluster was connected. Grant the NudgeBee app registration **Reader** on the cluster and on its workspace again. Logs come back on the next query, with no need to connect again. |
| `azure container logs: filtering by app needs the pod inventory (KubePodInventory), which this cluster's Container Insights does not send; filter by pod or namespace instead` | Add `KubePodInventory` to the cluster's data collection, or filter by pod or namespace. |
| `azure container logs: filtering by "service" is not available: Container Insights logs have no service column` | Filter by `app`, `pod` or `namespace` instead. The same applies to `cluster` and `trace_id`. |
| `azure container logs: paging reaches only the first 5000 lines; narrow the time range or the filters` | Narrow the time range or add filters. |

A query that runs for more than 30 seconds fails. Narrow the time range or add filters.

### Enabling or deleting a connection fails

Enabling a connection in **Integrations** runs the same checks as **Connect**, so any message from the Connect table can appear. Two more can:

| Message | What to do |
|---|---|
| `this azure_container_logs connection's cluster now resolves to <cloud>; connect it again from the cluster's Logs tab` | The cluster no longer runs on AKS. Connect its logs again from its Logs tab. |
| `integrations: a cloud logs connection can't be deleted; disable it instead` | Disable the connection in **Integrations**. |

---

## Notes

- No credential is stored for this source. Queries run as the Azure account already connected in NudgeBee.
- Each query is scoped to the cluster's own Azure resource, so a workspace shared by several clusters returns only this cluster's logs.
- One connection per cluster. Its name and cluster cannot be changed. You can change whether it is the cluster's default log provider, and disable or enable it, but not delete it.
- Connect records which AKS cluster it connected. If the cluster's agent later reports a different cluster, queries stop until you disable the connection and enable it again.
- A page of results holds at most 1,000 lines, and paging reaches the first 5,000.

---

## Helpful Links

- [Container Insights overview (Microsoft)](https://learn.microsoft.com/en-us/azure/azure-monitor/containers/container-insights-overview)
- [ContainerLogV2 schema (Microsoft)](https://learn.microsoft.com/en-us/azure/azure-monitor/containers/container-insights-logs-schema)
- [Azure account in NudgeBee](../../features/Cloud/Azure.md)
- [Tenant Settings → Features](../../features/tenant-settings.md#features)
