---
sidebar_position: 3
sidebar_label: Installing on OpenShift
---

# Installing the Agent on OpenShift

The install is the standard [agent installation](../agent/installation/index.md) with OpenShift mode turned on. Read its [Before You Begin](../agent/installation/index.md#1-before-you-begin) section first; the requirements apply here too.

## What OpenShift mode changes

With `openshift.enabled=true`, the chart renders Security Context Constraints (SCCs) and adjusts the pod security contexts for OpenShift. The node agent (eBPF) is privileged and needs the privileged SCC.

| Value | Default | Purpose |
|---|---|---|
| `openshift.enabled` | `false` | Render OpenShift SCCs. |
| `openshift.createScc` | `true` | Create the baseline SCC. |
| `openshift.createPrivilegedScc` | `false` | Create the privileged SCC the node agent needs. |

The full list, including SCC name and priority overrides, is in the [agent Helm values](../agent/operate/helm_values.md#platform-specific).

## Install with Helm

Log in as a cluster-admin (`oc login`), then follow Steps 1 and 2 of the [agent installation](../agent/installation/index.md#2-install-the-agent) and add the OpenShift values file to the agent command:

```bash
helm upgrade --install nudgebee-agent nudgebee-agent/nudgebee-agent \
  --namespace nudgebee-agent --create-namespace \
  -f https://raw.githubusercontent.com/nudgebee/k8s-agent/main/openshift-values.yaml \
  --set runner.nudgebee.auth_secret_key="<YOUR_AUTH_KEY>" \
  --set globalConfig.prometheus_url="<YOUR_PROMETHEUS_URL>"
```

[`openshift-values.yaml`](https://github.com/nudgebee/k8s-agent/blob/main/openshift-values.yaml) turns on OpenShift mode and the privileged SCC, and lets OpenShift assign the ClickHouse user ID.

## Install with the script

Pass `-o` with any value to turn on OpenShift mode. See the [install script options](../agent/installation/install-script.md).

## If you manage SCCs yourself

The node agent DaemonSet uses the runner's ServiceAccount, so grant the privileged SCC to that account:

```bash
oc adm policy add-scc-to-user privileged -z nudgebee-agent-runner-service-account -n nudgebee-agent
```

The ServiceAccount is `<release-name>-runner-service-account`; the command above uses the default release name.

## Without the node agent

If you can't grant the privileged SCC, install without the node agent (`-d` on the script). The node agent is what provides the eBPF data; the runner and event watcher don't need it.

## Troubleshooting

Node-agent pods rejected at admission, or stuck without pods, are usually missing SCC or Pod Security settings. See [Node agent configs](../agent/operate/node-agent-configs.md#1-pod-security-standards-psa-and-openshift-scc).
