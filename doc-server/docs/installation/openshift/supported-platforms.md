---
sidebar_position: 2
sidebar_label: Supported Platforms
---

# Supported Platforms

Which Red Hat OpenShift, Red Hat Enterprise Linux (RHEL) and Kubernetes versions NudgeBee runs on.

## Red Hat OpenShift Container Platform

| OpenShift version | Status |
|---|---|
| 4.22 | Tested. Agent installed and connected on OpenShift Local 4.22.14. |
| 4.14 – 4.21 | Supported. 4.14 is the minimum version; these releases are not part of the regular test matrix. |

- **Minimum version:** OpenShift 4.14 (Kubernetes 1.27). The Helm charts enforce this with `kubeVersion: ">=1.27.0-0"` and `charts.openshift.io/supportedOpenShiftVersions: ">=4.14"`.
- **Tested on:** OpenShift Local (CRC 2.64.0, OpenShift 4.22.14), agent chart 0.1.27 release candidates. All agent components connected, including the eBPF node agent on Red Hat CoreOS with the privileged SCC.
- **Architectures:** the agent images pass Red Hat preflight on `amd64` and `arm64`.
- **Installation:** enable OpenShift mode so the chart creates the Security Context Constraints (SCCs). See [Installing on OpenShift](./install.md), the `-o` flag in the [install script](../agent/installation/install-script.md) and the `openshift.*` values in the [agent Helm values](../agent/operate/helm_values.md). The eBPF node agent needs the privileged SCC (`openshift.createPrivilegedScc`).

## Red Hat Enterprise Linux

| Component | Base | Notes |
|---|---|---|
| NudgeBee container images | Red Hat Universal Base Image (UBI) 9 | Run on any host or OpenShift worker node that supports UBI 9 images. Not tested on specific RHEL 9.x or 10.x host releases. |
| OpenShift worker nodes (RHCOS) | Provided by the OpenShift release | Follows the OpenShift version in the table above. |

The eBPF node agent needs a kernel with BPF ring buffer support: 5.8 or newer, or a distribution kernel that backports it, such as RHEL 8's 4.18.

## Other Kubernetes distributions

Kubernetes 1.27 or newer, Helm 3.x, and a default StorageClass. See [Agent Installation](../agent/installation/index.md#1-before-you-begin) and [Server Installation](../server/index.md#system--sizing-requirements).

*Compatibility is verified against each NudgeBee release. Last verified: OpenShift install on 2026-10-06; image preflight and chart checks on 2026-11-30.*
