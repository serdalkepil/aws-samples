# E5 (student): Load balancing with an NLB Service and an ALB Ingress

| | |
|---|---|
| **Module** | M6 |
| **Time** | About 10 minutes (load balancers take 2 to 3 minutes each to become active, so the instructor starts them, then talks) |

## Goal

The two ways traffic enters a cluster from outside:

1. A **Service of type LoadBalancer** creates a **Network Load Balancer (NLB)**: layer 4, sends traffic straight to Pod IPs.
2. An **Ingress** creates one **Application Load Balancer (ALB)** that routes by URL path to two different Services: layer 7.

## Key terms

| Term | Meaning |
|---|---|
| AWS Load Balancer Controller | A controller in the cluster that watches Services and Ingresses and creates the matching AWS load balancers |
| NLB | Network Load Balancer: layer 4 (TCP/UDP), fast, simple |
| ALB | Application Load Balancer: layer 7 (HTTP), can route by path or host |
| Ingress | A Kubernetes object holding HTTP routing rules. A controller turns it into a real load balancer |
| IP target mode | The load balancer sends traffic directly to Pod IPs, not to node ports |

## Setup (done by the instructor before class)

```bash
bash eks-course-demos/e5-load-balancing/install-lbc.sh
kubectl get ingressclass
```

The script creates an IAM policy for the controller, a Pod Identity association for its service account, and installs the Helm chart. `kubectl get ingressclass` should list `alb`.

## Part 1: NLB with a LoadBalancer Service

```bash
cat eks-simple-nginx/nginx-deployment.yaml
kubectl apply -f eks-simple-nginx/nginx-deployment.yaml
kubectl get svc nginx-project -w
```

The Service in the file:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-project
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-scheme: internet-facing
    service.beta.kubernetes.io/aws-load-balancer-nlb-target-type: ip
spec:
  type: LoadBalancer
  loadBalancerClass: service.k8s.aws/nlb
  selector:
    app: nginx-project
  ports:
    - port: 80
      targetPort: 80
```

**Notice, in the YAML**

| Line | Meaning |
|---|---|
| `type: LoadBalancer` | Ask for an external load balancer |
| `loadBalancerClass: service.k8s.aws/nlb` | Hand the Service to the AWS Load Balancer Controller, which creates an **NLB**. (Spelling matters: a misspelled field name is silently ignored.) |
| `scheme: internet-facing` | Reachable from the internet. Without it, the load balancer is internal |
| `nlb-target-type: ip` | The NLB targets Pod IPs directly |

The Deployment behind it runs 4 replicas of nginx, each with a small CPU/memory request.

**What it does** applies both objects. `kubectl get svc ... -w` watches until `EXTERNAL-IP` changes from `<pending>` to an NLB DNS name.

While it provisions, open **EC2 → Load Balancers**, select the new NLB, and look at **Target groups**: the targets are **Pod IPs**, not instances.

```bash
NLB=$(kubectl get svc nginx-project -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
curl -s http://$NLB | grep -o '<title>.*</title>'
kubectl get pods -l app=nginx-project -o wide
```

**What it does**

- The first line stores the NLB's DNS name using `jsonpath`.
- `curl -s URL` fetches the page silently, and `grep -o` prints only the title.
- `get pods -o wide` shows each Pod's IP, so you can compare with the target group.

**You should see** `<title>Welcome to nginx!</title>`. If the request fails, the DNS name may need another minute or two to propagate.

## Part 2: One ALB, two Services

```bash
less eks-nginx-traffic-sample/nginx-traffic-sample.yaml
kubectl apply -f eks-nginx-traffic-sample/nginx-traffic-sample.yaml
kubectl -n traffic-demo get ingress fruit -w
```

The file creates the namespace `traffic-demo`, two Deployments (`apple` and `banana`, each answering with its own name), two Services, and one Ingress:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: fruit
  namespace: traffic-demo
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/healthcheck-path: /
spec:
  ingressClassName: alb
  rules:
    - http:
        paths:
          - path: /apple
            pathType: Prefix
            backend:
              service:
                name: apple-service
                port: { number: 80 }
          - path: /banana
            pathType: Prefix
            backend:
              service:
                name: banana-service
                port: { number: 80 }
```

**Notice**

| Line | Meaning |
|---|---|
| `ingressClassName: alb` | The AWS Load Balancer Controller handles this Ingress |
| `path: /apple` and `/banana` | Two routing rules on one load balancer |
| `port: { number: 80 }` | The **Service** port, not a node port |
| `scheme` and `target-type: ip` | Same ideas as for the NLB |

**What it does** creates everything; `-w` waits for `ADDRESS` to fill in (2 to 3 minutes).

```bash
ALB=$(kubectl -n traffic-demo get ingress fruit -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
curl -s http://$ALB/apple
curl -s http://$ALB/banana
curl -s -o /dev/null -w '%{http_code}\n' http://$ALB/cherry
```

**What it does**

- `curl -s URL` prints the response body. The first two return `apple` and `banana`.
- In the third, `-o /dev/null` discards the body and `-w '%{http_code}\n'` prints just the HTTP status code.

**You should see** `apple`, `banana`, and `404` for `/cherry`. The 404 comes from the ALB itself, because no rule matches.

Console: **EC2 → Load Balancers → the ALB → Listeners → rules**. The rules `/apple*` and `/banana*` forward to two target groups.

**Notice:** one load balancer serves many Services. That is the reason Ingress exists. The older `ingress-nginx` controller was retired by the Kubernetes project in March 2026 and no longer gets security fixes. On EKS, use the AWS Load Balancer Controller, and for new designs look at the Gateway API, which the controller also supports.

## Optional: steady traffic for Container Insights and Lab 4

```bash
kubectl -n traffic-demo run traffic-generator --image=curlimages/curl:8.11.1 --restart=Never -- \
  sh -c "while true; do curl -s -o /dev/null http://$ALB/apple; curl -s -o /dev/null http://$ALB/banana; sleep 1; done"
```

This Pod requests both paths once per second, forever. The double quotes make your shell fill in `$ALB` before the command is sent into the Pod.

## Check yourself

1. How does a Service tell the controller to create an NLB and not a classic load balancer?
   <details><summary>Answer</summary><code>type: LoadBalancer</code> with <code>loadBalancerClass: service.k8s.aws/nlb</code>.</details>
2. Why use an Ingress with an ALB for the apple and banana Services, rather than two NLBs?
   <details><summary>Answer</summary>One ALB can route by URL path to many Services, so you run and pay for one load balancer instead of one per Service.</details>

## Cleanup

Delete the Services and Ingresses **before** anything else. Load balancers left behind block deletion of the VPC.

```bash
kubectl delete -f eks-nginx-traffic-sample/nginx-traffic-sample.yaml
kubectl delete -f eks-simple-nginx/nginx-deployment.yaml
```

Then open **EC2 → Load Balancers** and confirm both load balancers are gone (1 to 2 minutes). Only at the end of the course, uninstall the controller itself:

```bash
helm uninstall aws-load-balancer-controller -n kube-system
```
