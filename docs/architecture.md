# Architecture — Whats The Time Demo

## Overview

This demo implements a complete cloud-native CI/CD system on OpenShift using two complementary open-source technologies: **Tekton** for continuous integration (build, test, push) and **ArgoCD** for continuous delivery (deploy, reconcile, promote). Together they form a GitOps pipeline where every change to every environment is driven by a commit to a git repository.

---

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│  Developer Workstation                                          │
│                                                                 │
│  git push ──────────────────────────────────────────────────►  │
│                  Gitea (192.168.1.81:3000)                      │
│                  ├── whatsthetime          (app source)         │
│                  ├── argo-whatsthetime-conf (GitOps config)     │
│                  ├── whats-the-time-pipeline                    │
│                  ├── whats-the-time-cluster-conf                │
│                  └── whats-the-time-prereqs                     │
└─────────────────────────────────────────────────────────────────┘
                           │ webhook / manual trigger
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│  OpenShift CRC Cluster                                          │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Namespace: whats-the-time-pipelines                     │  │
│  │                                                          │  │
│  │  Tekton Pipeline                                         │  │
│  │  ┌────────────┐  ┌───────────────┐  ┌────────────────┐  │  │
│  │  │fetch-source│─►│build-and-push │─►│update-dev-     │  │  │
│  │  │(git-clone) │  │(buildah)      │  │overlay(git-cli)│  │  │
│  │  └────────────┘  └───────────────┘  └────────────────┘  │  │
│  │        │                │                    │           │  │
│  │  Gitea clone      quay.io push         git push digest   │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
│                    argo-whatsthetime-conf (Gitea)               │
│                           │                                     │
│                           ▼                                     │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Namespace: openshift-gitops (ArgoCD)                    │  │
│  │                                                          │  │
│  │  Application: whats-the-time-dev   ──► whats-thetime-dev   (auto)  │  │
│  │  Application: whats-the-time-test  ──► whats-thetime-test  (manual│  │
│  │  Application: whats-the-time-prod  ──► whats-thetime-prod  (manual│  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐                  │
│  │ whats-thetime-dev │    │ whats-thetime-test │    │ whats-thetime-prod │  │
│  │ 1 replica│    │ 1 replica│    │ 2 replicas                  │
│  │ Tokyo... │    │ Sydney...│    │ New York.│                  │
│  └──────────┘    └──────────┘    └──────────┘                  │
└─────────────────────────────────────────────────────────────────┘
                           │
                           ▼
                    quay.io/martin_c_sumner/whatsthetime:<sha>
```

---

## Component Breakdown

### Gitea — Source of Truth

All five repositories live on a local Gitea instance. Gitea acts as the single source of truth for both application code and infrastructure configuration. Nothing is deployed to the cluster that is not first committed to git.

### Tekton — Continuous Integration

Tekton runs inside the cluster and is responsible for everything that produces an artifact: cloning source, building the container image, pushing it to the registry, and recording the result back to git.

### ArgoCD — Continuous Delivery

ArgoCD continuously reconciles the cluster state with the desired state declared in git. It watches the `argo-whatsthetime-conf` repository and ensures each environment's namespace matches exactly what the kustomize overlay describes.

### Kustomize — Environment Configuration

Kustomize provides a structured way to manage per-environment differences without duplicating manifests. A single `base/` describes the application; each `overlays/<env>/` applies environment-specific patches on top — different hostnames, replica counts, city configurations, and pinned image digests.

### Quay.io — Image Registry

Built images are pushed to Quay.io tagged by git commit SHA and pinned by digest. The digest (not the tag) is what gets written into the kustomize overlays, ensuring every deployment references an immutable, exact artifact.

---

## GitOps Flow in Detail

```
1. Developer pushes to whatsthetime (app source)
         │
         ▼
2. Tekton PipelineRun triggered
         │
         ├─► Task: git-clone
         │     Clones source at the triggering commit SHA
         │
         ├─► Task: buildah
         │     Builds multi-stage .NET 8 image
         │     Tags as quay.io/martin_c_sumner/whatsthetime:<commit-sha>
         │     Pushes to Quay.io
         │     Captures the registry-assigned sha256 digest
         │
         └─► Task: git-cli
               Clones argo-whatsthetime-conf
               Writes new digest into overlays/dev/kustomization.yaml
               Commits: "ci: update dev image to sha256:<digest>"
               Pushes to Gitea
         │
         ▼
3. ArgoCD detects change in overlays/dev/
         │
         ▼
4. ArgoCD syncs whats-thetime-dev automatically
         │   Applies kustomize-rendered manifests
         │   Deployment rolls to new image digest
         │
         ▼
5. Developer verifies dev, triggers promotion pipeline
         │
         ▼
6. promote-to-test pipeline
         │   Reads digest from overlays/dev/kustomization.yaml
         │   Writes same digest to overlays/test/kustomization.yaml
         │   Pushes to Gitea
         │
         ▼
7. Operator manually syncs whats-thetime-test in ArgoCD
         │
         ▼
8. promote-to-prod pipeline (same pattern, reads from test)
         │
         ▼
9. Operator manually syncs whats-thetime-prod in ArgoCD
```

The image is **built once** at step 2. Every subsequent step is a promotion of the same immutable digest — there is no risk of a rebuild producing a different artifact.

---

## Why Tekton?

Tekton is a Kubernetes-native CI/CD framework that has become the de facto build engine for enterprise OpenShift environments. Here is why it stands out for building containers.

### It runs inside your cluster

Tekton pipelines execute as ordinary Kubernetes Pods inside the cluster. This means:

- **No external CI server to maintain** — no Jenkins master, no hosted runner fleet, no network egress for builds
- **The build environment is the target environment** — the same RBAC, network policies, and storage classes apply to builds as to production workloads
- **Secrets stay in the cluster** — registry credentials and git tokens are Kubernetes Secrets, never sent to an external system

### Every task is a container

Each Tekton `Task` is a container image. This makes the build environment:

- **Reproducible** — the exact same image runs every time, on any cluster
- **Versioned** — you pin tasks by digest, just like application images
- **Composable** — tasks from the Tekton Hub (git-clone, buildah, trivy, sonarqube) can be mixed and matched without writing glue code

In this demo, `git-clone`, `buildah`, and `git-cli` are all cluster-provided tasks from OpenShift Pipelines — reusable across any pipeline in the organisation.

### Buildah runs rootless and privileged-free

Building containers inside containers is traditionally difficult because it requires elevated privileges. Tekton with buildah solves this:

- `buildah` uses the `vfs` storage driver, which requires no kernel features beyond what an ordinary pod has
- No `privileged: true` containers — the build respects the cluster's Security Context Constraints
- The result is an image that is built the same way it would run: without root

This is a critical security property for any shared enterprise cluster.

### Pipelines are Kubernetes resources

Tekton `Pipeline`, `Task`, and `PipelineRun` are Kubernetes Custom Resources. This means:

- **Pipelines live in git** — version controlled, reviewed, audited, and rolled back like any other manifest
- **RBAC controls who can trigger builds** — no separate CI permission model to manage
- **kubectl / oc is the interface** — the same tooling developers already know
- **Pipeline runs are observable** — logs, status, and results are queryable via the Kubernetes API, the `tkn` CLI, or the OpenShift web console

### Workspaces decouple storage from logic

Tekton Workspaces let tasks share data (source code, build artifacts, credentials) without coupling them to a specific storage implementation. In this pipeline:

- The `source` workspace is a PVC — source code persists between the clone and build tasks
- The `git-credentials` workspace is a Secret — credentials are injected without being baked into the task image
- The `gitops-source` workspace is an `emptyDir` — ephemeral, cleaned up after the run

Swapping a PVC for a different storage class, or a Secret for an external secrets operator, requires changing the `PipelineRun` only — not the `Pipeline` or `Task` definitions.

### The OpenShift Pipelines operator adds enterprise features

OpenShift Pipelines (the Red Hat distribution of Tekton) adds:

- **Cluster Tasks** — a curated set of reusable tasks installed cluster-wide (git-clone, buildah, git-cli, maven, npm, and more)
- **Tekton Chains** — automated supply chain security: signs images and pipeline runs, producing SLSA provenance
- **Tekton Results** — long-term storage of pipeline run history beyond the cluster's etcd
- **Pipeline-as-Code** — define pipelines in `.tekton/` directories inside the application repo, triggered automatically by pull requests

---

## Why GitOps with ArgoCD?

Traditional deployment approaches push changes to the cluster imperatively (`kubectl apply`, Helm install). GitOps inverts this:

- The cluster **pulls** its desired state from git
- The cluster **continuously reconciles** — if someone manually changes a resource, ArgoCD reverts it
- **Git is the audit log** — every deployment is a commit with an author, a timestamp, and a diff
- **Rollback is `git revert`** — no cluster-specific rollback commands needed

ArgoCD watches for drift every few minutes. If a pod is accidentally deleted, a ConfigMap is edited in-place, or a deployment is scaled manually, ArgoCD restores the declared state automatically.

---

## Security Properties of This Architecture

| Property | How it is achieved |
|----------|--------------------|
| Immutable artifacts | Every deployment references an image by `sha256` digest, never a mutable tag |
| No cluster credentials outside the cluster | Tekton runs inside OpenShift; no external system needs a kubeconfig |
| Secret isolation | Registry and git credentials are Kubernetes Secrets, scoped to the pipeline namespace |
| Least-privilege builds | buildah with `vfs` driver — no privileged containers, no host mounts |
| Git as audit trail | Every build result, promotion, and deployment is a signed git commit |
| Drift prevention | ArgoCD self-heal corrects any manual cluster changes within minutes |

---

## Extending This Architecture

This demo is intentionally minimal. Real-world pipelines built on the same foundation commonly add:

- **Automated testing** — a `run-tests` task between build and push
- **Image scanning** — Trivy or Clair as a task before the push, failing the pipeline on critical CVEs
- **Tekton Chains** — SLSA provenance and image signing with cosign, enforced by an admission controller
- **Pipeline-as-Code** — pipelines defined in `.tekton/` in the app repo, triggered by Gitea webhooks on pull requests
- **Notifications** — a final task posting build status to Slack or Teams
- **Progressive delivery** — Argo Rollouts replacing the standard Deployment for canary or blue/green releases
