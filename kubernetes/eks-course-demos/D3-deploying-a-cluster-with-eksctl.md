# D3 (student): Deploying a cluster with eksctl

| | |
|---|---|
| **Module** | M3 |
| **Time** | About 8 minutes |

## Goal

See what `eksctl` does by default, and see that a cluster definition is a **declarative file** that belongs in Git.

The instructor does **not** create a cluster live, because it takes 15 to 20 minutes. You will see the config, a dry run, and the cluster that was built the night before from the same file.

## Key terms

| Term | Meaning |
|---|---|
| eksctl | A command-line tool that creates and manages EKS clusters. It generates CloudFormation stacks behind the scenes |
| ClusterConfig | The eksctl YAML file format (`apiVersion: eksctl.io/v1alpha5`) |
| Dry run | Run the command and print the resulting configuration, creating nothing |
| Access entry | The EKS API way to grant an IAM identity access to the cluster (D8 covers it) |

## Steps

### 1. How the tools get installed (read only)

```bash
sed -n '/step 6/,/eksctl installation completed/p' eks-prerequisites/install-req-AL2023.sh
```

**What it does** `sed -n '/A/,/B/p'` prints only the lines from the first line matching `A` to the next line matching `B`. Here it shows the eksctl part of the install script, without running it.

**Notice:** the download comes from `github.com/eksctl-io/eksctl`, and the script verifies a checksum before installing. Some older material still shows the previous `weaveworks` location.

### 2. The one-command version, as a dry run

```bash
eksctl create cluster --name preview --region $AWS_REGION --dry-run | less
```

**What it does**

- `eksctl create cluster --name preview --region ...` is the simplest way to create a cluster.
- `--dry-run` prints the full configuration eksctl *would* use, and creates nothing.
- `| less` lets you scroll. Press `q` to quit.

**You should see** the defaults filled in:

- A new VPC `192.168.0.0/16` with public and private subnets.
- A managed node group (`m5.large` by default).
- IAM roles.
- `accessConfig.authenticationMode: API_AND_CONFIG_MAP`.
- The Kubernetes version.

**Notice:** every default is now written down. That written-down version is what you would commit to Git.

### 3. The file the course uses

```bash
less eks-course-demos/cluster/eks-demo-cluster.yaml
```

Read it top to bottom:

| Section | What it does |
|---|---|
| `metadata` | Cluster name, Region, Kubernetes version. You choose the minor version, so you also choose when to upgrade |
| `accessConfig` | Turns on access entries and the older `aws-auth` ConfigMap together. Module 9 explains why |
| `iam.withOIDC` | Creates an OIDC provider so IAM roles for service accounts (IRSA) work. Module 9 again |
| `vpc` | The default eksctl VPC with one NAT gateway. The API endpoint is reachable publicly and privately |
| `addons` | VPC CNI (with NetworkPolicy enabled), CoreDNS, kube-proxy, Pod Identity agent, EBS CSI driver, metrics-server. These are EKS add-ons |
| `managedNodeGroups` | Two `t3.medium` nodes on Amazon Linux 2023 in private subnets, with tags that Cluster Autoscaler uses to find the group |
| `fargateProfiles` | Pods in namespace `fargate-demo` run on Fargate (that was D2) |
| `cloudWatch` | Sends control-plane logs (`api`, `audit`, `authenticator`) to CloudWatch (Module 7) |

A short excerpt:

```yaml
apiVersion: eksctl.io/v1alpha5
kind: ClusterConfig
metadata:
  name: eks-demo
  region: us-east-1
  version: "1.35"
managedNodeGroups:
  - name: mng-default
    instanceType: t3.medium
    minSize: 2
    desiredCapacity: 2
    maxSize: 5
    privateNetworking: true
```

### 4. Validate the file

```bash
eksctl create cluster -f eks-course-demos/cluster/eks-demo-cluster.yaml --dry-run | head -30
```

**What it does**

- `-f file` takes the cluster definition from a file instead of command-line flags.
- `--dry-run` checks and expands it without creating anything.
- `| head -30` shows only the first 30 lines.

**Notice:** if the file has a mistake (a wrong field name, a version eksctl does not know), this is where you find out, before any money is spent.

### 5. See what the real create produced

```bash
aws cloudformation list-stacks --stack-status-filter CREATE_COMPLETE \
  --query "StackSummaries[?starts_with(StackName,'eksctl-eks-demo')].StackName"

eksctl get cluster --name $CLUSTER --region $AWS_REGION
eksctl get nodegroup --cluster $CLUSTER --region $AWS_REGION
kubectl get nodes
```

**What it does**

- `aws cloudformation list-stacks --stack-status-filter CREATE_COMPLETE` lists finished stacks.
- The `--query` expression keeps only stack names that start with `eksctl-eks-demo`.
- `eksctl get cluster` and `eksctl get nodegroup` show what eksctl manages.
- `kubectl get nodes` confirms the nodes joined the cluster.

**You should see** stacks such as:

```text
eksctl-eks-demo-cluster
eksctl-eks-demo-nodegroup-mng-default
```

plus a few add-on and Fargate stacks.

**Console tour:** CloudFormation → the cluster stack → **Resources** tab (VPC, subnets, roles). Then EKS → `eks-demo` → Overview, Compute, Add-ons, **Access**.

**Notice:** eksctl is a CloudFormation generator with good defaults: one stack for the control plane and one per node group.

### 6. Where this goes at work

In class you use eksctl. In real projects the same cluster is usually defined with Terraform or CDK (often with EKS Blueprints) and reviewed like application code.

## Check yourself

1. What does `--dry-run` change in your AWS account?
   <details><summary>Answer</summary>Nothing. It only prints the configuration eksctl would use.</details>
2. Why keep the cluster definition in a file instead of typing flags?
   <details><summary>Answer</summary>The file can be reviewed, versioned in Git, and re-applied to get the same cluster. Flags leave defaults implicit.</details>

## Cleanup

Nothing to clean up. A dry run creates nothing, and the cluster is shared for the whole course.
