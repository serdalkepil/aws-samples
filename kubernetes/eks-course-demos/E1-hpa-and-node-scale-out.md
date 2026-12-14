# E1 (student): HPA scale-out, then nodes scale out

| | |
|---|---|
| **Module** | M5 |
| **Time** | About 8 minutes |

## Goal

Two control loops, chained:

1. The **Horizontal Pod Autoscaler (HPA)** adds Pods when CPU use rises.
2. When the nodes are full, new Pods go `Pending`, and the **node autoscaler** (Cluster Autoscaler, from D4) adds a node.

## Key terms

| Term | Meaning |
|---|---|
| HPA | A controller that changes a Deployment's replica count to keep a metric (here CPU) near a target |
| metrics-server | The cluster add-on that supplies CPU and memory numbers to the HPA and to `kubectl top` |
| CPU request | The CPU a container asks the scheduler to reserve. The HPA's percentage is measured against it |
| Stabilization window | A wait before scaling **in**, so the replica count does not flap up and down |

## Before you start

metrics-server is running (`kubectl top nodes` works). For the node part, Cluster Autoscaler from D4 is still installed. Without it, the demo stops at "Pods Pending", and that is exactly where Cluster Autoscaler, Karpenter, or EKS Auto Mode would take over.

## Steps

### 1. The app and the HPA

```bash
cat eks-course-demos/e1-hpa/hpa-demo.yaml
kubectl apply -f eks-course-demos/e1-hpa/hpa-demo.yaml
kubectl get hpa php-apache
```

The file has three objects. The parts that matter:

```yaml
# Deployment "php-apache": one replica of a CPU-hungry sample web app
resources:
  requests: { cpu: 500m }          # HPA utilization is measured against requests
  limits: { cpu: "1" }
---
# Service "php-apache": gives the Pods a stable name inside the cluster
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: php-apache }
  minReplicas: 1
  maxReplicas: 12
  metrics:
    - type: Resource
      resource:
        name: cpu
        target: { type: Utilization, averageUtilization: 50 }   # aim for 50% of the request
```

**What it does** creates the app, a Service, and the HPA. `500m` means 500 millicores, half a vCPU.

**You should see** `TARGETS cpu: 0%/50%` (it may show `<unknown>` for about 30 seconds until metrics arrive).

**Notice:** the HPA measures utilization against the **request**. With no CPU request, the HPA has nothing to compare to. The same HPA could be created with `kubectl autoscale deployment php-apache --cpu-percent=50 --min=1 --max=12`.

### 2. Generate load (second terminal)

```bash
kubectl run load --image=public.ecr.aws/docker/library/busybox:stable --restart=Never -- \
  /bin/sh -c "while true; do wget -q -O- http://php-apache >/dev/null; done"
```

**What it does**

- `kubectl run load ...` starts a Pod named `load`. `--restart=Never` makes it a plain Pod and not a Deployment.
- After `--` comes the command inside the container: an endless loop of `wget` requests to the `php-apache` Service. `-q` is quiet, `-O-` writes the body to standard output, and `>/dev/null` throws it away.

### 3. Watch the HPA react (first terminal)

```bash
kubectl get hpa php-apache -w
```

**You should see** TARGETS climb well above 50%, and REPLICAS grow, for example 1 → 4 → 8, within 1 to 2 minutes.

**Notice:** every 15 seconds the HPA compares the current state with the desired state and acts on the difference. That is the same control loop idea as Module 1.

### 4. Pods outgrow the nodes

```bash
kubectl get pods -l app=php-apache -o wide
kubectl top nodes
```

**What it does** lists the Pods with their nodes, and shows live CPU and memory use per node (`kubectl top` reads from metrics-server).

With two `t3.medium` nodes, some replicas go `Pending`, because each one requests 500m CPU. If Cluster Autoscaler is installed:

```bash
kubectl get nodes -w
kubectl -n kube-system logs $(kubectl -n kube-system get deploy -o name | grep cluster-autoscaler) | grep -i 'scale-up' | tail -3
```

**What it does** watches for a new node, and shows the last 3 scale-up lines in the autoscaler's log (`$(...)` finds the Deployment name for you).

**You should see** a new node join after 1 to 2 minutes and the Pending Pods get scheduled.

If the HPA alone does not push past the node capacity, the instructor can add pressure with the D4 deployment:

```bash
kubectl apply -f eks-course-demos/d4-cluster-autoscaler/inflate.yaml && kubectl scale deploy/inflate --replicas=3
```

### 5. Stop the load and watch scale-in

```bash
kubectl delete pod load
kubectl get hpa php-apache -w
```

**You should see** the replica count come down only after the HPA's default **5-minute stabilization window**. Nodes are removed roughly 10 minutes after they become empty. The class will check again at the next break.

## Check yourself

1. Why does the HPA need `requests.cpu` on the container?
   <details><summary>Answer</summary>Utilization is a percentage of the requested CPU. Without a request there is no 100% to compare against.</details>
2. What happens when the HPA wants more replicas than the nodes can hold?
   <details><summary>Answer</summary>The extra Pods stay Pending. A node autoscaler (Cluster Autoscaler, Karpenter, or Auto Mode) sees them and adds nodes.</details>

## Cleanup

```bash
kubectl delete pod load --ignore-not-found
kubectl delete -f eks-course-demos/e1-hpa/hpa-demo.yaml
kubectl delete -f eks-course-demos/d4-cluster-autoscaler/inflate.yaml --ignore-not-found
```

`--ignore-not-found` keeps these commands quiet if the object was never created.
