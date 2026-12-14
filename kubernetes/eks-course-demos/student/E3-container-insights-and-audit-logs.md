# E3 (student): Container Insights and control-plane audit logs

| | |
|---|---|
| **Module** | M7 (and M9 for the audit trail) |
| **Time** | About 5 minutes live |

## Goal

See the **managed** way to observe EKS:

- The **CloudWatch Observability add-on** (Container Insights with enhanced observability, plus Fluent Bit for logs).
- **Control-plane audit logs**, searched with CloudWatch Logs Insights to answer "who did what, and when?".

Later, in Lab 4, you build the do-it-yourself version of the same pipeline.

## Key terms

| Term | Meaning |
|---|---|
| Container Insights | CloudWatch's view of cluster, node, Pod, and container metrics |
| CloudWatch agent | Collects metrics from nodes and Pods |
| Fluent Bit | A log shipper that sends container logs to CloudWatch Logs |
| Control-plane logs | Logs from the managed Kubernetes API server and related components. EKS can send these to CloudWatch |
| Audit log | A record of every API request: who, what action, which object |
| Authenticator log | A record of how IAM identities were mapped to Kubernetes identities |
| Logs Insights | CloudWatch's query language for searching logs |

## Setup (done by the instructor before class)

The instructor installs the add-on the night before, because it needs about 10 minutes before dashboards show data:

```bash
eksctl create podidentityassociation --cluster $CLUSTER --region $AWS_REGION \
  --namespace amazon-cloudwatch --service-account-name cloudwatch-agent \
  --permission-policy-arns arn:aws:iam::aws:policy/CloudWatchAgentServerPolicy
aws eks create-addon --cluster-name $CLUSTER --addon-name amazon-cloudwatch-observability
aws eks wait addon-active --cluster-name $CLUSTER --addon-name amazon-cloudwatch-observability
kubectl get pods -n amazon-cloudwatch
```

**What it does**

- The association gives the agent's service account permission to write to CloudWatch (Pod Identity, as in D4).
- `aws eks create-addon` installs the add-on, and `aws eks wait addon-active` blocks until it is ready.
- `kubectl get pods -n amazon-cloudwatch` should list a `cloudwatch-agent-...` and a `fluent-bit-...` Pod on every EC2 node.

## Steps (console tour)

### 1. Container Insights

1. Open **CloudWatch → Insights → Container Insights** and select the cluster `eks-demo`.
2. In the cluster view, find CPU, memory, node count, and Pod counts.
3. Switch to **Nodes**, then **Pods**. Pick a Pod with restarts, such as the crashing Pod from D5 or `php-apache` from E1.
4. Open a Pod and follow the **container logs** link. Fluent Bit sent them to the log group `/aws/containerinsights/eks-demo/application`.

**Notice:** one add-on gives you metrics (from the CloudWatch agent) and logs (from Fluent Bit). EKS installs and upgrades it for you.

### 2. Control-plane audit logs

1. Open **CloudWatch → Logs → Log groups → `/aws/eks/eks-demo/cluster`**.
2. Look at the log streams:

   | Stream prefix | What it holds |
   |---|---|
   | `kube-apiserver-...` | API server logs |
   | `kube-apiserver-audit-...` | The audit trail: every request to the API |
   | `authenticator-...` | IAM-to-Kubernetes identity mapping events |

3. Open **Logs Insights**, pick that log group, and run this query (saved as `audit-writes.logsinsights`):

```text
fields @timestamp, user.username, verb, objectRef.resource, objectRef.namespace, objectRef.name
| filter verb in ["create", "delete", "patch", "update"]
| filter user.username not like /^system:/
| sort @timestamp desc
| limit 25
```

**What each line does**

| Line | Meaning |
|---|---|
| `fields ...` | Choose which columns to show |
| `filter verb in [...]` | Keep only requests that **change** something (not reads) |
| `filter user.username not like /^system:/` | Hide the cluster's own internal users, leaving people and tools |
| `sort @timestamp desc` | Newest first |
| `limit 25` | Show 25 rows |

4. Then run the second saved query, `who-is-forbidden.logsinsights`, which finds requests that were denied (HTTP 403). The `EksDemoDev` role's refused calls from D8 appear here, with the IAM role ARN.

**Notice:** "who deleted the Deployment at 03:00?" is answered here: the identity, the action, the object. That is why audit and authenticator logs are the security minimum for any cluster.

If a query returns nothing, widen the time range (for example "Last 3 hours").

### 3. Bridge to Lab 4

In the lab you build the other way: Fluent Bit → Firehose → OpenSearch for logs, and Prometheus → Grafana for metrics. It has the same pillars, with more control and more to operate.

## Check yourself

1. Which log stream tells you who deleted a Deployment?
   <details><summary>Answer</summary>The audit stream (<code>kube-apiserver-audit-...</code>), with the <code>user.username</code>, <code>verb</code>, and <code>objectRef</code> fields.</details>
2. Which two components does the CloudWatch Observability add-on bring, and what does each do?
   <details><summary>Answer</summary>The CloudWatch agent collects metrics; Fluent Bit ships container logs.</details>

## Cleanup (end of the course)

```bash
aws eks delete-addon --cluster-name $CLUSTER --addon-name amazon-cloudwatch-observability
eksctl delete podidentityassociation --cluster $CLUSTER --region $AWS_REGION \
  --namespace amazon-cloudwatch --service-account-name cloudwatch-agent
```

Then, in CloudWatch, delete the log groups under `/aws/containerinsights/eks-demo/`. Log groups keep their data (and cost) after the add-on is removed.
