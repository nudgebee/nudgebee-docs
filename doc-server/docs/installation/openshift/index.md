---
sidebar_position: 1
sidebar_label: Overview
---

# NudgeBee on Red Hat OpenShift

NudgeBee monitors OpenShift clusters the same way it monitors any other Kubernetes cluster. The [NudgeBee agent](../agent/installation/index.md) runs in the cluster, and the chart adds the OpenShift-specific pieces (Security Context Constraints) when OpenShift mode is on.

| Topic | Where |
|---|---|
| Which OpenShift, RHEL and Kubernetes versions are supported | [Supported Platforms](./supported-platforms.md) |
| Installing the agent on OpenShift, including SCCs | [Installing on OpenShift](./install.md) |
| Running the self-hosted server on OpenShift | [Server Installation](../server/index.md) |
| Node agent (eBPF) permissions and SCC troubleshooting | [Node agent configs](../agent/operate/node-agent-configs.md) |

## Container images

NudgeBee images are built on Red Hat Universal Base Image (UBI) 9. The agent images are being certified through Red Hat Partner Connect.

## Getting help

For OpenShift questions, contact NudgeBee support through your usual channel.
