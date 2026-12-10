---
sidebar_position: 7.7
sidebar_label: Access Modes & Real-Time Events
keywords: [allow changes, change role, read-only role, read-only mode, standard mode, aws access mode, connect eventbridge, eventbridge not receiving events, real-time events, connect event grid, gcp real-time alerts, update permissions]
---

# Access Modes & Real-Time Events

## AWS access

How NudgeBee may change an AWS account depends on how the account is connected.

### Accounts connected with CloudFormation

The CloudFormation template always creates a **read-only role**. It creates a second **change role** only when you turn on **Allow changes**.

| Role | Created | What NudgeBee does with it |
|---|---|---|
| Read-only role | Always | Discovery, metrics, alarms, logs, cost data, investigations. It cannot change anything in the account, apart from the optional ECS alarms below. |
| Change role | Only with **Allow changes** on | Changes a person asks for or approves: run commands on instances through SSM, start, stop or reboot instances and databases, resize volumes, change database settings, scale ECS services, Auto Scaling groups and EKS node groups, set Lambda concurrency, and create CloudWatch alarms. |

NudgeBee uses the change role only for a change: an action you run from the UI, a fix you approve, or an automation step set to make changes. Everything else, including AI investigations, runs on the read-only role. A command that changes something fails on the read-only role, because AWS refuses it.

Each change opens its own short session on the change role, so it is easy to find in CloudTrail:

- The session name is `nb-<agent>-<run>`, naming what made the change.
- The session carries the tags `nb_run`, `nb_agent` and `nb_approver_unverified`. The last one is the approver as NudgeBee recorded it.

#### Options when you connect

On the **CloudFormation** tab of **Add AWS Account**:

| Option | Default | What it does |
|---|---|---|
| **Allow changes** | Off | Creates the change role. Off connects the account read-only; you can turn it on later. |
| **Automatic ECS alarms** | Follows **Allow changes** | Lets the read-only role create CloudWatch alarms and log metric filters, named `*-Auto`, for each new ECS service. This is the read-only role's only write access; turn it off to keep that role fully read-only. |
| **Real-time events** | Follows **Allow changes** | Sends AWS events to NudgeBee as they happen, through EventBridge rules in every region. It creates a Lambda function, so it starts off for a read-only connection, and you should leave it off if your organization does not allow Lambda functions. NudgeBee still reads CloudTrail changes and CloudWatch alarm states on a schedule, but does not receive AWS Health events. |
| **SSM Parameter Store access** | Off | Lets NudgeBee read parameter values. Only turn it on if your parameters do not contain secrets. |

#### Turning changes on or off later

1. Open **Admin → Integrations → Kubernetes & Cloud → AWS**.
2. In the account's row menu, choose **Update Permissions**.
3. Set **Allow changes** and the other options, then click **Open AWS Console**. The CloudFormation stack update opens with the new template selected.
4. In **Step 2 (Parameters)**, set the values the dialog lists. Then click **Next** through the remaining steps and **Submit**.

NudgeBee reads the stack again when the update completes. To read it immediately, use **Re-check**.

While changes are off, the account shows *Changes are off for this AWS account*. Actions that change something stay disabled and say why. This covers resource actions, applying fixes, and creating alarms. An admin of the account can open **Update Permissions** straight from that notice.

#### Stacks created from an older template

If the **CloudFormation** tab shows **Access Mode** instead of **Allow changes**, your NudgeBee server still offers the older template. Choose **Standard** or **Read-Only** there; they work as described for [IAM role ARN and access key accounts](#accounts-connected-with-an-iam-role-arn-or-access-keys).

A stack created before the change role existed keeps working as it was connected: **Standard** (read and write) or **Read-Only**. **Update Permissions** shows that the stack is on an older version and moves it to the latest template. In the same update you choose **Allow changes**.

### Accounts connected with an IAM role ARN or access keys

These accounts use the role or key you created, so NudgeBee has no separate change role. Choose the **Access Mode** when you connect:

| Mode | What NudgeBee can do |
|---|---|
| **Standard** | Read everything, plus create CloudWatch alarms, run resource actions and apply recommendation fixes, as far as the role's permissions allow. |
| **Read-Only** | Read only. NudgeBee does not attempt changes, alarm creation or automated recommendation actions. |

A Read-Only account shows this banner on its pages: *This account is connected in read-only mode. CloudWatch alarm creation, EventBridge event tracking, and automated recommendation actions are unavailable.*

The permissions each mode needs are listed in [AWS](./AWS.md).

### Accounts in an AWS Organization

Member accounts connected through the organization StackSet use the **Access Mode** set on the StackSet. To change it, update the StackSet in your management account. **Update Permissions** is not offered for member accounts.

## Real-time events

Without real-time events, NudgeBee learns about changes on its regular sync. Connect them to get events within minutes.

### AWS — Connect EventBridge

An AWS account connected with the CloudFormation template already has the EventBridge rules when **Real-time events** is on, or, on an older template, when it was connected in **Standard** mode. Use **Connect EventBridge** for accounts that don't. That includes accounts with **Real-time events** off, Read-Only accounts on an older template, and accounts connected with a manually created role.

1. Open **Admin → Integrations → Kubernetes & Cloud → AWS**.
2. In the account's row menu, choose **Connect EventBridge** (**Manage EventBridge** once connected).
3. Follow the steps to deploy the EventBridge stack in your AWS account. It creates only the EventBridge resources NudgeBee needs.

The events forwarded are EC2 instance state changes, RDS instance events, ECS service actions and task state changes, CloudWatch alarm state changes, and API calls (through CloudTrail) for EC2, RDS, ECS, Lambda, load balancers, SQS and SNS.

The **Real-Time Events** column shows the status:

| Status | Meaning |
|---|---|
| **waiting for events** | Recently connected; the first event appears once the stack is created in AWS |
| **active** | An event arrived in the last 7 days |
| **no recent events** | No event for more than 7 days — check that the EventBridge stack still exists in the AWS account |
| **no events received** | Connected a while ago but nothing has arrived — the stack may not have been created, or it isn't delivering |

### Azure — Connect Event Grid

In **Admin → Integrations → Kubernetes & Cloud → Azure**, choose **Connect Event Grid** in the subscription's row menu (**Manage Event Grid** once connected) to receive Azure resource-change events in real time — resource writes, deletes and actions such as VM start/stop and SQL operations.

### GCP — Enable Real-Time Alerts

In **Admin → Integrations → Kubernetes & Cloud → GCP**, choose **Enable Real-Time Alerts** in the project's row menu (**Manage Real-Time Alerts** once enabled). See [GCP](./GCP.md).

## Related

- [AWS](./AWS.md)
- [Cloud Synchronization & Missing Data Troubleshooting](./troubleshooting.md)
- [Troubleshoot](./troubleshoot-tab.md)
