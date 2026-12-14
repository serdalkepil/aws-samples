# D2 (student): Working with AWS Fargate

| | |
|---|---|
| **Module** | M2 |
| **Time** | About 8 minutes |

## Goal

The **same Pod spec** runs on Fargate or on an EC2 node depending only on whether it matches a **Fargate profile** selector. You will see the work of the mutating webhook and the one-Pod-per-node model.

## Key terms

| Term | Meaning |
|---|---|
| Fargate profile | A rule on the cluster: "Pods in this namespace (and with these labels) run on Fargate" |
| Pod execution role | The IAM role the Fargate infrastructure uses to pull images and register with the cluster |
| Mutating admission webhook | Code in the API server that edits Pods as they are created. On EKS it adds the Fargate scheduler to matching Pods |
| Managed node group | Regular EC2 worker nodes managed by EKS |

## Before you start

The cluster has a Fargate profile named `fp-demo` that selects the namespace `fargate-demo`.

## Steps

### 1. Look at the Fargate profile

```bash
aws eks describe-fargate-profile --cluster-name $CLUSTER --fargate-profile-name fp-demo \
  --query 'fargateProfile.{selectors:selectors,subnets:subnets,podExecutionRole:podExecutionRoleArn,status:status}'
```

**What it does**

- `aws eks describe-fargate-profile` returns the profile's full definition.
- `--query '...{a:b,...}'` builds a small JSON object with only the four fields shown.

**You should see**

- `selectors`: namespace `fargate-demo`, no labels. Any Pod in that namespace goes to Fargate.
- `subnets`: **private subnets only**. Fargate Pods get no public IP.
- `podExecutionRole`: lets the Fargate kubelet register the Pod and pull images.
- `status`: `ACTIVE`.

Console view: **EKS → eks-demo → Compute → Fargate profiles**.

### 2. Look at the manifest

```bash
cat eks-course-demos/d2-fargate/fargate-demo.yaml
```

The file defines two Pods. Key parts:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: on-fargate
  namespace: fargate-demo        # matches the Fargate profile
  labels: { app: where-am-i }
spec:
  containers:
    - name: nginx
      image: public.ecr.aws/nginx/nginx:stable
      resources:
        requests: { cpu: 250m, memory: 256Mi }   # Fargate sizes the microVM from requests
---
# the Pod "on-ec2" is identical, except namespace: default
```

**Notice:** two identical Pods. The only difference is the namespace. `requests` matter on Fargate because the platform sizes the Pod's compute from them.

### 3. Apply and watch where they land

```bash
kubectl apply -f eks-course-demos/d2-fargate/fargate-demo.yaml
kubectl get pods -A -l app=where-am-i -o wide -w
```

**What it does**

- `kubectl apply -f` creates the namespace and both Pods.
- `-A` looks in all namespaces, `-l app=where-am-i` keeps only these two Pods, `-o wide` adds the NODE column, `-w` keeps watching. Press `Ctrl-C` to stop.

**You should see**

- `on-ec2`: Running within seconds, on a node named `ip-192-168-...`.
- `on-fargate`: Pending for 30 to 90 seconds, then Running on a node named `fargate-ip-192-168-...`.

**Notice:** Fargate is starting a dedicated microVM for this one Pod, which takes longer than placing a Pod on a node that is already running. Start time is one reason to prefer node groups.

### 4. See what the webhook changed

```bash
kubectl get pod on-fargate -n fargate-demo -o yaml | grep -E 'schedulerName|fargate-profile'
kubectl get pod on-ec2 -o jsonpath='{.spec.schedulerName}{"\n"}'
```

**What it does**

- The first command prints the full Pod YAML and `grep -E` keeps only lines containing `schedulerName` or `fargate-profile`.
- The second uses `jsonpath` to print one field. `{"\n"}` adds a newline.

**You should see**

```text
eks.amazonaws.com/fargate-profile: fp-demo
schedulerName: fargate-scheduler
default-scheduler            <- the on-ec2 Pod
```

**Notice:** you never wrote `fargate-scheduler` in the manifest. The mutating admission webhook added it after checking the Pod against the profile.

### 5. One node per Pod

```bash
kubectl get nodes -L eks.amazonaws.com/compute-type
kubectl describe node $(kubectl get pod on-fargate -n fargate-demo -o jsonpath='{.spec.nodeName}') | grep -A6 Capacity
```

**What it does**

- `-L eks.amazonaws.com/compute-type` adds a column with that label's value (`ec2` or `fargate`).
- The inner `$(...)` gets the name of the node the Pod runs on. `kubectl describe node` prints details for that node. `grep -A6 Capacity` shows the `Capacity` line plus the 6 lines after it.

**You should see** an extra node with `compute-type=fargate` that exists just for `on-fargate`. Its capacity is sized from the Pod's requests, rounded up to a Fargate size.

**Notice:** you pay per Pod (its vCPU and memory), not per instance. That is the "unit of charge" difference from EC2 nodes.

### 6. (Optional) What does not work on Fargate

```bash
kubectl apply -f eks-course-demos/d2-fargate/daemonset-on-fargate.yaml
kubectl get ds node-agent -n fargate-demo
```

**What it does** creates a DaemonSet (one Pod per node) whose `nodeSelector` asks for `eks.amazonaws.com/compute-type: fargate`. `kubectl get ds` shows its status.

**You should see** `DESIRED 0`. DaemonSets never run on Fargate.

**Notice:** Fargate has no DaemonSets, no privileged Pods, no EBS volumes, and no GPUs. When you need any of those, use a node group.

## Check yourself

1. What decides whether a Pod runs on Fargate?
   <details><summary>Answer</summary>Whether the Pod matches a Fargate profile selector (namespace, and optionally labels). The Pod spec itself does not change.</details>
2. How many Fargate nodes does a Fargate Pod get?
   <details><summary>Answer</summary>One node per Pod.</details>

## Cleanup

```bash
kubectl delete -f eks-course-demos/d2-fargate/daemonset-on-fargate.yaml --ignore-not-found
kubectl delete -f eks-course-demos/d2-fargate/fargate-demo.yaml
kubectl get nodes
```

- `--ignore-not-found` stops the command failing if you skipped step 6.
- The `fargate-ip-...` node disappears within about a minute after its Pod is gone.
