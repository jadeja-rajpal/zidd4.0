<p align="center">
  <img src="images/05-eks-banner.png" alt="Module 05: Amazon EKS and Microservices" width="100%">
</p>

# Module 05 · Amazon EKS & Microservices

> *"Production Kubernetes the AWS way."*

| | |
|---|---|
| **Week** | 3 |
| **Track** | Both tracks |
| **Tools** | Amazon EKS, eksctl, kubectl, Helm, ingress-nginx, metrics-server, Cluster Autoscaler |
| **Project** | #05 Microservices on EKS |
| **Interview prep** | 20 interview questions: EKS and Ingress, autoscaling, Helm (below) |

In Module 03 you ran Kubernetes on your laptop with kind. Now you run it on **AWS**: a real EKS cluster with worker nodes in your own VPC. You'll see **why** every production cluster needs an **Ingress** (one load balancer in front of many apps), make the cluster **scale itself** with the load, and package your apps with **Helm**.

### This module has three parts

| Part | Topic | Recording | Task |
|---|---|---|---|
| [Part 1](#part-1--eks-cluster-setup--ingress) | EKS cluster setup + why we need an Ingress (live example) | ▶️ Zoom | Task 1 |
| [Part 2](#part-2--kubernetes-autoscaling) | Autoscaling: HPA + Cluster Autoscaler | ▶️ Zoom | Task 2 |
| [Part 3](#part-3--helm-for-kubernetes) | Helm: charts, values, upgrades, rollbacks | ▶️ Zoom | Task 3 |

Watch them in order: each part builds on the one before. All the code is in **[kubernetes-zidd3](https://github.com/jadeja-rajpal/kubernetes-zidd3)**.

---

## Part 1 · EKS cluster setup + Ingress

### ▶️ Watch the recording

Watch the EKS session first. Keep a terminal and the AWS console open next to the video and follow along.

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

### 🖼️ Part 1 · Visual cheat sheets

#### 1. Amazon EKS: who manages what
![Amazon EKS architecture](images/05-eks-architecture.png)

#### 2. Why we need an Ingress
![Why we need an Ingress](images/05-why-ingress.png)

---

### 🛠️ Part 1 · Hands-on task

#### Task 1 · EKS cluster + one Ingress for two apps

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

## Part 2 · Kubernetes Autoscaling

Your app gets 10× more traffic at 9 PM than at 9 AM. Autoscaling adds **Pods** when the load goes up (HPA), adds **nodes** when those Pods don't fit (Cluster Autoscaler), and removes both when the load drops.

### ▶️ Watch the recording

[![Watch the autoscaling recording](images/05-recording-cover-autoscaling.png)](https://us06web.zoom.us/rec/share/6BUepGYo9JG_TWeT2WwKGiFhnztRyFHDiAG3v9kB-gnKsvFKneHJyPrUOA30w2cu.Xyslct6OEFRHRjaZ)

▶️ **[Watch the autoscaling recording on Zoom](https://us06web.zoom.us/rec/share/6BUepGYo9JG_TWeT2WwKGiFhnztRyFHDiAG3v9kB-gnKsvFKneHJyPrUOA30w2cu.Xyslct6OEFRHRjaZ)**

🔑 **Passcode:** `g6+x@CY?`

### 📂 Source code used in the video

All the files and commands used in this recording are in the same repo: **[github.com/jadeja-rajpal/kubernetes-zidd3](https://github.com/jadeja-rajpal/kubernetes-zidd3)**. The repo's main README is the step-by-step autoscaling guide.

### What you will learn

- [ ] **Why autoscaling:** handle traffic spikes, and stop paying for idle capacity
- [ ] **metrics-server:** where Pod and node CPU numbers come from (`kubectl top`)
- [ ] **Requests and limits:** why the HPA needs a CPU **request** to calculate a percentage
- [ ] **HPA (Horizontal Pod Autoscaler):** target CPU, min and max replicas, and how it decides the replica count
- [ ] **Load testing:** generate traffic and watch the HPA scale up, then back down
- [ ] **Cluster Autoscaler:** Pods stuck in `Pending` → new nodes, and empty nodes → removed
- [ ] **Node group limits:** min, desired and max size of the Auto Scaling group
- [ ] **IRSA:** giving the Cluster Autoscaler AWS permissions through an IAM role for its service account
- [ ] **HPA + Cluster Autoscaler together**, end to end, and how scale-down works

### 🖼️ Part 2 · Visual cheat sheet

![Autoscaling: HPA and Cluster Autoscaler](images/05-autoscaling.png)

### 🛠️ Part 2 · Hands-on task

#### Task 2 · Make the cluster scale with the load

**The goal:** watch Kubernetes add Pods, then nodes, on its own, and remove them again when the load stops.

> 💸 Use the EKS cluster from Task 1 (or create it again), and **delete it when you're done**.

**Requirements**
1. `kubectl top nodes` shows numbers. If it doesn't, install **metrics-server** (on EKS, as an add-on).
2. Deploy the `php-apache` demo app (image `registry.k8s.io/hpa-example`) with a **CPU request** of `500m`, and a Service in front of it.
3. Create an **HPA**: target **50% CPU**, min **1**, max **10** replicas.
4. Generate load and watch the replicas go up.
5. Install the **Cluster Autoscaler** (follow the repo's README: OIDC provider, IAM policy, IRSA, Helm install). Set the node group's **max size** above 2.
6. Push the load until Pods go `Pending`, and watch a **new node** join.
7. Stop the load and watch everything scale back down.

<details>
<summary>💡 Hints (try first, then open)</summary>

```bash
kubectl top nodes                              # metrics-server works?

kubectl autoscale deployment php-apache --cpu-percent=50 --min=1 --max=10
kubectl get hpa -w                             # terminal 1
kubectl get pods -w                            # terminal 2
kubectl get nodes -w                           # terminal 3

# terminal 4: the load generator (Ctrl+C to stop)
kubectl run load --rm -it --image=busybox:1.36 --restart=Never -- \
  /bin/sh -c "while sleep 0.01; do wget -q -O- http://php-apache; done"
```
- The HPA formula: `desired = ceil(current × currentCPU ÷ targetCPU)`. One Pod at 180% with a 50% target → 4 Pods.
- The Cluster Autoscaler looks at **requests**, not real usage: a Pod is `Pending` when no node has enough **requested** CPU or memory free.
- Scale-down is slow on purpose: the HPA waits about 5 minutes, and the Cluster Autoscaler about 10 minutes before removing a node.
</details>

**Check your work**

| Test | Command | Expected |
|---|---|---|
| Metrics work | `kubectl top pods` | CPU and memory numbers |
| HPA sees the load | `kubectl get hpa` | `TARGETS` above `50%`, `REPLICAS` going up ✅ |
| Pods hit the limit | `kubectl get pods` | some Pods `Pending` |
| CA adds a node | `kubectl get nodes` | a **third** node joins, then the Pending Pods start ✅ |
| CA explains itself | `kubectl -n kube-system logs deploy/<cluster-autoscaler> \| grep -i scale` | scale-up decisions |
| Scale-down | stop the load, wait about 10 minutes | replicas back to 1, then the extra node is removed ✅ |

**Clean up:** delete the HPA, the app and the load generator, uninstall the Cluster Autoscaler with Helm, then delete the cluster if you're done for the day.

---

## Part 3 · Helm for Kubernetes

So far you wrote one YAML file per object, and copied them again for every environment. **Helm** packages them into a **chart**: write the templates once, and change only the **values** for dev and prod.

### ▶️ Watch the recording

[![Watch the Helm recording](images/05-recording-cover-helm.png)](https://us06web.zoom.us/rec/share/yreylxDAYJy7FB63mYfdhJcNkF5oHegpWIDC-KPG4C1GOABPNCgCom1f8YADLcM.2NtNho00XjQbWiJE)

▶️ **[Watch the Helm recording on Zoom](https://us06web.zoom.us/rec/share/yreylxDAYJy7FB63mYfdhJcNkF5oHegpWIDC-KPG4C1GOABPNCgCom1f8YADLcM.2NtNho00XjQbWiJE)**

🔑 **Passcode:** `Efnh@FE1`

### 📂 Source code used in the video

The chart used in this recording is in the same repo: **[github.com/jadeja-rajpal/kubernetes-zidd3](https://github.com/jadeja-rajpal/kubernetes-zidd3)**, in the `demo-app` folder.

### What you will learn

- [ ] **What Helm is:** the package manager for Kubernetes, like `apt` or `npm`
- [ ] **The words:** chart, release, values, template and revision
- [ ] **Chart structure:** `Chart.yaml`, `values.yaml` and the `templates/` folder
- [ ] **Templating:** filling YAML with `{{ .Values.backend.replicas }}`
- [ ] **Render before you install:** `helm template` to see the final YAML
- [ ] **Install, list and upgrade:** `helm install`, `helm list`, `helm upgrade --set`
- [ ] **One chart, many environments:** dev and prod in different namespaces, with `-f values-prod.yaml`
- [ ] **History and rollback:** `helm history` and `helm rollback`
- [ ] **Public charts:** `helm repo add`, like the ingress-nginx chart from Part 1

### 🖼️ Part 3 · Visual cheat sheet

![Helm: charts, values, releases and revisions](images/05-helm.png)

### 🛠️ Part 3 · Hands-on task

#### Task 3 · One chart, two environments, one rollback

**The goal:** deploy the same chart to **dev** and **prod** with different values, break a release on purpose, and roll it back.

> 💡 Helm works the same on any cluster. To save money, you can do this task on your **kind** cluster from [Module 03](../03-kubernetes-core/README.md).

**Requirements**
1. Clone [kubernetes-zidd3](https://github.com/jadeja-rajpal/kubernetes-zidd3) and render the `demo-app` chart with `helm template` **before** installing anything.
2. Install release `demo-dev` in namespace `dev` with the default `values.yaml`.
3. Install release `demo-prod` in namespace `prod` with `values-prod.yaml`.
4. Upgrade `demo-dev` to **3** backend replicas with `--set`.
5. Break it: upgrade `demo-dev` with an image tag that doesn't exist. Watch the Pods fail.
6. **Roll back** to the last good revision.
7. Uninstall both releases.

<details>
<summary>💡 Hints (try first, then open)</summary>

```bash
helm template demo ./demo-app | less                      # the final YAML, nothing installed

helm install demo-dev  ./demo-app -n dev  --create-namespace
helm install demo-prod ./demo-app -n prod --create-namespace -f demo-app/values-prod.yaml
helm list -A

helm upgrade demo-dev ./demo-app -n dev --set backend.replicas=3
helm upgrade demo-dev ./demo-app -n dev --set backend.replicas=3 --set backend.tag=does-not-exist

helm history demo-dev -n dev
helm rollback demo-dev 2 -n dev
```
`helm get values demo-dev -n dev` shows the values a release is running with.

**Watch out:** as soon as you pass any value, `helm upgrade` starts again from the chart defaults **plus only the values you pass this time**. That's why the "break it" command passes `backend.replicas=3` again.
</details>

**Check your work**

| Test | Command | Expected |
|---|---|---|
| Two releases | `helm list -A` | `demo-dev` in `dev`, `demo-prod` in `prod` |
| Different values | `kubectl get deploy -n dev` and `-n prod` | different replica counts, from `values.yaml` and `values-prod.yaml` |
| Upgrade worked | `kubectl get deploy backend -n dev` | `3/3` |
| Broken release | `kubectl get pods -n dev` | new backend Pods in `ImagePullBackOff` ❌ |
| History | `helm history demo-dev -n dev` | revisions 1, 2, 3 |
| Rollback worked | `helm rollback demo-dev 2 -n dev`, then `kubectl get pods -n dev` | all Pods `Running` again, and a new revision 4 ✅ |

**Clean up:** `helm uninstall demo-dev -n dev` and `helm uninstall demo-prod -n prod`, then delete the two namespaces.

---

## 📦 Project #05 · Microservices on EKS

> *Deploy a microservices application on EKS with an ALB and autoscaling.*

Tasks 1–3 give you all the pieces: a cluster, several services behind one Ingress (Part 1), autoscaling (Part 2), and a Helm chart for dev and prod (Part 3). The project puts them together for a microservices app, behind an AWS **Application Load Balancer**.

---

## 🎤 Interview questions

Answer each one **out loud** before you open the hint. Interviewers want to hear how you think and which commands you reach for.

### Part 1 · EKS and Ingress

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

### Part 2 · Autoscaling

### Q11. How does the HPA decide how many Pods to run?
<details>
<summary>What a good answer covers</summary>

- It reads Pod metrics from **metrics-server** (or custom metrics) every 15 seconds.
- CPU utilization is measured **as a percentage of the CPU request**, so Pods **must have requests**, or the HPA shows `<unknown>`.
- Formula: `desired = ceil(current replicas × current value ÷ target value)`, kept between `minReplicas` and `maxReplicas`.
- Scale-up is fast. Scale-down waits a **stabilization window** (5 minutes by default) so the replica count doesn't flap.
- It can also scale on memory, or on custom metrics like requests per second or queue length (with KEDA or a Prometheus adapter).
</details>

### Q12. HPA vs VPA vs Cluster Autoscaler?
<details>
<summary>What a good answer covers</summary>

- **HPA:** more or fewer **Pods** (horizontal).
- **VPA:** bigger or smaller **requests** for each Pod (vertical). Usually it recreates Pods to apply them. Don't use it together with an HPA on the same CPU metric.
- **Cluster Autoscaler:** more or fewer **nodes**, based on Pending Pods and empty nodes.
- They work together: the HPA adds Pods, the Pods don't fit, the Cluster Autoscaler adds nodes.
- **Karpenter** is the newer alternative to the Cluster Autoscaler on EKS: it launches right-sized EC2 instances directly, without node groups.
</details>

### Q13. `kubectl get hpa` shows `<unknown>/50%`. What's wrong?
<details>
<summary>What a good answer covers</summary>

1. **metrics-server** is missing or broken: check `kubectl top pods`, and its Pod and logs in `kube-system`.
2. The Pods have **no CPU request**, so there's nothing to calculate a percentage of.
3. The HPA targets the wrong Deployment name, or the Pods aren't Ready yet.
4. It just started: the first numbers take a minute.
- `kubectl describe hpa <name>` shows the exact reason in its events.
</details>

### Q14. When does the Cluster Autoscaler add or remove a node?
<details>
<summary>What a good answer covers</summary>

- **Add:** when Pods are `Pending` because no node has enough **requested** CPU or memory free (or because of taints and node selectors). It grows the node group's Auto Scaling group, up to its **max size**.
- It looks at **requests**, not real usage: a node at 10% real CPU can still be "full".
- **Remove:** when a node is under-used for about 10 minutes **and** its Pods can move elsewhere. It drains the node first, respecting PodDisruptionBudgets.
- A new node takes a few minutes, because a real EC2 instance has to boot and join.
</details>

### Q15. What is IRSA, and why does the Cluster Autoscaler need it?
<details>
<summary>What a good answer covers</summary>

- The Cluster Autoscaler runs as a Pod, but it calls **AWS APIs** (Auto Scaling, EC2) to change the node group size.
- **IRSA (IAM Roles for Service Accounts)** links a Kubernetes **service account** to an **IAM role** through the cluster's **OIDC provider**. Only Pods using that service account get the role's permissions, as temporary credentials.
- It's better than giving the permissions to the **node's** IAM role, which would give them to every Pod on the node.
- **EKS Pod Identity** is the newer, simpler way to do the same thing.
</details>

### Part 3 · Helm

### Q16. What is Helm, and why use it?
<details>
<summary>What a good answer covers</summary>

- Helm is the **package manager for Kubernetes**. A **chart** is a folder of YAML **templates** plus default **values**.
- Without it, you copy the same YAML for dev, staging and prod and edit it by hand. With it, you change only the values file.
- It tracks every install as a **release** with **revisions**, so you can upgrade and roll back with one command.
- It also lets you install other people's software in one line: ingress-nginx, kube-prometheus-stack, the Cluster Autoscaler.
</details>

### Q17. Chart vs release vs revision vs values?
<details>
<summary>What a good answer covers</summary>

- **Chart:** the package (templates + `values.yaml` + `Chart.yaml`).
- **Values:** the settings that fill in the templates. Defaults come from `values.yaml`, and you override them with `-f file.yaml` or `--set key=value`.
- **Release:** one installed copy of a chart, with a name, in a namespace. The same chart can be installed many times (`demo-dev`, `demo-prod`).
- **Revision:** a version of a release. Every install, upgrade and rollback creates a new one.
- Helm 3 stores release information as **Secrets** in the release's namespace. There is no server-side component (Tiller was removed in Helm 3).
</details>

### Q18. How do you deploy the same app to dev and prod with Helm?
<details>
<summary>What a good answer covers</summary>

- One chart, one values file per environment: `values.yaml` (defaults or dev) and `values-prod.yaml` with only the differences (replicas, resources, image tag, domains).
- `helm upgrade --install demo-prod ./chart -n prod -f values-prod.yaml`.
- Keep the values files in Git, so every change is reviewed and traceable.
- Never put real secrets in values files: use Kubernetes Secrets from a secret manager, or sealed or external secrets.
</details>

### Q19. A `helm upgrade` broke production. What do you do?
<details>
<summary>What a good answer covers</summary>

1. `helm history <release> -n <ns>` to find the last good revision.
2. `helm rollback <release> <revision> -n <ns>`. This creates a **new** revision with the old settings.
3. Check: `kubectl rollout status`, the Pods, and the app itself.
4. Then find the cause: `helm diff` (plugin), `helm get values`, and `helm get manifest` for both revisions.
- Prevention: `helm upgrade --atomic` rolls back automatically if the upgrade fails, and `--wait` waits until the resources are ready.
</details>

### Q20. How do you check a chart before installing it?
<details>
<summary>What a good answer covers</summary>

- `helm lint ./chart`: finds chart mistakes.
- `helm template ./chart -f values-prod.yaml`: shows the final YAML **without** touching the cluster. Pipe it to `kubectl apply --dry-run=server -f -` to validate it against the cluster.
- `helm install --dry-run --debug`: shows what would be installed.
- `helm diff upgrade` (plugin): shows exactly what an upgrade would change.
- In CI, run lint and template on every pull request.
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
| Autoscaling | `kubectl top nodes/pods`, `kubectl autoscale deploy <d> --cpu-percent=50 --min=1 --max=10`, `kubectl get hpa -w`, `kubectl describe hpa <name>` |
| Helm charts | `helm template <r> ./chart`, `helm lint ./chart`, `helm get values <r> -n <ns>`, `helm history <r> -n <ns>`, `helm rollback <r> <rev> -n <ns>` |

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
- [ ] Explain how the HPA calculates replicas, and why Pods need CPU requests
- [ ] Show the HPA adding Pods and the Cluster Autoscaler adding a node
- [ ] Explain IRSA in two sentences
- [ ] Install one Helm chart to dev and prod with different values
- [ ] Upgrade a Helm release, then roll it back

Stuck on something? Write down the command, what you expected and what you got. Bring it to the **Saturday or Sunday live doubt session**.

---

⬅️ [Module 04: AWS Cloud Foundations](../04-aws-cloud-foundations/README.md) &nbsp;·&nbsp; [Module 06: Monitoring on EKS](../06-monitoring-on-eks/README.md) ➡️

[Back to all modules](../../README.md)

---

<p align="center"><sub>© 2026 <b>DevOps Jadeja</b> (<a href="https://www.instagram.com/devops_jadeja/">@devops_jadeja</a>) · ZiDD 4.0<br>All content, images and code in this repo are for enrolled ZiDD 4.0 students only. Do not copy, resell or republish without written permission. See <a href="../../LICENSE">LICENSE</a>.</sub></p>
