# kafka-acls-gitops

Test repo: manage Kafka ACLs with ArgoCD.

| File | What it is |
|------|------------|
| [`acls/acls.csv`](./acls/acls.csv) | The list of ACLs. This is the file you edit |
| [`acls/values.yaml`](./acls/values.yaml) | The settings of the Job: image, Kafka address, protected users, delete limit |
| [`acls/templates/acl-configmap.yaml`](./acls/templates/acl-configmap.yaml) | Builds the ConfigMap from `acls.csv` |
| [`acls/templates/acl-job.yaml`](./acls/templates/acl-job.yaml) | The Job that makes Kafka match the list. ArgoCD runs it on every sync |
| [`acls/Chart.yaml`](./acls/Chart.yaml) | Tells ArgoCD that `acls/` is a Helm chart. You don't need Helm yourself |
| [`argocd-app.yaml`](./argocd-app.yaml) | The ArgoCD Application. Apply it once by hand |

**NOTE: the Job deletes every user ACL that isn't in the list.** It never touches the ACLs of `sr`, `connect`, `c3` and `flink`.

This repo is public. Don't put passwords in it.

## Setup

```bash
oc apply -f argocd-app.yaml
oc get application kafka-acls -n openshift-gitops
```

## Settings

Change them in `acls/values.yaml` and push. For another cluster, add a file with only the differences, for example `acls/values-prod.yaml`, and list it in that cluster's `argocd-app.yaml`:

```yaml
    path: acls
    helm:
      valueFiles:
        - values.yaml
        - values-prod.yaml
```

## Change the ACLs

1. Edit `acls/acls.csv`, one ACL per line:
   ```
   user,type,name,pattern,ops
   user1,topic,orders,literal,read|describe
   ```
2. See what would change:
   ```bash
   oc exec -i -n confluent acl-helper-0 -- manage-acls -q --plan sync /dev/stdin < acls/acls.csv
   ```
3. Push to `main`. ArgoCD checks the repo every few minutes. To start at once, press **Refresh** in its UI.
4. Check the result:
   ```bash
   oc logs job/kafka-acls -n confluent
   ```
