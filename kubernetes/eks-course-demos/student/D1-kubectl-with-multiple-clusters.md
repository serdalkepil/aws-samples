# D1 (student): kubectl with more than one cluster

| | |
|---|---|
| **Module** | M1 |
| **Time** | About 8 minutes |

## Goal

kubectl does not "know" any cluster. It reads a **kubeconfig** file. Inside that file, a **context** is a bundle of three things: a **cluster**, a **user** (how to authenticate), and a default **namespace**. Switching context means switching cluster, identity, or namespace.

## Key terms

| Term | Meaning |
|---|---|
| kubeconfig | A YAML file (default `~/.kube/config`) that tells kubectl where clusters are and how to log in |
| context | A named combination of cluster + user + namespace |
| current context | The context kubectl uses right now |
| namespace | A named partition inside a cluster. Commands default to the `default` namespace unless the context says otherwise |

## Before you start

The demo cluster `eks-demo` exists and your shell has the variables from the [README](README.md).

## Steps

### 1. See what kubectl is using right now

```bash
kubectl config get-contexts
kubectl config current-context
kubectl config view --minify
```

**What it does**

- `kubectl config get-contexts` lists every context in your kubeconfig. The row with `*` is the current one.
- `kubectl config current-context` prints only the name of the current context.
- `kubectl config view` prints the whole kubeconfig. `--minify` trims it to just the entries the current context uses.

**You should see** three blocks in the `view` output:

| Block | What is in it |
|---|---|
| `clusters` | The API server address and its certificate authority |
| `users` | An `exec` section that runs `aws eks get-token` |
| `contexts` | The pair of the two above, plus a namespace |

**Notice:** kubectl logs in with your **IAM** identity (through `aws eks get-token`). What you may do inside the cluster is decided later by Kubernetes **RBAC**. Authentication and authorization are two separate systems. You will meet that split again in D8.

### 2. Add the cluster under a friendly name

```bash
aws eks update-kubeconfig --name $CLUSTER --region $AWS_REGION --alias demo
kubectl config get-contexts
```

**What it does**

- `aws eks update-kubeconfig` asks EKS for the cluster's endpoint and certificate, then writes a cluster, user, and context entry into `~/.kube/config`.
- `--name $CLUSTER` picks the cluster. `--region $AWS_REGION` says where it is.
- `--alias demo` names the new context `demo`. Without it, the name would be the long cluster ARN.

**You should see** a context called `demo`, now marked current.

### 3. Create a second context with a different default namespace

```bash
kubectl create namespace team-a
kubectl config set-context demo-team-a \
  --cluster "$(kubectl config view --minify -o jsonpath='{.clusters[0].name}')" \
  --user    "$(kubectl config view --minify -o jsonpath='{.users[0].name}')" \
  --namespace team-a
kubectl config get-contexts
```

**What it does**

- `kubectl create namespace team-a` makes a new namespace in the cluster.
- `kubectl config set-context demo-team-a` creates (or edits) a context with that name. It only changes your local kubeconfig file. Nothing changes in the cluster.
- `--cluster` and `--user` reuse the entries from the current context. The `$(...)` parts ask kubectl for those names with `-o jsonpath`, so nothing has to be typed by hand.
- `--namespace team-a` is the part that is different: the default namespace for this context.

**You should see** two contexts, `demo` and `demo-team-a`, that point at the same cluster.

### 4. Switch and see the difference

```bash
kubectl config use-context demo-team-a
kubectl run hello --image=public.ecr.aws/nginx/nginx:stable
kubectl get pods                      # hello is here

kubectl config use-context demo
kubectl get pods                      # empty: default namespace
kubectl get pods -n team-a            # hello again
```

**What it does**

- `kubectl config use-context NAME` sets the current context (written to your kubeconfig).
- `kubectl run hello --image=...` creates one Pod named `hello` running an nginx image from ECR Public. No namespace flag, so it goes into the context's namespace, `team-a`.
- `kubectl get pods` lists Pods in the current context's default namespace.
- `-n team-a` overrides the namespace for one command.

**Check:** same cluster, same user. What changed? Only the default namespace stored in the context.

### 5. Separate kubeconfig files and the `KUBECONFIG` variable

```bash
aws eks update-kubeconfig --name $CLUSTER --region $AWS_REGION \
  --kubeconfig ~/.kube/eks-demo.yaml --alias demo-file

KUBECONFIG=~/.kube/eks-demo.yaml kubectl config get-contexts
export KUBECONFIG=~/.kube/config:~/.kube/eks-demo.yaml
kubectl config get-contexts
unset KUBECONFIG
```

**What it does**

- `--kubeconfig ~/.kube/eks-demo.yaml` writes the entries into a separate file instead of `~/.kube/config`.
- `KUBECONFIG=file kubectl ...` (variable in front of the command) applies to that one command only. kubectl reads only that file, so only `demo-file` is listed.
- `export KUBECONFIG=a:b` sets the variable for the whole shell. A colon-separated list makes kubectl **merge** the files, so you see every context.
- `unset KUBECONFIG` goes back to the default file.

**Notice:** teams with many clusters keep one file per cluster and merge them this way, or use tools such as kubectx. The mechanism underneath is always the same.

### 6. (Optional) A context with a different identity

```bash
aws eks update-kubeconfig --name $CLUSTER --region $AWS_REGION --alias as-dev --user-alias as-dev \
  --role-arn arn:aws:iam::$ACCOUNT:role/EksDemoDev
kubectl --context as-dev get pods -A
# error: You must be logged in to the server (Unauthorized)
kubectl config use-context demo
```

**What it does**

- `--role-arn` tells `aws eks get-token` to assume that IAM role before it requests a token. kubectl will authenticate as the role, not as you.
- `--user-alias as-dev` gives the new user entry its own name. Without it, the new entry would replace the one the `demo` context uses, and your admin context would silently become `EksDemoDev`.
- `kubectl --context as-dev ...` runs one command with a different context, without switching.
- `-A` means all namespaces.

**You should see** `Unauthorized`. That is expected here. IAM gave the role a token, but the role has no access entry in the cluster yet. D8 fixes that.

## Check yourself

1. What are the three things a context bundles together?
   <details><summary>Answer</summary>A cluster, a user, and a namespace.</details>
2. You run `kubectl get pods` and see nothing, but the Pods exist. What is the most likely reason?
   <details><summary>Answer</summary>They are in a different namespace from your context's default. Try <code>-n &lt;namespace&gt;</code> or <code>-A</code>.</details>

## Cleanup

```bash
kubectl delete namespace team-a
kubectl config delete-context demo-team-a
kubectl config delete-context as-dev 2>/dev/null; kubectl config delete-user as-dev 2>/dev/null
rm -f ~/.kube/eks-demo.yaml
kubectl config use-context demo
```

- Deleting the namespace also deletes the `hello` Pod inside it.
- `delete-context` and `delete-user` only edit your local kubeconfig.
- `2>/dev/null` hides the error if you skipped the optional step 6.
