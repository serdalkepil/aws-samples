# E2 (student): NetworkPolicy default deny

| | |
|---|---|
| **Module** | M6 |
| **Time** | About 6 minutes |

## Goal

Start with the Kubernetes default (everything can talk to everything), switch to **default deny** (everything breaks, even DNS), then allow exactly one path: `client` → `nginx` on port 80. An `intruder` Pod stays blocked.

## Key terms

| Term | Meaning |
|---|---|
| NetworkPolicy | A Kubernetes object that says which Pods may talk to which. It selects Pods by **labels**, not by IP |
| Ingress / Egress | Ingress is traffic coming **into** the selected Pods. Egress is traffic going **out** of them |
| Default deny | A policy that selects every Pod and allows nothing, so only later "allow" policies open paths |
| Enforcement | Policies are only rules. A component must apply them. Here the VPC CNI's node agent does, using eBPF |

## Before you start

The VPC CNI add-on is configured with `enableNetworkPolicy: "true"`.

## Steps

### 1. Check that enforcement is on

```bash
aws eks describe-addon --cluster-name $CLUSTER --addon-name vpc-cni --query addon.configurationValues
kubectl get pods -n kube-system -l k8s-app=aws-node -o jsonpath='{.items[0].spec.containers[*].name}{"\n"}'
```

**What it does**

- The first command prints the settings given to the VPC CNI add-on. You should see `{"enableNetworkPolicy": "true"}`.
- The second lists the container names in one `aws-node` Pod (one runs on each node).

**You should see** `aws-node aws-eks-nodeagent`. The second container is the node agent that enforces policies.

### 2. Deploy the app: everything is allowed

```bash
kubectl apply -f eks-course-demos/e2-network-policy/00-app.yaml
kubectl -n web wait --for=condition=Ready pod --all --timeout=90s
kubectl -n web exec client   -- wget -qO- -T 3 http://nginx | grep -o '<title>.*</title>'
kubectl -n web exec intruder -- wget -qO- -T 3 http://nginx | grep -o '<title>.*</title>'
```

The file creates the namespace `web` and four things in it:

| Object | Label | Purpose |
|---|---|---|
| Pod `nginx` + Service `nginx` | `app: nginx` | The web server we want to protect |
| Pod `client` | `app: client` | The Pod that is **allowed** to reach nginx |
| Pod `intruder` | `app: intruder` | The Pod that should be **blocked** |

**What it does**

- `kubectl wait ... pod --all` waits until every Pod in the namespace is Ready.
- `kubectl exec POD -- COMMAND` runs a command inside the Pod.
- `wget -qO- -T 3 http://nginx` fetches the page quietly (`-q`), to standard output (`-O-`), with a 3-second timeout (`-T 3`). `nginx` is the Service name, and DNS resolves it.
- `grep -o '<title>.*</title>'` prints just the page title.

**You should see** `<title>Welcome to nginx!</title>` from **both** Pods.

**Notice:** by default every Pod can reach every Pod, in every namespace.

### 3. Default deny

```bash
cat eks-course-demos/e2-network-policy/10-default-deny.yaml
kubectl apply -f eks-course-demos/e2-network-policy/10-default-deny.yaml
kubectl -n web exec client -- wget -qO- -T 3 http://nginx
```

The policy:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny
  namespace: web
spec:
  podSelector: {}                  # empty selector = every Pod in the namespace
  policyTypes: [Ingress, Egress]   # and no allow rules = nothing is allowed
```

**You should see** `wget: bad address 'nginx'`.

**Notice:** egress deny blocks **DNS** too, so the name `nginx` cannot even be looked up. This is the first thing that breaks when teams add a deny-all policy in production.

### 4. Allow exactly what is needed

```bash
cat eks-course-demos/e2-network-policy/20-allow-client-to-nginx.yaml
kubectl apply -f eks-course-demos/e2-network-policy/20-allow-client-to-nginx.yaml
kubectl -n web exec client   -- wget -qO- -T 3 http://nginx | grep -o '<title>.*</title>'
kubectl -n web exec intruder -- wget -qO- -T 3 http://nginx
kubectl -n web get networkpolicy
```

The file holds two policies:

```yaml
# 1) Egress from client: to nginx on port 80, plus DNS
kind: NetworkPolicy
metadata: { name: client-egress, namespace: web }
spec:
  podSelector: { matchLabels: { app: client } }     # applies to the client Pod
  policyTypes: [Egress]
  egress:
    - to: [ { podSelector: { matchLabels: { app: nginx } } } ]
      ports: [ { port: 80, protocol: TCP } ]
    - to:                                            # DNS (CoreDNS Pods carry k8s-app=kube-dns)
        - namespaceSelector: {}
          podSelector: { matchLabels: { k8s-app: kube-dns } }
      ports: [ { port: 53, protocol: UDP }, { port: 53, protocol: TCP } ]
---
# 2) Ingress to nginx: only from client, only port 80
kind: NetworkPolicy
metadata: { name: nginx-ingress-from-client, namespace: web }
spec:
  podSelector: { matchLabels: { app: nginx } }       # applies to the nginx Pod
  policyTypes: [Ingress]
  ingress:
    - from: [ { podSelector: { matchLabels: { app: client } } } ]
      ports: [ { port: 80, protocol: TCP } ]
```

**You should see**

- `client`: works again (`Welcome to nginx!`).
- `intruder`: still blocked (`bad address` or a timeout).
- `kubectl get networkpolicy` listing three policies.

**Notice:** you need **two** rules for one connection. The sender needs egress permission, and the receiver needs ingress permission. Pods are chosen by **labels**, so the rules keep working when Pod IPs change.

### 5. Defense in depth

NetworkPolicy filters Pod-to-Pod traffic by labels. Security groups filter at the network interface (and can also be applied to Pods). They work together; one does not replace the other.

## Check yourself

1. Why did `client` fail with `bad address 'nginx'` after default deny, when the rule only talked about traffic?
   <details><summary>Answer</summary>DNS lookups are egress traffic to the CoreDNS Pods. Default deny blocked egress, including DNS.</details>
2. Why do we need both a `client-egress` and a `nginx-ingress-from-client` policy?
   <details><summary>Answer</summary>Default deny blocks both directions. The client must be allowed to send, and nginx must be allowed to receive.</details>

## Cleanup

```bash
kubectl delete namespace web
```

Deleting the namespace removes the Pods, the Service, and all three policies.
