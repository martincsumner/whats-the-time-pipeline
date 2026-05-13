# whats-the-time-pipeline

Tekton pipelines for building, pushing, and promoting the `whats-the-time` .NET 8 service across dev, test, and prod environments on OpenShift CRC.

## Repository layout

| File | Purpose |
|------|---------|
| `whats-the-time-pipeline.yaml` | Build pipeline — clone, build, push, update dev overlay |
| `whats-the-time-pipelinerun.yaml` | PipelineRun template for the build pipeline |
| `promote-to-test-pipeline.yaml` | Promotion pipeline — copies image digest from dev to test overlay |
| `promote-to-test-pipelinerun.yaml` | PipelineRun template for dev→test promotion |
| `promote-to-prod-pipeline.yaml` | Promotion pipeline — copies image digest from test to prod overlay |
| `promote-to-prod-pipelinerun.yaml` | PipelineRun template for test→prod promotion |
| `whats-the-time-secret.yaml` | Git credentials secret and Quay.io registry secret |

## Pipeline overview

### Build pipeline (`whats-the-time-pipeline`)

Triggered on every code push. Runs three tasks in sequence:

1. **fetch-source** — clones `whatsthetime.git` from Gitea using the `git-clone` cluster task
2. **build-and-push** — builds the .NET 8 container image with buildah (rootless, vfs storage driver) and pushes to `quay.io/martin_c_sumner/whatsthetime:<commit-sha>`
3. **update-dev-overlay** — writes the new image digest into `overlays/dev/kustomization.yaml` in the GitOps config repo and pushes to Gitea; ArgoCD auto-syncs dev immediately

### Promotion pipelines

No rebuild — these pipelines copy the pinned digest between kustomize overlays and push to the GitOps repo. ArgoCD syncs the target environment when triggered.

```
Build pipeline    →  overlays/dev    (runs automatically on every build)
promote-to-test   →  overlays/test   (manual trigger — promotes from dev)
promote-to-prod   →  overlays/prod   (manual trigger — promotes from test)
```

## Secrets

Apply once before running any pipeline:

```bash
oc apply -f whats-the-time-secret.yaml
```

- **`whats-the-time-git-secret`** — Gitea credentials mounted as the `basic-auth` workspace for `git-clone` and `git-cli` tasks. Uses `.gitconfig` + `.git-credentials` keys. Password is URL-encoded (`Bl%40ckm00r`) because `@` is a URL delimiter.
- **`whats-the-time-registry-secret`** — Quay.io robot account (`martin_c_sumner+whatsthetime`) `.dockerconfigjson`, mounted as the `dockerconfig` workspace for buildah.

## Running the pipelines

> Use `oc create` (not `oc apply`) for PipelineRuns — `generateName` is incompatible with apply.

```bash
# Apply pipeline definitions
oc apply -f whats-the-time-pipeline.yaml
oc apply -f promote-to-test-pipeline.yaml
oc apply -f promote-to-prod-pipeline.yaml

# Trigger a build
oc create -f whats-the-time-pipelinerun.yaml

# Promote dev → test
oc create -f promote-to-test-pipelinerun.yaml

# Promote test → prod
oc create -f promote-to-prod-pipelinerun.yaml
```

## Watching runs

```bash
# Stream logs for the most recent run
tkn pipelinerun logs --last -f -n whats-the-time-pipelines

# List all runs
tkn pipelinerun list -n whats-the-time-pipelines

# Describe a failed task run
oc describe taskrun <name> -n whats-the-time-pipelines

# Clean up completed runs
tkn pipelinerun delete --all -n whats-the-time-pipelines
```

## Deployed environments

| Environment | Namespace | URL | Replicas | ArgoCD sync |
|-------------|-----------|-----|----------|-------------|
| dev | `whats-thetime-dev` | `http://whats-the-time-dev.apps-crc.testing/time` | 1 | Automatic |
| test | `whats-thetime-test` | `http://whats-the-time-test.apps-crc.testing/time` | 1 | Manual |
| prod | `whats-thetime-prod` | `http://whats-the-time.apps-crc.testing/time` | 2 | Manual |

## Related repositories

| Repo | Role |
|------|------|
| `whatsthetime` | .NET 8 application source and Dockerfile |
| `argo-whatsthetime-conf` | Kustomize base/overlays — written by Tekton, read by ArgoCD |
| `whats-the-time-cluster-conf` | ArgoCD Application CRs and namespace definitions |
| `whats-the-time-prereqs` | Ansible playbook — full cluster bootstrap (operators, namespaces, ArgoCD config) |
