# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Purpose

Tekton `Pipeline` definition for building and deploying the `whats-the-time` .NET 8 service. This is one component of the `tekton-lab` learning environment; see sibling directories for the application code, cluster prerequisites, and ArgoCD delivery config.

## Instructions
Build out a tekton pipeline using the cluster tasks provided via openshift pipelines, to build the code found at the follow git repo: http://192.168.1.81:3000/guser/whatsthetime.git
You will need to add git authentication secrets guser/Bl@ckm00r
Build using a suitable.net ubi base image, and once created then push the image to quay.io
using the robot account: 9OJKJCAQP8D2LU0A89RR5BJ0CJL5Q2R19CYLF8U0N7MPPZYR2CJ6ISYJQYIO23W8 this should be included as a secret.
which you will find as whats-the-time-secret.yaml

Can you now please create a kustomize based set of configurations to deploy this image into dev, test, production ultimately using argoCD and expose the service via 'oc expose'.





## Environment

- **Cluster:** CRC (CodeReady Containers / OpenShift Local) running locally
- **Operator:** OpenShift Pipelines (Tekton) — installed via `../../pre-reqs/whatsthetime-platform-standup.yaml`
- **CLIs:** `oc` (OpenShift CLI), `tkn` (Tekton CLI)
- **Image registry:** `https://martin.quay.io/martins/whatsthetime`

## Connect to the cluster

```bash
export CRC_PASSWORD=$(crc console --credentials -o json | jq -r '.clusterConfig.adminCredentials.password')
oc login https://api.crc.testing:6443 --username=kubeadmin --password=$CRC_PASSWORD --insecure-skip-tls-verify=true
```

## Apply and run the pipeline

```bash
# Apply (or update) the pipeline definition
oc apply -f whats-the-time-pipeline.yaml

# Trigger a pipeline run (fill in param values as needed)
tkn pipeline start whats-the-time-pipeline --showlog -n <namespace>

# List pipeline runs
tkn pipelinerun list -n <namespace>

# Watch a run
oc get pipelineruns -w -n <namespace>

# Stream logs for a task run
tkn taskrun logs <name> -f -n <namespace>

# Describe a failed task run
oc describe taskrun <name> -n <namespace>

# Clean up all runs before re-running
tkn pipelinerun delete --all -n <namespace>
```

## Sibling directories

| Directory | Role |
|-----------|------|
| `../../pre-reqs` | Ansible playbook — installs OpenShift Pipelines operator via OLM |
| `../../pre-reqs-clusterconf` | Cluster-level resources: namespaces, ServiceAccounts, RBAC, PVCs, shared Tasks |
| `../../lab-1-whats-the-time` | .NET 8 source and Dockerfile for the application this pipeline builds |
| `../../argo-whatsthetime-conf` | Kustomize base/overlays — GitOps config repo watched by ArgoCD |

## Resource conventions

- Use `oc apply -f` (declarative); avoid `oc create` for repeatable resources.
- Namespace all namespaced resources explicitly — do not rely on the active `oc project`.
- The pipeline definition lives in `whats-the-time-pipeline.yaml`; cluster-level shared Tasks belong in `../../pre-reqs-clusterconf`, not here.
