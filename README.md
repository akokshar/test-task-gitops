# test-task-gitops

GitOps repo for Argo CD: it deploys the `lab-test` EKS cluster (us-east-1).

## Layout

```
apps/apps.yaml                     root ApplicationSet (apply to the argocd namespace)
apps/us-east-1/lab-test/<group>/<app>/
  appspec.yaml                     optional: extra Application settings (e.g. a Helm source)
  values.yaml                      Helm values, used when appspec.yaml defines `helm:`
  *.yaml                           plain manifests, synced as-is
charts/test-task-service/          Helm chart for the test service
.github/                           deploy and app-status workflows
```

## How it works

`apps/apps.yaml` creates one Argo CD Application, named `<group>-<app>`, for each `<group>/<app>` directory on `main`.

If `appspec.yaml` has a `helm:` block, the Application also installs that chart with the directory's `values.yaml`. The chart comes from either:
- `repoURL` + `chart` + `targetRevision`: an external chart repo, or
- `repoURL` + `path`: a chart in this repo.

Applications sync automatically into the namespace `<app>`, which is created if missing.

## Apps

| Application | What it deploys |
|---|---|
| `cluster-aws-load-balancer` | AWS Load Balancer Controller (eks-charts, 1.12.0) |
| `cluster-external-secrets` | `ClusterSecretStore` for AWS Secrets Manager |
| `services-test-task-service` | `charts/test-task-service`: ECR image, DB credentials from Secrets Manager, ALB ingress, 2 replicas spread across zones |

## Workflows

- **deploy**: sets `image.tag` in `apps/us-east-1/lab-test/services/<service>/values.yaml` and pushes the change to `main`. It can be called from other repos (needs `GITOPS_REPO_TOKEN`).
- **app-status**: reports an Argo CD Application's status and can trigger a sync and wait for it (needs `ARGOCD_CI_TOKEN`).

## Useful commands

```sh
helm lint charts/test-task-service
helm template test charts/test-task-service -f apps/us-east-1/lab-test/services/test-task-service/values.yaml
argocd appset generate apps/apps.yaml -o yaml
```
