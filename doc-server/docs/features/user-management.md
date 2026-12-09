---
sidebar_position: 9
sidebar_label: Access & Users
---

# Access & Users

**Admin → Access & Users**

Who can use NudgeBee and what they can do: **Users**, **Groups**, **Roles**, **Ownership** and the **Audit Log**. A tab is greyed out when your role can't read it; tenant admins (including read-only tenant admins) can open them all.

![NudgeBee Admin page, Access & Users → Users tab, listing team members with their status, role, email, group, and last accessed time, alongside the Groups, Roles, Ownership, and Audit Log tabs](./img/admin-users.png)

## Users

| Column | Meaning |
|---|---|
| **Name**, **Email** | The user (sortable) |
| **Status** | Active, Inactive or Suspended |
| **Role** | Built-in and custom roles. A user's effective access can also come from their groups |
| **Permissions** | **Permissions · N**: everything the user can do, from their own roles and their groups' roles. Click for a breakdown. Filled in when [custom roles](./custom-roles.md) are on and you can read roles |
| **Group** | Groups the user belongs to |
| **Last Accessed** | When they last used NudgeBee |

Filter by **Status** (Active by default) or by name. Expand a row to see the user's **Groups** and **Integration profiles**.

**Add New User** (needs permission to manage users) opens *Add User*: **First name**, **Last name**, **Work email**, one or more **Roles**, and **Status**:

| Status | Effect |
|---|---|
| **Active** | Can sign in |
| **Inactive** | Created or invited but hasn't signed in yet; signing in makes the user **Active** |
| **Suspended** | Sign-in blocked and existing sessions revoked immediately |

You can also add the user to groups and integration profiles. Edit a user from their row (you can't edit yourself). **How to add a user** starts a short guided tour. See [Security](./security.md) for sign-in methods.

## Groups

Give the same roles to many people at once.

| Column | Meaning |
|---|---|
| **Group Name**, **Description** | The group |
| **Total Members** | How many users it has |
| **Owner** | Who manages it |
| **Roles** | Roles its members receive |
| **Created At** | When it was created |

*Add Group* has **Group Info** and **Members**; **Assign Roles** appears once the group is saved. Built-in roles are assigned on two tabs: **Tenant** (Tenant Admin or Tenant Admin (Read-only), for the whole tenant) and **Account** (Account Admin or Account Admin (Read-only), for chosen accounts). Custom roles have their own **Custom Roles** section; where each one reaches is set on the role itself.

## Roles

**Built-in roles** (read-only):

| Role | Access |
|---|---|
| **Tenant Admin** | Everything in the tenant |
| **Tenant Admin (Read-only)** | See everything, change nothing |
| **Account Admin** | Manage the accounts it is assigned to |
| **Account Admin (Read-only)** | See the accounts it is assigned to |
| **K8s Namespace Admin** | Manage the Kubernetes namespaces it is assigned to |
| **K8s Namespace Admin (Read-only)** | See the namespaces it is assigned to |

**Custom roles** <Enterprise/> <Cloud/> add permissions on top of a user's built-in roles, module by module, and reach data on the accounts the role names. The **Roles** tab appears when a tenant admin turns on **Custom roles** in [Tenant Settings → Features](./tenant-settings.md#features). See [Custom Roles](./custom-roles.md) for the editor, scopes and every module.

**Policies** <Enterprise/> <Cloud/> make changes that roles allow ask for approval first, stay under a limit, or stop, for people, NuBi, task agents and automations. The **Policies** tab appears when a tenant admin turns on **Policies** in [Tenant Settings → Features](./tenant-settings.md#features). See [Policies](./policies.md).

## Ownership

Rules that assign owners to resources automatically, so alerts and recommendations reach the right team.

| Column | Meaning |
|---|---|
| **Name** | The rule |
| **Match** | Which resources it covers |
| **Account scope** | Accounts it applies to |
| **Owner** | Who owns the matched resources |
| **Enabled** | Switch the rule on or off |

**Add rule** (needs ownership write access): **Name**, **Domain** (**Kubernetes** or **Cloud**), **Match**, **Owner** and **Enabled**, optionally limited to accounts.

| Domain | Match by |
|---|---|
| Kubernetes | Label (`key = value`), Namespace name, Specific workloads |
| Cloud | Tag (`key = value`), Resource type, Region, Specific resources |

## Audit Log

Every change and action in the tenant, by people and by NudgeBee itself.

| Column | Meaning |
|---|---|
| **User** | Who did it (**SYSTEM** for NudgeBee) |
| **Summary** | What happened |
| **Category/Type**, **Action** | The kind of change |
| **Status** | Whether it succeeded |
| **Created At** | When |
| **Target** | What it was done to |

Filter by **Status**, **Category**, **Event Type**, **Action**, **User**, **Cluster**, **Target** and a date range (default: last 24 hours). Expand a row to see the before/after **Diff State** or the **Command** that ran. **Download** exports the filtered list.

### Watch a Walkthrough

<div style={{position: "relative", paddingBottom: "53.125%", height: 0}}><iframe src="https://www.loom.com/embed/fbab917be45249259498023a9bacec9a?sid=02e8947b-ba16-4704-8833-079fe9de8fbc" frameborder="0" webkitallowfullscreen mozallowfullscreen allowfullscreen style={{position: "absolute", top: 0, left: 0, width: "100%", height: "100%"}}></iframe></div>

## Related

- [Admin](./admin.md)
- [Security](./security.md) — authentication and the role model
- [Tenant Settings](./tenant-settings.md)
