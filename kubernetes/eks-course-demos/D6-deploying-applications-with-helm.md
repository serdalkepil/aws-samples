# D6 (student): Deploying applications with Helm

| | |
|---|---|
| **Module** | M4 |
| **Time** | About 10 to 12 minutes |

## Goal

- **Part A:** install a public chart (Fluent Bit), upgrade it, and roll it back.
- **Part B:** work with your own chart: render it, dry-run it, install, upgrade by changing values, run two releases side by side, and publish the chart to ECR.

Helm is not magic. It fills in templates with values and sends the resulting YAML to the API server. Rendering locally lets you see exactly what it will send.

## Key terms

| Term | Meaning |
|---|---|
| Chart | A package of Kubernetes templates plus default values |
| Release | One installed copy of a chart, with a name. You can install the same chart many times |
| Values | Settings that fill the templates. Defaults live in `values.yaml`; you override with `--set` |
| Revision | A numbered snapshot of a release. Every install, upgrade, or rollback creates one |
| `version` / `appVersion` | `version` is the chart's own version. `appVersion` is the version of the app it deploys |
| OCI registry | A container registry that can also store Helm charts. ECR is one |

## Before you start

The ECR repositories `nodejs-simple-app` (with image `1.0`, from D5) and `eks-nodejs-helm-app` exist.

```bash
aws ecr describe-repositories --repository-names nodejs-simple-app eks-nodejs-helm-app \
  --query 'repositories[].repositoryName'
```

## Part A: install and upgrade an existing chart

The chart is Fluent Bit from the AWS EKS charts repository. It ships container logs to CloudWatch Logs, so it needs IAM permissions.

### A1. Add the repository and find the chart

```bash
helm repo add eks https://aws.github.io/eks-charts
helm repo update eks
helm search repo eks/aws-for-fluent-bit
helm show values eks/aws-for-fluent-bit | grep -A8 '^cloudWatchLogs:'
```

**What it does**

- `helm repo add NAME URL` registers a chart repository locally. `helm repo update` refreshes its list.
- `helm search repo` finds charts in your registered repositories.
- `helm show values` prints the chart's default values. `grep -A8 '^cloudWatchLogs:'` shows that section and the 8 lines after it.

**Notice:** the default Region is `us-east-1` and the log group name is generic. The demo overrides both.

### A2. Permissions first (Pod Identity)

```bash
eksctl create podidentityassociation --cluster $CLUSTER --region $AWS_REGION \
  --namespace kube-system --service-account-name aws-for-fluent-bit \
  --permission-policy-arns arn:aws:iam::aws:policy/CloudWatchAgentServerPolicy
```

**What it does** gives the service account `aws-for-fluent-bit` in `kube-system` an IAM role with the AWS-managed `CloudWatchAgentServerPolicy`, which allows writing logs and metrics to CloudWatch (same pattern as D4).

### A3. Install with values that match the cluster

```bash
helm install aws-for-fluent-bit eks/aws-for-fluent-bit -n kube-system \
  --set serviceAccount.name=aws-for-fluent-bit \
  --set cloudWatchLogs.region=$AWS_REGION \
  --set cloudWatchLogs.logGroupName=/aws/eks/$CLUSTER/fluentbit \
  --set cloudWatchLogs.logRetentionDays=1
helm ls -n kube-system
kubectl get daemonset aws-for-fluent-bit -n kube-system
```

**What it does**

- `helm install RELEASE CHART` installs the chart as a release with that name.
- Each `--set` overrides one default value: service account name, Region, log group, and retention in days.
- `helm ls -n kube-system` lists the releases in that namespace.
- `kubectl get daemonset` shows one Pod per EC2 node. There are none on Fargate nodes.

Check that logs arrive (give it a minute):

```bash
aws logs describe-log-streams --log-group-name /aws/eks/$CLUSTER/fluentbit \
  --order-by LastEventTime --descending --max-items 3 --query 'logStreams[].logStreamName'
```

**Notice:** one `helm install` created a service account, RBAC rules, a ConfigMap, and a DaemonSet, and logs are already flowing to CloudWatch.

### A4. Upgrade and roll back

```bash
helm upgrade aws-for-fluent-bit eks/aws-for-fluent-bit -n kube-system --reuse-values \
  --set cloudWatchLogs.logRetentionDays=3
helm history aws-for-fluent-bit -n kube-system
helm get values aws-for-fluent-bit -n kube-system
helm rollback aws-for-fluent-bit 1 -n kube-system --dry-run
helm rollback aws-for-fluent-bit 1 -n kube-system
helm history aws-for-fluent-bit -n kube-system
```

**What it does**

- `helm upgrade ... --reuse-values --set ...` changes one value and keeps all the other values from the last release. Without `--reuse-values`, values you set earlier would fall back to the chart defaults.
- `helm history` lists revisions. After the upgrade you see revisions 1 and 2.
- `helm get values` shows only the values you overrode.
- `helm rollback RELEASE 1` goes back to revision 1's settings. `--dry-run` shows what would happen without doing it.

**Notice:** rollback does not go back in time. It creates a **new** revision (3) holding a copy of revision 1.

## Part B: our own chart

### B1. Anatomy of a chart

```bash
cd eks-helm-nodejs-app
ls -R
cat Chart.yaml
cat values.yaml
head -35 templates/deployment.yaml
```

The files:

| File | Role |
|---|---|
| `Chart.yaml` | The one mandatory file: name, `version` (the chart), `appVersion` (the app) |
| `values.yaml` | Default values. There is no account ID in it |
| `templates/` | Kubernetes YAML with `{{ ... }}` placeholders |
| `templates/_helpers.tpl` | Reusable snippets, such as the standard labels |
| `templates/NOTES.txt` | Text printed after install |

Template expressions in `templates/deployment.yaml`:

| Expression | Meaning |
|---|---|
| `{{ .Release.Name }}` | The name you gave at install time |
| `{{ .Values.replicaCount }}` | A value from `values.yaml` or `--set` |
| `{{ .Values.image.tag \| default .Chart.AppVersion }}` | Use `image.tag`; if empty, fall back to `appVersion` |
| `{{ required "Set image.repository ..." .Values.image.repository }}` | Stop with this message if the value is empty |
| `{{- include "nodejs.selectorLabels" . \| nindent 6 }}` | Insert a named snippet from `_helpers.tpl`, indented 6 spaces |

### B2. "Not magic": render locally

```bash
helm lint . --set image.repository=$REGISTRY/nodejs-simple-app
helm template web . --set image.repository=$REGISTRY/nodejs-simple-app | less
helm template web .
```

**What it does**

- `helm lint` checks the chart for mistakes.
- `helm template RELEASE CHART` prints the final YAML locally. Nothing reaches the cluster. The `.` means "the chart in this folder".
- The last command leaves out `image.repository` on purpose.

**You should see** the third command stop with an error: `Set image.repository to your ECR repository`.

**Notice:** Helm told you what was missing before anything touched the cluster.

### B3. Dry run against the cluster, then install

```bash
helm install web . -n demo --create-namespace \
  --set image.repository=$REGISTRY/nodejs-simple-app --dry-run --debug | tail -40
helm install web . -n demo --create-namespace --set image.repository=$REGISTRY/nodejs-simple-app
helm ls -n demo
kubectl -n demo get deploy,svc,pods
kubectl -n demo port-forward svc/web 8080:80
```

**What it does**

- `--create-namespace` creates `demo` if it does not exist.
- `--dry-run --debug` contacts the cluster, validates the release, and prints the manifests without installing. `tail -40` keeps the end of the output.
- The real install prints the `NOTES.txt` text with next steps.
- `kubectl get deploy,svc,pods` lists three resource types in one command.
- `port-forward` serves the app at <http://localhost:8080>, which shows `Version: 1.0`.

### B4. Upgrade by changing values, not files

```bash
helm upgrade web . -n demo --reuse-values --set app.version=2.0 --set app.color='#e0007a' --set replicaCount=4
kubectl -n demo rollout status deploy/web
helm history web -n demo
helm get values web -n demo
helm rollback web 1 -n demo
```

**You should see** the web page change to version 2.0 with a pink top border and 4 Pods (restart the port-forward if it dropped). `helm rollback web 1` brings back version 1.0 and 3 replicas.

**Notice:** you changed behaviour with settings, not by editing YAML.

### B5. Two releases of the same chart

```bash
helm install web2 . -n demo --set image.repository=$REGISTRY/nodejs-simple-app --set app.version=blue
kubectl -n demo get pods -L app.kubernetes.io/instance
kubectl -n demo get endpoints web web2
```

**What it does**

- A second release named `web2` from the same chart.
- `-L app.kubernetes.io/instance` adds a column with the release name label.
- `get endpoints` shows which Pod IPs each Service sends traffic to.

**Notice:** each Service selects only its own release's Pods, because the labels include the release name. An older version of this chart had a Service selector that matched no Pods, so the Service had **no endpoints**. That is one of the most common Helm mistakes: when a Service does not work, check `kubectl get endpoints`.

### B6. Package and publish to ECR

```bash
helm package .
aws ecr get-login-password --region $AWS_REGION | helm registry login --username AWS --password-stdin $REGISTRY
helm push eks-nodejs-helm-app-0.2.0.tgz oci://$REGISTRY/
helm show chart oci://$REGISTRY/eks-nodejs-helm-app --version 0.2.0
cd ~/src/aws-samples/kubernetes
```

**What it does**

- `helm package .` creates `eks-nodejs-helm-app-0.2.0.tgz` (name and version come from `Chart.yaml`).
- `helm registry login` works like `docker login`, using the same ECR token.
- `helm push FILE oci://REGISTRY/` uploads the chart to the ECR repository named after the chart.
- `helm show chart oci://...` reads it back from the registry.

**Notice:** the same chart can live in other places too. In Lab 2 you will use S3 as the repository (an `index.yaml` plus `.tgz` files). ECR is the AWS-native option.

## Check yourself

1. What does `helm template` do that `helm install --dry-run` does not need?
   <details><summary>Answer</summary><code>helm template</code> works entirely offline and does not contact the cluster. <code>--dry-run</code> on install also validates against the cluster.</details>
2. After `helm rollback web 1`, which revision number does `helm history` show as current?
   <details><summary>Answer</summary>A new revision, one higher than the last. Rollback creates a copy of the old settings as a new revision.</details>

## Cleanup

```bash
helm uninstall web web2 -n demo && kubectl delete namespace demo
helm uninstall aws-for-fluent-bit -n kube-system
eksctl delete podidentityassociation --cluster $CLUSTER --region $AWS_REGION \
  --namespace kube-system --service-account-name aws-for-fluent-bit
aws logs delete-log-group --log-group-name /aws/eks/$CLUSTER/fluentbit
rm -f eks-helm-nodejs-app/eks-nodejs-helm-app-*.tgz
```

- `helm uninstall` removes everything the release created.
- The log group is deleted separately, because logs outlive the Pods that wrote them.
- Keep the chart in ECR until the end of the course.
