<p align="center">
  <img src="images/06-monitoring-banner.png" alt="Module 06: Monitoring on EKS" width="100%">
</p>

# Module 06 · Monitoring on EKS

> *"Find problems before your users do."*

| | |
|---|---|
| **Week** | 3 |
| **Track** | Both tracks |
| **Tools** | Prometheus, Grafana, Alertmanager, Helm, kube-prometheus-stack, Discord |
| **Project** | #06 Monitoring on EKS |
| **Interview prep** | 10 monitoring interview questions (below) |

A cluster can look "up" while an app is slowly running out of CPU. Monitoring shows you **what is happening right now**, and alerting **tells you** before your users notice. In this module you install the standard Kubernetes monitoring stack on EKS, watch real CPU and memory in Grafana, and send an alert to Discord.

---

## Step 1 · Watch the recording

Watch the full monitoring session first. Keep a terminal and Grafana open next to the video and follow along.

[![Watch the monitoring recording](images/06-recording-cover.png)](https://us06web.zoom.us/rec/share/laWy1D2s2d2Ha_EH7idYLdlqRmutqoG2Qnjig1ch3TsY7-ghU2vHyH-hjXgMDWLl.WV3FKDI7uunBsWsV)

▶️ **[Watch the monitoring recording on Zoom](https://us06web.zoom.us/rec/share/laWy1D2s2d2Ha_EH7idYLdlqRmutqoG2Qnjig1ch3TsY7-ghU2vHyH-hjXgMDWLl.WV3FKDI7uunBsWsV)**

🔑 **Passcode:** `3%8!uD=D`

### 📂 Source code used in the video

All the files and commands used in this recording are in the same repo as Modules 03 and 05: **[github.com/jadeja-rajpal/kubernetes-zidd3](https://github.com/jadeja-rajpal/kubernetes-zidd3)**, in the `monitoring` folder.

```bash
git clone https://github.com/jadeja-rajpal/kubernetes-zidd3.git     # or: git pull
cd kubernetes-zidd3/monitoring
```

### What you will learn

Tick these off as you go.

- [ ] **Why monitoring:** metrics vs logs vs traces, and what to watch (CPU, memory, errors, latency, restarts)
- [ ] **kube-prometheus-stack:** what's inside: Prometheus, Grafana, Alertmanager, the Prometheus Operator, node-exporter and kube-state-metrics
- [ ] **Installing it with Helm** into its own `monitoring` namespace, with a pinned chart version
- [ ] **EKS specifics:** why the control-plane targets (etcd, scheduler, controller manager) show as down on EKS
- [ ] **Opening the UIs** with `kubectl port-forward`, and reading the Grafana admin password from a Secret
- [ ] **Prometheus and PromQL basics:** targets, metrics, and queries like `rate()` and `sum by (pod)`
- [ ] **Grafana dashboards:** the ready-made dashboards for nodes, namespaces and Pods
- [ ] **Demo apps:** a quiet `web` app and a `stress` app that burns CPU, to see the difference live
- [ ] **Grafana alerting:** a Discord **contact point**, a **notification policy**, and an **alert rule** for CPU above 80% of the limit
- [ ] **Alert messages and recovery:** templates with `{{ $labels.pod }}`, and the **Resolved** message when things are fine again

**Key concepts at a glance:** Prometheus · Grafana · Alertmanager · Helm · node-exporter · kube-state-metrics · PromQL · Dashboards · Alerts · Discord

---

## 🖼️ Visual cheat sheet

### The kube-prometheus-stack on EKS
![Monitoring on EKS with kube-prometheus-stack](images/06-monitoring-stack.png)

---

## 🛠️ Step 2 · Hands-on task

### Task 1 · Dashboards and a CPU alert to Discord

**The goal:** install the monitoring stack on EKS, see a CPU-hungry app in Grafana, and get a **Firing** message in Discord, then a **Resolved** one when you fix it.

> 💸 This runs on an **EKS cluster** (see [Module 05](../05-eks-microservices/README.md)), which costs money while it runs. The stack needs some room: use **2 × `t3.medium`** nodes or bigger. **Delete the cluster when you're done.**

**Requirements**
1. Install **kube-prometheus-stack** with Helm, as release `kps`, in namespace `monitoring`, with the chart version used in the recording.
2. All the monitoring Pods are `Running`.
3. Log in to **Grafana** (port-forward) with the admin password from the Secret.
4. Deploy the two demo apps from the repo (`web` and `stress`) in namespace `demo`.
5. In Grafana, find the **CPU and memory** of both apps on a ready-made dashboard. The `stress` Pod should stand out.
6. Create a **Discord webhook** and a Grafana **contact point** for it. Send a test message.
7. Create an **alert rule** `CPU Usage`: fire when a Pod uses more than **80% of its CPU limit**, with a message that names the Pod.
8. Watch it **fire** in Discord. Then lower the `stress` app's CPU and watch it **resolve**.

<details>
<summary>💡 Hints (try first, then open)</summary>

Install (check the repo's `monitoring/README.md` for the exact version and flags):
```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm install kps prometheus-community/kube-prometheus-stack \
  --namespace monitoring --create-namespace --version 92.2.0

kubectl -n monitoring get pods
```

Grafana:
```bash
kubectl -n monitoring get secret kps-grafana -o jsonpath='{.data.admin-password}' | base64 -d; echo
kubectl -n monitoring port-forward svc/kps-grafana 3000:80        # open http://localhost:3000, user: admin
```

The alert query: each Pod's CPU as a **percentage of its CPU limit**.
```promql
sum by (pod) (rate(container_cpu_usage_seconds_total{namespace="demo", container!=""}[2m]))
/
sum by (pod) (kube_pod_container_resource_limits{namespace="demo", resource="cpu"})
* 100
```
- Discord: channel settings → **Integrations** → **Webhooks** → New Webhook → copy the URL.
- Grafana: **Alerting** → **Contact points** → add one of type **Discord** → paste the URL → **Test**.
- Grafana: **Alerting** → **Alert rules** → **New alert rule**. Paste the query, set the threshold to **is above 80**, and add a summary like `{{ $labels.pod }} is using a lot of CPU`.
- Make the "pending" period short (for example 1 minute) while you test, so you don't wait long.
- The `stress` Pod **must have a CPU limit**, or there's nothing to divide by.
</details>

**Check your work**

| Test | Command / where | Expected |
|---|---|---|
| Stack is running | `kubectl -n monitoring get pods` | Prometheus, Grafana (`3/3`), Alertmanager, operator, kube-state-metrics, one node-exporter per node, all `Running` |
| Prometheus scrapes | Prometheus UI → **Status → Targets** (port-forward 9090) | your nodes and Pods `UP` (EKS control-plane targets down: that's expected) |
| Grafana works | http://localhost:3000 | you're logged in, and the dashboards list is full |
| Demo apps visible | dashboard *Kubernetes / Compute Resources / Namespace (Pods)*, namespace `demo` | `stress` uses far more CPU than `web` |
| Test message | contact point → **Test** | a test message in your Discord channel ✅ |
| **Alert fires** | Alerting → Alert rules | `Normal` → `Pending` → **`Firing`**, and a Discord message naming the `stress` Pod ✅ |
| **Alert resolves** | lower the stress CPU, wait 2–3 minutes | a **Resolved** message in Discord ✅ |

**Think about it:**
1. Why is the alert based on **percentage of the limit** and not on raw CPU cores?
2. What should a good alert message contain, so the person woken up at 3 AM knows what to do?

**Clean up:**
```bash
kubectl delete namespace demo
helm -n monitoring uninstall kps
kubectl get crd -o name | grep monitoring.coreos.com | xargs kubectl delete    # Helm does not remove CRDs
kubectl delete namespace monitoring
```
Then delete the EKS cluster if you're done for the day.

---

## 📦 Project #06 · Monitoring on EKS

> *Install kube-prometheus-stack, build dashboards and alerts, then load-test and watch the HPA scale.*

Task 1 covers the stack, dashboards and alerts. To finish the project, add the **HPA from [Module 05 Part 2](../05-eks-microservices/README.md#part-2--kubernetes-autoscaling)**: run a load test and watch the replicas and CPU rise and fall on a Grafana dashboard.

---

## 🎤 Step 3 · Interview questions

Answer each one **out loud** before you open the hint. Interviewers want to hear how you think and which commands you reach for.

### Q1. What should you monitor in a Kubernetes cluster?
<details>
<summary>What a good answer covers</summary>

- **Nodes:** CPU, memory, disk and network (node-exporter). Is a node full or `NotReady`?
- **Pods and containers:** CPU and memory against requests and limits, **restarts**, `OOMKilled`, Pods stuck in `Pending` or `CrashLoopBackOff` (kube-state-metrics, cAdvisor).
- **Apps:** the **four golden signals**: latency, traffic, errors and saturation. Or **RED** for services: rate, errors, duration.
- **Cluster:** Deployments with fewer ready replicas than desired, the HPA at its max, PVCs filling up, expiring certificates.
- Metrics are only one part: add **logs** (what happened) and **traces** (where the time went in a request).
</details>

### Q2. How does Prometheus collect metrics?
<details>
<summary>What a good answer covers</summary>

- Prometheus **pulls** (scrapes) metrics over HTTP from `/metrics` endpoints, every 15–30 seconds, and stores them as **time series** in its own database.
- Targets are found by **service discovery**: in Kubernetes, through the API (Pods, Services, endpoints).
- Each series has a metric name and **labels**: `container_cpu_usage_seconds_total{namespace="demo", pod="stress-…"}`.
- Short-lived jobs that can't be scraped push to a **Pushgateway** instead.
- Prometheus evaluates **alerting rules** and sends firing alerts to **Alertmanager**, which groups, silences and routes them (to Slack, PagerDuty, email).
</details>

### Q3. What is in kube-prometheus-stack, and what does the Prometheus Operator do?
<details>
<summary>What a good answer covers</summary>

- One Helm chart that installs **Prometheus**, **Alertmanager**, **Grafana** (with ready-made dashboards), **node-exporter**, **kube-state-metrics**, and the **Prometheus Operator**, plus default alert rules.
- The **Operator** lets you configure monitoring with Kubernetes objects (CRDs) instead of editing Prometheus config files:
  - **ServiceMonitor** / **PodMonitor**: "scrape the Pods behind this Service".
  - **PrometheusRule**: alert and recording rules.
- So a team can add monitoring for their app by adding one ServiceMonitor next to their Deployment.
</details>

### Q4. node-exporter vs kube-state-metrics vs cAdvisor?
<details>
<summary>What a good answer covers</summary>

| | What it measures | Example |
|---|---|---|
| **node-exporter** | the **machine**: CPU, memory, disk, network of each node (runs as a DaemonSet) | `node_memory_MemAvailable_bytes` |
| **cAdvisor** (in the kubelet) | real **usage** of each container | `container_cpu_usage_seconds_total` |
| **kube-state-metrics** | the **state of Kubernetes objects** from the API: desired vs ready replicas, restarts, requests and limits | `kube_deployment_status_replicas_available` |

- Usage comes from cAdvisor. **What was asked for** (requests, limits, replicas) comes from kube-state-metrics. You often divide one by the other, as in the CPU alert.
</details>

### Q5. Counter vs gauge, and why do we use `rate()`?
<details>
<summary>What a good answer covers</summary>

- A **counter** only goes **up** (it resets to 0 on restart): total requests, total CPU seconds used. The raw value isn't useful by itself.
- A **gauge** goes up and down: memory in use, the number of Pods, temperature.
- `rate(counter[2m])` gives the **per-second increase** over the last 2 minutes, and handles counter resets. `rate(container_cpu_usage_seconds_total[2m])` = CPU cores in use.
- `sum by (pod)` adds up the series, keeping one per Pod.
- `irate()` uses only the last two points: more spiky, good for fast graphs, bad for alerts.
</details>

### Q6. Why are some targets down on EKS right after installing the stack?
<details>
<summary>What a good answer covers</summary>

- On EKS, **AWS runs the control plane**. etcd, the scheduler and the controller manager don't run on your nodes, and you can't scrape them.
- So their targets show as **down**, and a few default alerts about them may fire. That's expected.
- Fix: turn those scrape jobs and rules off in the chart values (for example `kubeEtcd.enabled: false`, `kubeScheduler.enabled: false`, `kubeControllerManager.enabled: false`).
- You can still see API server metrics. AWS also offers control-plane metrics and logs through CloudWatch.
</details>

### Q7. Grafana-managed alerts vs Prometheus/Alertmanager alerts?
<details>
<summary>What a good answer covers</summary>

- **Prometheus alerts:** rules live in Prometheus (as `PrometheusRule` objects), and firing alerts go to **Alertmanager**, which routes them. Rules are code: kept in Git and reviewed.
- **Grafana-managed alerts:** created in the Grafana UI, can query several data sources, and send through Grafana **contact points** and **notification policies**. Easy to start with, as in the recording.
- Both support labels, grouping, silences and routing to different channels.
- In a company, alert rules are usually kept **as code**, so they survive a reinstall and every change is reviewed.
</details>

### Q8. What makes a good alert?
<details>
<summary>What a good answer covers</summary>

- It's **actionable**: someone has to do something. If nobody acts on it, delete it or make it a dashboard.
- It alerts on **symptoms users feel** (errors, latency) more than on causes (CPU is high).
- It has a **`for:` duration** (for example 5 minutes), so short spikes don't page anyone.
- It has a **severity** (warning vs critical) and goes to the right channel or person.
- The message says **what, where and how bad** (`{{ $labels.pod }} at 92% of its CPU limit`), with a link to a dashboard or a **runbook**.
- It sends **Resolved** too. Too many noisy alerts cause **alert fatigue**, and then real ones get ignored.
</details>

### Q9. How do you keep Prometheus data when its Pod restarts, and how long do you keep it?
<details>
<summary>What a good answer covers</summary>

- By default the data is in the Pod's storage and can be lost. Give Prometheus a **PersistentVolume** (`storageSpec` in the chart values), which is an EBS volume on EKS.
- Set **retention** by time or size (for example 15 days or 50 GB). Prometheus is not meant for long-term storage.
- For months of data, or one view across many clusters: **Thanos**, **Grafana Mimir**, or **Amazon Managed Service for Prometheus** (remote write).
- Same for Grafana: persist its database, or keep dashboards as code (JSON in Git, provisioned by the chart).
</details>

### Q10. How do you give your team access to Grafana safely?
<details>
<summary>What a good answer covers</summary>

- `kubectl port-forward` is fine for you while learning, but not for a team.
- Put Grafana behind an **Ingress** with **HTTPS** (Module 05), on a private or internal load balancer if possible.
- **Change the default admin password** (store it in a Secret), and use **SSO** (Google, GitHub, Okta) with roles: Viewer, Editor, Admin.
- Never expose Prometheus or Alertmanager to the internet: they have no login of their own.
</details>

---

## 🧰 Command cheat sheet

| Topic | Commands to know |
|---|---|
| Install | `helm repo add prometheus-community https://prometheus-community.github.io/helm-charts`, `helm install kps prometheus-community/kube-prometheus-stack -n monitoring --create-namespace --version <v>` |
| Check | `kubectl -n monitoring get pods,svc`, `helm list -n monitoring` |
| Grafana | `kubectl -n monitoring get secret kps-grafana -o jsonpath='{.data.admin-password}' \| base64 -d`, `kubectl -n monitoring port-forward svc/kps-grafana 3000:80` |
| Prometheus | `kubectl -n monitoring port-forward svc/kps-kube-prometheus-stack-prometheus 9090:9090` → **Status → Targets** |
| Alertmanager | `kubectl -n monitoring port-forward svc/kps-kube-prometheus-stack-alertmanager 9093:9093` |
| Usage | `kubectl top nodes`, `kubectl top pods -A --sort-by=cpu` |
| PromQL | `rate(x[2m])`, `sum by (pod) (…)`, `kube_pod_container_resource_limits{resource="cpu"}`, `kube_pod_container_status_restarts_total` |
| Clean up | `helm -n monitoring uninstall kps`, then delete the `monitoring.coreos.com` CRDs |

---

## ✅ Check yourself

By the end of the week you should be able to:

- [ ] Name what to monitor in a cluster, and the four golden signals
- [ ] Explain how Prometheus scrapes, stores and alerts
- [ ] Install kube-prometheus-stack with Helm and open Grafana, Prometheus and Alertmanager
- [ ] Say what node-exporter, kube-state-metrics and cAdvisor each measure
- [ ] Write a PromQL query with `rate()` and `sum by (pod)`
- [ ] Find a CPU-hungry Pod on a Grafana dashboard
- [ ] Create a Grafana alert that sends Firing and Resolved messages to Discord
- [ ] Explain what makes an alert useful instead of noisy

Stuck on something? Write down the command, what you expected and what you got. Bring it to the **Saturday or Sunday live doubt session**.

---

⬅️ [Module 05: Amazon EKS & Microservices](../05-eks-microservices/README.md) &nbsp;·&nbsp; [Module 07: CI/CD Pipelines & GitOps](../07-cicd-gitops/README.md) ➡️

[Back to all modules](../../README.md)

---

<p align="center"><sub>© 2026 <b>DevOps Jadeja</b> (<a href="https://www.instagram.com/devops_jadeja/">@devops_jadeja</a>) · ZiDD 4.0<br>All content, images and code in this repo are for enrolled ZiDD 4.0 students only. Do not copy, resell or republish without written permission. See <a href="../../LICENSE">LICENSE</a>.</sub></p>
