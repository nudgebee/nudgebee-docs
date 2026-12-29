---
sidebar_position: 9
sidebar_label: Scripting Tasks
---

# Scripting Tasks

Execute custom scripts in multiple languages across different execution environments.

## `scripting.run_script`

**Display Name:** Run Script

Execute a custom script in Bash, Python, JavaScript, or PowerShell. Scripts can run on Kubernetes, a local agent, or remotely via AWS SSM, Azure Run Command, GCP SSH, or SSH.

![Run Script Task](./img/scripting-run-script.png)

![Run Script Configuration](./img/scripting-run-script-config.png)

### Parameters

| Name | Type | Required | Description |
|:---|:---|:---|:---|
| `script` | string | Yes | The script to execute. |
| `language` | string | No | Script language. Options: `bash`, `python`, `javascript`, `powershell`. Default: `bash`. |
| `args` | array | No | Arguments to pass to the script. |
| `env` | object | No | Environment variables (key-value map). |
| `executor_type` | string | No | Execution environment. Options: `kubernetes`, `agent`, `aws_ssm`, `azure_run_command`, `gcp_compute_ssh`, `ssh`. |
| `os_type` | string | No | Target OS. Options: `linux`, `windows`. Default: `linux`. |
| `target_id` | string | No | VM/Instance ID for remote execution. Required for `aws_ssm`, `azure_run_command`, `gcp_compute_ssh`. |
| `region` | string | No | Cloud region for remote execution. Required for `aws_ssm`, `azure_run_command`, `gcp_compute_ssh`. |
| `integration_id` | integration | No | SSH integration ID. Required for `ssh` executor type. |
| `host` | string | No | Target host (hostname or IPv4) for the `ssh` executor type. Overrides the integration's host; required for agent SSH integrations without a fixed host. |
| `port` | integer | No | Target SSH port for the `ssh` executor type. Defaults to the integration's port. |
| `cwd` | string | No | Working directory for the script. |
| `image` | string | No | Container image override (for `kubernetes` or `agent` executor types). |
| `resources` | object | No | Resource limits for Kubernetes execution: `cpu_request`, `cpu_limit`, `memory_request`, `memory_limit`. |
| `parser_type` | string | No | Output format parser. Set to `json` to parse stdout as JSON. |
| `account_id` | account | No | NudgeBee account ID. |

### Cloud credentials

With `executor_type: kubernetes`, the script runs as the cloud account the step names (`account_id`, else the automation's account). What the script receives depends on how that account is connected:

| Account | What the script gets | Expires |
|:---|:---|:---|
| AWS, connected with an IAM role | Temporary credentials for the account's role (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`). Where the account has a separate change role, a step needs `allow_aws_changes: true` to get it; otherwise it gets the read-only role. | Within 1 hour |
| AWS, connected with an access key | The account's access key itself. | **Never**: the key works until you deactivate it in IAM |
| GCP | An access token for the account's service account (`CLOUDSDK_AUTH_ACCESS_TOKEN`, `GOOGLE_OAUTH_ACCESS_TOKEN`) and the project id. | Within 1 hour |
| Azure | The tenant, client and subscription ids only (`AZURE_*` / `ARM_*`). No credentials: use the `azure.cli` task for Azure commands. | — |

Anything a script prints or sends can be read by whoever sees the output. An access key in particular keeps working after the run ends, so to give scripts only expiring credentials, connect the AWS account with an IAM role (CloudFormation) instead of an access key.

Variables the step sets itself in `env` are kept and are not replaced by the account's.

### Output

| Name | Type | Description |
|:---|:---|:---|
| `data` | any | Script output. If `parser_type` is `json`, this is a parsed object; otherwise, raw string. |

