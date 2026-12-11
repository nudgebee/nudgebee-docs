---
sidebar_position: 7
sidebar_label: Cloud CLI Tasks
---

# Cloud CLI Tasks

Run cloud provider CLI commands against your connected accounts.

## `cloud.aws.cli` / `aws.cli`

**Display Name:** AWS CLI

Run AWS CLI commands against your AWS account. The command is executed in a secure, sandboxed environment with credentials from your connected AWS account.

### Parameters

| Name | Type | Required | Description |
|:---|:---|:---|:---|
| `command` | string | Yes | AWS CLI command to execute (e.g., `aws s3 ls`, `aws ec2 describe-instances`). |
| `account_id` | account | No | NudgeBee account ID to use for AWS credentials. |
| `role_arn` | string | No | Run the command under this role in the account instead of the account's own role. See [Narrower Access for a Step](./scoped-credentials.md). |

### Output

| Name | Type | Description |
|:---|:---|:---|
| `data` | string | Command output (stdout). |

---

## `cloud.azure.cli` / `azure.cli`

**Display Name:** Azure CLI

Run Azure CLI commands against your Azure subscription.

### Parameters

| Name | Type | Required | Description |
|:---|:---|:---|:---|
| `command` | string | Yes | Azure CLI command (e.g., `az vm list`). |
| `account_id` | account | No | NudgeBee account ID. |

### Output

| Name | Type | Description |
|:---|:---|:---|
| `data` | string | Command output (stdout). |

---

## `cloud.gcp.cli` / `gcp.cli`

**Display Name:** GCP CLI

Run gcloud commands against your GCP project.

### Parameters

| Name | Type | Required | Description |
|:---|:---|:---|:---|
| `command` | string | Yes | GCP CLI command (e.g., `gcloud compute instances list`). |
| `account_id` | account | No | NudgeBee account ID. |
| `gcp_service_account` | string | No | Run the command as this service account instead of the account's own. See [Narrower Access for a Step](./scoped-credentials.md). |

### Output

| Name | Type | Description |
|:---|:---|:---|
| `data` | string | Command output (stdout). |

---

## `cloud.k8s.cli` / `k8s.cli`

**Display Name:** Kubectl

Run kubectl commands against your Kubernetes cluster.

### Parameters

| Name | Type | Required | Description |
|:---|:---|:---|:---|
| `command` | string | Yes | kubectl command (e.g., `kubectl get pods -n default`). |
| `account_id` | account | No | NudgeBee account ID. |
| `k8s_service_account` | string | No | Run the command as a scoped identity declared on the agent. See [Narrower Access for a Step](./scoped-credentials.md). |

### Output

| Name | Type | Description |
|:---|:---|:---|
| `data` | string | Command output (stdout). |
| `stderr` | string | `k8s.cli` only: warning output (stderr) from a command that succeeded. `cloud.k8s.cli` fails the step on any stderr output instead. |

