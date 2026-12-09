---
sidebar_position: 9.6
sidebar_label: Policies
---

# Policies <Enterprise/> <Cloud/>

:::info[Enterprise / Cloud feature]
Policies are available in the Enterprise and Cloud editions. They are not part of the Community edition. See [Editions](../editions.md).
:::

A **policy** decides what happens to a change *before* it runs: let it run, make it wait for someone to approve it, let it run only while it stays small, or stop it.

Roles decide **what** someone may do. Policies decide **how** and **when** those changes may happen. For example:

- *"NuBi may restart workloads in production, but someone has to approve it first."*
- *"No one deletes anything in production between Friday 18:00 and Monday 06:00."*
- *"Task agents may scale a workload, but if they scale the same deployment more than 3 times in an hour, a person has to approve the next one."*

Policies cover four kinds of change: the ones people make themselves, the ones NuBi makes for a person in a chat, the ones task agents make, and the ones automations make.

## How policies work

A policy does nothing on its own. It works through roles:

1. You create a policy on **Admin → Access & Users → Policies**: what it covers, whose changes it covers, and what happens to them.
2. You put the policy in a [custom role](./custom-roles.md).
3. The role is given to people, groups or task agents, or to **Everyone**. From then on the policy applies to their changes.

When a change is about to run, Nudgebee checks every policy that applies to it, in this order:

| Order | If… | Then… |
|---|---|---|
| 1 | Any policy says **Block** | The change doesn't run. Block always wins. |
| 2 | Any policy says **Ask first**, or the change goes over a **Limit** | The change waits until enough approvers say yes. |
| 3 | The person's roles allow the change | The change runs. |
| 4 | The roles don't allow it | The change is **not allowed**, as it would be without policies. |

**Policies never give access.** Ask first and Limit only hold back changes that a role already allows. If someone's roles don't allow a change, approving it doesn't help: it stays not allowed.

**Reads are never held.** Viewing, listing and reading logs always follow roles alone. To take reading away, change the role.

### A worked example

Your organization has an environment called **Production** with the cluster `prod-eks` in it. You create a policy:

- **Name:** Production changes need approval
- **Resource:** Production
- **Made by:** NuBi, Task agents, Automations
- **Actions:** Kubernetes (K8s): **Change** = Ask first, **One-way** = Block
- **In roles:** a custom role called *Everyone's policies*, given to **Everyone**

What happens next:

- Priya asks NuBi to restart `checkout` on `prod-eks`. A restart is a **Change**, so NuBi doesn't run it. The chat shows *Held by a policy · Asked by a policy* and the policy's name. Raj opens **Agent Studio → Approvals** and approves it. Priya continues from the chat and the restart runs.
- Priya asks NuBi to delete a volume claim on `prod-eks`. A delete is **One-way**, so the policy blocks it. NuBi says it was *Blocked by Production changes need approval*.
- Priya clicks **Restart** on the same workload herself. The policy covers only NuBi, task agents and automations, not *The person themselves*, so her click runs, as it would without the policy.
- NuBi restarts a workload on a cluster that isn't in Production. The policy doesn't cover that cluster, so the restart runs.

## Words on this page

| Word | What it means |
|---|---|
| **Policy** | A named rule: where it applies (**Resource**), whose changes it covers (**Made by**), and what happens to them (**Actions**). |
| **Module** | An area of the product, such as Kubernetes, Cloud, Integrations or Automations. The same modules as in [custom roles](./custom-roles.md). |
| **Risk** | How serious a change is: **Read**, **Change**, **One-way** or **Privileged**. See [Risks](#risks). |
| **Cell** | One module and one risk in the **Actions** grid, set to Not set, Ask first, Limit or Block. |
| **Approver** | A person who can say yes to a held change. |
| **Window** | A weekly time range, such as Friday 18:00 to Monday 06:00, when the policy applies. |
| **Monitor mode** | A trial: for 7 days the policy only records what it would have done, and holds nothing. |
| **Decision** | One check of one change: who made it, what and where it was, and the result. |

## Turn on policies

Policies are off until a tenant admin turns them on: **Admin → Tenant Settings → Features → Access & platform → Policies**. See [Tenant Settings → Features](./tenant-settings.md#features).

When policies are **on**:

- The **Policies** tab appears under **Admin → Access & Users**.
- The custom role editor shows **Policies in this role**, and **Everyone** and **All task agents** under **Assigned to**. See [Policies in a role](./custom-roles.md#policies-in-a-role).
- The two [built-in policies](#built-in-policies) apply to NuBi and task agents straight away, even before you create a policy.
- Automation runs that start from then on are checked step by step. A run that started before policies were turned on finishes without being checked, and so do the runs it starts.

When policies are **off**, nothing is held or blocked by a policy anywhere in the organization, and the **Policies** tab is hidden. Your policies, and the roles that hold them, are kept. They apply again when you turn policies back on.

Only a tenant admin can turn policies on or off. A custom role can't, even one that may change other tenant settings, because otherwise someone a policy blocks could switch it off.

## Who can see and change policies

| Who | What they can do |
|---|---|
| **Tenant Admin** | Everything: create, edit, enforce, stop, start and delete policies, set the time zone for windows, use **Check access** and see decisions. |
| **Tenant Admin (Read-only)** | See the **Policies** tab, open each policy read-only, use **Check access** and see decisions. |
| **Super admins** | A super admin can do what a Tenant Admin can; a read-only super admin, what a Tenant Admin (Read-only) can. |
| Everyone else | Doesn't see the **Policies** tab. A custom role can't give access to policies. |

A tenant admin can always change roles and policies, even while a policy blocks their other changes. So a Block that covers people can never lock every admin out.

## The Policies tab

Go to **Admin → Access & Users → Policies**.

At the top:

| Control | What it does |
|---|---|
| **Time zone for windows** | The time zone every policy's windows are read in. See [Time zone](#time-zone). |
| **Check access** | Shows what one person's changes would come to, module by module. See [Check access](#check-access). |
| Refresh | Reads the list again. |
| **New policy** | Opens the policy editor. Tenant admins only. |

If any policy is in monitor mode, a blue banner names each one, how many days it has run, and what it would have done so far.

### The list

| Column | What it shows |
|---|---|
| **Policy** | The name and description. Click the name to open the policy. |
| **Resource** | Where it applies, for example `Production › prod-eks › payments`. **Whole organisation** when it applies everywhere. |
| **Made by** | Whose changes it covers. **Anyone** when all four are ticked. |
| **What it does** | Its cells in a line, for example `Change Ask first · Kubernetes (K8s) One-way Block`. |
| **When** | **Always**, or its windows, for example `Fri 18:00 – Mon 06:00`. |
| **In roles** | The custom roles that hold it. **Not in a role** means it applies to no one yet. |
| **State** | See the table below. |
| **Last 7 days** | What it did: *blocked 2*, *held 5*, and in monitor mode *would have blocked 1*, *would have held 3*. Click a count to see each decision. **Nothing held or blocked** when there is none. |
| ⋯ | **Edit**, **Enforce now** (only while a version is in monitor mode), **Stop** or **Start**, **Delete**. Tenant admins only. |

| State | Meaning |
|---|---|
| **Monitoring** | A new policy on trial. It holds and blocks nothing; it only records what it would have done. The column shows *day 3 of 7*. |
| **Enforced** | The policy applies. If you saved a new version in monitor mode, the column also shows *version 2 monitored, day 3 of 7* while the old version keeps applying. |
| **Stopped** | The policy does nothing, and records nothing. |
| **Built in** | One of the two [built-in policies](#built-in-policies). Can't be edited, stopped or deleted. |
| **Ready to enforce** (extra label) | A version has been in monitor mode for 7 days. It doesn't enforce itself: it keeps recording until you click **Enforce now**. |

## Create a policy

Click **New policy**. The editor has numbered steps on the left; click a step to jump to it. Each section title has an info icon that explains it, with an example.

### 1. Policy

| Field | What to enter |
|---|---|
| **Name** (required) | Up to 64 characters. People see it when a change is held or blocked, on approval requests and in the decision history, so make it say why: *Production weekend freeze* is better than *Policy 3*. Two policies can't have the same name. |
| **Description** | Up to 500 characters. Shown under the name in the list. |

### 2. Resource

Where the policy applies. A resource covers itself and everything under it.

Each resource row has:

| Field | Choices |
|---|---|
| **Environment** | **Any environment**, or one environment from **Admin → Environments**. |
| **Integration** | **Everything in this environment** (or **Every integration** with no environment), or one account or integration. Clusters and cloud accounts are listed here too. |
| **Namespace** | Only for a Kubernetes cluster. Empty means any namespace. Type the exact name. |
| **Kind** | Only for a Kubernetes cluster: Deployment, StatefulSet, DaemonSet, Pod, Service, ConfigMap, Secret, Job, CronJob, PersistentVolumeClaim, or type another. Empty means any kind. |
| **Name** | Only after a kind. One object's name, or a pattern where `*` stands for any characters, such as `*-api`. Empty means any name. |

Examples:

| You pick | The policy covers |
|---|---|
| Nothing (one empty row) | The **whole organisation**. |
| Environment **Production** | Every account and integration in Production. Adding a cluster to Production later brings it under the policy; taking it out lifts the policy from it. |
| Integration `prod-eks`, any environment | That cluster, whichever environment it's in. |
| `prod-eks` › namespace `payments` | Everything in the `payments` namespace of that cluster. |
| `prod-eks` › `payments` › Deployment `*-api` | Deployments ending in `-api` in `payments`, such as `orders-api`, and the pods they run. |

Click **+ Resource** to add another row, up to 50. A change is covered if it lands in **any** row. Every row needs something picked: an empty row next to others is refused, because it would quietly mean the whole organisation.

**When a change doesn't say enough.** Some changes don't show exactly where they land, for example a command that selects pods by label, or a step that names only an account. If the policy can't tell whether such a change is inside its resource, a Block stops it and Ask first asks, rather than guess. The reason says so: *can't tell whether this touches Deployment \*-api*.

:::caution[A policy limited to a place also reaches changes that don't say where they land]
Many changes don't name an environment, account or namespace. A person editing a dashboard, changing an alert's status or editing an integration is one example. A policy whose resource is an environment, account, namespace or object can't tell whether such a change is inside it, so a Block stops it and Ask first asks, **wherever it really happens**.

This matters most for a Block on **The person themselves**: with **Any module**, it also stops those people's dashboard, alert and integration changes everywhere. Pick only the modules you mean, such as **Kubernetes (K8s)**, and try the policy in [monitor mode](#monitor-mode-and-versions) first to see what it would have blocked.
:::

### 3. Made by

Whose changes the policy covers. Tick one or more:

| Option | Covers |
|---|---|
| **The person themselves** | Their own clicks in the app and their own API calls. |
| **NuBi, for a person** | Changes NuBi makes in a chat for someone. |
| **Task agents** | Changes task agents make. The person who started an agent's run limits it too. |
| **Automations** | Changes automations make. Each automation runs as its owner: the person who last made one of its versions live. |

A new policy starts with NuBi, Task agents and Automations ticked.

**A person's own click can only be blocked.** It can't wait for an approver. So while **The person themselves** is ticked, **Ask first** and **Limit** can't be picked. To hold NuBi's changes for approval and also block people's own clicks, make two policies.

When a Block covers people, the editor warns: *This blocks people's own clicks too, tenant admins' included.* Tenant admins can still edit roles and policies, so they can always lift it.

### 4. Actions

The heart of the policy: a grid with one row per module and one column per risk. Each cell is one of:

| Option | What happens to a covered change |
|---|---|
| **Not set** | Nothing: this policy doesn't affect it. |
| **Ask first** | The change waits until an approver says yes. See [Approvals](#6-approvals). |
| **Limit** | The change runs while it stays within the [limits](#5-limits). Over any limit, it waits for approval. |
| **Block** | The change doesn't run. |

The first row is always **Any module**: a cell there covers every module. Use **+ Add a module** to add rows for single modules. Where a module has its own cell and **Any module** also has one, the stricter of the two wins (Block, then Ask first, then Limit).

You must set at least one cell.

:::tip
**Any module** really means every module, NuBi's own housekeeping included: saving a memory is a Change in **AI Memory**. For an Ask first or Block limited to a place, name the modules you mean, such as Kubernetes (K8s), Cloud and Integrations, unless you want everything held.
:::

#### Risks

Every change has a risk. Reads are never held, so the grid has three columns:

| Risk | Means | Example |
|---|---|---|
| **Change** | Can be undone: restart, scale, edit a setting, create something. | Scaling `checkout` from 3 to 5 replicas; it can be scaled back. |
| **One-way** | Can't be undone: delete, drain. | Deleting a volume claim; the data is gone. |
| **Privileged** | Opens wider access, or runs whatever it's given: a shell in a pod, a tunnel, an API token, a free-form command. | `kubectl exec` into a pod. |

Two things that surprise people:

- **A database statement NuBi runs counts as a Change**, in the **Integrations** module, whatever it does. To hold `DROP TABLE`, set **Change** in Integrations (or Any module) to Ask first or Block.
- **An automation step that runs a command or a script is Privileged**, whatever it runs, even a read. This covers the Kubernetes CLI, cloud CLI, database query, SSH and script steps. To control those steps, set the **Privileged** cell.

#### Which modules you can pick

The **+ Add a module** list offers only modules where some change is checked, and under each name it says for whom: *People · NuBi · Task agents · Automations*. Each module's info icon gives an example for each risk.

Some modules check NuBi's or automations' changes but not people's own clicks. If you add a Block on such a module while **The person themselves** is ticked, the row says *People's changes here aren't checked yet*, and the save is refused. Untick the person, or pick a module where people's changes are checked: the list's caption shows *People* for those.

<details>
<summary>What each module catches, by risk</summary>

| Module | Change | One-way | Privileged |
|---|---|---|---|
| Kubernetes (K8s) | A person clicks Restart or Scale; NuBi runs `kubectl rollout restart` or `kubectl scale`; an automation's Restart workload or rightsize step. | A person deletes a workload or a volume; NuBi runs `kubectl delete`; an automation's Delete pod or Node graceful shutdown step. | A person runs a command in a pod; NuBi runs `kubectl exec`, `port-forward` or `cp`, or any shell command that changes something; any automation Kubernetes CLI step, even `kubectl get`. |
| Cloud | A person syncs a cloud account or edits resource attributes; NuBi or a task agent runs an AWS, GCP or Azure command that creates or changes something. | NuBi or a task agent runs a cloud command that deletes something (`aws ec2 terminate-instances`). | A person runs a cloud command or updates cloud credentials; NuBi runs a command on a VM; any automation step that runs a cloud CLI command or a script in a cloud account. |
| Integrations | A person adds or edits an integration; NuBi or a task agent writes through one (any database statement, `DROP TABLE` included, GitHub, Argo CD, RabbitMQ, an MCP tool); an automation opens a pull request. | A person deletes an integration; NuBi or a task agent deletes through one (an Argo CD app, a GitHub branch). | NuBi runs a command on a server over SSH; any automation step that runs a CLI, SSH, HTTP or MCP call through an integration. |
| Recommendations | A person or NuBi applies or dismisses a recommendation, or opens a ticket for it; an automation's rightsize step opens a pull request for one. | | NuBi runs a recommendation's cloud command. |
| Automations | A person or NuBi creates, edits, publishes, runs or pauses an automation. | A person or NuBi deletes an automation or one of its versions. | An automation's Run script step. |
| Database | | | An automation's (or a task agent run's) Database query or Redis step, whatever query it runs. |
| Vm (VMs and servers) | | | An automation's (or a task agent run's) Run script step on a VM or server (SSH, AWS SSM, Azure Run Command, GCP). |
| AI Gateway | | | An automation's (or a task agent run's) AI step: run NuBi, investigate an alert. |
| Tickets | NuBi creates or updates a ticket; an automation's (or a task agent run's) Update, Transition or Resolve ticket step. | | |
| Notifications | A person edits daily email settings; an automation sends an email or a Slack or Teams message, or creates a channel. | A person deletes a notification rule. | |
| Events | A person changes an alert's status, edits a triage rule or applies a tuning suggestion. | A person deletes a triage rule. | |
| Alert Manager | A person creates, edits or turns off an alert rule. These also count in Kubernetes, Cloud and Integrations, where the rule is written. | | |
| Incidents | A person changes an incident's status, merges incidents, closes one or records a verdict. | A person deletes a verdict. | |
| Environments | A person creates or edits an environment, its members or who may use it. | A person deletes an environment. | |
| Users | A person adds a user or edits a profile or status. | A person removes a user from the organization or an account. | A person creates, edits or deletes an API token. |
| User Groups | A person creates or edits a group or its members. | | |
| Task (task agents) | A person installs, pauses, resumes or changes the settings of a task agent. | A person uninstalls a task agent or removes a source. | |
| Dashboards | A person creates or edits a dashboard. | A person deletes a dashboard. | |
| AI Memory | NuBi saves or changes a memory. | | |
| AI Tools | NuBi sends a chat message, or runs a tool that has no module of its own. | | |

This is a selection, under the names the editor shows. The info icon next to each module in the editor gives its examples for every module it offers.

</details>

Rolling a workload back still runs during a Block. See [Changes that run during a Block](#changes-that-run-during-a-block).

#### When the module or risk can't be told

Some changes don't say which module or risk they are, for example an automation step run on its own, or a command that can't be read. These are decided by the **strictest cell anywhere in the policy**. So a policy with only *Kubernetes · One-way = Block* also blocks a command it can't read, if that command lands inside the policy's resource.

### 5. Limits

This step appears once a cell is set to **Limit**. Limits belong to the whole policy, so every Limit cell shares them. Set at least one.

**Within every limit, the change runs. Over any of them, it waits for approval exactly as asked: nothing is cut down.** If NuBi asks to scale to 10 and the limit allows 6, it waits for approval to scale to 10; it never scales to 6 instead.

Limits apply to NuBi, task agents and automations only, never to a person's own click.

| Limit | What it counts | Example |
|---|---|---|
| **Replicas per change** | At most this many times the replicas running now. Scaling down never counts. It always allows at least one more than now, so a workload at 1 can still go to 2. | At **2×**, NuBi may scale `checkout` from 3 to 6. From 3 to 10 asks first. |
| **Objects per change** | How many objects one change may touch. | At **3**, `kubectl delete pod a b c` runs; four pods ask first. |
| **Changes per hour, per object** | Changes to one object in the last 60 minutes, adding up NuBi, task agents and automations. Counted per object when the change names one, otherwise per account or integration. Reads and people's own clicks don't count. | At **3**, `checkout` can be restarted three times in an hour by any mix of NuBi, task agents and automations; the fourth asks first. |

Things to know:

- **Replicas per change** and **Objects per change** are shown only when Kubernetes or Any module has a Limit cell. They only count NuBi's own Kubernetes commands, so the policy's **Made by** must be **NuBi** alone: untick Task agents and Automations, or use **Changes per hour** instead.
- When the number of replicas running now can't be read, the change asks first.
- With **Objects per change** set, any change under a Limit cell that doesn't name its objects (helm, a label selector, a cloud command) asks first, because it can't be counted.
- Objects per change and changes per hour are whole numbers. Replicas per change is a factor of at least 1, such as 1.5 or 2.

### 6. Approvals

Who can say yes to **Ask first** and to a change over a limit.

| Field | What it does | Default |
|---|---|---|
| **Who can approve** | People or groups. Leave it empty to let **anyone who holds the right** approve: anyone whose own roles allow the change and whom no policy blocks from it. | Anyone who holds the right |
| **Request expires after** | How long a held change waits: 30 minutes, 2 hours, 8 hours or 1 day. | 2 hours |
| **Two approvers for** | Risks whose changes need **two different approvers**: tick Change, One-way and/or Privileged. | One-way and Privileged |

Always true, and can't be turned off:

- **An approver must hold the same right themselves.** Someone whose roles don't allow the change can't approve it, even if the policy names them.
- **Whoever asked, or started the run, can't approve it.** If Priya asks NuBi to restart a workload, someone else must approve it.
- **One "no" ends it.** If any approver rejects, the change doesn't run.
- Each person answers once.

**A held NuBi change that doesn't name an account can't be approved by anyone**, because no one can be shown to hold the right to make it. It waits until it expires.

**When it expires,** the change doesn't run and a late yes is refused. An automation's step fails; NuBi or the task agent says it wasn't approved and can ask again.

**When several policies hold the same change,** the approver must be allowed by every one of them: named in each policy that names approvers. The change needs the highest number of approvers any of them asks for, and expires at the earliest expiry.

### 7. When

| Option | Meaning |
|---|---|
| **Always** | The policy applies at every hour of the week. |
| **Only in weekly windows** | The policy applies only inside the windows you add. Outside every window it does nothing. |

Each window runs from a day and time to a day and time, such as **Fri 18:00 → Mon 06:00**. A window may wrap past Saturday into the next week. Times are `HH:MM`, in the organization's [time zone](#time-zone). A policy can have up to 14 windows, and a window can't start and end at the same time.

Use windows for:

- **A change freeze:** Block changes Fri 18:00 – Mon 06:00.
- **Out-of-hours rules:** Ask first for everything outside working hours, with windows Mon 19:00 – Tue 08:00, Tue 19:00 – Wed 08:00, and so on.

### 8. In roles

Pick the custom roles that hold the policy. **A policy does nothing until a role that holds it is given to someone.** Roles given to everyone show as *Role name · given to everyone*; roles given to every task agent as *Role name · given to all task agents*.

You can also add a policy to a role from the role editor. See [Policies in a role](./custom-roles.md#policies-in-a-role).

Built-in roles such as Tenant Admin never hold a policy. To cover tenant admins too, put the policy in a custom role given to **Everyone**, or to the admins.

### Save

A new policy, or a change to a policy's rules, has two save buttons:

| Button | What happens |
|---|---|
| **Save in monitor mode (7 days)** | The policy only records what it would have held or blocked, for 7 days, and holds nothing. For a policy that is already enforced, the old version keeps applying while the new one is monitored. |
| **Save and enforce** | The policy applies now. |

If you change only the name, description or roles, there is one **Save** button, and nothing about the policy's state changes.

If the editor finds a problem, the step with the problem turns red and its message says how to fix it.

## Monitor mode and versions

Monitor mode lets you try a policy on real traffic before it holds anything.

- For 7 days the policy records each change it **would have blocked** or **would have held**, and lets everything run. The list shows these counts in **Last 7 days**; click one to see the changes.
- On day 7 the policy shows **Ready to enforce**. It doesn't enforce itself: it keeps monitoring until you click **Enforce now**, from the ⋯ menu or at the top of the policy.
- You can enforce at any time before day 7 if the record looks right.

Each time you save new rules, the policy gets a new version. The top of an open policy shows its state, *version 3 enforced · version 4 monitored, day 2 of 7 · last 7 days: held 3*, and a **History** line with each version, when it was saved and by whom.

**Stop** makes the policy do nothing, and record nothing, at once. **Start** turns it back on: an enforced policy applies again, and a version in monitor mode starts its 7 days again.

**Delete** removes the policy. If it's in roles, the dialog names them: the policy is taken out of those roles and stops applying at once.

## Who a policy applies to

A policy applies to whoever holds a custom role that contains it:

- **People** the role is given to, directly or through a [group](./user-management.md#groups).
- **NuBi, for a person:** decided under the policies of the person in the chat.
- **Task agents:** decided under the policies of the agent's own role, and of the person who started the run. The stricter answer wins. A change the person who started the run couldn't make themselves is refused.
- **Automations:** decided under the policies of the automation's owner (the person who last made one of its versions live), and of the person who started the run, if someone else did. The stricter answer wins.
- **Everyone** and **All task agents:** a role given to everyone covers every person and every task agent; a role given to all task agents covers every task agent, now and later.

Then the policy's own **Made by** decides which of their changes it covers. For example, a policy in a role given to Priya, with Made by = NuBi only, holds what NuBi does in Priya's chats but not Priya's own clicks.

**A role given only on some accounts** applies its policies only on those accounts. A change that doesn't say which account it's on is treated as inside.

**Changes with no person behind them** are decided under **every policy any role holds**, so a freeze on Production applies to them, whoever's role holds it. Auto-optimize counts as **Automations**, and a NuBi session started by an alert counts as **NuBi, for a person**.

AI agents in Agent Studio act for the person who asks them, so their changes are decided under that person's policies.

## What happens when a change is held or blocked

| Who made the change | Blocked | Held (Ask first or over a limit) |
|---|---|---|
| **A person** (their own click or API call) | The action fails with a message naming the policy and the role, such as *Blocked by Production freeze (role Platform team)*. | Never held: Ask first and Limit don't apply to a person's own clicks. |
| **NuBi, in a chat** | NuBi doesn't run it and says which policy blocked it. | The chat shows a card, *Held by a policy · Asked by a policy* (or *Over a limit*), with each policy's reason and *Waiting for …*. Approvers answer from **Agent Studio → Approvals**. When it's approved, the person who asked continues from the card, or withdraws it. |
| **NuBi, in an alert's session** | Not run. | The card on the alert's chat takes approvers' answers directly: each approver's yes is a vote. |
| **A task agent** | The change doesn't run; the agent is told which policy blocked it and reports it. | The change isn't run. It's recorded on the agent's run as awaiting approval, with the policy's reason, and approvers answer from **Agent Studio → Approvals**. The run carries on. |
| **An automation** | The step fails with the policy's reason. | That step waits for approval, then runs; the run's other steps go on meanwhile. If the request expires, the step fails. A step run as a hook can't wait, so it doesn't run. |
| **Auto-optimize** | That change is skipped, with the policy's reason; the rest of the plan runs. | The whole plan waits in **Agent Studio → Approvals**, even if auto-optimize is set to need no approval. Each approval counts as a vote on every held change in it. |

### Approving a held change

Held changes appear in **Agent Studio → Approvals**, grouped as **Needs a decision**, **Waiting on others** and **Done today**. Each shows where it came from: NuBi, Task agent, Automation or Auto Optimize.

Open one to see:

- **Why it waits:** *Asked by a policy* or *Over a limit*.
- **Policy:** each policy that holds it, the roles that hold that policy, and why, for example *Over the limit of Scale-up cap: 3 → 10 replicas is over 2× the current count (at most 6)*.
- **Approvals:** how far it has got, for example *1 of 2 approved*. The button says **Approve (2nd of 2)** when a second approver is needed.
- **Approval covers:** *This request only*, when it does.

If you can't answer, the item says why: you asked for it, you started the run, you've already answered, you aren't one of the approvers the policy names, or you can't make this change yourself.

### Changes that run during a Block

A freeze must never trap a runaway change. During a Block:

- **Rollbacks still run:** `kubectl rollout undo`, `helm rollback` and `argocd app rollback`, written as plain commands, and an automation's Rollout undo step.
- **People can still stop things:** cancel a run, pause an automation, pause a task agent, turn auto-optimize off, and reject an approval or a task agent's or auto-optimize's waiting changes.

Approving, resuming and every other change stay blocked.

## Built-in policies

Every organization has two built-in policies, given to everyone. They apply to **NuBi and task agents** only, at all times, as soon as policies are turned on. They can't be edited, stopped or deleted.

| Policy | What it does | Example |
|---|---|---|
| **Unclassified commands** | **Ask first**, with two approvers, for this request only, expiring after 2 hours. Applies when NuBi or a task agent calls a tool with a command that Nudgebee can't match to one action, so it can't tell whether it reads or changes something. | A command the tool's own rules don't recognise. Before policies, such a call ran as a read. |
| **Obfuscated commands** | **Block.** Applies to a command NuBi or a task agent writes that hides what it runs: downloaded or decoded text piped into a shell, `eval`, or a shell run on a variable. | `echo … \| base64 -d \| sh`, `bash <(curl …)`, `sh -c "$CMD"` |

## Check access

**Check access** answers *"what happens if this person, or NuBi or an agent for them, changes something here?"* It's on the Policies tab.

| Field | What to pick |
|---|---|
| **Who** | A person. |
| **Made by** | The person themselves, NuBi for them, a task agent or an automation. |
| **Where** | Anywhere, or an account or integration. For a cluster, also **Namespace**, **Kind** and **Name**. |
| **When** | **Now**, or **At** a day and time, which is read as the next one in the organization's time zone. Use it to check a window. |

Click **Check**. The result is a grid of modules by risk. Each cell shows:

- **Block**, **Ask first** or **Not allowed** when a policy, or the roles, say so, with each policy's reason underneath.
- A grey **Roles allow** chip whenever the person's roles allow it. Shown on its own, it means no policy holds the change.

Checked in this order: Block, then Ask first or over a Limit, then Allow, else not allowed. Check access shows one person's policies. A task agent's run is also checked against the agent's own role, and an automation's against its owner's; that half isn't shown.

## See what a policy did

On the Policies list, click a count in **Last 7 days** (for example *held 5*). A panel lists each decision from the last 7 days, newest first:

| Column | Shows |
|---|---|
| **When** | When it was decided. |
| **Made by** | The person's name (*A person* if it isn't known), *NuBi for Priya*, *Task agent …* or *Automation*. |
| **What** | The module and the action. |
| **Where** | The account, integration or object. |
| **Result** | *Blocked*, *Held for approval*, *Approved*, *Approved, ran*, *Rejected*, *Expired*, *Would have blocked*, *Would have held*, and so on. |

Open a row to see who made the change, what and where it was (with its risk), and why the policy stopped it. A change NuBi or a task agent made also links to its chat (**Open the chat**) or run (**Open the run**). A person's own click has no chat or run behind it.

Decisions are kept for 30 days.

## Policies elsewhere in the app

- **Custom role editor:** **Policies in this role**, and **Everyone** / **All task agents** under **Assigned to**. A role given to Everyone or All task agents holds policies only. See [Policies in a role](./custom-roles.md#policies-in-a-role).
- **Admin → Environments, an environment's details:** a **Policies** section lists the policies that name the environment, with their state. While a policy names an environment:
  - the environment can't be deleted (*N policy(ies) name this environment; a tenant admin must change them first*), even if the policy is stopped;
  - only a tenant admin can take accounts or integrations out of it, if the policy is running, because that would lift the policy from them.
- **A task agent's page:** an **Organisation policies** section lists the Block and Ask first policies that apply to the agent at account level, and its recent decisions.
- **An AI agent's panel in Agent Studio:** *Changes are decided under the policies of the person asking.*

## Time zone

Windows are read in one time zone for the whole organization, **UTC** until a tenant admin picks another in **Time zone for windows** on the Policies tab. Changing it asks first: every policy's windows keep their days and times, so *Fri 18:00* then means 18:00 in the new zone.

## Audit Log

Every change to a policy is in the [Audit Log](./user-management.md#audit-log), under the **ROLES** category:

| Event | When |
|---|---|
| `POLICY_CREATE` | A policy is created. |
| `POLICY_UPDATE` | A policy is edited, enforced, stopped or started, or the time zone for windows is changed. |
| `POLICY_DELETE` | A policy is deleted. |

Each entry records who made the change and what changed.

## Examples

### Weekend change freeze on production

*Nothing changes in Production from Friday evening to Monday morning, whoever makes it.*

- **Resource:** Production
- **Made by:** all four
- **Actions:** Any module: Change, One-way and Privileged = **Block**
- **When:** Only in weekly windows: Fri 18:00 → Mon 06:00
- **In roles:** a role given to **Everyone**

On Saturday, NuBi, task agents, automations and people (tenant admins included) can't change anything in Production. Rollbacks, cancelling runs and pausing automations still work. On Monday at 06:00 everything runs as usual. Tenant admins can still edit the policy to lift it in an emergency.

Because the policy covers people with **Any module**, during the window it also stops changes that don't say where they land, anywhere: editing a dashboard, changing an alert's status, editing an integration. See [the caution under Resource](#2-resource). If that's too much, make two policies: one for NuBi, task agents and automations with Any module, and one for people with only the modules you mean, such as Kubernetes (K8s) and Cloud.

### NuBi asks before it changes production

*NuBi may change things in production, but a second person checks first. Deletes need two.*

- **Resource:** Production
- **Made by:** NuBi, for a person
- **Actions:** Kubernetes (K8s), Cloud and Integrations, each: Change = **Ask first**, One-way = **Ask first**, Privileged = **Block**
- **Approvals:** Who can approve: group *SRE on call*; Two approvers for: One-way
- **In roles:** a role given to **Everyone**

Priya asks NuBi to restart `checkout`: one person from *SRE on call* approves, then Priya continues and it runs. Priya asks NuBi to delete a pod: two different people from the group must approve. NuBi can't open a shell in a production pod at all. Priya's own clicks aren't affected.

### Cap NuBi's scale-ups

*NuBi may scale up to twice the current size on its own; anything bigger needs approval.*

- **Resource:** `prod-eks`
- **Made by:** NuBi, for a person (only)
- **Actions:** Kubernetes: Change = **Limit**
- **Limits:** Replicas per change = **2**

NuBi scales `checkout` from 3 to 6: it runs. From 3 to 10: it waits for approval to go to 10. Scaling down always runs.

### Stop restart loops

*No workload is restarted more than 3 times an hour by agents and automations without a person looking.*

- **Resource:** Production
- **Made by:** NuBi, Task agents, Automations
- **Actions:** Kubernetes: Change = **Limit**
- **Limits:** Changes per hour, per object = **3**
- **Approvals:** Request expires after 30 minutes

A task agent and an automation together restart `orders-api` three times in 40 minutes: all three run. The fourth restart within the hour waits for approval. Restarts of other workloads are counted on their own.

### Keep contractors out of payments

*People in the Contractors group can't change anything in the `payments` namespace themselves.*

- **Resource:** `prod-eks` › namespace `payments`
- **Made by:** The person themselves
- **Actions:** Kubernetes (K8s): Change, One-way and Privileged = **Block**
- **In roles:** a custom role named *Contractors*, given to the **Contractors** group

A contractor clicks **Restart** on a deployment in `payments`: *Blocked by Keep contractors out of payments (role Contractors)*. The message names the role, not the group. The same click in another namespace works, as their roles allow.

Why Kubernetes (K8s) and not Any module: with Any module, the policy would also stop the contractors' changes that don't say where they land, such as editing a dashboard or changing an alert's status, everywhere. See [the caution under Resource](#2-resource).

### Try a policy first

You want an *Ask first* policy for every task agent change in Production, but don't know how often it would fire. Save it with **Save in monitor mode (7 days)**. After a few days, **Last 7 days** shows *would have held 42*. Click it to see which agents and actions those were. If 42 is too many, narrow the resource or the modules, save again in monitor mode, and enforce when the numbers look right.

## Things to know

- **Policies don't give access.** Approving a change someone's roles don't allow doesn't make it run.
- **Reads are never held.**
- **A person's own clicks can only be blocked**, never asked or limited, and only in modules where people's changes are checked.
- **Replicas per change and Objects per change count only NuBi's own Kubernetes commands.**
- **Automation steps that run commands or scripts are Privileged**, whatever they run.
- **NuBi's database statements are a Change in Integrations**, whatever they do.
- **A run already going when policies are turned on** isn't checked, nor are runs it starts later.
- **Decisions are kept for 30 days**; the list counts the last 7.

## Troubleshooting

| You see | Why | What to do |
|---|---|---|
| No **Policies** tab | Policies are off, or you aren't a tenant admin or read-only tenant admin. | A tenant admin turns on **Policies** in [Tenant Settings → Features](./tenant-settings.md#features). |
| *Policies are off for this organisation* | The **Policies** switch is off. | As above. |
| A policy never holds anything | It isn't in a role, the role isn't given to anyone, **Made by** doesn't include who made the change, it's outside the policy's windows, the change is outside its resource, or it's **Monitoring** or **Stopped**. | Check **In roles**, **Made by**, **When** and **State**. Use **Check access** for the person and place. |
| *Blocked by Name (role Role)* | A policy in one of the person's roles blocks the change. | Wait for the window to end, ask a tenant admin, or change the policy. |
| *…can't tell whether this touches …* | The change doesn't show exactly where it lands, so the policy applied anyway. | Make the change name its object (for example the deployment, not a label selector), or narrow the policy's resource. |
| *you asked for this change, so someone else must approve it* | Whoever asked, or started the run, can't approve it. | Another approver answers. |
| *you can't make this change yourself, so you can't approve it* | An approver must hold the same right. | Someone whose roles allow the change answers. |
| *you aren't one of the approvers this policy names* | The policy names approvers and you aren't one of them. | One of the named people or groups answers. |
| *this request has expired* | Nobody approved it in time. | Ask again. An automation's step has failed; run it again. |
| *this automation has no owner, so its changes can't be decided* | The automation has no one to run as: it was saved before owners existed, or its owner was removed. | Make one of its versions live (or publish a change and make it live), so it runs as you. |
| *policies could not be checked; try again* | The policies couldn't be read just then. The change was refused to be safe. | Try again. |
| *a policy holds this environment, so only a tenant admin can take members out of it* | A running policy names the environment. | A tenant admin makes the change. |
| *N policy(ies) name this environment; a tenant admin must change them first* | You're deleting an environment a policy names. | Take the environment out of those policies, or delete them, then delete the environment. |

## Related

- [Custom Roles](./custom-roles.md): the roles that hold policies.
- [User Management](./user-management.md): people, groups and built-in roles.
- [Tenant Settings → Features](./tenant-settings.md#features): the **Policies** switch.
- [Editions](../editions.md): what each edition includes.
- [Audit Log](./user-management.md#audit-log): who changed which policy.
