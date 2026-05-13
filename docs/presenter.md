# Presenter Notes — Fresh CRC Deployment

Key things to have to hand when deploying from scratch against a fresh CRC cluster.

---

## 1. Export credentials before running the playbook

```bash
export CRC_PASSWORD=$(crc console --credentials -o json | jq -r '.clusterConfig.adminCredentials.password')
export GITEA_PASSWORD='Bl@ckm00r'
```

## 2. Run the bootstrap playbook

```bash
cd whats-the-time-prereqs
ansible-playbook whatsthetime-platform-standup.yaml
```

## 3. Apply pipeline secrets

Secrets are not part of the bootstrap playbook — apply them manually before the first pipeline run:

```bash
cd whats-the-time-pipeline
oc apply -f whats-the-time-secret.yaml
```

## 4. Apply pipeline definitions

```bash
oc apply -f whats-the-time-pipeline.yaml
oc apply -f promote-to-test-pipeline.yaml
oc apply -f promote-to-prod-pipeline.yaml
```

## 5. Trigger the first build

> Use `oc create` not `oc apply` — `generateName` is incompatible with apply.

```bash
oc create -f whats-the-time-pipelinerun.yaml
```

Watch the logs:

```bash
tkn pipelinerun logs --last -f -n whats-the-time-pipelines
```

The first run pulls the .NET 8 base images from Red Hat — this takes a few minutes. Subsequent runs are significantly faster once the layer cache is warm.

## 6. Verify dev is live

```bash
curl http://whats-the-time-dev.apps-crc.testing/time
```

## 7. Promote to test and sync

```bash
oc create -f promote-to-test-pipelinerun.yaml

oc patch application whats-the-time-test -n openshift-gitops \
  --type merge -p '{"operation":{"sync":{"syncStrategy":{"apply":{"force":false}}}}}'

curl http://whats-the-time-test.apps-crc.testing/time
```

## 8. Promote to prod and sync

```bash
oc create -f promote-to-prod-pipelinerun.yaml

oc patch application whats-the-time-prod -n openshift-gitops \
  --type merge -p '{"operation":{"sync":{"syncStrategy":{"apply":{"force":false}}}}}'

curl http://whats-the-time.apps-crc.testing/time
```

## 9. ArgoCD console

```bash
# Get the URL
oc get route openshift-gitops-server -n openshift-gitops -o jsonpath='{.spec.host}'
```

Log in via **"Log In Via OpenShift"** using `kubeadmin` credentials.
