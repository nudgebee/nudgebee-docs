---
sidebar_position: 9.5
sidebar_label: Custom Roles
---

# Custom Roles <Enterprise/> <Cloud/>

:::info[Enterprise / Cloud feature]
Custom roles are part of the **Enterprise** and **Cloud** editions. The free **Community** edition has the built-in roles only (Tenant Admin, Account Admin and K8s Namespace Admin, each with a read-only form). The **Roles** tab and the custom-role actions are not in Community builds. See [Editions](../editions.md).
:::

**Admin → Access & Users → Roles**

A custom role is a named set of permissions that you choose module by module: what the role may **Read**, **Write** or **Execute**. You give it to people and groups, alongside their built-in roles.

Use one when the built-in roles don't fit. Tenant Admin gives everything, and Account Admin gives everything on its accounts. A custom role gives exactly what a job needs, for example:

- an **auditor** who reads the Audit Log and events, and changes nothing;
- an **on-call engineer** who runs and approves Automations, but can't edit them;
- a **cost analyst** who reads spend and recommendations on the production accounts only.

## How custom roles work

| Rule | What it means |
|---|---|
| **Roles only add** | A person's access is everything their built-in roles give, plus every custom role they hold directly or through a group. A custom role never takes access away. |
| **Grants reach data** | An Account-level grant lets its holder read that module's data on the role's accounts, even with no built-in role on those accounts. Someone who holds only a custom role sees exactly what the role allows. |
| **Scope lives on the role** | Where a role reaches is part of the role: one set of accounts for all of its Account-level permissions, and a list of integrations for each integration type. Whoever gets the role gets all of it, the same way. |
| **Changes apply within seconds** | Creating, editing, assigning or deleting a role reaches people who are already signed in within a few seconds. They don't need to sign out. |
| **Role administration stays with tenant admins** | Only a tenant admin can create, edit, delete or assign roles, and no custom role can grant that right. See [What a custom role can never grant](#what-a-custom-role-can-never-grant). |

### Read, Write and Execute

| Box | Allows | Example |
|---|---|---|
| **Read** | Viewing | List events, view a dashboard, read the Audit Log |
| **Write** | Creating, editing and deleting | Edit an Automation, change a notification rule, dismiss a recommendation |
| **Execute** | Running, applying, syncing, canceling | Run an Automation, apply a recommendation, sync an account |

- Ticking **Write** or **Execute** ticks **Read** too, and unticking **Read** clears both. The one exception is **Kubernetes (K8s): Execute**, which can be held on its own (see [Account-level permissions](#account-level-permissions)).
- **Write** also counts as **Read**. **Write** never counts as **Execute**: a role that edits Automations can't run them unless **Execute** is ticked too.
- A box shows **—** when the module has nothing of that kind.
- Hover any box to list every action it covers.

## Turn on custom roles

Custom roles are off until a tenant admin turns them on: **Admin → Tenant Settings → Features → Access & platform → Custom roles**. See [Tenant Settings → Features](./tenant-settings.md#features).

- **On:** the **Roles** tab appears under **Access & Users**, and roles apply from the next request.
- **Off:** the **Roles** tab disappears and only the built-in roles apply. Anyone relying on a custom role loses the access it gave them, at once. The roles and their assignments are kept, and they apply again when the switch is turned back on.
- Only a tenant admin can change the switch. A custom role can't, even one that may change other tenant settings.
- **Task agents need it.** A task agent acts through a custom role of its own, so installing one is refused while custom roles are off. Turning them off takes away the rights of the task agents that are already installed.
- **Licensed installs:** if your Enterprise license key includes custom roles, the server turns the switch on, unless a tenant admin has already set it. A tenant admin's **Off** wins: the license never turns custom roles back on, not even after the license is renewed. When the license expires, or a new key no longer includes custom roles, the server removes the switch it turned on; a switch a tenant admin turned off stays off.

### Turn custom roles off for a whole self-hosted install

On a self-hosted install, an operator can turn custom roles off for every tenant without touching the database. Set this in your Helm values and upgrade the release:

```yaml
services-server:
  env:
    CUSTOM_ROLES_DISABLED: "true"
```

This overrides every tenant's switch: built-in roles only, no **Roles** tab, and role changes and task agent installs are refused. Roles stay stored. People who are already signed in can keep their old access for up to 30 minutes while their cached sessions expire. Remove the value and upgrade again to restore custom roles; that too can take up to 30 minutes to reach people who are signed in.

## Who can see and change roles

| Who | On the Roles tab |
|---|---|
| **Tenant Admin** | Everything: create, edit, delete, assign, and **Manage access** for built-in roles |
| **Tenant Admin (Read-only)** | Both tables and every role's permissions, read-only |
| A custom role with **Custom Roles: Read** | Both tables and every role's permissions, read-only. This is the only box the Custom Roles module offers. To see who holds each role, the role also needs **Users: Read** and **User Groups: Read**. |
| Anyone else | No **Roles** tab |

## The Roles tab

The tab has two tables.

**Built-in roles** lists **Tenant Admin**, **Tenant Admin (Read-only)**, **Account Admin** and **Account Admin (Read-only)**. They can't be edited or deleted. The K8s Namespace roles are not listed here. They are assigned per account and namespace, from the user's and group's own settings.

| Column | Meaning |
|---|---|
| **Built-in role** | The role |
| **Permissions** | **Permissions · N**: click to see everything the role allows, by scope |
| **Users**, **Groups** | How many hold it. Hover to see who. |
| **Manage access** | Tenant admins only: add or remove holders (see below) |

In **Manage access** for **Tenant Admin** or **Tenant Admin (Read-only)**, everyone you pick holds the role tenant-wide. Someone who already holds a different tenant-level role is moved to this one. For **Account Admin** or **Account Admin (Read-only)**, pick an **Account** first, then the users and groups who hold the role on that account. If you switch accounts with unsaved changes, you are asked whether to discard them.

**Custom roles** lists your own roles:

| Column | Meaning |
|---|---|
| **Name**, **Description** | The role |
| **Permissions** | **Permissions · N**, the number of grants. Click to see them by scope. A **✓** with a **+N** badge is limited to N accounts or integrations; hover it to see which. |
| **Users**, **Groups** | How many hold it directly. Hover to see who. |
| Edit, Delete | Tenant admins only |

Roles that task agents create for themselves are not listed. They change only when the task agent is updated or removed.

## Create a role

1. Open **Admin → Access & Users → Roles** and click **New role**.
2. Enter a **Name** (required, unique in your organization) and a **Description**.
3. Tick permissions on the three tabs: **Tenant-level**, **Account-level** and **Integrations**. Each tab shows how many boxes you've ticked on it, so ticks on a hidden tab aren't lost.
4. On **Account-level**, choose **Common accounts**: all accounts, or specific ones.
5. On **Integrations**, optionally limit each integration type to some of its connected integrations.
6. Under **Assigned to**, pick **Users** and **Groups**.
7. Click **Save**. The role is created, then given to the people and groups you picked.

**Search modules** filters the list by name, for example "Kubernetes" or "k8s". Each tab has a **Select all** row that ticks a whole column of the visible modules, and on **Account-level** each category header has its own **Select all**.

Below the matrix, **Built-in role permissions** shows what each built-in role already allows on the tab you're viewing, as a count per box. Hover a count to list the modules. Use it to see what a person already has before you add to it.

### Tenant-level permissions

Organization-wide settings and identity. These grants are never limited to accounts.

| Module (key) | Read | Write | Execute |
|---|---|---|---|
| **AI Gateway** (`llm`) | Usage, quality, request and session history | — | — |
| **AI Models** (`ai_models`) | Model list, model catalog, pricing and retirements | Change model pricing and retirement overrides | — |
| **Audits** (`audits`) | The Audit Log | — | — |
| **Automation Config** (`config`) | Automation configuration entries | Save and delete them | — |
| **Custom Roles** (`customroles`) | The Roles tab, read-only | — | — |
| **Egress Filter** (`egressfilter`) | The tenant's [Egress Filter](./ai/egress-filter.md) policy | Change the policy, patterns and overrides | — |
| **Environments** (`environments`) | Environments and their members | Create, edit and delete environments, change members | — |
| **Integrations** (`integrations`) | The integrations list, webhook activity, connection checks, and **Read data** through every integration type | Add, edit, enable, disable and delete any integration | Run an MCP server's health check, and **Make changes** through every integration type |
| **Messaging Platforms** (`messagingplatforms`) | Slack, Teams and other platform connections, and channel-to-account mappings | Change them | — |
| **Notifications** (`notifications`) | Channels, rules, paging policies, daily email settings | Change them, and send a test message to a channel | Start or stop watching a channel, send the daily email now |
| **Ownership** (`ownership`) | Owners and ownership rules | Assign owners, edit rules | Clean up ownership |
| **Tenants** (`tenants`) | Tenant settings and the feature list | Rename the tenant, change tenant attributes and feature switches | — |
| **User Groups** (`usergroups`) | Groups and their members | Create and edit groups, change members | — |
| **Users** (`users`) | Users, their history and tenant roles | Add users, edit profiles and status | — |

A few of these don't reach everything their name suggests:

- **Integrations** covers every integration type, with no per-integration limit: **Read** gives **Read data**, **Write** gives **Manage**, and **Execute** gives **Make changes** on every row of the **Integrations** tab. For example, **Integrations: Execute** lets Automations and NuBi running as the role make changes through Jira, GitHub and databases alike.
- **AI Gateway** settings, routing rules, tiers and rate limits stay with tenant admins. Only the usage views are grantable.
- **Tenants: Write** can't change the settings that guard access: the **Custom roles** and **Policies** switches, other admin-only features, the default sign-in role, allowed sign-in domains and AWS onboarding settings still need a tenant admin.
- **Users: Write** can add users and edit them, and create and revoke the holder's own API tokens. It can't give anyone a role, suspend a tenant admin, or remove anyone from the organization.
- **User Groups: Write** can change a group's members only when the holder already has everything the group gives: each built-in account, namespace or environment role the group carries must already be theirs, directly or through another group. Groups that carry a tenant-level built-in role or a custom role, and groups named as approvers in a policy, stay with tenant admins. Through an API key, only groups that carry no role can be changed.

### Account-level permissions

Work on cloud accounts and clusters. Every permission on this tab reaches the role's **Common accounts**:

| Common accounts | Reaches |
|---|---|
| **All accounts (tenant-wide)** (default) | Every account in the organization, including accounts added later |
| **Specific accounts** | Only the accounts you pick. An account added later is **not** included until you edit the role. |

The card's chip shows **All N accounts** or **N of M selected**. Common accounts applies to every Account-level permission in the role, the same way. If one module needs a different set of accounts, put it in a second role and give that role to the same people.

A holder reads a module's data on the role's accounts, plus any accounts their built-in roles give them. With **Specific accounts**, they don't see that module's data on any other account.

The modules are grouped into categories. Expand one to see its modules.

<details>
<summary><strong>Accounts</strong></summary>

| Module (key) | Read | Write | Execute |
|---|---|---|---|
| **Accounts** (`accounts`) | Accounts and clusters, agent health, onboarding details | Add accounts (AWS, AWS Organizations, Azure subscriptions, GCP projects), edit how an account connects | Sync an account, set up its monitoring webhook |
| **Cloud** (`cloud`) | Cloud resources, their metrics, details and spend trend | Edit resource and account attributes, update credentials | Run cloud commands, sync services |
| **Kubernetes (K8s)** (`k8s`) | Pods, workloads, nodes, namespaces, and live reads from the cluster | — | Make changes to Kubernetes resources (restart, rightsize, kubectl) from Automation steps and AI agent runs. Checked when the step runs. Can be held without Read. |

</details>

<details>
<summary><strong>Infrastructure</strong></summary>

| Module (key) | Read | Write | Execute |
|---|---|---|---|
| **Applications** (`applications`) | Application groups and profiles | Create and edit groups | Run and convert profiles |
| **AWS** (`aws`) | CloudFormation onboarding link, AWS Organizations status | Get the EventBridge onboarding link (creates the account's event token) | Refresh the AWS Organizations token |
| **Azure** (`azure`) | Subscriptions | Get the Event Grid onboarding link (creates the account's event token) | — |
| **Clusters** (`clusters`) | Cluster health check | — | — |
| **Database** (`database`) | Database performance insights | — | — |
| **GCP** (`gcp`) | Projects | — | — |
| **Vm** (`vm`) | VM service map | — | — |
| **Workload** (`workload`) | Workload criticality | Set and remove criticality | — |

</details>

<details>
<summary><strong>Cost</strong></summary>

| Module (key) | Read | Write | Execute |
|---|---|---|---|
| **Auto Optimize** (`autooptimize`) | Auto-optimize setups, tasks and approvals | Create, edit, turn on and off | Approve its planned changes |
| **Recommendations** (`recommendations`) | Recommendations, security findings, rightsizing scans, export | Dismiss, create a ticket for one | Apply, retry, run vertical rightsizing |
| **Spend** (`spend`) | Cost and spend data | — | — |
| **Upgrade** (`upgrade`) | Upgrade plans and their history | Create a plan | Run upgrade commands, pre- and post-flight checks |
| **Upgrade Plans** (`upgradeplans`) | — | Edit a plan's tasks | — |

</details>

<details>
<summary><strong>Observability</strong></summary>

| Module (key) | Read | Write | Execute |
|---|---|---|---|
| **Dashboards** (`dashboards`) | Dashboards and their versions | Create, edit and delete | Run panel queries |
| **Insights** (`insights`) | Insights | — | — |
| **Logs** (`logs`) | Logs, labels and saved queries | — | — |
| **Metrics** (`metrics`) | Metrics, labels and saved queries | — | Forecast a metric |
| **Ml** (`ml`) | — | — | Generate node recommendations |
| **Observability** (`observability`) | Connected providers, default provider, label mapping | — | — |
| **Slo** (`slo`) | SLOs and their reports | Create, edit and delete SLOs | — |
| **Traces** (`traces`) | Traces, service map, heatmap | — | — |

</details>

<details>
<summary><strong>Events</strong></summary>

| Module (key) | Read | Write | Execute |
|---|---|---|---|
| **Alert Manager** (`alertmanager`) | Alert actions | Create and edit rules | Disable a rule |
| **Anomalies** (`anomalies`) | Anomalies | Change a spend anomaly's status | Run anomaly detection |
| **Critiques** (`critiques`) | Critiques and their trend | — | — |
| **Eventrules** (`eventrules`) | Alert controls | Mute alerts | Apply a rule change, sync rules from the provider |
| **Events** (`events`) | Events, timelines, triage rules, threshold suggestions, delivery history | Update events, triage rules, classifications and missed issues | Apply or revert threshold and tuning suggestions, resolve by remediation, dry runs, analysis digests |
| **Incidents** (`incidents`) | Incidents | Change status, merge, record verdicts and feedback | — |

</details>

<details>
<summary><strong>AI</strong></summary>

| Module (key) | Read | Write | Execute |
|---|---|---|---|
| **AI Agents** (`ai_agents`) | AI agents and their per-account settings | Create, edit and delete agents | — |
| **AI Budget** (`ai_budget`) | Budgets and their status | Change budgets | — |
| **AI Conversations** (`ai_conversations`) | Conversations, pending chat approvals, feedback | Save and delete conversations, give feedback, answer chat approvals | — |
| **AI Generation** (`ai_generation`) | Root-cause reports, similar incidents | — | Generate dashboards, log and metric queries, Automations |
| **AI Guardrails** (`ai_guardrails`) | Guardrails | Change guardrails | — |
| **AI Knowledge Bases** (`ai_kbs`) | Knowledge bases, documents, SOP reviews | Create and edit knowledge bases and their sources | Sync, generate document plans |
| **AI Memory** (`ai_memory`) | Memory | Change, confirm and delete memory | Run memory maintenance |
| **AI Miscellaneous** (`ai_misc`) | AI usage and cost reports, alert playbooks | Edit alert playbook items, the cost report schedule | Start and cancel investigations, send chat messages, generate and run remediations |
| **AI RCA** (`ai_rca`) | Root-cause analyses and the RCA format | Change the RCA format | — |
| **AI Tools** (`ai_tools`) | AI tools and their usage | Create, edit and delete tools | — |

:::tip
To chat with NuBi, **AI Conversations** isn't enough on its own. The role also needs **AI Miscellaneous: Execute** to send a message, **Accounts: Read** to list accounts to chat about, and **AI Models: Read** (Tenant-level) to load the models. The editor shows this as an ⓘ next to **AI Conversations**.
:::

</details>

<details>
<summary><strong>Automation</strong></summary>

| Module (key) | Read | Write | Execute |
|---|---|---|---|
| **Agents** (`agents`) | Agent playbooks | Create an agent install token | — |
| **Automations** (`workflows`) | Automations, runs, templates, versions, pending approvals, and task agents with their runs and findings | Create, edit and delete Automations and their versions | Run, cancel, pause, resume and replay runs, answer approvals, run a task agent now |
| **Kg** (`kg`) | The Knowledge Graph | Manual nodes and dependencies, saved filters | Resolve and merge manual entries |
| **Knowledge** (`knowledge`) | Knowledge base entries | — | — |
| **Toolapproval** (`toolapproval`) | Tool approval rules | Create, edit and delete them | — |

</details>

<details>
<summary><strong>Others</strong></summary>

| Module (key) | Read | Write | Execute |
|---|---|---|---|
| **Security** (`security`) | Image and VM scan status | Turn VM scanning on or off | Run image and VM scans |
| **Tickets** (`tickets`) | Tickets and their comments | Create tickets, comment, configure ticketing | — |

</details>

Modules come from the product's actions, so a release can add one. The editor is always current: hover a box to see exactly what it allows.

### Integration permissions

What an **Automation** or **NuBi** may do through each type of integration, when it runs as this role. One row per type:

| Column | Allows |
|---|---|
| **Read data** | Read through integrations of this type: run a SELECT, fetch logs or metrics, look up a Jira ticket. Checked when the run uses the integration. |
| **Make changes** | Change things through them: create a Jira ticket, open a GitHub pull request, sync an Argo CD app. Includes **Read data**. |
| **Manage** | Add, edit, enable, disable and delete integrations of this type. **Observability providers only** (Datadog, Prometheus, Loki, New Relic and the rest). Ticks **Read data** too, but does **not** allow **Make changes**. |

Types with **Read data** and **Make changes** only: ArgoCD, ClickHouse, Freshdesk, GitHub, GitLab, Jira, MCP servers (one row for every MCP server), MongoDB, MySQL, Oracle, PagerDuty, PostgreSQL, RabbitMQ, Redis, ServiceNow, SQL Server, SSH and ZenDuty.

With any box ticked on a row, a holder sees that type's integrations in the integrations list. To manage them fully, the Activity Log, diagnose-connection and auto-generated options for the type also need **Integrations: Read** on the Tenant-level tab.

**Limit a type to some of its integrations.** By default a row reaches every connected integration of its type. To narrow it:

1. Click the arrow on the row. Each connected, enabled integration of the type is listed as an **Account**. Here "Account" means a connected integration, such as one Datadog account, not a cloud account.
2. Untick boxes on the integrations that should get less. An integration can match the row or have less, never more. Boxes the row doesn't have are grayed out.
3. Set **Same for new Accounts** on the row:
   - **Ticked** (default): an integration of this type connected later gets the row's permissions.
   - **Unticked**: only the integrations listed get anything. One connected later gets nothing until you edit the role. At least one integration must keep a permission, or the role won't save.

**GitHub repositories.** For GitHub, expand an account to load its repositories. Each repository has its own boxes, and the account has its own **Same for new Repos**. A repository that was saved before but is no longer returned shows **Not found**. Untick it if it's gone, or leave it if it's still valid. A previously saved integration that is deleted or disabled is shown by its ID.

**Auto-select children** (next to **Search modules**) decides what your next tick does:

- **On** (default): ticking a row or an account also ticks everything already listed under it.
- **Off**: ticking affects only that row. The rows under it keep what they had, so you can give a long list of repositories access one by one.

Unticking always applies to everything under the row. The setting isn't saved and resets each time you open the editor.

A row shows **Not connected** when there are no integrations of that type yet.

### Assign the role

Under **Assigned to**, pick **Users** and **Groups**. Each holder gets the whole role: every Tenant-level permission, the Account-level permissions on the Common accounts, and each integration type with its own limit.

- New picks are given the role when you click **Save**.
- On a saved role, removing someone already assigned (click **×**, or untick them in the list) takes effect **at once**, before **Save**.
- Only people and groups in your organization can be picked. A task agent's account can't be given a role: its access changes only through the task agent.
- Members of a group get the group's custom roles for as long as they're members.

You can also assign custom roles from the other side:

- **Users** tab → add or edit a user → **Access** → **Custom Roles**.
- **Groups** tab → edit a group → **Assign Roles** → **Custom Roles**. A new group gets **Assign Roles** once it is saved.

There, a role reaches whatever the role itself is set to. You don't pick accounts. Only tenant admins can change these pickers. Tenant Admin (Read-only) and **Custom Roles: Read** holders see them read-only; others don't see them.

## Edit or delete a role

Click the edit icon on a role's row. **Save** writes your changes. If nothing changed, you see **No changes to save**. A new or changed name must still be unique.

Click the delete icon to remove a role. It is removed from everyone who holds it at once, directly or through a group.

Built-in roles and task agents' roles can't be edited or deleted here.

## What holders see

**Users** and **Groups** tabs:

- **Role** shows the built-in roles, then up to two custom roles and **+N more** for the rest. An account role shows **+N** for its accounts; hover to list them.
- **Permissions** shows **Permissions · N**: everything the user or group can do, from every role they hold, including their groups' roles. Click it for a breakdown: one tab per built-in role, one **Custom Roles** tab that merges every custom role, and the Tenant-level, Account-level and Integrations tabs in each. The column is filled in when custom roles are on and you can read roles. A **✓** with **+N** is limited to N accounts or integrations; hover to see which. A bare **✓** applies everywhere.

**People whose access comes only from custom roles.** Someone with no built-in role sees the product shaped to their roles:

- Menu entries, cluster tabs and quick links for modules they can't use are disabled.
- A page they can't use says, for example, *You need the "workflows:Read" permission. Ask an admin to grant it.* The name is the module key from the tables above followed by the box, so `workflows:Read` is **Automations: Read**.

People who also hold a built-in role see the same screens as before. Their custom roles add to what those screens allow.

## What a custom role can never grant

These stay with tenant admins (some with super admins), whatever a role ticks. The editor doesn't offer them.

- Creating, editing, deleting and assigning custom roles
- Assigning built-in roles, including Environment roles, and removing people from the organization
- Turning **Custom roles**, **Policies** and other admin-only switches on or off
- Policies: viewing, creating, editing and stopping them (read-only tenant admins can view them)
- AI Gateway settings, routing rules, tiers and rate limits
- Listing and revoking every API token in the organization
- Installing, uninstalling, pausing and resuming task agents, and changing their settings, modes and sources
- Branding, billing and the diagnostics bundle
- Syncing webhook subject mappings, and reloading the shared Automation templates

## Policies in a role

When **Policies** is turned on for your organization, the role editor shows two more things:

- **Policies in this role**: pick policies. Whoever holds the role is held by them (**Ask first**, **Limit**, **Block**) for what they, NuBi acting for them, task agents and Automations change. Edit the policies themselves on **Admin → Access & Users → Policies**.
- Under **Assigned to**: **Everyone** (every person and every task agent) and **All task agents** (every task agent, now and later).

A role given to **Everyone** or **All task agents** holds policies only. Its permission boxes are grayed out and cleared when you save, and people's access comes from their own roles. Deleting a role that holds policies stops those policies applying to everyone the role was given to.

Policies never give access. They only hold or stop changes that a role allows.

## Audit Log

Every role change is recorded in the [Audit Log](./user-management.md#audit-log), under the **ROLES** category:

| Event type | When |
|---|---|
| `CUSTOM_ROLE_CREATE` | A role is created. The entry has its permissions, Common accounts, integration limits and policies. |
| `CUSTOM_ROLE_UPDATE` | A role is saved. The entry has the role as saved. |
| `CUSTOM_ROLE_DELETE` | A role is deleted |
| `CUSTOM_ROLE_ASSIGN` | Users or groups are added to or removed from a role |

## Examples

**Auditor:** sees what happened, changes nothing.

- Tenant-level: **Audits: Read**, **Users: Read**, **User Groups: Read**
- Account-level: **Events: Read**, **Automations: Read**; Common accounts **All accounts**

**On-call engineer:** works incidents and runs the fixes the team already approved.

- Account-level: **Events: Read, Write, Execute**, **Incidents: Read, Write**, **Automations: Read, Execute**, **Kubernetes (K8s): Read, Execute**, **Logs: Read**, **Metrics: Read**, **Traces: Read**
- Integrations: **Jira: Make changes**, so runs can open tickets

**Cost analyst (production only):**

- Account-level: **Spend: Read**, **Recommendations: Read**, **Cloud: Read**, **Auto Optimize: Read**
- Common accounts: **Specific accounts**, the production accounts

## Troubleshooting

| Message | What to do |
|---|---|
| *Custom roles are not enabled for this tenant* | Turn on **Custom roles** in Tenant Settings (see [Turn on custom roles](#turn-on-custom-roles)). |
| *A role with this name already exists* | Pick another name. Names are unique within the organization. |
| *Pick at least one account for Common, or switch back to All accounts* | **Specific accounts** is selected with no account picked. |
| *Common accounts includes …, which is no longer in this tenant* | An account in the list was deleted. Remove it and save again. |
| *"…" is scoped to specific integrations, but none are selected* | **Same for new Accounts** is unticked and no integration keeps a permission. Give one a permission, or tick it again. |
| *…'s scope includes integration …, which is no longer in this tenant* | An integration in the list was deleted. Open the type's row, find the integration shown by its ID, give it the same boxes as the row (or none, if **Same for new Accounts** is unticked), and save again. |
| *Only people in this organization can be given a role* | Someone picked isn't in your organization. The same applies to groups. |
| *Changing the members of this group requires a tenant admin: it gives access you don't hold, or approves policy changes* | You have **User Groups: Write**, but the group gives a role you don't already have outside it, carries a tenant-level or custom role, or is named as an approver in a policy. A tenant admin changes its members. Through an API key, only groups that carry no role can be changed. |
| *A task agent's permissions change only by updating the task agent* | A task agent's account was picked. Remove it. |
| *A task agent's role can only be changed by updating or removing the task agent* | The role belongs to a task agent. |
| *Policies are off for this organisation…* | Turn on **Policies**, or remove the role's policies and the **Everyone** / **All task agents** choice. |
| *You need the "module:Class" permission* | Shown to a holder. Tick that box in one of their roles, for example `events:Read` is **Events: Read**. |
| A holder still sees old access | Changes reach signed-in people within seconds. If it persists, check their groups: access from any role they hold through a group still applies. |

## Related

- [Access & Users](./user-management.md): users, groups, built-in roles and the Audit Log
- [Tenant Settings → Features](./tenant-settings.md#features): the **Custom roles** switch
- [Security](./security.md): sign-in and the built-in role model
- [Editions](../editions.md): what each edition includes
