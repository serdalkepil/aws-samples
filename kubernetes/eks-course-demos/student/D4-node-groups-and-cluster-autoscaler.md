# D4 (student): Node groups and Cluster Autoscaler

| | |
|---|---|
| **Module** | M3 (Part B may be shown in M5) |
| **Time** | Part A about 8 minutes, Part B about 7 minutes |

## Goal

- **Part A:** look at the IAM role your worker nodes use, and add a second managed node group running **Bottlerocket**.
- **Part B:** install the **Cluster Autoscaler**, create Pods that do not fit, and watch it add a node. Its AWS permissions come from **EKS Pod Identity**.

## Key terms

| Term | Meaning |
|---|---|
| Managed node group | EC2 worker nodes that EKS creates and updates for you, backed by an Auto Scaling group (ASG) |
| Node IAM role | The role worker nodes use to join the cluster and pull images from ECR |
| Bottlerocket | An open-source, container-only Linux from AWS: no package manager, updated as whole images |
| Cluster Autoscaler (CA) | A controller that raises an ASG's desired size when Pods are `Pending` for lack of room, and lowers it when nodes sit idle |
| Pod Identity association | An EKS API object: "this service account in this namespace gets this IAM role" |
| Pending Pod | A Pod the scheduler cannot place on any node yet |

## Part A: Kubeconfig, node role, Bottlerocket node group

### A1. Point kubectl at the cluster

```bash
aws eks update-kubeconfig --name $CLUSTER --region $AWS_REGION --alias demo
kubectl get nodes -o wide
```

**What it does** writes the kubeconfig entry (see D1) and lists the nodes with extra columns such as OS image and internal IP.

### A2. The node IAM role that eksctl created

```bash
NODE_ROLE=$(aws eks describe-nodegroup --cluster-name $CLUSTER --nodegroup-name mng-default \
  --query 'nodegroup.nodeRole' --output text | awk -F/ '{print $NF}')
aws iam list-attached-role-policies --role-name $NODE_ROLE --query 'AttachedPolicies[].PolicyName'
aws eks list-access-entries --cluster-name $CLUSTER
```

**What it does**

- `aws eks describe-nodegroup ... --query 'nodegroup.nodeRole' --output text` returns the role ARN as plain text.
- `awk -F/ '{print $NF}'` splits that text on `/` and prints the last piece, which is the role name. The result goes into `NODE_ROLE`.
- `aws iam list-attached-role-policies` lists the managed policies on that role. `[].PolicyName` keeps just the names.
- `aws eks list-access-entries` shows which IAM identities can reach the cluster.

**You should see** policies such as `AmazonEKSWorkerNodePolicy`, `AmazonEC2ContainerRegistryReadOnly` (or `...PullOnly`), `AmazonEKS_CNI_Policy`, and `AmazonSSMManagedInstanceCore`. In the access entries list, the node role appears with type `EC2_LINUX`.

**Notice:** this is how the kubelet registers the node and how nodes pull images from ECR. Pods on a node can also reach this role through the instance metadata service unless you block it. Module 9 shows how Pod Identity fixes that.

### A3. Add a Bottlerocket node group (takes 3 to 4 minutes)

```bash
eksctl create nodegroup --cluster $CLUSTER --region $AWS_REGION --name mng-bottlerocket \
  --node-type t3.medium --nodes 1 --nodes-min 1 --nodes-max 2 \
  --node-ami-family Bottlerocket --node-private-networking
```

**What it does**

| Flag | Meaning |
|---|---|
| `--name mng-bottlerocket` | Name of the new node group |
| `--node-type t3.medium` | EC2 instance type |
| `--nodes 1 --nodes-min 1 --nodes-max 2` | Start with 1 node, allow 1 to 2 |
| `--node-ami-family Bottlerocket` | Use the Bottlerocket AMI instead of Amazon Linux |
| `--node-private-networking` | Put the nodes in private subnets |

While it runs, open **EC2 → Auto Scaling groups**. A new `eks-mng-bottlerocket-...` group appears. A managed node group is backed by an ASG.

```bash
kubectl get nodes -L eks.amazonaws.com/nodegroup -o wide
```

**You should see** a new node whose `OS-IMAGE` says `Bottlerocket OS ...`, and the `NODEGROUP` column showing which group each node belongs to.

## Part B: Cluster Autoscaler with Pod Identity

### B1. The IAM policy for EC2 Auto Scaling

```bash
cat eks-course-demos/d4-cluster-autoscaler/ca-policy.json
POLICY_ARN=$(aws iam create-policy --policy-name EksDemoClusterAutoscaler \
  --policy-document file://eks-course-demos/d4-cluster-autoscaler/ca-policy.json \
  --query Policy.Arn --output text 2>/dev/null || echo arn:aws:iam::$ACCOUNT:policy/EksDemoClusterAutoscaler)
echo $POLICY_ARN
```

**What it does**

- `cat` shows the policy. `create-policy` creates it from that file (`file://` means "read from this path").
- `--query Policy.Arn --output text` returns just the ARN for the new policy.
- `2>/dev/null || echo ...` handles a policy that already exists: the create fails quietly, and the ARN is built by hand instead.

**Notice, in the JSON:**

- The first statement allows read-only `Describe*` calls on `*`.
- The second statement allows the write actions (`SetDesiredCapacity`, `TerminateInstanceInAutoScalingGroup`) only on resources tagged `k8s.io/cluster-autoscaler/eks-demo: owned`. That is least privilege: CA can only resize ASGs that belong to this cluster.

### B2. Give the autoscaler's service account that policy

```bash
eksctl create podidentityassociation --cluster $CLUSTER --region $AWS_REGION \
  --namespace kube-system --service-account-name cluster-autoscaler \
  --permission-policy-arns $POLICY_ARN
aws eks list-pod-identity-associations --cluster-name $CLUSTER
```

**What it does**

- `eksctl create podidentityassociation` creates an IAM role (with the right trust policy) holding the policy you pass, and links it to the service account `cluster-autoscaler` in `kube-system`.
- `aws eks list-pod-identity-associations` lists all such links in the cluster.

**Notice:** no OIDC provider and no hand-edited trust policy. One association maps namespace + service account to a role.

### B3. Install Cluster Autoscaler with Helm

```bash
helm repo add autoscaler https://kubernetes.github.io/autoscaler && helm repo update autoscaler
helm upgrade --install cluster-autoscaler autoscaler/cluster-autoscaler -n kube-system \
  --set autoDiscovery.clusterName=$CLUSTER --set awsRegion=$AWS_REGION \
  --set rbac.serviceAccount.name=cluster-autoscaler
CA_DEPLOY=$(kubectl -n kube-system get deploy -o name | grep cluster-autoscaler)
kubectl -n kube-system rollout status $CA_DEPLOY
kubectl -n kube-system logs $CA_DEPLOY | grep -i -m5 'asg\|node group'
```

**What it does**

| Part | Meaning |
|---|---|
| `helm repo add NAME URL` | Register a chart repository under a local name |
| `helm repo update autoscaler` | Download that repository's chart list |
| `helm upgrade --install NAME CHART` | Install the chart, or upgrade it if the release already exists |
| `-n kube-system` | Install into the `kube-system` namespace |
| `--set key=value` | Override a chart value. `autoDiscovery.clusterName` makes CA find ASGs by tag |
| `rbac.serviceAccount.name=cluster-autoscaler` | Use the same service account name as the association in B2 |
| `kubectl get deploy -o name` | Print names like `deployment.apps/...`; `grep` picks the autoscaler's |
| `kubectl rollout status` | Wait until the Deployment is fully rolled out |
| `kubectl logs ... \| grep -i -m5` | Show the first 5 log lines mentioning an ASG or node group (`-i` ignores case) |

**You should see** log lines showing that CA discovered the node groups' ASGs.

### B4. Make Pods go Pending and watch a node arrive

```bash
kubectl apply -f eks-course-demos/d4-cluster-autoscaler/inflate.yaml
kubectl scale deploy/inflate --replicas=4
kubectl get pods -l app=inflate -o wide
kubectl get nodes -w
```

In another terminal:

```bash
kubectl -n kube-system logs -f $CA_DEPLOY | grep -i 'scale-up\|expanding'
```

**What it does**

- `inflate.yaml` is a Deployment that starts at 0 replicas. Each Pod requests **1 vCPU** and runs a do-nothing `pause` container. It exists only to take up room.
- `kubectl scale deploy/inflate --replicas=4` asks for 4 copies (4 vCPU in total).
- `kubectl get pods -l app=inflate -o wide` shows which are Running and which are `Pending`.
- `kubectl get nodes -w` watches nodes join.
- `logs -f` follows the autoscaler's log live.

**You should see** some `inflate` Pods `Pending`, then CA logging a scale-up, then a new node appearing in about 1 to 2 minutes, and the Pending Pods being scheduled.

**Notice:** the chain is: Pending Pods → CA raises the ASG's desired capacity → new node → Pods scheduled. CA only works inside the ASG's min and max sizes.

### B5. Scale in

```bash
kubectl scale deploy/inflate --replicas=0
```

Idle nodes are removed after about 10 minutes of being unneeded. The instructor will not wait for it in class; check again at the next break.

## Check yourself

1. Why are `Pending` Pods the signal Cluster Autoscaler reacts to?
   <details><summary>Answer</summary>A Pod that cannot be scheduled for lack of CPU or memory is Pending. CA sees it, finds an ASG whose node type would fit, and raises that ASG's desired capacity.</details>
2. What did the Pod Identity association replace compared with the older IRSA approach?
   <details><summary>Answer</summary>The OIDC provider setup and the hand-edited trust policy. One EKS API call links the namespace and service account to the role.</details>

## Cleanup

```bash
kubectl delete -f eks-course-demos/d4-cluster-autoscaler/inflate.yaml
eksctl delete nodegroup --cluster $CLUSTER --region $AWS_REGION --name mng-bottlerocket
# Keep Cluster Autoscaler if E1 comes next. Otherwise:
helm uninstall cluster-autoscaler -n kube-system
eksctl delete podidentityassociation --cluster $CLUSTER --region $AWS_REGION \
  --namespace kube-system --service-account-name cluster-autoscaler
```

- `eksctl delete nodegroup` removes the Bottlerocket nodes and their ASG.
- `helm uninstall` removes the autoscaler. `eksctl delete podidentityassociation` removes the link between the service account and its IAM role.
- The `EksDemoClusterAutoscaler` IAM policy stays until the end-of-course cleanup.
