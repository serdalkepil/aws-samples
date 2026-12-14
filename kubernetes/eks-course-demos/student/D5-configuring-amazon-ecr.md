# D5 (student): Configuring Amazon ECR

| | |
|---|---|
| **Module** | M4 |
| **Time** | About 8 minutes (the image is built before class) |

## Goal

The full registry workflow, end to end: create a repository, log in, build, tag, push, scan, and finally run your image on EKS. Along the way you will see **tag immutability**, **scan on push**, and why EKS needs **no image pull secret**.

## Key terms

| Term | Meaning |
|---|---|
| ECR | Amazon Elastic Container Registry. One private registry per account and Region, with many repositories inside |
| Repository | A named collection of images, for example `nodejs-simple-app` |
| Tag | A label on an image version, for example `1.0` |
| Immutable tag | A tag that cannot be moved to a different image once pushed |
| Scan on push | ECR scans each pushed image for known vulnerabilities |
| Image pull secret | Registry credentials stored in Kubernetes. Not needed here |

## Steps

### 1. The app and its Dockerfile

```bash
cat eks-simple-nodejs-app/simple-nodejs-app/app.js | head -20
cat eks-simple-nodejs-app/simple-nodejs-app/Dockerfile
```

The Dockerfile:

```dockerfile
FROM public.ecr.aws/docker/library/node:22-alpine   # base image from ECR Public
WORKDIR /app
ENV NODE_ENV=production
COPY package.json .
RUN npm install --omit=dev                          # install only runtime dependencies
COPY app.js .
USER node                                           # do not run as root
EXPOSE 8080
CMD [ "node", "app.js" ]
```

**Notice**

- The base image comes from **ECR Public**, so there are no Docker Hub rate limits.
- The container runs as the non-root user `node`.
- The app has `/healthz` for health probes and `/error`, which crashes the process on purpose. You will use it in step 8.

### 2. The repository

```bash
aws ecr describe-repositories --repository-names nodejs-simple-app \
  --query 'repositories[0].{uri:repositoryUri,immutable:imageTagMutability,scanOnPush:imageScanningConfiguration.scanOnPush}'
```

If it did not exist, this would create it:

```bash
aws ecr create-repository --repository-name nodejs-simple-app \
  --image-tag-mutability IMMUTABLE --image-scanning-configuration scanOnPush=true
```

**What it does**

- `describe-repositories` shows the repository's address (`uri`) and its settings.
- `--image-tag-mutability IMMUTABLE` forbids re-pushing an existing tag.
- `scanOnPush=true` turns on the automatic vulnerability scan.

**You should see** `immutable: IMMUTABLE` and `scanOnPush: true`.

### 3. Authenticate Docker to the registry

```bash
aws ecr get-login-password --region $AWS_REGION | docker login --username AWS --password-stdin $REGISTRY
```

**What it does**

- `aws ecr get-login-password` asks IAM for a temporary registry token (valid 12 hours).
- The `|` passes it to `docker login`. `--username AWS` is a fixed name for ECR, `--password-stdin` reads the token from the pipe, so it never appears in your shell history.
- `$REGISTRY` is the registry address.

**You should see** `Login Succeeded`.

**Notice:** there is no long-lived registry password anywhere. Your IAM permissions decide who can push or pull.

### 4. Build and tag

```bash
cd eks-simple-nodejs-app/simple-nodejs-app
docker build -t nodejs-simple-app:1.0 .
docker tag nodejs-simple-app:1.0 $REGISTRY/nodejs-simple-app:1.0
docker images | grep nodejs-simple-app
cd ~/src/aws-samples/kubernetes
```

**What it does**

- `docker build -t NAME:TAG .` builds an image from the Dockerfile in the current folder (`.`) and names it.
- `docker tag SOURCE TARGET` adds a second name. The new name starts with the registry address, which tells Docker where to push it.
- `docker images | grep ...` lists local images, filtered to this one. You should see two names for the same image ID.
- On an Apple-silicon Mac, add `--platform linux/amd64` to the build, because the EKS nodes are x86.

### 5. Push and read the scan

```bash
docker push $REGISTRY/nodejs-simple-app:1.0
aws ecr wait image-scan-complete --repository-name nodejs-simple-app --image-id imageTag=1.0
aws ecr describe-image-scan-findings --repository-name nodejs-simple-app --image-id imageTag=1.0 \
  --query 'imageScanFindings.findingSeverityCounts'
```

**What it does**

- `docker push` uploads the image layers to ECR.
- `aws ecr wait image-scan-complete` blocks until the scan finishes.
- `describe-image-scan-findings` returns the results. `--query` keeps only the count per severity (for example `HIGH`, `MEDIUM`).

Console: **ECR → nodejs-simple-app → image 1.0 → vulnerabilities**.

**Notice:** basic scanning is built into ECR. Enhanced scanning adds language packages and continuous re-scans through Amazon Inspector.

### 6. Immutable tags in action

```bash
docker push $REGISTRY/nodejs-simple-app:1.0
```

**You should see** an error saying the tag `1.0` already exists and cannot be overwritten because the repository is immutable.

**Notice:** nobody can quietly change what `1.0` means. Never deploy `latest`.

### 7. Run it on EKS

```bash
export IMAGE=$REGISTRY/nodejs-simple-app:1.0
envsubst < eks-simple-nodejs-app/deployment.yaml | kubectl apply -f -
kubectl -n eks-nodejs-app rollout status deploy/eks-nodejs-deployment
kubectl -n eks-nodejs-app get pods -o wide
```

**What it does**

- `export IMAGE=...` sets the full image address.
- The manifest contains the text `${IMAGE}` instead of a hard-coded account number. `envsubst` replaces it with the variable's value. `< file` feeds the file in.
- The `|` pipes the finished YAML into `kubectl apply -f -` (`-` means "read from the pipe").
- `rollout status` waits until all replicas are ready.

The manifest creates a namespace, a Deployment with 3 replicas, and a Service. Key parts of the Deployment:

```yaml
spec:
  replicas: 3
  template:
    spec:
      topologySpreadConstraints:       # spread Pods across Availability Zones
      - maxSkew: 1
        topologyKey: topology.kubernetes.io/zone
        whenUnsatisfiable: ScheduleAnyway
      containers:
      - name: nodejs-app
        image: ${IMAGE}
        resources:
          requests: { cpu: 100m, memory: 64Mi }
          limits: { memory: 128Mi }
        readinessProbe: { httpGet: { path: /healthz, port: http } }
        livenessProbe:  { httpGet: { path: /healthz, port: http } }
```

**Check:** where is the `imagePullSecret`? There is none. The worker nodes' IAM role already has permission to read from ECR (you saw that policy in D4, step A2).

### 8. See it, and see self-healing

```bash
kubectl -n eks-nodejs-app port-forward svc/eks-nodejs-service 8080:80
```

**What it does** `port-forward` opens a tunnel from `localhost:8080` on your machine to port 80 of the Service. The command stays running; use another terminal for the next one.

Open <http://localhost:8080>. The page shows the version and the name of the Pod that answered. Then open <http://localhost:8080/error> to crash that Pod, and in another terminal run:

```bash
kubectl -n eks-nodejs-app get pods -w
```

**You should see** `RESTARTS` go from 0 to 1 on one Pod.

**Notice:** the container died and the kubelet restarted it. That is the control loop from Module 1. If the port-forward drops after the crash, start it again.

## Check yourself

1. Why does `docker push` of `1.0` fail the second time?
   <details><summary>Answer</summary>The repository has immutable tags, so an existing tag cannot be overwritten. Push a new tag such as <code>1.1</code>.</details>
2. How does a worker node pull from a private ECR repository without a secret?
   <details><summary>Answer</summary>The node's IAM role includes the ECR read-only managed policy, and the kubelet uses it.</details>

## Cleanup

```bash
kubectl delete namespace eks-nodejs-app
```

Keep the repository and image: D6 uses them. Delete them at the end of the course.
