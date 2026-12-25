---
sidebar_position: 14
sidebar_label: Source Control Tasks
---

# Source Control Tasks

Interact with source control platforms.

## `scm.github.cli`

**Display Name:** GitHub CLI

Run GitHub CLI commands for managing issues, PRs, releases, and more.

### Parameters

| Name | Type | Required | Description |
|:---|:---|:---|:---|
| `integration_id` | integration | Yes | GitHub integration ID. |
| `command` | string | Yes | GitHub CLI command, run as a shell script, so start it with `gh` (e.g., `gh issue create --title "Bug" --body "Details"`). |
| `account_id` | account | No | NudgeBee account ID. |
| `repositories` | array | No | GitHub App integrations: limit the token to these repositories. See [Narrower Access for a Step](./scoped-credentials.md). |
| `permissions` | object | No | GitHub App integrations: limit the token to these permissions, e.g. `{"contents": "read"}`. |

### Output

| Name | Type | Description |
|:---|:---|:---|
| `data` | string | GitHub CLI response. |

## `scm.gitlab.cli`

**Display Name:** GitLab CLI

Run GitLab CLI (`glab`) commands for managing issues, merge requests, pipelines, and more.

### Parameters

| Name | Type | Required | Description |
|:---|:---|:---|:---|
| `integration_id` | integration | Yes | GitLab integration ID. |
| `command` | string | Yes | GitLab CLI command, run as a shell script, so start it with `glab` (e.g., `glab issue create --title "Bug" --description "Details"`). |
| `account_id` | account | No | NudgeBee account ID. |

### Output

| Name | Type | Description |
|:---|:---|:---|
| `data` | string | GitLab CLI response. |

:::note Self-managed GitLab
The task authenticates `glab` with the host from the selected integration, so self-managed instances work without extra configuration.
:::
