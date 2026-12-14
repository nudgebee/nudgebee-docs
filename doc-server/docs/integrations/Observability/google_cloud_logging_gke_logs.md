---
sidebar_position: 18
---
# Google Cloud Logging for GKE

If your GKE clusters already send pod logs to Google Cloud Logging, NudgeBee can read them where they are. There is no log integration to fill in and no new credential: NudgeBee uses the GCP account you already connected, and each query reads only that cluster's container logs, even when several clusters share a project.

## Prerequisites

- The GKE cluster is connected to NudgeBee through the NudgeBee agent. The agent reports that the cluster runs on GKE, with its project, its region or zone, and the cluster name it detected.
- The GCP project the cluster runs in is connected to NudgeBee as a GCP account, and its service account has **Viewer** (`roles/viewer`) or **Logs Viewer** (`roles/logging.viewer`) on that project (see [GCP](../../features/Cloud/GCP.md)).
- Workload logging is on for the cluster, so its container logs reach Cloud Logging.
- The **Connect Cloud Logging logs for GKE clusters automatically** feature is on in [Tenant Settings → Features](../../features/tenant-settings.md#features).
- You can manage integrations on the cluster and read the GCP account it runs in.

---

## How Clusters Get Connected

With the feature on, NudgeBee checks every 6 hours and connects each GKE cluster that meets the prerequisites, has a connected agent and was added to NudgeBee at least an hour ago. It runs the same checks as **Connect** below:

- A cluster that already has a log source keeps it as the default; Cloud Logging is added beside it. On a cluster with no other log source, Cloud Logging becomes the default. If NudgeBee can't tell the cluster's current log source at that moment, it waits for the next check.
- A connection someone disabled stays disabled.
- When a cluster or its GCP account is removed from NudgeBee, the next check removes the cluster's connection.

Turning the feature off stops new connections. Clusters already connected keep reading their logs.

To connect a cluster right away, use its Logs tab.

## Step 1: Connect from the Logs Tab

1. Open the cluster and go to **Monitoring** > **Query Log**.
2. When the cluster qualifies, a banner says **Cloud Logging has this cluster's pod logs** and names the connected GCP account. Click **Connect**.

   ![The Connect banner on a cluster's Logs tab](../../../static/img/google_cloud_logging_gke_logs_connect.png)

3. NudgeBee reads one pod log entry from the last hour to check that this cluster's pod logs reach Cloud Logging, then adds the connection. Only entries that belong to a namespace count, so the log lines GKE's own node agents write do not. If the cluster already has a log source, that source stays the default and Cloud Logging is added beside it. If it has none, Cloud Logging becomes the default.
4. To read the logs, pick **Google Cloud Logging** in the **Log Provider** menu.

   ![Google Cloud Logging in the Log Provider menu](../../../static/img/google_cloud_logging_gke_logs_provider.png)

Connections are listed in **Integrations** under **Google Cloud Logging**, one per cluster. There you can disable or enable a connection and change whether it is the cluster's default log provider. There is no form to add one, and a connection can't be deleted: disable it instead.

![A cluster's Google Cloud Logging connection in Integrations](../../../static/img/google_cloud_logging_gke_logs_integrations.png)

---

## What Gets Connected

Logs only. NudgeBee builds the Cloud Logging filter from your filters, runs it through the GCP account, and shows the query above the results. Only container entries that belong to a namespace are read.

![Pod logs from Cloud Logging, filtered by namespace and container](../../../static/img/google_cloud_logging_gke_logs_query.png)

| Capability | Supported | Notes |
|---|---|---|
| Builder queries | Yes | The only query mode for this source |
| Filters | Yes | `namespace`, `pod`, `container`, `app` (the pod's top-level workload, such as a Deployment, StatefulSet, DaemonSet or Job), `severity` and the log message |
| Operators | Yes | equals, not equals, in, not in, contains and does not contain. Contains ignores case. The message takes only contains and does not contain; `severity` takes only equals, not equals, in and not in |
| Severity values | Yes | `DEFAULT`, `DEBUG`, `INFO`, `NOTICE`, `WARNING`, `ERROR`, `CRITICAL`, `ALERT`, `EMERGENCY`. `WARN`, `ERR`, `FATAL` and `TRACE` are accepted and read as `WARNING`, `ERROR`, `CRITICAL` and `DEBUG` |
| Value suggestions | Yes | From the cluster's current pods as NudgeBee knows them (at most 500 values), so they use none of the project's read quota |
| Sorting | Yes | By time only, newest first by default |
| Auto-refresh | Every minute at most | Live and shorter intervals are not offered, because every refresh spends the project's read quota (see below) |
| Code and AI query modes | No | NudgeBee runs only the queries it builds from filters, so a typed query cannot read other clusters or other logs in the project |
| Filtering by node, stream, service, cluster or trace ID | No | Refused with a message rather than dropped, since a dropped filter would return more lines than you asked for |
| Filtering by time in the Builder | No | Set the time with the time range picker |

### Cloud Logging's read quota

Cloud Logging allows **60 read requests a minute per project**, shared by everything that reads the project's logs: other NudgeBee users, your own tools and the Google Cloud console. One NudgeBee query uses at most three requests. Listing fields, suggesting values and previewing the query use none.

When a query stops before it has searched the whole time range, the results show **Showing the newest matching lines only**. Narrow the time range or add filters to see the rest.

### Logs Cloud Logging does not keep

NudgeBee can read only what Cloud Logging stores. If a log sink exclusion drops a namespace's logs, or routes them out of the project, that namespace still appears in the drop-down (suggestions come from the cluster's pods) but its queries return no lines.

---

## Verify the Connection

1. On the cluster's Logs tab, pick **Google Cloud Logging** in the **Log Provider** menu.
2. Add a filter such as `namespace = <a namespace on the cluster>` and click **Run Query**.
3. Confirm the rows come from that namespace and fall inside the time range, and that the query shown above them names the same filter.

---

## Troubleshooting

### The Connect banner does not appear

The banner appears only when every prerequisite above is met. Check them in order: the feature switch, your permissions, whether the cluster is GKE, whether its project is connected in NudgeBee, and whether its pod logs reach Cloud Logging. With the feature on, a cluster that qualifies is usually connected by the next 6-hourly check, so it may already be connected. If the logs were connected before and then disabled, the tab says so instead: *Pod logs from Cloud Logging are connected for this cluster but disabled. Someone who manages this cluster's integrations and can read its cloud account can enable them in Integrations.*

### Connect fails

**Could not connect pod logs from Cloud Logging** is shown with one of these reasons:

| Message | What to do |
|---|---|
| `Cloud Logging has no pod logs from this cluster in the last hour; check that workload logging is on for this GKE cluster` | Turn on workload logging for the cluster, or check that its pods have written logs in the last hour. |
| `Cloud Logging did not finish checking the last hour for this cluster's pod logs; try again` | Try again. |
| `Cloud Logging read quota reached for project <project> (60 requests per minute); retry in a minute` | Wait a minute and try again. Something else is reading the project's logs heavily. |
| `the connected GCP account cannot read this cluster's logs; grant its service account roles/viewer (or roles/logging.viewer) on project <project>` | Grant the service account **Viewer** or **Logs Viewer** on the project. |
| `you need read access to the cloud account this cluster runs in to connect its logs` | Ask an admin who can read that GCP account to connect, or to give you access. |
| `you need permission to manage integrations on this cluster` | Ask an admin who can manage integrations on the cluster. |
| `cloud logs are available for AKS, GKE and EKS clusters only; this cluster's agent reports none of them` | This source works for GKE clusters only. |
| `this cluster's agent does not report its GKE cluster name; upgrade the agent` | Upgrade the NudgeBee agent on the cluster. |
| `this cluster's agent no longer reports the GKE cluster name it detected (<name>); upgrade or restart the agent` | Upgrade or restart the NudgeBee agent. |
| `this cluster's agent does not report its GCP project and location; upgrade the agent` | Upgrade the NudgeBee agent on the cluster. |
| `no GKE cluster named <name> in <location> of project <project> was found in a connected GCP account; connect that project or wait for the next inventory sync` | Connect the project in NudgeBee, or wait for the next inventory sync. |
| `<n> GKE clusters named <name> in project <project> match this agent's region and zone; the cluster can't be told apart` | Contact NudgeBee support with the cluster name. |
| `Cloud Logging container logs are already connected` | The cluster is already connected; pick **Google Cloud Logging** in the **Log Provider** menu. |

### Queries fail

| Message | What to do |
|---|---|
| `cloud logs are not connected for this cluster; connect them from the cluster's Logs tab` | Connect the cluster (Step 1), or enable its connection in **Integrations**. |
| `this cluster's agent now reports a different cloud cluster than the one that was connected; someone who can manage integrations and read the cloud account must disable the cloud logs connection in Integrations, then enable it again` | The agent now runs on another GKE cluster. Disable the connection in **Integrations**, then enable it: enabling checks the cluster again and records the one the agent runs on now. |
| `this cloud logs connection does not record which cluster it was made for; someone who can manage integrations and read the cloud account must disable it in Integrations, then enable it again` | The connection was made by an earlier version of NudgeBee. Disable it in **Integrations**, then enable it. |
| `gcp container logs: Cloud Logging stopped partway through reading this window, often because the project's read quota (60 requests per minute) ran out; retry in a minute` | Wait a minute and run the query again. |
| `gcp container logs: Cloud Logging did not finish searching this window; narrow the time range or the filters` | Narrow the time range or add filters. |
| `gcp container logs: paging reaches only the first 1000 lines; page further back by narrowing the time window` | Narrow the time range to reach older lines. |
| `gcp container logs: filtering by "node" is not available for GKE pod logs` | Filter by `pod`, `namespace` or `app` instead. The same applies to `stream`, `service`, `cluster` and `trace_id`. |
| `gcp container logs: search message with _icontains or _nicontains` | Use contains or does not contain on the message. |
| `gcp container logs: _icontains on message: a value of just * matches every line in Cloud Logging; remove the filter to see every line` | Remove the filter. Cloud Logging reads a lone `*` as "this field exists". A `*` among other characters is searched as written. |
| `gcp container logs: "loud" is not a Cloud Logging severity; use one of DEFAULT, DEBUG, …` | Use one of the severity values listed above. |
| `gcp container logs: Cloud Logging sorts by time only, not by "pod"` | Sort by time. |
| `gcp container logs: the filter is <n> characters, more than Cloud Logging's 20000; use fewer values` | Use fewer values in your `in` and `not in` filters. |

The read quota and access messages from the Connect table can also appear on a query, prefixed with `gcp container logs:`, and have the same fixes.

A query that runs for more than 30 seconds fails. Narrow the time range or add filters.

### Enabling or deleting a connection fails

Enabling a connection in **Integrations** runs the same checks as **Connect**, so any message from the Connect table can appear. Two more can:

| Message | What to do |
|---|---|
| `this gcp_container_logs connection's cluster now resolves to <cloud>; connect it again from the cluster's Logs tab` | The cluster no longer runs on GKE. Connect its logs again from its Logs tab. |
| `integrations: a cloud logs connection can't be deleted; disable it instead` | Disable the connection in **Integrations**. |

---

## Notes

- No credential is stored for this source. Queries run as the GCP account already connected in NudgeBee.
- Each query is limited to the cluster's own container logs (its project, location and cluster name), so a project shared by several clusters returns only this cluster's logs.
- One connection per cluster. Its name and cluster cannot be changed. You can change whether it is the cluster's default log provider, and disable or enable it, but not delete it.
- Connect records which GKE cluster it connected. If the cluster's agent later reports a different cluster, queries stop until you disable the connection and enable it again.
- A page of results holds at most 1,000 lines, and paging reaches the first 1,000.
- Turning the feature off hides the Connect offer and stops new automatic connections. Clusters already connected keep reading their logs.

---

## Helpful Links

- [About GKE logs (Google Cloud)](https://cloud.google.com/kubernetes-engine/docs/concepts/about-logs)
- [Cloud Logging quotas and limits (Google Cloud)](https://cloud.google.com/logging/quotas)
- [GCP account in NudgeBee](../../features/Cloud/GCP.md)
- [Tenant Settings → Features](../../features/tenant-settings.md#features)
