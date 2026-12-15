+++
title = "Introducing bootc-operator: declarative OS management for Kubernetes nodes"
date = 2026-12-11
slug = "2026-dec-11-introducing-bootc-operator"

[extra]
author = "cverna"
+++

# Introducing bootc-operator: declarative OS management for Kubernetes nodes

You deploy applications on Kubernetes by pushing an OCI container image to a registry, updating a manifest, and letting a controller converge the cluster. The operating system running underneath those pods lives outside that loop on most clusters. Teams patch hosts with configuration management scripts, rebuild VM fleets on each release, or tie themselves to a distribution-specific control plane.

[bootc](https://github.com/bootc-dev/bootc) changes the host side of that equation by packaging a complete Linux operating system as an OCI container image and applying updates in place. [bootc-operator](https://github.com/bootc-dev/bootc-operator) brings that capability into the Kubernetes control plane. You declare the target OS image for a set of nodes in a Custom Resource, and the operator stages images, drains workloads, and coordinates reboots across the cluster.

## Why bootc-operator?

Kubernetes node operating systems need transactional updates, predictable rollbacks, and health-gated rollouts. `bootc` gives any Linux distribution a uniform interface for image-based host management (`bootc switch`, `bootc status`, soft-reboot). Keeping that interface consistent across distributions means one Kubernetes operator can manage Fedora, CentOS Stream, RHEL, or any other bootc-based node image on vanilla Kubernetes.

Building an operator around bootc also feeds requirements back into bootc itself. Features that matter for cluster nodes, including locked staging, progress reporting, soft-reboot, config overlays, and sysexts, benefit bootc users inside and outside Kubernetes.

## What bootc-operator does

Two binaries ship in one container image: a **controller** (`Deployment`) and a **daemon** (`DaemonSet`).

```
                    BootcNodePool (user-created)
                           │
                           ▼
                  ┌─────────────────┐
                  │   Controller    │
                  │  (Deployment)   │
                  └────────┬────────┘
                           │ writes BootcNode.spec
                           ▼
                  BootcNode.spec ──────► BootcNode.status
                  (desired state)        (observed state)
                           │                    ▲
                           ▼                    │
                  ┌─────────────────┐           │
                  │     Daemon      ├───────────┘
                  │  (DaemonSet)    │  writes status
                  │   per node      │
                  └─────────────────┘
```

The controller and daemon exchange state through per-node `BootcNode` resources:

1. **You create a `BootcNodePool`** that selects nodes by Kubernetes labels and specifies the target OCI image.
2. **The controller** resolves image tags to digests, labels matching nodes with `bootc.dev/managed`, creates one `BootcNode` per node, and writes the desired state into `BootcNode.spec`.
3. **The daemon** schedules onto labeled nodes, watches its single `BootcNode` object to keep API server load low, runs `bootc` commands in the host mount namespace via `nsenter`, and writes observed host state into `BootcNode.status`.

Installing the operator leaves your nodes untouched until you create a `BootcNodePool`. You can install a pre-release via the published OCI Helm chart or the release `install.yaml` manifest from [GitHub Releases](https://github.com/bootc-dev/bootc-operator/releases):

```shell
helm install bootc-operator oci://ghcr.io/bootc-dev/bootc-operator/charts/bootc-operator \
  --create-namespace --namespace bootc-operator
```

On clusters enforcing Pod Security Admission, exempt the `bootc-operator` namespace for the `privileged` level so the node daemon can run `bootc` on the host.

### Declaring a node pool

A `BootcNodePool` defines node membership, the desired OS image, and rollout controls:

```yaml
apiVersion: node.bootc.dev/v1alpha1
kind: BootcNodePool
metadata:
  name: workers
spec:
  nodeSelector:
    matchLabels:
      node-role.kubernetes.io/worker: ""
  image:
    ref: quay.io/example/myos@sha256:abc123...
  rollout:
    maxUnavailable: 1
  disruption:
    rebootPolicy: AllowSoftReboot
```

You can pin `spec.image.ref` to an immutable digest or track a mutable tag. With a tag reference, the controller polls the registry on an interval and starts a rollout after the resolved digest changes. Each Kubernetes node belongs to at most one pool; overlapping selectors mark the conflicting pools `Degraded` with reason `NodeConflict` rather than picking a winner.

### How a rollout progresses

The operator separates image download from node disruption:

1. **Non-disruptive staging.** Once `targetDigest` changes, the controller updates `spec.desiredImage` across the pool's `BootcNode` objects. Each daemon pulls and stages the new image with `bootc switch` inside a transient systemd unit while workloads keep running.
2. **Reboot slot assignment.** The pool maintains `maxUnavailable` reboot slots (an integer or percentage, defaulting to `1`). The controller picks a staged, healthy node, marks its slot with an annotation, cordons the Kubernetes `Node`, and drains workloads.
3. **Reboot or soft-reboot.** After drain finishes, the controller sets `desiredImageState: Booted` on the `BootcNode`. The daemon reboots the host into the staged image. Setting `rebootPolicy: AllowSoftReboot` lets bootc run a userspace restart when the update supports it, falling back to a full reboot for kernel changes.
4. **Health verification and safety halt.** After the node returns, the daemon reads `bootc status --json` and updates `BootcNode.status`. The controller holds the reboot slot until the node runs the target digest and reports `Ready`, then restores the node's prior cordon state and frees the slot for the next candidate. If two or more nodes occupying reboot slots become `Degraded` or stay `NotReady`, the controller halts the rollout (`RolloutHalted`) to stop a bad image from taking down the pool.

You can track progress with `kubectl get bootcnodepool workers` (which displays `Nodes`, `Updated`, `Updating`, and `Degraded` counts alongside `UpToDate` and `Degraded` conditions) and inspect per-node booted, staged, and rollback entries on `BootcNode` resources. Setting `spec.rollout.paused: true` lets active staging finish while blocking new reboots. Rolling back points `spec.image.ref` at the previous digest; nodes running that image stay idle, while updated nodes cycle back through staging and reboot.

### What works today

The `v0.2.x` pre-releases cover the core rollout lifecycle, private pull secrets, soft-reboot, and observability. Additional operational features have landed on `main` for the next release:

- **Private registry pull secrets:** Reference a `dockerconfigjson` Secret in `spec.pullSecretRef`. The controller authenticates registry tag lookups, while the daemon writes credentials to `/run/ostree/auth.json` in tmpfs (keeping `/etc` clean across reboots) and updates nodes after Secret rotation. On `main`, the controller aggregates pull secrets into a mounted Secret so the daemon needs no Secret RBAC.
- **Observability:** The daemon watches `/proc/1/root/ostree/bootc` with `fsnotify` so external `bootc` state changes appear without waiting for a poll timer, and the controller emits Kubernetes Events for rollout milestones.
- **Operator configuration (`main`):** A cluster-scoped `BootcOperatorConfig` resource lets administrators tune tag resolution periods, status poll fallbacks, insecure registry flags, and allowed pull-secret namespaces separate from installation manifests.
- **[Karpenter](https://karpenter.sh/) coordination and startup taints (`main`):** On Karpenter-managed nodes, the controller checks for active disruption signals before draining and sets temporary `karpenter.sh/do-not-repair` and `karpenter.sh/do-not-disrupt` annotations while a node holds a reboot slot. For any node lifecycle manager, applying the `bootc.dev/os-not-ready:NoSchedule` taint to fresh nodes holds normal workloads back until `bootc-operator` verifies the target OS image and removes the taint.

## What comes next

`bootc-operator` is in early development (`v1alpha1` APIs may change) with active work across the [roadmap](https://github.com/bootc-dev/bootc-operator/blob/main/ROADMAP.md):

- **ARM (`arm64`) support:** Today's published operator images target `amd64` only. Multi-architecture `arm64` images and testing will allow `bootc-operator` to manage `arm64` and mixed-architecture clusters.
- **Rollout controls and safety:** maintenance windows, phased staging, cross-pool rollout ordering (such as updating workers before control-plane nodes), and automatic rollback on unhealthy boots.
- **Security and host features:** image signature verification, transient `/etc` and `/var`, dynamic config overlays, sysexts, and pull-through image caching.
- **Operations and ecosystem:** Prometheus metrics, download progress reporting from bootc's progress API, and Cluster API integration hooks.

## How to contribute

With the project at `v1alpha1`, early feedback shapes both the CRD design and the roadmap. Maintainers welcome contributions across testing, documentation, design reviews, and Go code.

### Try it out with bink and file issues

You do not need cloud VMs, bare-metal servers, or Go code to test `bootc-operator` and contribute feedback. [bink](https://github.com/bootc-dev/bink) creates lightweight, unprivileged Kubernetes clusters backed by real `bootc` nodes using Podman, complete with a local OCI registry for OS images.

After installing `bink` (or running it from its container image `ghcr.io/bootc-dev/bink/bink:latest`), you can spin up a multi-node `bootc` cluster, export `KUBECONFIG`, and add a worker node:

```shell
bink cluster start
eval $(bink api expose)
bink node add node2
```

From there, install `bootc-operator` with Helm, apply a `BootcNodePool` to run through an upgrade or rollback, and report bugs or API friction on [GitHub Issues](https://github.com/bootc-dev/bootc-operator/issues). Real-world cluster topologies (private registries, custom node taints, Karpenter pools, mixed OS images) surface edge cases faster than synthetic tests.

### Pick an issue and open a PR

1. Browse open issues in [bootc-dev/bootc-operator](https://github.com/bootc-dev/bootc-operator/issues), including the [`good first issue`](https://github.com/bootc-dev/bootc-operator/issues?q=is%3Aissue+state%3Aopen+label%3A%22good+first+issue%22) label and the items in [ROADMAP.md](https://github.com/bootc-dev/bootc-operator/blob/main/ROADMAP.md).
2. Read the [Architecture guide](https://github.com/bootc-dev/bootc-operator/blob/main/docs/design/ARCHITECTURE.md) and [CONTRIBUTING.md](https://github.com/bootc-dev/bootc-operator/blob/main/CONTRIBUTING.md) for local development setup, testing instructions, and coding conventions. For large changes, open an issue first to align on the design with maintainers.

### Join the community

- **Discussions:** Ask questions and propose ideas in [bootc Discussions](https://github.com/bootc-dev/bootc/discussions).
- **Issues and PRs:** Track bugs and features in [bootc-dev/bootc-operator](https://github.com/bootc-dev/bootc-operator).
- **Developer meetings:** Join the weekly bootc development and community calls on the [bootc LFX meeting calendar](https://zoom-lfx.platform.linuxfoundation.org/meetings/bootc?view=week) (governance details live in [bootc-dev/community](https://github.com/bootc-dev/community/blob/main/GOVERNANCE.md)).
