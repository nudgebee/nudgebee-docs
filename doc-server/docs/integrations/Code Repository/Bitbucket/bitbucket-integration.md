---
sidebar_position: 3
---

# Bitbucket Integration Guide

## Overview

NudgeBee connects to **Bitbucket Cloud** (bitbucket.org) and to your own **Bitbucket Data Center** server (self-hosted: see [Self-hosted Bitbucket](#self-hosted-bitbucket-data-center)). Once connected, NudgeBee can:

- open pull requests that apply rightsizing recommendations, alert-threshold changes and event fixes;
- follow up on those pull requests: answer reviewers in their threads and push the changes they ask for;
- answer questions about your repositories in Nubi, and comment on, approve, merge or decline a pull request after you approve the action;
- run Bitbucket steps in automations;
- show your Bitbucket workspaces, projects, repositories and people in the Knowledge Graph.

---

## Prerequisites

| | Bitbucket Cloud | Bitbucket Data Center |
|---|---|---|
| **Credential** | An Atlassian **API token with scopes**, plus the email of the Atlassian account it belongs to | An **HTTP access token** |
| **Who creates it** | A member of the workspace. A workspace **owner** if you want webhooks (see [Webhooks](#webhooks)) and the Knowledge Graph's list of who can access each repository | A user with access to the projects NudgeBee should use. A project **admin** if you want webhooks and that access list |
| **Network** | Nothing to open | NudgeBee must reach your server over HTTPS (`http://` is not supported). For webhooks, your server must reach NudgeBee. See [Self-hosted Bitbucket](#self-hosted-bitbucket-data-center) |

Use an account created for NudgeBee (a service account) rather than a person's account, so the connection keeps working when people leave.

---

## Step 1a: Create a Bitbucket Cloud API token

1. Sign in to [id.atlassian.com](https://id.atlassian.com/manage-profile/security/api-tokens) as the account NudgeBee will use, and open **Security → API tokens**.
2. Click **Create API token with scopes**. Atlassian may email you a verification code first.
3. Give the token a name (for example `nudgebee`) and an expiry date. Atlassian allows at most 365 days.

   ![Name API token step in Atlassian](../../../../static/img/integrations/bitbucket-cloud-api-token-name.png)

4. On **Select app**, choose **Bitbucket**.
5. On **Select scopes**, tick the scopes for the features you want:

   | Feature | Scopes |
   |---|---|
   | Connect, and map Bitbucket people to NudgeBee users | `read:user:bitbucket`, `read:workspace:bitbucket` |
   | Repositories, roles and the Knowledge Graph | `read:project:bitbucket`, `read:repository:bitbucket` |
   | Open and update pull requests | `write:repository:bitbucket`, `read:pullrequest:bitbucket`, `write:pullrequest:bitbucket` |
   | Webhooks | `read:webhook:bitbucket`, `write:webhook:bitbucket` |
   | Nubi questions about pipelines | `read:pipeline:bitbucket` |

   NudgeBee needs the first row to connect. Without the others, the matching feature reports a permission error and the rest keep working.

6. Click **Create token** and copy it. Atlassian does not show it again.

:::caution
From 1 March 2027, Atlassian revokes API tokens that have not been used for 90 days. Set a reminder to rotate the token before it expires.
:::

## Step 1b: Create a Bitbucket Data Center HTTP access token

1. In Bitbucket, open your avatar → **Manage account → HTTP access tokens**, and click **Create token**.
2. Name the token (for example `nudgebee`) and set an expiry date.
3. Set the permissions:
   - **Project permissions: Write** to let NudgeBee open, approve and merge pull requests. Choose **Admin** if you also want webhooks and the Knowledge Graph's list of who can access each repository.
   - **Repository permissions: Write**.
4. Click **Create** and copy the token.

You can also use a **project** or **repository** HTTP access token. It can read and open pull requests, but Bitbucket does not let such tokens merge a pull request. Use a personal token if NudgeBee should merge.

---

## Step 2: Add Bitbucket in NudgeBee

1. In NudgeBee, go to **Admin → Integrations → Repos**, and click the **Bitbucket** tile.

   ![Bitbucket tile on the Repos tab](../../../../static/img/integrations/bitbucket-card.png)

2. Click **Add Bitbucket Account**.
3. Choose the **Deployment** and fill in the form.

**Bitbucket Cloud**

![Add Bitbucket Account form for Bitbucket Cloud](../../../../static/img/integrations/bitbucket-cloud-form.png)

| Field | Value |
|---|---|
| **Deployment** | `Cloud` |
| **Workspace** | The workspace ID, as in `bitbucket.org/<workspace>` |
| **Email** | The email of the Atlassian account the token belongs to |
| **Token** | The API token from Step 1a |
| **Name** | A name for this connection, for example the workspace name |
| **Environments** | Optional. Leave empty unless your automations are scoped to environments |

**Bitbucket Data Center**

![Add Bitbucket Account form for Bitbucket Data Center](../../../../static/img/integrations/bitbucket-dc-form.png)

| Field | Value |
|---|---|
| **Deployment** | `Datacenter` |
| **Server URL** | Your server's base URL. It must start with `https://`, for example `https://bitbucket.example.com`. Include the context path if your server has one (`https://example.com/bitbucket`) |
| **Token** | The HTTP access token from Step 1b |
| **Name** | A name for this connection, for example the server name |
| **Environments** | Optional |

4. Click **Test Connection**. NudgeBee signs in to Bitbucket and checks the workspace or server. If it fails, the message names the problem: a wrong email or token, a missing scope, or a server URL that does not answer as Bitbucket.
5. Click **Save**. The connection appears in the list.

   ![Bitbucket connection in the accounts list](../../../../static/img/integrations/bitbucket-accounts-table.png)

---

## Step 3: Point workloads at their repositories

NudgeBee opens a pull request in the repository named on the Kubernetes workload, the same way it does for GitHub and GitLab. Add these annotations to the Deployment, StatefulSet or DaemonSet:

```yaml
metadata:
  annotations:
    # Bitbucket Cloud
    ci.nudgebee.com/git.repo: "https://bitbucket.org/acme/widgets.git"
    # Bitbucket Data Center
    # ci.nudgebee.com/git.repo: "https://bitbucket.example.com/scm/ACME/widgets.git"
    ci.nudgebee.com/helm.values.filePath: "helm/values.yaml"
    ci.nudgebee.com/git.branch: "main"
```

Use the repository's HTTPS clone URL. SSH clone URLs (`git@bitbucket.org:acme/widgets.git`, `ssh://git@bitbucket.example.com:7999/acme/widgets.git`) and Data Center browse URLs (`/projects/ACME/repos/widgets`) also work. Repositories in a Data Center user's personal space (`/scm/~user/...`) are not supported.

:::caution Data Center host name
On Data Center, the host in the annotation must be the same as the host in the connection's **Server URL**, unless it starts with `bitbucket.`. If your server has two names (for example an internal and an external one), use the one you entered as the Server URL, or NudgeBee does not recognise the repository and opens no pull request.
:::

See the [GitHub guide](../GitHub/github-integration.md#annotation-reference) for every annotation, including custom paths for non-standard Helm values files.

---

## Limit which repositories a role can use

A custom role can be narrowed to some repositories of a Bitbucket connection. On the role's **Integrations** tab, expand the Bitbucket connection and select repositories. They are named `workspace/repository` on Cloud and `PROJECT/repository` on Data Center. Nubi, the code agent and automations then refuse repositories outside the selection. See [Custom roles](../../../features/custom-roles.md).

Renaming a repository in Bitbucket removes it from roles that selected it; select it again under its new name.

---

## Map Bitbucket people to NudgeBee users

Identity sync lists the people in the connected workspace or server so they can be mapped to NudgeBee users.

- **Data Center** shares each user's email, so people are mapped automatically.
- **Cloud** does not share members' emails, so map Cloud members by hand, as for GitHub.

---

## Use Bitbucket in automations

Automations have a **Bitbucket API** step. Pick the connection and an **Action**: list open pull requests; read, diff, comment on, approve, merge or decline a pull request; read a file; or read a commit's build status. **Custom API call** sends a REST request you write yourself.

![Bitbucket step in the automation editor, with the Action list open](../../../../static/img/integrations/bitbucket-automation-actions.png)

**Repository** takes `workspace/repo` on Cloud and `PROJECT/repo` on Data Center, as in the repository's URL.

---

## Webhooks

When NudgeBee opens a pull request, it registers a webhook in that Cloud workspace or Data Center project. Comments, merges and declines on NudgeBee's pull requests then reach NudgeBee within seconds. Without the webhook, NudgeBee checks its open pull requests on a schedule, every 6 hours by default.

There is nothing to set up by hand, but registering a webhook needs:

- a **workspace owner** (Cloud) or **project admin** (Data Center) token, with the webhook scopes on Cloud;
- for a self-hosted NudgeBee, an HTTPS address in `BASE_URL` that Bitbucket can reach (not `localhost` or a private IP address).

If the token cannot register the webhook, NudgeBee keeps working on the scheduled check and tries again once a day while it has an open pull request there. After you give the token more access, the webhook can take up to 24 hours to appear.

Deleting the Bitbucket connection in NudgeBee does **not** remove its webhooks from Bitbucket. Remove them in Bitbucket: **Workspace settings → Webhooks** on Cloud, or **Project settings → Webhooks** on Data Center. NudgeBee's webhook is named `Nudgebee pull request follow-up`.

---

## Self-hosted Bitbucket (Data Center)

Bitbucket Data Center is the edition of Bitbucket you run on your own servers. Connect it with **Deployment** set to **Datacenter** in [Step 2](#step-2-add-bitbucket-in-nudgebee). The rest of this page applies to it, with these points to check first.

- **Server URL.** Enter the address you open Bitbucket at in a browser, including any context path, for example `https://git.example.com/bitbucket`. It must start with `https://`.
- **Certificates.** NudgeBee checks the server's TLS certificate, and has no setting to skip that check or to trust your own certificate authority. Use a certificate from a public certificate authority. With a self-signed or internal-CA certificate, **Test Connection** fails with *could not reach … certificate signed by unknown authority*.
- **Network.** NudgeBee connects to your server directly: Bitbucket has no **Proxy Agent** connection mode. NudgeBee must be able to open HTTPS connections to the host and port in the Server URL. It clones repositories over HTTPS with the token, so the SSH port (7999 by default) does not need to be open. If your server is reachable only from inside your network, contact NudgeBee support before you set it up.
- **Webhooks** go the other way: your server must be able to reach NudgeBee. See [Webhooks](#webhooks).
- **Versions.** NudgeBee is tested with Bitbucket Data Center 10.5. Bitbucket Server, the older self-hosted edition that reached end of support in February 2024, has not been tested.

---

## Troubleshooting

| Message | Fix |
|---|---|
| *rejected the email or API token* | The token must belong to the Atlassian account with this email, and must not be expired or revoked. |
| *the API token may not read …; give it the … scope* | Create a new token with the scope named in the message (Step 1a). |
| *is not a member of workspace* | Add the Atlassian account to the workspace, or use a token from a member. |
| *there is no workspace* | Check the workspace ID: it is the part after `bitbucket.org/`, not the workspace's display name. |
| *could not reach* | NudgeBee cannot connect to Bitbucket. For Data Center, check the Server URL and that your firewall lets NudgeBee in. If the message mentions a certificate, see [Certificates](#self-hosted-bitbucket-data-center). |
| *rejected the token* (Data Center) | Use an HTTP access token that has not expired or been revoked. Passwords are not accepted. |
| *is not a Bitbucket server* | Check the Server URL, including the context path. |
| *redirects to …* | Enter the address the server redirects to. |
| Pull request not opened | Check the workload's `ci.nudgebee.com/git.repo` annotation, that its host matches the Server URL (Data Center), and that the token can write to the repository. |

---

## Related documentation

- [GitHub Integration](../GitHub/github-integration.md)
- [GitLab Integration](../GitLab/gitlab-integration.md)
- [Custom roles](../../../features/custom-roles.md)
