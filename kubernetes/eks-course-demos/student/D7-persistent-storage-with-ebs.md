# D7 (student): Persistent storage with Amazon EBS

| | |
|---|---|
| **Module** | M8 |
| **Time** | About 10 minutes |

## Goal

Follow the chain **StorageClass → PersistentVolumeClaim → PersistentVolume → Pod** live. You will see why a claim can sit `Pending` on purpose, that data survives a Pod being deleted, and that `reclaimPolicy: Retain` keeps the EBS volume even after the claim is gone.

## Key terms

| Term | Meaning |
|---|---|
| StorageClass | A recipe for creating storage: which driver, which volume type, what happens on delete |
| PersistentVolumeClaim (PVC) | A Pod's request for storage: "I need 4 GiB, read-write by one node" |
| PersistentVolume (PV) | The actual storage object, here an EBS volume. Created automatically when a PVC needs it |
| CSI driver | The plugin that talks to the storage service. The EBS CSI driver calls the EC2 API to create and attach volumes |
| `WaitForFirstConsumer` | Delay creating the volume until a Pod that uses the claim is scheduled |
| `reclaimPolicy` | What happens to the volume when the claim is deleted: `Delete` removes it, `Retain` keeps it |

## Steps

### 1. The CSI driver is running

```bash
kubectl get pods -n kube-system -l app.kubernetes.io/name=aws-ebs-csi-driver
kubectl get csidriver
kubectl get storageclass
```

**What it does**

- The first command lists the driver's Pods, selected by label.
- `kubectl get csidriver` lists installed storage drivers. You should see `ebs.csi.aws.com`.
- `kubectl get storageclass` lists the available StorageClasses (the cluster already has a default one).

**Notice:** the CSI driver is an EKS add-on. It has its own IAM permissions to create and attach EBS volumes.

### 2. The StorageClass and the PVC

```bash
cat eks-course-demos/d7-ebs-storage/ebs-retain.yaml
kubectl apply -f eks-course-demos/d7-ebs-storage/ebs-retain.yaml
kubectl get sc ebs-retain
kubectl get pvc data-pvc
```

The file:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: ebs-retain
provisioner: ebs.csi.aws.com             # which driver creates the volumes
volumeBindingMode: WaitForFirstConsumer  # create the volume in the AZ where the Pod lands
reclaimPolicy: Retain                    # the point of the demo
allowVolumeExpansion: true
parameters:
  type: gp3                              # EBS volume type
  encrypted: "true"
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data-pvc
spec:
  accessModes: ["ReadWriteOnce"]         # mountable read-write by one node
  storageClassName: ebs-retain
  resources:
    requests:
      storage: 4Gi
```

**What it does** creates the StorageClass and the PVC. (`sc` is the short name for `storageclass`.)

**You should see** the PVC with `STATUS Pending`. This is not an error.

```bash
kubectl describe pvc data-pvc
```

The events say `waiting for first consumer to be created before binding`.

**Notice:** an EBS volume lives in a single Availability Zone. With `WaitForFirstConsumer`, Kubernetes waits until it knows which node, and so which AZ, the Pod lands on. The alternative, `Immediate`, would pick a zone before knowing, and could pick the wrong one.

### 3. The Pod that uses it

```bash
cat eks-course-demos/d7-ebs-storage/writer-pod.yaml
kubectl apply -f eks-course-demos/d7-ebs-storage/writer-pod.yaml
kubectl wait --for=condition=Ready pod/writer --timeout=120s
kubectl get pvc,pv
```

The Pod:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: writer
spec:
  containers:
    - name: app
      image: public.ecr.aws/docker/library/busybox:stable
      command: ["/bin/sh", "-c", "while true; do date -u >> /data/out.txt; sleep 5; done"]
      volumeMounts:
        - name: data
          mountPath: /data               # where the volume appears inside the container
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: data-pvc              # use the claim from step 2
```

**What it does**

- The container appends the current UTC time to `/data/out.txt` every 5 seconds.
- `kubectl wait --for=condition=Ready ... --timeout=120s` blocks until the Pod is ready (or 120 seconds pass).
- `kubectl get pvc,pv` lists claims and volumes together.

**You should see** the PVC `Bound`, and a new PV named `pvc-...` that Kubernetes created automatically (dynamic provisioning).

### 4. Prove it is a real EBS volume in the node's AZ

```bash
PV=$(kubectl get pvc data-pvc -o jsonpath='{.spec.volumeName}')
VOL=$(kubectl get pv $PV -o jsonpath='{.spec.csi.volumeHandle}')
NODE=$(kubectl get pod writer -o jsonpath='{.spec.nodeName}')
echo "volume $VOL on node $NODE"
aws ec2 describe-volumes --volume-ids $VOL --query 'Volumes[0].{AZ:AvailabilityZone,Type:VolumeType,Size:Size,Encrypted:Encrypted,State:State}'
kubectl get node $NODE -L topology.kubernetes.io/zone
```

**What it does**

- The three `$(...)` lines collect the PV name (from the claim), the EBS volume ID (from the PV), and the node name (from the Pod), each with `jsonpath`.
- `aws ec2 describe-volumes` asks EC2 about that volume. `--query` builds a small summary.
- `-L topology.kubernetes.io/zone` shows the node's zone as a column.

**You should see** the same AZ for the volume and the node, type `gp3`, encrypted, state `in-use`. The volume is also visible in **EC2 → Volumes**.

### 5. Data outlives the Pod

```bash
kubectl exec writer -- tail -3 /data/out.txt
kubectl delete pod writer
kubectl apply -f eks-course-demos/d7-ebs-storage/writer-pod.yaml
kubectl wait --for=condition=Ready pod/writer --timeout=120s
kubectl exec writer -- head -3 /data/out.txt
```

**What it does**

- `kubectl exec writer -- COMMAND` runs a command inside the container. Everything after `--` is that command.
- `tail -3` shows the last 3 lines, `head -3` the first 3.

**You should see** that after the Pod is deleted and re-created, the **oldest** lines are still there. The Pod is disposable; the volume is not.

### 6. (Optional) Expand the volume

```bash
kubectl patch pvc data-pvc -p '{"spec":{"resources":{"requests":{"storage":"8Gi"}}}}'
kubectl get pvc data-pvc -w
```

**What it does** `kubectl patch -p '...'` changes one field of an existing object, here the requested size. The StorageClass has `allowVolumeExpansion: true`, so the CAPACITY column goes from 4Gi to 8Gi.

### 7. Delete the app and the claim: the punchline

```bash
kubectl delete pod writer
kubectl delete pvc data-pvc
kubectl get pv $PV
aws ec2 describe-volumes --volume-ids $VOL --query 'Volumes[0].State'
```

**You should see**

- The PV with `STATUS Released` and `RECLAIM POLICY Retain`.
- The EBS volume in state `"available"` (it exists, but is attached to nothing).

**Notice:** with `Delete`, the usual default, the volume and its data would be gone right now. `Retain` keeps them, but now a person has to deal with them. Kubernetes will not reuse a `Released` PV on its own.

## Check yourself

1. Why was the PVC `Pending` before the Pod existed?
   <details><summary>Answer</summary>The StorageClass uses <code>WaitForFirstConsumer</code>. The volume is created only once a Pod is scheduled, so it lands in the same Availability Zone as the Pod.</details>
2. After deleting the PVC with <code>Retain</code>, what still exists and what must you do?
   <details><summary>Answer</summary>The PV (Released) and the EBS volume with its data. A person must delete the volume manually or re-attach it deliberately.</details>

## Cleanup

```bash
kubectl delete pv $PV
aws ec2 delete-volume --volume-id $VOL
kubectl delete sc ebs-retain
```

With `Retain`, Kubernetes will not delete the EBS volume, so you do it yourself. Skipping this step leaves a billed volume behind.
