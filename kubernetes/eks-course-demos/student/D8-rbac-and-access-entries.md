# D8 (student): RBAC and EKS access entries

| | |
|---|---|
| **Module** | M9 |
| **Time** | About 10 minutes |

## Goal

1. Define permissions inside Kubernetes with a **Role** and a **RoleBinding** to a **group**.
2. Test them with impersonation.
3. Connect a real **IAM role** to that group with an **access entry**, and see the difference before and after.
4. Use an AWS-managed **access policy** as the no-YAML alternative.

## Key terms

| Term | Meaning |
|---|---|
| Authentication | Proving who you are. On EKS this is **IAM** |
| Authorization | Deciding what you may do. In the cluster this is **RBAC** |
| Role | A list of allowed actions (verbs) on resources, **inside one namespace** |
| RoleBinding | Gives a Role to subjects: users, groups, or service accounts |
| Group | A Kubernetes group name. It is not an IAM group and exists only as a string |
| Access entry | An EKS API object that maps an IAM principal to Kubernetes groups and/or AWS-managed access policies |
| `aws-auth` ConfigMap | The older way to map IAM to Kubernetes. Deprecated |

## Before you start

The IAM role `EksDemoDev` exists. It can be assumed from your account, but it has no access to the cluster yet.

## Steps

### 1. Role and RoleBinding

```bash
cat eks-course-demos/d8-rbac/dev-rbac.yaml
kubectl apply -f eks-course-demos/d8-rbac/dev-rbac.yaml
kubectl -n dev get role,rolebinding
```

The file (shortened):

```yaml
apiVersion: v1
kind: Namespace
metadata: { name: dev }
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata: { name: pod-manager, namespace: dev }
rules:
  - apiGroups: [""]                          # "" = the core API group
    resources: ["pods", "pods/log"]
    verbs: ["get", "list", "watch", "create", "delete"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata: { name: dev-team-pod-manager, namespace: dev }
subjects:
  - kind: Group
    name: dev-team                           # a Kubernetes group, not an IAM group
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-manager
  apiGroup: rbac.authorization.k8s.io
```

**Notice**

- The Role only covers `pods` (and their logs) in the namespace `dev`.
- The RoleBinding's subject is the **group** `dev-team`. Nothing in IAM has that name.

### 2. Test RBAC alone with impersonation

```bash
kubectl auth can-i create pods        -n dev     --as jane --as-group dev-team
kubectl auth can-i create pods        -n default --as jane --as-group dev-team
kubectl auth can-i delete deployments -n dev     --as jane --as-group dev-team
kubectl auth can-i --list -n dev --as jane --as-group dev-team | head
```

**What it does**

- `kubectl auth can-i VERB RESOURCE` asks the API server whether an action would be allowed.
- `--as jane --as-group dev-team` makes the question be asked **as if** you were user `jane` in group `dev-team`. (You can do this because you are cluster admin.)
- `--list` prints everything that identity may do in that namespace.

**You should see** `yes` for creating Pods in `dev`, and `no` for the other two.

**Notice:** RBAC works. But no real person is in `dev-team` yet. Kubernetes does not store users. Something must map an AWS identity to that group.

### 3. Before: the IAM role cannot get in

```bash
aws eks update-kubeconfig --name $CLUSTER --region $AWS_REGION --alias dev-user --user-alias dev-user \
  --role-arn arn:aws:iam::$ACCOUNT:role/EksDemoDev
kubectl config use-context demo
kubectl --context dev-user get pods -n dev
```

**What it does**

- `update-kubeconfig --role-arn ...` makes a new context `dev-user` that authenticates as the `EksDemoDev` role (see D1, step 6).
- `--user-alias dev-user` keeps the new user entry separate. Without it, the command would overwrite the user that the admin context `demo` uses.
- `use-context demo` switches back to admin, because `update-kubeconfig` switched to the new context.
- `--context dev-user` runs only this one command as the role.

**You should see** `error: You must be logged in to the server (Unauthorized)`.

### 4. The old way, for recognition only

```bash
kubectl -n kube-system get configmap aws-auth -o yaml 2>/dev/null \
  || echo "No aws-auth ConfigMap: this cluster's node groups use access entries"
aws eks describe-cluster --name $CLUSTER --query cluster.accessConfig
```

**What it does** looks for the `aws-auth` ConfigMap, and prints the cluster's authentication mode. This cluster uses `API_AND_CONFIG_MAP`, which accepts both methods.

**Notice:** on older clusters you edited that ConfigMap by hand. A YAML typo could lock everyone out, and the change did not appear in CloudTrail. AWS deprecated it. The replacement is an AWS API: access entries.

### 5. The modern way: an access entry

```bash
aws eks create-access-entry --cluster-name $CLUSTER \
  --principal-arn arn:aws:iam::$ACCOUNT:role/EksDemoDev \
  --kubernetes-groups dev-team
aws eks list-access-entries --cluster-name $CLUSTER
aws eks describe-access-entry --cluster-name $CLUSTER --principal-arn arn:aws:iam::$ACCOUNT:role/EksDemoDev
```

**What it does**

- `create-access-entry` lets that IAM role into the cluster. `--kubernetes-groups dev-team` puts it in the Kubernetes group `dev-team`, so the RoleBinding from step 1 now applies to it.
- `list-access-entries` and `describe-access-entry` show the result.

### 6. After: same commands as step 3

```bash
kubectl --context dev-user get pods -n dev
kubectl --context dev-user run test --image=public.ecr.aws/nginx/nginx:stable -n dev
kubectl --context dev-user get pods -n default
kubectl --context dev-user get nodes
kubectl --context dev-user auth whoami
```

**You should see**

| Command | Result |
|---|---|
| `get pods -n dev` | Allowed (empty list) |
| `run test ... -n dev` | Allowed (create is in the Role) |
| `get pods -n default` | `Forbidden` (the Role covers only `dev`) |
| `get nodes` | `Forbidden` (nodes are cluster-wide, not in the Role) |
| `auth whoami` | The assumed-role ARN and the group `dev-team` |

**Notice:** authentication is **IAM** (the role), authorization is **RBAC** (the group binding). The access entry is the bridge, and it is an API call, so it shows in CloudTrail and can be managed with Terraform or CloudFormation.

### 7. The no-YAML alternative: an AWS-managed access policy

```bash
aws eks associate-access-policy --cluster-name $CLUSTER \
  --principal-arn arn:aws:iam::$ACCOUNT:role/EksDemoDev \
  --policy-arn arn:aws:eks::aws:cluster-access-policy/AmazonEKSViewPolicy \
  --access-scope type=namespace,namespaces=default
aws eks list-associated-access-policies --cluster-name $CLUSTER --principal-arn arn:aws:iam::$ACCOUNT:role/EksDemoDev
kubectl --context dev-user get pods -n default
kubectl --context dev-user auth can-i delete pods -n default
```

**What it does**

- `associate-access-policy` attaches a ready-made permission set to the access entry. `AmazonEKSViewPolicy` is read-only.
- `--access-scope type=namespace,namespaces=default` limits it to the `default` namespace. (`type=cluster` would cover everything.)
- The last two commands test it.

**You should see** `get pods -n default` now allowed, and `can-i delete pods` answering `no` (view only).

**Notice:** AWS provides managed policies for the common levels (cluster admin, admin, edit, view), scoped to the cluster or to namespaces. Use groups with your own RBAC when you need custom rules, like the `pod-manager` Role.

### 8. Who is cluster admin?

```bash
aws eks list-access-entries --cluster-name $CLUSTER
aws eks list-associated-access-policies --cluster-name $CLUSTER \
  --principal-arn $(aws sts get-caller-identity --query Arn --output text | sed 's#assumed-role/\([^/]*\)/.*#role/\1#; s#:sts:#:iam:#')
```

**What it does** lists all access entries, then lists the policies on the entry for *your own* identity. The `sed` command turns your session ARN (`arn:aws:sts::...:assumed-role/NAME/session`) into the role ARN (`arn:aws:iam::...:role/NAME`), which is the format `--principal-arn` expects.

**Notice:** the person who created the cluster has a visible access entry with `AmazonEKSClusterAdminPolicy`. With `aws-auth`, that creator admin was invisible. Access entries remove the need for the special `system:masters` group.

## Check yourself

1. The Role says `dev-team` can create Pods in `dev`. Why could `EksDemoDev` not do it before step 5?
   <details><summary>Answer</summary>IAM authenticated it, but the cluster had no access entry mapping the role to a Kubernetes group, so the cluster did not accept the identity.</details>
2. What is the difference between the group binding in step 1 and the access policy in step 7?
   <details><summary>Answer</summary>The group binding uses RBAC rules you write yourself. The access policy is an AWS-managed permission set attached through the EKS API, with no RBAC YAML to maintain.</details>

## Cleanup

```bash
kubectl config use-context demo
aws eks delete-access-entry --cluster-name $CLUSTER --principal-arn arn:aws:iam::$ACCOUNT:role/EksDemoDev
kubectl delete -f eks-course-demos/d8-rbac/dev-rbac.yaml
kubectl config delete-context dev-user; kubectl config delete-user dev-user
```

- Deleting the access entry also removes its associated policies.
- Deleting the manifest removes the `dev` namespace, the Role, and the RoleBinding (and the `test` Pod).
