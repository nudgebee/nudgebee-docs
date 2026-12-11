---
sidebar_position: 19
sidebar_label: Narrower Access for a Step
keywords: [role_arn, scoped role, least privilege, aws role per step, gcp_service_account, gcp service account impersonation, k8s_service_account, scopedIdentities, kubernetes service account per step, github app token repositories, github token permissions, automation credentials]
---

# Narrower Access for a Step

By default, a step runs with the identity your account or integration is connected with: the
AWS account's role, the GCP account's service account, the cluster agent's own service account,
or everything a GitHub integration can reach. When a step only needs part of that, give it
narrower access:

- **AWS** — name a role you created in `role_arn`. The step runs with only that role's permissions.
- **GCP** — name a service account in `gcp_service_account`. The step runs as that service account.
- **Kubernetes** — name a scoped identity declared on the agent in `k8s_service_account`. The
  step's kubectl calls run as that identity's service account.
- **GitHub** — list `repositories` and `permissions`. The step's GitHub App token covers only those.

If the narrower access can't be used, the step **fails**. It never falls back to the account's
identity or the integration's full access.

## AWS: run a step under your own role

### 1. Create the role

Use the **NudgeBee scoped role** CloudFormation template:

[Launch the template](https://console.aws.amazon.com/cloudformation/home#/stacks/quickcreate?templateURL=https%3A%2F%2Fnudgebee-prod-documents.s3.amazonaws.com%2Fnudgebee-aws-scoped-role-v1.json&stackName=nudgebee-scoped-role)
in the AWS account the step works in. Fill in:

| Parameter | What to enter |
|:---|:---|
| **Role name** | A name for the role, e.g. `nudgebee-orders-db`. |
| **Allowed actions** | IAM actions the role may perform, comma-separated, e.g. `rds:DescribeDBInstances,rds:RebootDBInstance`. |
| **On these resources** | The resource ARNs those actions apply to, e.g. `arn:aws:rds:us-east-1:123456789012:db:orders`. Use `*` only for actions that do not support resource-level permissions. |
| **Managed policies** | Optional. Comma-separated managed policy ARNs, e.g. `arn:aws:iam::aws:policy/AmazonRDSReadOnlyAccess` or a policy you created. Use this for anything a single list of actions can't express. |
| **NudgeBee principal** | The `NudgebeeIamRole` parameter of your NudgeBee account stack (CloudFormation → your NudgeBee stack → **Parameters**). |
| **NudgeBee organization ID** | The `NudgebeeID` parameter of the same stack. It is the role's External ID. |

Give the role at least allowed actions or one managed policy; the stack refuses to create a role
with neither. Copy the stack's **RoleArn** output.

:::note
NudgeBee uses the role only when your organization ID is its External ID. A role that can be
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
      "Condition": { "StringEquals": { "sts:ExternalId": "<YOUR_NUDGEBEE_ORGANIZATION_ID>" } }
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
| can be used without your External ID | Add the `sts:ExternalId` condition with your organization ID to the role's trust policy. |
| accepts External IDs other than yours | The trust policy must require exactly your organization ID. |
| cannot be assumed with your External ID | The trust policy must trust the NudgeBee principal and require your organization ID. |
| is in AWS account … | Use a role in the step's own AWS account. |
| is the role a connected account uses | Create a separate role for the step. |
| AccessDenied from AWS | The role does not allow that action on that resource. |
| route missing | Your NudgeBee server is older than this feature; update it. |
| rendered to an empty value | `role_arn` comes from an input or template that produced nothing for this run. |

## GCP: run a step as your own service account

### 1. Create the service account and let NudgeBee use it

1. Create a service account and grant it only the roles the step needs, for example
   `roles/compute.viewer` on one project.
2. Grant the service account your GCP account is connected with the
   **Service Account Token Creator** role (`roles/iam.serviceAccountTokenCreator`) on the new
   service account — on that service account only, not on the project:

   ```bash
   gcloud iam service-accounts add-iam-policy-binding <SCOPED_SA_EMAIL> \
     --member="serviceAccount:<CONNECTED_SA_EMAIL>" \
     --role="roles/iam.serviceAccountTokenCreator"
   ```

3. Make sure the **IAM Service Account Credentials API** is enabled.

NudgeBee gets a short-lived token for the scoped service account through the connected one, and
stores no key for it. Only a service account you granted Token Creator can get that token, so
another organization's connection is refused by Google.

:::note
Anything that can act as the connected service account can also get a token for the scoped
one. Grant the scoped service account only what steps should be allowed to do.
:::

### 2. Name the service account on the step

Set `gcp_service_account` to the service account's email
(`name@project.iam.gserviceaccount.com`) on one of these steps:

| Step | Notes |
|:---|:---|
| `gcp.cli` / `cloud.gcp.cli` | The command runs as the service account. `gcloud auth` commands, and flags that switch credentials (`--impersonate-service-account`, `--access-token-file`, `--credential-file-override`), are refused. |
| `scripting.run_script` | Needs `executor_type` `kubernetes` and a GCP account. The script gets a short-lived access token for the service account in `CLOUDSDK_AUTH_ACCESS_TOKEN`. The step's `env` may set only project, region and zone variables (`CLOUDSDK_CORE_PROJECT`, `GOOGLE_CLOUD_PROJECT`, `CLOUDSDK_COMPUTE_REGION`, …); other `GOOGLE_*` / `CLOUDSDK_*` variables are refused. Do not impersonate inside the script. A step can't set both `role_arn` and `gcp_service_account`. |

The service account can't be the one the GCP account is connected with.

### When the step fails

| Message mentions | What to do |
|:---|:---|
| could not get a token for … Grant it roles/iam.serviceAccountTokenCreator | Grant the connected service account the Token Creator role on the scoped service account, and check the IAM Service Account Credentials API is enabled. |
| is the service account this GCP account is connected with | Create a separate service account for the step. |
| is not a GCP service account email | Use the full email, `name@project.iam.gserviceaccount.com`. |
| can only be used on a GCP account | The step's account is not a GCP account. |
| PERMISSION_DENIED from Google | The service account does not have that permission on that resource. |
| the step's env sets … | Remove that variable from the step's `env`. |

After you remove the Token Creator grant, CLI steps can keep using an already-issued token for up
to 15 minutes. A token already handed to a script stays valid until it expires (at most an hour).

## Kubernetes: run a step as a scoped identity

A scoped identity is a service account the cluster agent can act as for one step. You declare it
in the agent's Helm values; the agent never creates RBAC on its own.

### 1. Declare the identity on the agent

Needs agent chart **0.1.33** or later with `runner.splitIdentities` on (the default). Add the
identity under `runner.scopedIdentities` and upgrade the agent:

```yaml
runner:
  scopedIdentities:
    # The chart creates the service account <release>-scoped-shop-restarter
    # with only these rules.
    - name: shop-restarter
      namespaceRules:
        shop:
          - apiGroups: ["apps"]
            resources: ["deployments"]
            verbs: ["get", "list", "patch"]
    - name: node-reader
      clusterRules:
        - apiGroups: [""]
          resources: ["nodes"]
          verbs: ["get", "list"]
    # A service account you manage yourself, in the agent's namespace.
    - name: platform-ops
      existingServiceAccount: platform-ops
      allowScripts: true
```

| Field | Meaning |
|:---|:---|
| `name` | The name steps use. A lowercase DNS label of at most 40 characters. `reader`, `writer` and `exec` are reserved. |
| `namespaceRules` | RBAC rules per namespace. Every namespace listed must exist. |
| `clusterRules` | Cluster-wide RBAC rules. |
| `existingServiceAccount` | Use a service account you already manage in the agent's namespace (your own RBAC, GitOps or policy engine) instead. The chart creates no account or RBAC for it, and takes no rules with it. It can't be one of the agent's own service accounts. |
| `allowScripts` | Default `false`. Lets `scripting.run_script` run its pod as this identity. See below. |

The identity works whether or not the agent allows changes. With `runner.readOnly`, only `get`,
`list` and `watch` rules are accepted, and an identity with `existingServiceAccount` also needs
`acknowledgeExternalRbac: true` on that identity, because the chart can't see that service account's RBAC.

### 2. Name the identity on the step

Set `k8s_service_account` to the identity's `name` on one of these steps:

| Step | Notes |
|:---|:---|
| `k8s.cli` / `cloud.k8s.cli` | The command runs as the identity's service account. Allowed: read commands, plus `scale`, `rollout`, `annotate`, `label`, `delete`, `cordon`, `uncordon`, `drain`, `patch` and `set image` / `set resources` / `set env`. `exec`, pipes, redirects and flags that read local files are refused; give values inline. |
| `k8s.workload_restart`, `k8s.pod_delete`, `k8s.rollout_undo`, `k8s.vertical_rightsize`, `k8s.horizontal_rightsize`, `k8s.pv_rightsize`, `k8s.node_graceful_shutdown` | Every kubectl call the step makes runs as the identity. If the identity is forbidden from a call — including the step's safety checks, such as reading a workload's HPA — the step fails instead of skipping the check. |
| `scripting.run_script` | Needs an identity with `allowScripts: true` and `executor_type` `agent` (the default for Kubernetes accounts). The script pod runs in the agent's namespace as the identity's service account, with no Secret mounted. Can't be combined with `role_arn` or `gcp_service_account`. |

:::caution
A script runs any code, in an image the step chooses. With `allowScripts`, it can do everything
the service account's RBAC allows, plus anything else the account carries (for example a cloud
workload-identity annotation or image pull secrets). The kubectl command limits above do not
apply to scripts.
:::

The cluster's audit log shows each call made by `system:serviceaccount:<namespace>:<release>-scoped-<name>`
(or your own service account's name).

### When the step fails

| Message mentions | What to do |
|:---|:---|
| scoped identity not declared on this agent | Add the identity to `runner.scopedIdentities` and upgrade the agent, or fix the name on the step. |
| does not support k8s_service_account | The agent is older than this feature; upgrade it. |
| is one of the agent's own identities | Name a scoped identity, not `reader`, `writer` or `exec`. |
| is not available to a scoped identity | That kubectl verb or flag is not allowed for scoped identities. |
| Forbidden from the API server | The identity's RBAC does not allow that call. |
| needs executor_type 'agent' | Set `executor_type` to `agent` on the script step. |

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

`role_arn`, `gcp_service_account`, `k8s_service_account`, `repositories` and `permissions` can
come from an input or template. If such a value is empty for a run, the step fails rather than run
with full access. A field you leave blank in the editor means no narrowing.

A step that doesn't support one of these parameters fails if given it, instead of ignoring it.
