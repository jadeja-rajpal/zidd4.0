<p align="center">
  <img src="images/05-eks-banner.png" alt="Module 05: Amazon EKS and Microservices" width="100%">
</p>

# Module 05 · Amazon EKS & Microservices

> *"Production Kubernetes the AWS way."*

| | |
|---|---|
| **Week** | 3 |
| **Track** | Both tracks |
| **Tools** | Amazon EKS, eksctl, kubectl, Helm, ingress-nginx |
| **Project** | #05 Microservices on EKS |
| **Interview prep** | 10 EKS and Ingress interview questions (below) |

In Module 03 you ran Kubernetes on your laptop with kind. Now you run it on **AWS**: a real EKS cluster with worker nodes in your own VPC. Then you'll see **why** every production cluster needs an **Ingress**: one load balancer in front of many apps, instead of one load balancer per app.

---

## Step 1 · Watch the recording

Watch the full EKS session first. Keep a terminal and the AWS console open next to the video and follow along.

[![Watch the EKS recording](images/05-recording-cover.png)](https://us06web.zoom.us/rec/share/AEOJSrecdNSOKi_RUEpK6th_VLgv542nUoHLIgx_DUHZPBgJZeoPx8JtEWAwFPCe.5r9isorPocGsvcmR)

▶️ **[Watch the EKS recording on Zoom](https://us06web.zoom.us/rec/share/AEOJSrecdNSOKi_RUEpK6th_VLgv542nUoHLIgx_DUHZPBgJZeoPx8JtEWAwFPCe.5r9isorPocGsvcmR)**

🔑 **Passcode:** `3RZ.GHRh`

### 📂 Source code used in the video

All the files used in the recording are in this repo: **[github.com/jadeja-rajpal/kubernetes-zidd3](https://github.com/jadeja-rajpal/kubernetes-zidd3)**

It's the same repo as [Module 03](../03-kubernetes-core/README.md). If you already cloned it, run `git pull` to get the latest.
```bash
git clone https://github.com/jadeja-rajpal/kubernetes-zidd3.git
cd kubernetes-zidd3
```

### What you will learn

Tick these off as you go.

- [ ] **What Amazon EKS is:** what AWS manages (the control plane) and what you manage (the worker nodes)
- [ ] **Tools:** installing and setting up `aws`, `eksctl`, `kubectl` and `helm`
- [ ] **Creating an EKS cluster with eksctl:** the cluster, a managed node group and the VPC it creates
- [ ] **Connecting to the cluster:** `aws eks update-kubeconfig` and how your IAM identity logs you in
- [ ] **Deploying apps on EKS:** the same Deployments and Services you wrote in Module 03
- [ ] **Why we need an Ingress:** the cost and mess of one LoadBalancer Service per app, shown live
- [ ] **Installing an Ingress controller:** ingress-nginx with Helm, behind one AWS load balancer
- [ ] **Ingress rules:** routing by **path** (`/app1`, `/app2`) and by **host** (`devops.local`)
- [ ] **Cleaning up:** deleting things in the right order, so no load balancer keeps costing money

**Key concepts at a glance:** Amazon EKS · eksctl · Node Groups · kubeconfig · Why Ingress · ingress-nginx · Helm · Path Routing · Host Routing

---

## 🖼️ Visual cheat sheets

### 1. Amazon EKS: who manages what
![Amazon EKS architecture](images/05-eks-architecture.png)

### 2. Why we need an Ingress
![Why we need an Ingress](images/05-why-ingress.png)

---

## 🛠️ Step 2 · Hands-on task

### Task 1 · EKS cluster + one Ingress for two apps

**The goal:** create an EKS cluster, see the problem of one load balancer per app, then fix it with an **Ingress controller**, so two apps share **one** load balancer.

> 💸 **This task costs real money while it runs:** the EKS control plane is billed per hour, plus the EC2 nodes and every load balancer. Do the whole task in **one sitting** and **finish the clean-up** at the end. Keep your budget alert from Module 04 on.

**You need:** your own AWS profile with admin rights (not the read-only `zidd-dev` user from Module 04), plus [`aws`](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html), [`eksctl`](https://eksctl.io/installation/), [`kubectl`](https://kubernetes.io/docs/tasks/tools/) and [`helm`](https://helm.sh/docs/intro/install/) installed.

**Part A: create the cluster**
1. Create a cluster `zidd-eks` in `ap-south-1` with a managed node group of **2 × `t3.medium`** nodes. It takes about 15–20 minutes.
2. Connect `kubectl` to it, and check that both nodes are `Ready`.

**Part B: the problem (one load balancer per app)**
1. Deploy two apps, `app1` and `app2`. Use `hashicorp/http-echo` so each replies with its own name (`hello from app1`, `hello from app2`).
2. Expose **both** as `type: LoadBalancer`.
3. Look at `kubectl get svc` and the **EC2 → Load Balancers** page: you now have **two** AWS load balancers, two URLs and two bills. Imagine 20 microservices.

**Part C: the fix (one Ingress)**
1. Change both Services to `type: ClusterIP`. Check that the two load balancers disappear from the AWS console.
2. Install **ingress-nginx** with Helm. Only **its** Service gets an AWS load balancer.
3. Create an **Ingress** for host `devops.local`, with `/app1 → app1` and `/app2 → app2`. You can start from the Ingress file in the [source code repo](https://github.com/jadeja-rajpal/kubernetes-zidd3).
4. Call both apps through the **one** load balancer.

<details>
<summary>💡 Hints (try first, then open)</summary>

**Part A:**
```bash
eksctl create cluster \
  --name zidd-eks \
  --region ap-south-1 \
  --nodegroup-name workers \
  --node-type t3.medium \
  --nodes 2

aws eks update-kubeconfig --name zidd-eks --region ap-south-1
kubectl get nodes
```
`eksctl` uses CloudFormation behind the scenes. Watch the stacks being created in the CloudFormation console.

**Part B:** one app (copy it for `app2`):
```yaml
# ZiDD 4.0 · DevOps Jadeja (@devops_jadeja) · github.com/jadeja-rajpal
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app1
spec:
  replicas: 2
  selector:
    matchLabels:
      app: app1
  template:
    metadata:
      labels:
        app: app1
    spec:
      containers:
        - name: app1
          image: hashicorp/http-echo:1.0
          args: ["-text=hello from app1", "-listen=:5678"]
          ports:
            - containerPort: 5678
---
apiVersion: v1
kind: Service
metadata:
  name: app1
spec:
  type: LoadBalancer        # Part C: change this to ClusterIP
  selector:
    app: app1
  ports:
    - port: 80
      targetPort: 5678
```

**Part C:** install ingress-nginx and find its load balancer:
```bash
helm upgrade --install ingress-nginx ingress-nginx \
  --repo https://kubernetes.github.io/ingress-nginx \
  --namespace ingress-nginx --create-namespace

kubectl get svc -n ingress-nginx ingress-nginx-controller   # wait for EXTERNAL-IP
```
You have no real DNS for `devops.local`, so send the host name in a header:
```bash
LB=$(kubectl get svc -n ingress-nginx ingress-nginx-controller \
  -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
curl -H "Host: devops.local" http://$LB/app1
curl -H "Host: devops.local" http://$LB/app2
```
A new AWS load balancer can take 2–3 minutes before its DNS name answers.
</details>

**Check your work**

| Test | Command | Expected |
|---|---|---|
| Cluster is up | `kubectl get nodes` | 2 nodes, `Ready` |
| B: two load balancers | `kubectl get svc` | `app1` and `app2` are `LoadBalancer`, each with its own `…elb.amazonaws.com` |
| C: apps are private now | `kubectl get svc app1 app2` | both `ClusterIP`, no external address |
| C: one load balancer | `kubectl get svc -n ingress-nginx` | only `ingress-nginx-controller` has an external address |
| C: Ingress is ready | `kubectl get ingress` | class `nginx`, host `devops.local`, an `ADDRESS` |
| **C: path routing works** | `curl -H "Host: devops.local" http://$LB/app1` and `/app2` | `hello from app1`, then `hello from app2` ✅ |
| C: host rule works | `curl http://$LB/app1` (no Host header) | `404 Not Found` from nginx: no rule matches ✅ |

**Think about it:**
1. You removed two load balancers and added one. With 20 microservices, how many load balancers would each approach need?
2. Why did the request **without** the `Host` header get a 404?

**Clean up, in this order:**
1. `helm uninstall ingress-nginx -n ingress-nginx`. This deletes its AWS load balancer. **Do this before deleting the cluster**, or the load balancer can be left behind, still costing money.
2. Delete your apps: `kubectl delete -f <your-files>`.
3. `eksctl delete cluster --name zidd-eks --region ap-south-1` (about 10 minutes).
4. Check the **EC2 → Load Balancers** page and the **CloudFormation** console: nothing from `zidd-eks` should be left.

---

## 📦 Project #05 · Microservices on EKS

> *Deploy a microservices application on EKS with an ALB and autoscaling.*

Task 1 is the base: a cluster, several services, and one Ingress in front. The project builds on it with an AWS **Application Load Balancer** and **autoscaling** (HPA and Cluster Autoscaler).

---

## 🎤 Step 3 · Interview questions

Answer each one **out loud** before you open the hint. Interviewers want to hear how you think and which commands you reach for.

### Q1. What is Amazon EKS, and what does AWS manage for you?
<details>
<summary>What a good answer covers</summary>

- EKS is **managed Kubernetes** on AWS. AWS runs the **control plane**: the API server and etcd across several AZs, with patching, backups and scaling.
- **You** manage the **worker nodes** (unless you use Fargate or EKS Auto Mode), the apps, and add-ons like the ingress controller.
- EKS connects Kubernetes to AWS: IAM for login, the VPC for Pod networking (VPC CNI), and load balancers and EBS volumes for Services and storage.
- Trade-off: you pay a per-hour fee for the control plane, and in return you don't run etcd or upgrade the masters yourself.
</details>

### Q2. What does `eksctl create cluster` actually create?
<details>
<summary>What a good answer covers</summary>

- `eksctl` builds everything through **CloudFormation** stacks:
  - a **VPC** with public and private subnets across AZs, an Internet Gateway, a NAT Gateway and route tables (Module 04),
  - the **EKS control plane**,
  - a **managed node group**: an Auto Scaling group of EC2 instances,
  - the **IAM roles** for the cluster and the nodes.
- It also writes your **kubeconfig**, so `kubectl` works straight away.
- In a company, the same thing is usually done with **Terraform** (Module 08), so it's versioned and repeatable.
</details>

### Q3. How does `kubectl` log in to an EKS cluster?
<details>
<summary>What a good answer covers</summary>

- `aws eks update-kubeconfig` adds the cluster to `~/.kube/config`, with a command that gets a **token from your AWS IAM identity**.
- EKS checks the token, then maps your IAM user or role to Kubernetes permissions. Newer clusters use **access entries**. Older ones use the `aws-auth` ConfigMap.
- So "I can see the cluster in the console but `kubectl` says Unauthorized" usually means your IAM identity has **no access entry** in the cluster.
- Check who you are with `aws sts get-caller-identity`.
</details>

### Q4. Managed node groups vs self-managed nodes vs Fargate?
<details>
<summary>What a good answer covers</summary>

- **Managed node groups:** AWS creates and updates the EC2 nodes for you, and drains them safely during upgrades. The usual choice.
- **Self-managed nodes:** your own Auto Scaling group. Full control (custom AMIs, special setups), but you handle updates yourself.
- **Fargate:** no nodes at all. Each Pod runs on its own AWS-managed compute. Good for small or bursty workloads, but no DaemonSets, and it costs more per Pod.
- Also worth knowing: **Karpenter** and **EKS Auto Mode**, which pick and launch the right nodes automatically.
</details>

### Q5. Why do we need an Ingress? Why not just use LoadBalancer Services?
<details>
<summary>What a good answer covers</summary>

- Every `type: LoadBalancer` Service creates **its own** AWS load balancer: 20 microservices means 20 load balancers, 20 bills and 20 URLs.
- An **Ingress** puts **one** load balancer in front of the cluster and routes HTTP requests by **path** (`/api`, `/app`) or **host** (`api.example.com`) to ClusterIP Services.
- It also gives you one place for **TLS certificates**, redirects, rewrites and rate limits.
- Use a plain LoadBalancer Service for **non-HTTP** traffic (TCP or UDP, like a database or MQTT).
</details>

### Q6. What is the difference between an Ingress and an Ingress controller?
<details>
<summary>What a good answer covers</summary>

- An **Ingress** is just a Kubernetes object: a set of **rules** ("host `devops.local`, path `/app1` → Service `app1`"). On its own it does nothing.
- An **Ingress controller** is the software running in the cluster that **reads those rules and does the routing**: for example ingress-nginx, Traefik, or the AWS Load Balancer Controller.
- `ingressClassName` (`nginx`, `alb`) says which controller should handle which Ingress.
- Classic mistake: you create an Ingress, but no controller is installed, so it never gets an `ADDRESS`.
</details>

### Q7. ingress-nginx vs the AWS Load Balancer Controller on EKS?
<details>
<summary>What a good answer covers</summary>

| | ingress-nginx | AWS Load Balancer Controller |
|---|---|---|
| Who routes | nginx Pods **inside** the cluster | the **AWS ALB** itself |
| AWS resource | one load balancer in front of the nginx Pods | an **ALB** per Ingress (or shared with an IngressGroup) |
| Works on | any cloud, or kind | AWS only |
| Extras | nginx features (rewrites, rate limits) | ACM certificates, WAF, Cognito, IP targets straight to Pods |

- Good to know: the community **ingress-nginx project was retired in 2026**, so new production setups on EKS usually use the **AWS Load Balancer Controller** or the newer **Gateway API**. ingress-nginx is still the simplest way to learn how an Ingress works.
</details>

### Q8. Path-based vs host-based routing, and what does `rewrite-target` do?
<details>
<summary>What a good answer covers</summary>

- **Path-based:** one host, different paths: `example.com/app1` → app1, `example.com/app2` → app2.
- **Host-based:** different host names: `api.example.com` → api, `shop.example.com` → shop. In DNS, all of them point to the same load balancer.
- You can combine both, as in the demo: host `devops.local` plus paths `/app1` and `/app2`.
- `nginx.ingress.kubernetes.io/rewrite-target: /` changes the path **before** it reaches the app. The app gets `/` instead of `/app1`, so it doesn't need to know which prefix it is served under.
- `pathType: Prefix` matches `/app1` and everything under it. `Exact` matches only that exact path.
</details>

### Q9. Your Ingress returns 404 or 503. How do you debug it?
<details>
<summary>What a good answer covers</summary>

1. `kubectl get ingress`: does it have an **ADDRESS**? If not, the controller isn't installed, or the `ingressClassName` is wrong.
2. **404 from nginx:** no rule matched. Check the **host** (are you sending the right `Host` header?) and the **path**.
3. **503:** a rule matched, but the backend has no healthy Pods. Run `kubectl get endpoints <svc>`: an empty list means the Service selector doesn't match the Pod labels, or the Pods aren't Ready.
4. Check the Service's `port` / `targetPort` against the container port.
5. Read the controller logs: `kubectl logs -n ingress-nginx deploy/ingress-nginx-controller`.
</details>

### Q10. How do you delete an EKS cluster without leaving costs behind?
<details>
<summary>What a good answer covers</summary>

- Delete what **Kubernetes created in AWS** first: Services of type LoadBalancer and Ingress controllers (their load balancers), and PersistentVolumeClaims (their EBS volumes). If you delete the cluster first, these can be left behind with nobody managing them.
- Then `eksctl delete cluster`, which removes the node group, the control plane and the VPC stacks.
- Check afterwards: **EC2 → Load Balancers**, **EC2 → Volumes**, **Elastic IPs**, **NAT Gateways**, and the **CloudFormation** stacks.
- In real teams: tag everything, and use budgets and Cost Explorer to catch leftovers.
</details>

---

## 🧰 Command cheat sheet

| Topic | Commands to know |
|---|---|
| Create | `eksctl create cluster --name <n> --region <r> --nodegroup-name workers --node-type t3.medium --nodes 2` |
| Connect | `aws eks update-kubeconfig --name <n> --region <r>`, `kubectl config get-contexts` |
| Inspect | `eksctl get cluster --region <r>`, `eksctl get nodegroup --cluster <n> --region <r>`, `kubectl get nodes -o wide` |
| Scale nodes | `eksctl scale nodegroup --cluster <n> --name workers --nodes 3 --region <r>` |
| Helm | `helm repo add <name> <url>`, `helm upgrade --install <release> <chart> -n <ns> --create-namespace`, `helm list -A`, `helm uninstall <release> -n <ns>` |
| Ingress | `kubectl get ingress`, `kubectl describe ingress <name>`, `kubectl get ingressclass` |
| Debug | `kubectl get endpoints <svc>`, `kubectl logs -n ingress-nginx deploy/ingress-nginx-controller` |
| Test | `curl -H "Host: devops.local" http://<lb-dns>/app1` |
| Delete | `helm uninstall ingress-nginx -n ingress-nginx`, then `eksctl delete cluster --name <n> --region <r>` |

---

## ✅ Check yourself

By the end of the week you should be able to:

- [ ] Explain what EKS manages and what you still manage
- [ ] Create an EKS cluster with eksctl and connect `kubectl` to it
- [ ] Explain how your IAM identity becomes a Kubernetes user
- [ ] Show, with numbers, why one LoadBalancer per app doesn't scale
- [ ] Install ingress-nginx with Helm and find its load balancer
- [ ] Write an Ingress with host and path rules, and test it with `curl -H "Host: …"`
- [ ] Debug an Ingress that returns 404 or 503
- [ ] Delete a cluster in the right order, and check that nothing is left costing money

Stuck on something? Write down the command, what you expected and what you got. Bring it to the **Saturday or Sunday live doubt session**.

---

⬅️ [Module 04: AWS Cloud Foundations](../04-aws-cloud-foundations/README.md) &nbsp;·&nbsp; [Module 06: Monitoring on EKS](../06-monitoring-on-eks/README.md) ➡️

[Back to all modules](../../README.md)

---

<p align="center"><sub>© 2026 <b>DevOps Jadeja</b> (<a href="https://www.instagram.com/devops_jadeja/">@devops_jadeja</a>) · ZiDD 4.0<br>All content, images and code in this repo are for enrolled ZiDD 4.0 students only. Do not copy, resell or republish without written permission. See <a href="../../LICENSE">LICENSE</a>.</sub></p>
