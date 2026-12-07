---
sidebar_position: 19
sidebar_label: Narrower Access for a Step
keywords: [role_arn, scoped role, least privilege, aws role per step, github app token repositories, github token permissions, automation credentials]
---

# Narrower Access for a Step

By default, an AWS step runs with your connected account's role, and a GitHub step runs with
everything its GitHub integration can reach. When a step only needs part of that, give it
narrower access:

- **AWS** — name a role you created in `role_arn`. The step runs with only that role's permissions.
- **GitHub** — list `repositories` and `permissions`. The step's GitHub App token covers only those.

If the narrower access can't be used, the step **fails**. It never falls back to the account's
role or the integration's full access.

## AWS: run a step under your own role

### 1. Create the role

Use the **Nudgebee scoped role** CloudFormation template:

[Launch the template](https://console.aws.amazon.com/cloudformation/home#/stacks/quickcreate?templateURL=https%3A%2F%2Fnudgebee-prod-documents.s3.amazonaws.com%2Fnudgebee-aws-scoped-role-v1.json&stackName=nudgebee-scoped-role)
in the AWS account the step works in. Fill in:

| Parameter | What to enter |
|:---|:---|
| **Role name** | A name for the role, e.g. `nudgebee-orders-db`. |
| **Allowed actions** | IAM actions the role may perform, comma-separated, e.g. `rds:DescribeDBInstances,rds:RebootDBInstance`. |
| **On these resources** | The resource ARNs those actions apply to, e.g. `arn:aws:rds:us-east-1:123456789012:db:orders`. Use `*` only for actions that do not support resource-level permissions. |
| **Managed policies** | Optional. Comma-separated managed policy ARNs, e.g. `arn:aws:iam::aws:policy/AmazonRDSReadOnlyAccess` or a policy you created. Use this for anything a single list of actions can't express. |
| **Nudgebee principal** | The `NudgebeeIamRole` parameter of your NudgeBee account stack (CloudFormation → your NudgeBee stack → **Parameters**). |
| **Nudgebee organisation ID** | The `NudgebeeID` parameter of the same stack. It is the role's External ID. |

Give the role at least allowed actions or one managed policy; the stack refuses to create a role
with neither. Copy the stack's **RoleArn** output.

:::note
NudgeBee uses the role only when your organisation ID is its External ID. A role that can be
assumed without it, or with a different one, is refused.
:::

#### Creating the role yourself

Without the template, give the role this trust policy and your own permissions policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "AWS": "<NUDGEBEE_PRINCIPAL_ARN>" },
      "Action": "sts:AssumeRole",
      "Condition": { "StringEquals": { "sts:ExternalId": "<YOUR_NUDGEBEE_ORGANISATION_ID>" } }
    },
    {
      "Effect": "Allow",
      "Principal": { "AWS": "<NUDGEBEE_PRINCIPAL_ARN>" },
      "Action": "sts:TagSession",
      "Condition": { "ForAllValues:StringLike": { "aws:TagKeys": "nb_*" } }
    }
  ]
}
```

The second statement lets NudgeBee tag each session with the automation run it belongs to, so
CloudTrail shows which run made each call.

### 2. Name the role on the step

Set `role_arn` to the role's ARN on one of these steps:

| Step | Notes |
|:---|:---|
| `aws.cli` / `cloud.aws.cli` | The command runs with only the role's permissions. |
| `scripting.run_script` | Needs `executor_type` `kubernetes` and an AWS account. The step's `env` must not set `AWS_*` variables other than `AWS_REGION` / `AWS_DEFAULT_REGION`. The script gets the role's temporary credentials; do not assume roles inside the script. |

The role must be in the step's AWS account, and it can't be one of the roles the account itself is
connected with. Account changes being turned off does not stop a step with `role_arn`: your role
decides what it may do.

### When the step fails

| Message mentions | What to do |
|:---|:---|
| can be used without your External ID | Add the `sts:ExternalId` condition with your organisation ID to the role's trust policy. |
| accepts External IDs other than yours | The trust policy must require exactly your organisation ID. |
| cannot be assumed with your External ID | The trust policy must trust the NudgeBee principal and require your organisation ID. |
| is in AWS account … | Use a role in the step's own AWS account. |
| is the role a connected account uses | Create a separate role for the step. |
| AccessDenied from AWS | The role does not allow that action on that resource. |
| route missing | Your NudgeBee server is older than this feature; update it. |
| rendered to an empty value | `role_arn` comes from an input or template that produced nothing for this run. |

## GitHub: limit a step's token

On a GitHub integration that signs in as a **GitHub App**, these steps accept `repositories` and
`permissions`:

`scm.github.cli`, `scm.github.pr_get`, `scm.github.react`, `scm.github.pr_review`

| Parameter | Example | Meaning |
|:---|:---|:---|
| `repositories` | `["api", "my-org/web"]` | The token covers only these repositories. Names or `owner/name`; all from the installation's owner. |
| `permissions` | `{"contents": "read", "pull_requests": "write"}` | The token has only these [GitHub App permissions](https://docs.github.com/en/rest/apps/apps#create-an-installation-access-token-for-an-app), each `read`, `write` or `admin`. |

The installation's own access is the ceiling: asking for a repository or permission it doesn't
have fails the step. If GitHub returns a token wider than asked, the step fails rather than use it.

- **Public repositories** stay readable with any GitHub token; the limit applies to private
  repositories and to every write.
- **Token integrations** (personal access tokens) can't be limited per step. Create a fine-grained
  personal access token for only what the step needs and use it as a separate integration.
- **Other steps** that use a GitHub integration (for example opening a pull request or a code
  review) fail if given `repositories` or `permissions`, instead of running with full access.

## Values that come from inputs

`role_arn`, `repositories` and `permissions` can come from an input or template. If such a value is
empty for a run, the step fails rather than run with full access. A field you leave blank in the
editor means no narrowing.
