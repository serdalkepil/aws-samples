# E4 (student): EKS Pod Identity vs IRSA

| | |
|---|---|
| **Module** | M9 |
| **Time** | About 8 minutes |

## Goal

Give a Pod **its own** IAM role, instead of letting it use the node's role. You will see the problem first (every Pod gets the node role), fix it live with **EKS Pod Identity**, and then compare with **IRSA**, the older method.

## Key terms

| Term | Meaning |
|---|---|
| Node role | The IAM role of the EC2 worker node. Pods on the node can reach it through the instance metadata service |
| Service account | The Kubernetes identity a Pod runs as |
| Pod Identity | An EKS feature: an **association** links a service account to an IAM role, and an agent on each node hands out the role's credentials to that Pod |
| IRSA | IAM Roles for Service Accounts. The service account carries a role annotation and the role trusts the cluster's OIDC provider |
| Session tags | Labels (cluster, namespace, service account) attached to the role session, usable in IAM policy conditions |

## Steps

### 1. Without anything: the Pod uses the node role

```bash
kubectl run nobody --image=public.ecr.aws/aws-cli/aws-cli:latest --command -- sleep 3600
kubectl wait --for=condition=Ready pod/nobody --timeout=90s
kubectl exec nobody -- aws sts get-caller-identity --query Arn
```

**What it does**

- `kubectl run nobody --image=... --command -- sleep 3600` starts a Pod from the AWS CLI image that just sleeps for an hour. `--command` says everything after `--` is the container's command.
- `kubectl wait` blocks until it is Ready.
- `aws sts get-caller-identity --query Arn` run **inside** the Pod prints which IAM identity the Pod is using.

**You should see** an ARN like `...assumed-role/eksctl-eks-demo-nodegroup-...-NodeInstanceRole-.../i-0abc...`. That is the **node's** role.

**Notice:** every Pod on this node inherits the same permissions through the instance metadata service. That is not what we want.

### 2. Create a role that trusts Pod Identity

```bash
cat eks-pod-identity-test/trust-pod-identity.json
aws iam create-role --role-name pod-identity-s3-example \
  --assume-role-policy-document file://eks-pod-identity-test/trust-pod-identity.json
aws iam attach-role-policy --role-name pod-identity-s3-example \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
```

The trust policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "pods.eks.amazonaws.com" },
    "Action": ["sts:AssumeRole", "sts:TagSession"]
  }]
}
```

**What it does**

- The trust policy says: the EKS Pod Identity service may assume this role (and tag the session).
- `create-role` makes the role with that trust policy. `attach-role-policy` gives it read-only S3 access.

**Notice:** the trust policy has no cluster name and no OIDC URL. The same role can serve every cluster in the account.

### 3. Create the association and the Pod

```bash
aws eks create-pod-identity-association --cluster-name $CLUSTER \
  --namespace default --service-account pod-identity \
  --role-arn arn:aws:iam::$ACCOUNT:role/pod-identity-s3-example
kubectl apply -f eks-pod-identity-test/pod-identity-deployment.yaml
kubectl rollout status deploy/pod-identity
POD=$(kubectl get pod -l app=pod-identity -o jsonpath='{.items[0].metadata.name}')
```

**What it does**

- `create-pod-identity-association` says: the service account `pod-identity` in namespace `default` gets this role.
- The manifest creates that service account and a Deployment that uses it (`serviceAccountName: pod-identity`).
- The last line stores the Pod's name in `POD`.

The service account has no annotation:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: pod-identity
  namespace: default
  # No eks.amazonaws.com/role-arn annotation: the link is made through the EKS API.
```

**Order matters.** Create the association **before** the Pod starts, or restart the Pod afterwards (`kubectl rollout restart deploy/pod-identity`).

### 4. Test

```bash
kubectl exec $POD -- aws sts get-caller-identity --query Arn
kubectl exec $POD -- aws s3 ls | head -3
kubectl exec $POD -- env | grep AWS_CONTAINER
kubectl get sa pod-identity -o yaml | grep -c role-arn
```

**What it does**

- The first command prints the identity again, now from the new Pod.
- `aws s3 ls | head -3` lists S3 buckets (first 3), proving the role's permission works.
- `env | grep AWS_CONTAINER` shows environment variables inside the Pod that start with `AWS_CONTAINER`.
- `grep -c role-arn` counts lines containing `role-arn` in the service account.

**You should see**

- `...assumed-role/pod-identity-s3-example/eks-eks-demo-pod-identi-...`: the Pod's **own** role.
- Bucket names listed.
- Two injected variables, `AWS_CONTAINER_CREDENTIALS_FULL_URI` and `AWS_CONTAINER_AUTHORIZATION_TOKEN_FILE`.
- `0` from the last command: no annotation is needed.

**Notice:** the Pod Identity webhook injected the variables. The AWS SDK inside the container calls the agent on the node, and the agent exchanges the service account token for credentials. The role session carries tags (cluster, namespace, service account) you can use in IAM conditions.

### 5. Compare with IRSA (whiteboard)

IRSA's setup uses `eksctl utils associate-iam-oidc-provider` once per cluster, and then `eksctl create iamserviceaccount`, which creates a role whose trust policy names the cluster's OIDC issuer and annotates the service account.

| | Pod Identity | IRSA |
|---|---|---|
| Per-cluster setup | The Pod Identity Agent add-on | An OIDC provider |
| Trust policy | `pods.eks.amazonaws.com`, written once | The cluster's OIDC issuer, different per cluster |
| How the role is linked | An EKS API association | An annotation on the service account |
| Session tags | Yes | No |
| Works outside EKS | No | Yes |

**Notice:** AWS recommends Pod Identity on EKS whenever it can be used. You will still meet IRSA often: older clusters, many Helm charts, and self-managed Kubernetes.

## Check yourself

1. In step 1, why could a Pod with no special setup read the node's permissions?
   <details><summary>Answer</summary>Pods can call the instance metadata service on the node and get the node role's credentials, so every Pod on the node shares them.</details>
2. What do you create to link a service account to a role with Pod Identity, and what does IRSA use instead?
   <details><summary>Answer</summary>Pod Identity: an association created through the EKS API. IRSA: an annotation on the service account plus a trust policy for the cluster's OIDC provider.</details>

## Cleanup

```bash
kubectl delete pod nobody
kubectl delete -f eks-pod-identity-test/pod-identity-deployment.yaml
ASSOC=$(aws eks list-pod-identity-associations --cluster-name $CLUSTER \
  --namespace default --service-account pod-identity --query 'associations[0].associationId' --output text)
aws eks delete-pod-identity-association --cluster-name $CLUSTER --association-id $ASSOC
aws iam detach-role-policy --role-name pod-identity-s3-example \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
aws iam delete-role --role-name pod-identity-s3-example
```

**What it does**

- Deletes the test Pod and the Deployment and service account.
- Looks up the association's ID for that service account, then deletes the association (the link).
- Detaches the policy from the role, then deletes the role. IAM refuses to delete a role that still has policies attached.
