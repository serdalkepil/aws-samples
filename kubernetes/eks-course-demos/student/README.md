# EKS course demos: student guides

Follow-along guides for the instructor demos in **Running Containers on Amazon EKS**. While the instructor runs a demo, keep the matching guide open. Each step shows the command, explains every part of it, and tells you what output to expect and what to notice.

You do not have to type anything. The guides are written so you can follow by reading. If you want to try a demo yourself, you need a cluster like the instructor's (see "Running a demo yourself" below).

## How each guide is laid out

| Section | What it gives you |
|---|---|
| **Goal** | The one idea the demo is meant to show |
| **Before you start** | What must already exist (usually the demo cluster) |
| **Steps** | The commands, in the order the instructor runs them |
| **What it does** | A breakdown of each command, flag by flag |
| **You should see** | The expected result, so you can tell it worked |
| **Notice** | The point to take away from that step |
| **Check yourself** | Two questions; answers are folded under the question |
| **Cleanup** | How to remove what the demo created |

## Demo index

| Demo | Module | You will see |
|---|---|---|
| [D1](D1-kubectl-with-multiple-clusters.md) kubectl with multiple clusters | M1 | How kubeconfig, contexts, and namespaces decide where kubectl sends your commands |
| [D2](D2-working-with-aws-fargate.md) Working with AWS Fargate | M2 | The same Pod landing on Fargate or on EC2, depending only on its namespace |
| [D3](D3-deploying-a-cluster-with-eksctl.md) Deploying a cluster with eksctl | M3 | A cluster defined in one YAML file, and what eksctl creates from it |
| [D4](D4-node-groups-and-cluster-autoscaler.md) Node groups and Cluster Autoscaler | M3 | A Bottlerocket node group, then a new node appearing because Pods are Pending |
| [D5](D5-configuring-amazon-ecr.md) Configuring Amazon ECR | M4 | Build, push, scan, and run your own container image on EKS |
| [D6](D6-deploying-applications-with-helm.md) Deploying applications with Helm | M4 | Install, upgrade, roll back, and publish a Helm chart |
| [D7](D7-persistent-storage-with-ebs.md) Persistent storage with EBS | M8 | StorageClass, PVC, and PV; data surviving a Pod; `Retain` keeping the volume |
| [D8](D8-rbac-and-access-entries.md) RBAC and access entries | M9 | Mapping an IAM role to Kubernetes permissions |
| [E1](E1-hpa-and-node-scale-out.md) HPA and node scale-out | M5 | Pods scaling on CPU, then nodes scaling because Pods no longer fit |
| [E2](E2-networkpolicy-default-deny.md) NetworkPolicy default deny | M6 | Blocking all Pod traffic, then allowing exactly one path |
| [E3](E3-container-insights-and-audit-logs.md) Container Insights and audit logs | M7 | Metrics, logs, and the "who did what" audit trail in CloudWatch |
| [E4](E4-eks-pod-identity-vs-irsa.md) EKS Pod Identity vs IRSA | M9 | A Pod using its own IAM role instead of the node's |
| [E5](E5-load-balancing-nlb-and-alb.md) Load balancing: NLB and ALB | M6 | A Service creating an NLB, an Ingress creating an ALB with path routing |

D0 (building the demo cluster the night before) is instructor-only and has no student guide.

## The demo environment

Every demo runs against one shared cluster, **`eks-demo`**, in `us-east-1`. The instructor loads four variables before each demo:

```bash
export CLUSTER=eks-demo
export AWS_REGION=us-east-1
export ACCOUNT=$(aws sts get-caller-identity --query Account --output text)
export REGISTRY=$ACCOUNT.dkr.ecr.$AWS_REGION.amazonaws.com
```

| Variable | Meaning |
|---|---|
| `CLUSTER` | Name of the EKS cluster |
| `AWS_REGION` | Region the cluster lives in |
| `ACCOUNT` | The 12-digit AWS account ID. `$(...)` runs the command inside and pastes its output; `--query Account --output text` extracts just that one field as plain text |
| `REGISTRY` | The address of your private ECR registry (`<account>.dkr.ecr.<region>.amazonaws.com`) |

The instructor also runs `alias k=kubectl`, so you may see `k get pods` in the room. It is the same as `kubectl get pods`.

## Command cheat sheet: flags you will see in every demo

**kubectl**

| You see | It means |
|---|---|
| `-n <name>` / `--namespace <name>` | Run the command in that namespace instead of the current default |
| `-A` / `--all-namespaces` | Look in every namespace |
| `-o wide` | Show extra columns (node name, Pod IP) |
| `-o yaml` / `-o json` | Print the full object |
| `-o jsonpath='{...}'` | Pull out one field, for example `{.spec.nodeName}` |
| `-w` / `--watch` | Keep running and print every change. Press `Ctrl-C` to stop |
| `-l key=value` | Only objects whose label matches (a *label selector*) |
| `-L key` | Add a column showing the value of that label |
| `--` (double dash) | Everything after it is the command to run *inside* the container (`kubectl exec`, `kubectl run`) |
| `apply -f file.yaml` | Create or update whatever the file describes |
| `delete -f file.yaml` | Delete whatever the file describes |
| `--dry-run` | Show what would happen without doing it |

**AWS CLI**

| You see | It means |
|---|---|
| `--query '...'` | Filter the JSON output with a JMESPath expression, so you see only the fields you care about |
| `--output text` | Plain text instead of JSON, handy for putting a value into a shell variable |
| `aws <service> wait ...` | Block until a resource reaches a state (for example "image scan complete") |

**Shell**

| You see | It means |
|---|---|
| `VAR=$(command)` | Run `command` and store its output in `VAR` |
| `a \| b` | Send the output of `a` into `b` |
| `cmd1 && cmd2` | Run `cmd2` only if `cmd1` succeeded |
| `cmd1 \|\| cmd2` | Run `cmd2` only if `cmd1` failed |
| `2>/dev/null` | Hide error messages |
| `cat <<'EOF' ... EOF` | Write several lines to a file in one go |
| `grep -E 'a\|b'` | Show only lines containing `a` or `b` |
| `\` at the end of a line | The command continues on the next line |

## Running a demo yourself

You need:

1. An EKS cluster built from `eks-course-demos/cluster/eks-demo-cluster.yaml` (the instructor's cluster definition; D3 walks through it).
2. `aws` (CLI v2), `kubectl`, `eksctl`, `helm`, and `docker` installed. `eks-prerequisites/install-req-AL2023.sh` installs them on Amazon Linux 2023.
3. The four variables above, set in your shell, and your shell started from the repository's `kubernetes/` folder (the demos use paths relative to it).

Use your own lab account. Do not point these commands at someone else's cluster.

Each guide ends with a **Cleanup** section. Run it when you finish: load balancers, EBS volumes, and node groups keep costing money until they are deleted.

## A word on safety

- The commands in these guides create real AWS resources. Read what a command does (the "What it does" blocks) before you run it in your own account.
- Never paste real credentials, access keys, or tokens into notes or chat.
- If a command fails, read the error message first. Most errors in these demos name the missing piece.
