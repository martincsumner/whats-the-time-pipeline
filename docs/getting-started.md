# Getting Started — Whats The Time

This guide walks you through the `whats-the-time` demo from zero to a running application across three environments on OpenShift. It is intended for developers new to OpenShift who want to see a complete CI/CD pipeline in action.

---

## What is it?

`whats-the-time` is a minimal .NET 8 REST API that returns the current UTC time for one or more cities. It exists purely as a vehicle to demonstrate:

- Building and pushing a container image with **Tekton Pipelines**
- Deploying to OpenShift using **ArgoCD** and **Kustomize**
- Promoting an image through **dev → test → prod** without rebuilding
- Per-environment configuration using **kustomize ConfigMapGenerator**

The application itself is a single file (`Program.cs`) — the interesting part is the pipeline around it.

---

## Prerequisites

You will need the following tools installed on your laptop:

| Tool | Purpose | Install |
|------|---------|---------|
| [CRC](https://developers.redhat.com/products/openshift-local/overview) | Local OpenShift cluster | Red Hat Developer Portal |
| `oc` | OpenShift CLI | Bundled with CRC |
| `tkn` | Tekton CLI | [github.com/tektoncd/cli](https://github.com/tektoncd/cli/releases) |
| `ansible` | Run bootstrap playbook | `pip install ansible` |
| `ansible kubernetes.core` | Ansible k8s modules | `ansible-galaxy collection install -r requirements.yml` |
| `python kubernetes` | Required by Ansible | `pip install kubernetes` |
| `jq` | Parse CRC credentials | `brew install jq` / `apt install jq` |
| `git` | Clone repositories | [git-scm.com](https://git-scm.com) |

---

## Repositories

The demo is spread across five git repositories, all hosted on a local Gitea instance at `http://192.168.1.81:3000`:

| Repository | Contents |
|------------|---------|
| `guser/whatsthetime` | .NET 8 application source and Dockerfile |
| `guser/whats-the-time-pipeline` | Tekton build and promotion pipelines |
| `guser/whats-the-time-cluster-conf` | ArgoCD Application CRs and namespace definitions |
| `guser/argo-whatsthetime-conf` | Kustomize base/overlays — the GitOps config repo |
| `guser/whats-the-time-prereqs` | Ansible playbook — full cluster bootstrap |

Clone the ones you need:

```bash
@todo fix this....

```

---

## Step 1 — Start CRC

```bash
crc start
```

Once running, log in:

```bash
export CRC_PASSWORD=$(crc console --credentials -o json | jq -r '.clusterConfig.adminCredentials.password')
oc login https://api.crc.testing:6443 --username=kubeadmin --password=$CRC_PASSWORD --insecure-skip-tls-verify=true
```

---

## Step 2 — Bootstrap the cluster

The Ansible playbook in `whats-the-time-prereqs` installs both operators, creates all namespaces, configures ArgoCD, and wires up the application in one run.

```bash
cd whats-the-time-prereqs

# Install Ansible dependencies (first time only)
ansible-galaxy collection install -r requirements.yml
pip install kubernetes

# Run the playbook
export CRC_PASSWORD=$(crc console --credentials -o json | jq -r '.clusterConfig.adminCredentials.password')
export GITEA_PASSWORD='<gitea-password>'
ansible-playbook whatsthetime-platform-standup.yaml
```

The playbook takes 5–10 minutes on first run (operator installs). It is idempotent — safe to re-run.

When complete you will have:
- OpenShift Pipelines (Tekton) installed
- OpenShift GitOps (ArgoCD) installed and accessible
- Namespaces `whats-thetime-dev`, `whats-thetime-test`, `whats-thetime-prod`, and `whats-the-time-pipelines` created
- ArgoCD configured to watch the `argo-whatsthetime-conf` repo

---

## Step 3 — Apply the pipeline secrets

The build pipeline needs credentials to pull from Gitea and push to Quay.io. Apply the secrets from the pipeline repo:

```bash
cd whats-the-time-pipeline
oc apply -f whats-the-time-secret.yaml
```

---

## Step 4 — Apply the pipeline definitions

```bash
oc apply -f whats-the-time-pipeline.yaml
oc apply -f promote-to-test-pipeline.yaml
oc apply -f promote-to-prod-pipeline.yaml
```

---

## Step 5 — Run the build pipeline

```bash
oc create -f whats-the-time-pipelinerun.yaml
```

Watch it run:

```bash
tkn pipelinerun logs --last -f -n whats-the-time-pipelines
```

The pipeline runs three tasks:

1. **fetch-source** — clones the application source from Gitea
2. **build-and-push** — builds the container image with buildah and pushes to Quay.io
3. **update-dev-overlay** — writes the new image digest into `argo-whatsthetime-conf/overlays/dev/kustomization.yaml` and pushes to Gitea

ArgoCD detects the change and automatically deploys to `whats-thetime-dev`.

---

## Step 6 — Access the application

Once the pipeline completes and ArgoCD has synced, the application is available at:

| Environment | URL |
|-------------|-----|
| dev | `http://whats-the-time-dev.apps-crc.testing/time` |
| test | `http://whats-the-time-test.apps-crc.testing/time` |
| prod | `http://whats-the-time.apps-crc.testing/time` |

Test it:

```bash
curl http://whats-the-time-dev.apps-crc.testing/time
```

Example response:

```json
[
  "the time in Tokyo, is presently 2026-05-05 14:35:19 UTC",
  "the time in Sao Paulo, is presently 2026-05-05 14:35:19 UTC",
  "the time in Nairobi, is presently 2026-05-05 14:35:19 UTC"
]
```

You can also pass a `cities` query parameter to override the configured list ad-hoc:

```bash
curl "http://whats-the-time-dev.apps-crc.testing/time?cities=Paris,Berlin,Madrid"
```

---

## Step 7 — Promote to test and prod

Promotion pipelines copy the pinned image digest from one environment's kustomize overlay to the next — no rebuild required.

```bash
# Promote dev → test
oc create -f promote-to-test-pipelinerun.yaml

# Then sync test in ArgoCD
oc patch application whats-the-time-test -n openshift-gitops \
  --type merge -p '{"operation":{"sync":{"syncStrategy":{"apply":{"force":false}}}}}'

# When ready, promote test → prod
oc create -f promote-to-prod-pipelinerun.yaml

# Then sync prod in ArgoCD
oc patch application whats-the-time-prod -n openshift-gitops \
  --type merge -p '{"operation":{"sync":{"syncStrategy":{"apply":{"force":false}}}}}'
```

Or use the ArgoCD web console to trigger the sync visually.

---

## Configuration — Cities per environment

Each environment is configured with a different set of cities via a kustomize `configMapGenerator`. The cities are defined in each overlay's `kustomization.yaml` inside `argo-whatsthetime-conf`:

| Environment | Cities |
|-------------|--------|
| dev | Tokyo, Sao Paulo, Nairobi |
| test | Sydney, Mumbai, Toronto |
| prod | New York, Cape Town, Dubai |

To change cities for an environment, edit the `configMapGenerator` in the relevant overlay:

```yaml
# overlays/dev/kustomization.yaml
configMapGenerator:
  - name: whats-the-time-config
    literals:
      - CITIES=Amsterdam,Seoul,Lagos
```

Commit and push. ArgoCD detects the change, generates a new ConfigMap with a new content hash, and rolls out the deployment automatically.

---

## ArgoCD console

The ArgoCD web console is available at:

```bash
# Get the URL
oc get route openshift-gitops-server -n openshift-gitops -o jsonpath='{.spec.host}'
```

Log in using **"Log In Via OpenShift"** with your `kubeadmin` credentials. You will see the three applications and can trigger manual syncs for test and prod from here.

---

## Useful commands

```bash
# List all pipeline runs
tkn pipelinerun list -n whats-the-time-pipelines

# Stream logs for the most recent run
tkn pipelinerun logs --last -f -n whats-the-time-pipelines

# Check ArgoCD application status
oc get applications -n openshift-gitops

# Check pods in each environment
oc get pods -n whats-thetime-dev
oc get pods -n whats-thetime-test
oc get pods -n whats-thetime-prod

# Clean up completed pipeline runs
tkn pipelinerun delete --all -n whats-the-time-pipelines
```

---

## How it fits together

```
Developer pushes code to Gitea
        │
        ▼
Tekton build pipeline
  ├─ clones source
  ├─ builds image → quay.io/martin_c_sumner/whatsthetime:<sha>
  └─ writes digest → argo-whatsthetime-conf/overlays/dev/
        │
        ▼
ArgoCD detects change → auto-syncs whats-thetime-dev
        │
        ▼ (manual: run promote-to-test pipeline)
ArgoCD manual sync → whats-thetime-test
        │
        ▼ (manual: run promote-to-prod pipeline)
ArgoCD manual sync → whats-thetime-prod
```

The image is built once and promoted by digest — the same artifact that ran in dev is exactly what runs in prod.
