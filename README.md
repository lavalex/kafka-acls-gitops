# kafka-acls-gitops

Test repo: manage Kafka ACLs with ArgoCD.

| File | What it is |
|------|------------|
| [`acls/acl-configmap.yaml`](./acls/acl-configmap.yaml) | The list of ACLs. This is the only file you edit |
| [`acls/acl-job.yaml`](./acls/acl-job.yaml) | The Job that makes Kafka match the list. ArgoCD runs it on every sync |
| [`argocd-app.yaml`](./argocd-app.yaml) | The ArgoCD Application. Apply it once by hand |

**NOTE: the Job deletes every user ACL that isn't in the list.** It never touches the ACLs of `sr`, `connect`, `c3` and `flink`.

This repo is public. Don't put passwords in it.

## Setup

```bash
oc apply -f argocd-app.yaml
oc get application kafka-acls -n openshift-gitops
```

## Change the ACLs

1. Edit the list in `acls/acl-configmap.yaml`, one ACL per line:
   ```
   user,type,name,pattern,ops
   user1,topic,orders,literal,read|describe
   ```
2. Push to `main`. ArgoCD checks the repo every few minutes. To start at once, press **Refresh** in its UI.
3. Check the result:
   ```bash
   oc logs job/kafka-acls -n confluent
   ```
