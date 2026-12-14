---
sidebar_position: 19
---
# CloudWatch Logs for EKS

If your EKS clusters already send pod logs to CloudWatch Logs through the Amazon CloudWatch Observability add-on (Container Insights), NudgeBee can read them where they are. There is no log integration to fill in and no new credential: NudgeBee uses the AWS account you already connected, and each query reads only that cluster's application log group.

## Prerequisites

- The EKS cluster is connected to NudgeBee through the NudgeBee agent, and the agent is recent enough to report the cluster's service-account token issuer (its OIDC issuer). NudgeBee uses the issuer to find the EKS cluster the agent runs on. If Connect says the agent does not report it, upgrade the agent.
- The AWS account that owns the cluster is connected to NudgeBee, and NudgeBee's inventory has synced the cluster.
- That account's role allows `logs:StartQuery`, `logs:GetQueryResults` and `logs:StopQuery` on the cluster's log group. A role created with the CloudFormation method already allows them; a role created by hand needs them in its policy (see [Least-Privilege IAM Policy](../../features/Cloud/AWS.md#least-privilege-iam-policy-manual-role-creation)).
- The Amazon CloudWatch Observability add-on is installed on the cluster, so pod logs reach the log group `/aws/containerinsights/<cluster name>/application`.
- The **Connect CloudWatch logs for EKS clusters automatically** feature is on in [Tenant Settings → Features](../../features/tenant-settings.md#features).
- You can manage integrations on the cluster and read the AWS account it runs in.

---

## How Clusters Get Connected

With the feature on, NudgeBee checks every 6 hours and connects each EKS cluster that meets the prerequisites, has a connected agent and was added to NudgeBee at least an hour ago. It runs the same checks as **Connect** below, including the Logs Insights test query:

- A cluster that already has a log source keeps it as the default; CloudWatch Logs is added beside it. On a cluster with no other log source, CloudWatch Logs becomes the default. If NudgeBee can't tell the cluster's current log source at that moment, it waits for the next check.
- A cluster whose agent does not report its issuer yet is skipped until the agent is upgraded.
- A connection someone disabled stays disabled.
- When a cluster or its AWS account is removed from NudgeBee, the next check removes the cluster's connection.

Turning the feature off stops new connections. Clusters already connected keep reading their logs.

To connect a cluster right away, use its Logs tab.

## Step 1: Connect from the Logs Tab

1. Open the cluster and go to **Monitoring** > **Query Log**.
2. When the cluster qualifies, a banner says **CloudWatch Logs has this cluster's pod logs** and names the connected AWS account. Click **Connect**.
3. NudgeBee runs one Logs Insights query for a single log entry from the last hour to check that this cluster's pod logs reach CloudWatch, then adds the connection. If the cluster already has a log source, that source stays the default and CloudWatch Logs is added beside it. If it has none, CloudWatch Logs becomes the default.
4. To read the logs, pick **Amazon CloudWatch Logs** in the **Log Provider** menu.

Connections are listed in **Integrations** under **Amazon CloudWatch Logs**, one per cluster. There you can disable or enable a connection and change whether it is the cluster's default log provider. There is no form to add one, and a connection can't be deleted: disable it instead.

---

## What Gets Connected

Logs only. NudgeBee builds the Logs Insights query from your filters, runs it through the AWS account, and shows the query above the results.

| Capability | Supported | Notes |
|---|---|---|
| Builder queries | Yes | The only query mode for this source |
| Filters | Yes | `namespace`, `pod`, `container`, `app` (the workload), `stream` (stdout or stderr) and the log message |
| Operators | Yes | equals, not equals, in and not in. The message takes only contains and does not contain |
| Message search | Case-sensitive | Special characters are matched as written. A case-insensitive search would scan, and be billed for, the whole time range, so it is not offered |
| Filtering by workload (`app`) | Yes, up to 100 pods | The add-on records no pod labels, so NudgeBee finds the workload's pods in its inventory of the cluster and filters on their names |
| Value suggestions | Yes | From the cluster's current pods as NudgeBee knows them (at most 500 values), without a CloudWatch query. A pod that has been replaced is not listed, but you can type its name |
| Sorting | Yes | By time only, newest first by default |
| Auto-refresh | Every minute at most | Live and shorter intervals are not offered, because every refresh is a billed query |
| Code and AI query modes | No | NudgeBee runs only the queries it builds from filters, so a typed query cannot read other log groups |
| Filtering by node, severity, level, service, cluster or trace ID | No | The add-on's pod log records have no such field. The filter is refused with a message rather than dropped, since a dropped filter would return more lines than you asked for |
| Filtering by time in the Builder | No | Set the time with the time range picker |

### Cost and limits

CloudWatch Logs Insights bills the connected AWS account for the data each query scans. Filters by namespace or pod barely reduce that: on a test cluster they still scanned 90–100% of the time range's data. The time range is what sets the cost, so every read is bounded:

- **At most 6 hours** per query. A longer range is refused; narrow it. Log cards on events read the newest 6 hours of the event's time range.
- **At most 1,000 lines** per query, and paging reaches the first 1,000.
- **20 seconds** per query. A query that runs longer is stopped in CloudWatch, so it is not billed further.
- **A few queries at once** per AWS account. A query that cannot start within 2 seconds fails with the busy message below.

Listing fields, suggesting values and previewing the query run no CloudWatch query.

---

## Verify the Connection

1. On the cluster's Logs tab, pick **Amazon CloudWatch Logs** in the **Log Provider** menu.
2. Add a filter such as `namespace = <a namespace on the cluster>`, keep the time range at an hour or less, and click **Run Query**.
3. Confirm the rows come from that namespace and fall inside the time range, and that the query shown above them names the same filter.

---

## Troubleshooting

### The Connect banner does not appear

The banner appears only when every prerequisite above is met. Check them in order: the feature switch, your permissions, whether the cluster is EKS, whether the agent reports the cluster's issuer, whether the AWS account is connected in NudgeBee, and whether the add-on is installed. With the feature on, a cluster that qualifies is usually connected by the next 6-hourly check, so it may already be connected. If the logs were connected before and then disabled, the tab says so instead: *Pod logs from CloudWatch Logs are connected for this cluster but disabled. Someone who manages this cluster's integrations and can read its cloud account can enable them in Integrations.*

### Connect fails

**Could not connect pod logs from CloudWatch Logs** is shown with one of these reasons:

| Message | What to do |
|---|---|
| `CloudWatch has no log group /aws/containerinsights/<cluster>/application in <region>; install the Amazon CloudWatch Observability add-on (Container Insights) on this EKS cluster` | Install the Amazon CloudWatch Observability add-on on the cluster. |
| `CloudWatch has no pod logs from this cluster in the last hour in /aws/containerinsights/<cluster>/application; check that the Amazon CloudWatch Observability add-on is running on it` | Check that the add-on's pods are running, then try again. |
| `CloudWatch Logs Insights did not finish checking the last hour for this cluster's pod logs; try again` | Try again. |
| `CloudWatch Logs Insights is busy for this AWS account (too many queries at once); retry shortly` | Wait a moment and try again. |
| `the connected AWS account cannot read this cluster's logs; allow logs:StartQuery, logs:GetQueryResults and logs:StopQuery on /aws/containerinsights/<cluster>/application in <region>` | Add these actions to the role NudgeBee uses for the AWS account. |
| `you need read access to the cloud account this cluster runs in to connect its logs` | Ask an admin who can read that AWS account to connect, or to give you access. |
| `you need permission to manage integrations on this cluster` | Ask an admin who can manage integrations on the cluster. |
| `cloud logs are available for AKS, GKE and EKS clusters only; this cluster's agent reports none of them` | This source works for EKS clusters only. |
| `this cluster's agent does not report the issuer that links it to its EKS cluster; upgrade the agent` | Upgrade the NudgeBee agent on the cluster. |
| `this cluster's agent reports a service-account issuer that is not an EKS cluster's, so its EKS cluster can't be found` | The cluster does not run on EKS, or uses a custom service-account issuer. This source cannot be used for it. |
| `no EKS cluster in <region> of a connected AWS account has this cluster's issuer; connect the AWS account that owns the cluster or wait for the next inventory sync` | Connect the AWS account that owns the cluster, or wait for the next inventory sync. |
| `<n> EKS clusters in <region> carry this cluster's issuer; the cluster can't be told apart` | Contact NudgeBee support with the cluster name. |
| `CloudWatch Logs container logs are already connected` | The cluster is already connected; pick **Amazon CloudWatch Logs** in the **Log Provider** menu. |

### Queries fail

| Message | What to do |
|---|---|
| `cloud logs are not connected for this cluster; connect them from the cluster's Logs tab` | Connect the cluster (Step 1), or enable its connection in **Integrations**. |
| `this cluster's agent now reports a different cloud cluster than the one that was connected; someone who can manage integrations and read the cloud account must disable the cloud logs connection in Integrations, then enable it again` | The agent now runs on another EKS cluster. Disable the connection in **Integrations**, then enable it: enabling checks the cluster again and records the one the agent runs on now. |
| `this cloud logs connection does not record which cluster it was made for; someone who can manage integrations and read the cloud account must disable it in Integrations, then enable it again` | The connection was made by an earlier version of NudgeBee. Disable it in **Integrations**, then enable it. |
| `aws container logs: CloudWatch pod logs are read at most 6 hours at a time, and every read is billed by the data it scans; narrow the time range` | Pick a time range of 6 hours or less. |
| `aws container logs: CloudWatch Logs Insights did not finish within 20 seconds and the query was stopped; narrow the time range or the filters` | Narrow the time range or add filters. |
| `aws container logs: CloudWatch Logs Insights is busy for this AWS account (too many queries at once); retry shortly` | Wait a moment and run the query again. |
| `aws container logs: paging reaches only the first 1000 lines; page further back by narrowing the time window` | Narrow the time range to reach older lines. |
| `aws container logs: message search in CloudWatch is case-sensitive here (a case-insensitive search scans, and bills, the whole window); use _contains` | Use contains, and type the text with the case it has in the logs. |
| `aws container logs: filtering by "node" is not available for EKS pod logs` | Filter by `pod`, `namespace` or `app` instead. The same applies to `severity`, `level`, `service`, `cluster` and `trace_id`. |
| `aws container logs: namespace takes _eq, _neq, _in or _not_in` | Use equals, not equals, in or not in on this field. Only the message takes contains. |
| `aws container logs: stream is stdout or stderr, not "<value>"` | Use `stdout` or `stderr`. |
| `aws container logs: <app> has <n> pods, more than the 100 a workload filter can name; filter by pod or namespace instead` | Filter by pod or namespace instead. |
| `aws container logs: no pods of <app> are in this cluster's inventory; filter by pod name instead` | Filter by pod name instead. |
| `aws container logs: pod logs sort by time only, not by "pod"` | Sort by time. |
| `aws container logs: the query is <n> characters, more than Logs Insights' 10000; use fewer values` | Use fewer values in your `in` and `not in` filters. |

The access and missing log group messages from the Connect table can also appear on a query, prefixed with `aws container logs:`, and have the same fixes.

### Enabling or deleting a connection fails

Enabling a connection in **Integrations** runs the same checks as **Connect**, so any message from the Connect table can appear. Two more can:

| Message | What to do |
|---|---|
| `this aws_container_logs connection's cluster now resolves to <cloud>; connect it again from the cluster's Logs tab` | The cluster no longer runs on EKS. Connect its logs again from its Logs tab. |
| `integrations: a cloud logs connection can't be deleted; disable it instead` | Disable the connection in **Integrations**. |

---

## Notes

- No credential is stored for this source. Queries run as the AWS account already connected in NudgeBee.
- Each query reads only the cluster's own log group, `/aws/containerinsights/<cluster name>/application`, in the cluster's region.
- One connection per cluster. Its name and cluster cannot be changed. You can change whether it is the cluster's default log provider, and disable or enable it, but not delete it.
- Connect records which EKS cluster it connected. If the cluster's agent later reports a different cluster, queries stop until you disable the connection and enable it again.
- Turning the feature off hides the Connect offer and stops new automatic connections. Clusters already connected keep reading their logs.

---

## Helpful Links

- [Install the Amazon CloudWatch Observability EKS add-on (AWS)](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/install-CloudWatch-Observability-EKS-addon.html)
- [Amazon CloudWatch pricing (AWS)](https://aws.amazon.com/cloudwatch/pricing/)
- [AWS account in NudgeBee](../../features/Cloud/AWS.md)
- [Tenant Settings → Features](../../features/tenant-settings.md#features)
