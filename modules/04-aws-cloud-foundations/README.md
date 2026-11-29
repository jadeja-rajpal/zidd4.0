<p align="center">
  <img src="images/04-aws-banner.png" alt="Module 04: AWS Cloud Foundations" width="100%">
</p>

# Module 04 · AWS Cloud Foundations

> *"Build enterprise-grade cloud foundations."*

| | |
|---|---|
| **Week** | 2 |
| **Track** | Both tracks |
| **Tools** | AWS Console, AWS CLI, IAM, S3, CloudFront, VPC, EC2 |
| **Project** | #04 Multi-AZ VPC on AWS |
| **Interview prep** | 10 AWS interview questions (below) |

Every company you'll work for runs on a cloud, and AWS is the biggest one. This module sets up the foundations every AWS project needs: **who** can do what (IAM), **where** things run (regions and AZs), **how** to serve a website globally (S3 + CloudFront), and **the private network** your servers live in (VPC). EKS in Module 05 runs inside exactly this kind of VPC.

---

## Step 1 · Watch the recording

Watch the full AWS session first. Keep the AWS console open next to the video and follow along.

[![Watch the AWS recording](images/04-recording-cover.png)](https://us06web.zoom.us/rec/share/_hY8cIqhuGKRLFa6Ye96s6tncJxJNg9GV55qIQr9_iZnR6cA-1AW-fvms-HsqeaO.R-nBPthgLo0-46IM)

▶️ **[Watch the AWS recording on Zoom](https://us06web.zoom.us/rec/share/_hY8cIqhuGKRLFa6Ye96s6tncJxJNg9GV55qIQr9_iZnR6cA-1AW-fvms-HsqeaO.R-nBPthgLo0-46IM)**

🔑 **Passcode:** `7d*NSu?Z`

### What you will learn

Tick these off as you go.

- [ ] **AWS global infrastructure:** regions, Availability Zones (AZs) and edge locations, and how to choose a region
- [ ] **Securing the root account:** MFA, never using root for daily work, and a billing budget alert
- [ ] **IAM users:** console login and access keys for the CLI
- [ ] **IAM groups:** giving permissions to a team instead of one person at a time
- [ ] **IAM policies:** reading the JSON (`Effect`, `Action`, `Resource`), AWS managed vs custom policies, and least privilege
- [ ] **AWS CLI:** `aws configure`, and checking who you are with `aws sts get-caller-identity`
- [ ] **S3:** buckets, objects, Block Public Access and bucket policies
- [ ] **Static website hosting on S3:** `index.html`, `error.html` and the website endpoint
- [ ] **CloudFront:** a CDN in front of S3 for HTTPS, speed and caching, with Origin Access Control (OAC) and cache invalidation
- [ ] **VPC from scratch:** the CIDR block, and public and private subnets across two AZs
- [ ] **Internet Gateway, NAT Gateway and route tables:** what makes a subnet "public" or "private"
- [ ] **Security groups:** controlling traffic, and launching EC2 inside your own VPC

**Key concepts at a glance:** Regions & AZs · IAM Users · Groups · Policies · S3 · Static Website · CloudFront · VPC · Subnets · NAT Gateway

---

## 🖼️ Visual cheat sheets

### 1. Static website: S3 + CloudFront
![Static website with S3 and CloudFront](images/04-s3-cloudfront.png)

### 2. VPC from scratch: 2 AZs, public and private subnets
![VPC with public and private subnets across two AZs](images/04-vpc-architecture.png)

---

## 🛠️ Step 2 · Hands-on tasks

You need an **AWS account** and the **[AWS CLI v2](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)** installed.

> 💸 **Before you touch anything, set a budget alert:** Billing and Cost Management → **Budgets** → Create budget → "Zero spend budget" or a small monthly budget with an email alert.
>
> Most of this module is free or very cheap, but the **NAT Gateway in Task 3 is charged by the hour** even when nothing uses it. **Delete it the same day.** Each task ends with a clean-up step: do it.

Use one region for everything. The examples use **`ap-south-1` (Mumbai)**.

---

### Task 1 · IAM: a user and a group with least privilege

**The goal:** stop using the root account. Create a team group with limited permissions, put a user in it, and prove the user can do **only** what the group allows.

**Requirements**
1. Turn on **MFA for the root user**. From now on, log in as root only for billing and account settings.
2. Create a group `devops-team` and attach the AWS managed policy **`AmazonS3ReadOnlyAccess`**.
3. Create a user `zidd-dev` with **console access**, and add it to `devops-team` (attach **no** policies to the user directly).
4. Create an **access key** for `zidd-dev` and configure the CLI with it.
5. Prove the permissions: the user **can** list S3 buckets, but **cannot** list EC2 instances or create a bucket.

<details>
<summary>💡 Hints (try first, then open)</summary>

- Root MFA: click your account name (top right) → **Security credentials** → **Assign MFA device**.
- In the **IAM** console: **User groups** → Create group → attach `AmazonS3ReadOnlyAccess`. Then **Users** → Create user → tick "Provide user access to the AWS Management Console" → add to group.
- Access key: open the user → **Security credentials** → **Create access key** → "Command Line Interface (CLI)". Download it once: you can't see the secret again.

Configure a separate CLI profile, so you don't overwrite your own:
```bash
aws configure --profile zidd-dev
# AWS Access Key ID:      AKIA...
# AWS Secret Access Key:  ********
# Default region name:    ap-south-1
# Default output format:  json
```

What the policy looks like inside (open it in IAM → Policies):
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:Get*", "s3:List*", "s3:Describe*"],
      "Resource": "*"
    }
  ]
}
```
Anything not allowed is **denied by default**.
</details>

**Check your work**

| Test | Command | Expected |
|---|---|---|
| Who am I? | `aws sts get-caller-identity --profile zidd-dev` | `"Arn": "arn:aws:iam::<account-id>:user/zidd-dev"` |
| S3 read is allowed | `aws s3 ls --profile zidd-dev` | a list of buckets (or empty, with no error) ✅ |
| EC2 is denied | `aws ec2 describe-instances --profile zidd-dev` | `An error occurred (UnauthorizedOperation)` ✅ |
| S3 write is denied | `aws s3 mb s3://zidd-test-$RANDOM --profile zidd-dev` | `AccessDenied` ✅ |
| Root is protected | IAM → **Dashboard** | no security warning about root MFA |

**Think about it:** why attach the policy to the **group** and not to the user? What happens on the day 20 new engineers join, or one of them leaves?

**Bonus:** write a **custom policy** that allows read **and** write, but only on **one** bucket (`arn:aws:s3:::your-bucket` and `arn:aws:s3:::your-bucket/*`). Attach it to the group and test it.

**Clean up:** deactivate the access key when you're done practicing. Keep the user and the group: you'll reuse them.

---

### Task 2 · Host a static website with S3 + CloudFront

**The goal:** put a small website on S3, then serve it worldwide over **HTTPS** through CloudFront, with the bucket **closed to the public**.

**Part A: S3 static website hosting**
1. Create a bucket with a **globally unique** name, for example `zidd-site-<your-name>`, in `ap-south-1`.
2. Upload an `index.html` and an `error.html`.
3. Turn on **Static website hosting** (index document `index.html`, error document `error.html`).
4. Make the objects publicly readable: turn off **Block Public Access** for this bucket and add a public-read **bucket policy**.
5. Open the **website endpoint** from the bucket's **Properties** tab. Then open a page that doesn't exist and check you get `error.html`.

**Part B: put CloudFront in front, then lock the bucket**
1. Create a **CloudFront distribution**. As the origin, choose the S3 bucket (the bucket itself, **not** the website endpoint) with **Origin Access Control (OAC)**.
2. Set the **default root object** to `index.html`, and redirect HTTP to HTTPS.
3. Update the bucket policy so **only your distribution** can read the objects (CloudFront gives you the policy to copy). Remove the public-read statement and turn **Block Public Access back on**.
4. Open `https://<id>.cloudfront.net`. It works, over HTTPS.
5. Change `index.html`, upload it again, and check the CloudFront URL. You still see the **old** page, because it's cached. Create an **invalidation** for `/*` and check again.

<details>
<summary>💡 Hints (try first, then open)</summary>

A small page to start with:
```html
<!-- ZiDD 4.0 · DevOps Jadeja (@devops_jadeja) · github.com/jadeja-rajpal -->
<!doctype html>
<html>
  <head><meta charset="utf-8"><title>ZiDD 4.0 · My first AWS website</title></head>
  <body>
    <h1>Hello from S3 + CloudFront 🚀</h1>
    <p>Built in ZiDD 4.0 with DevOps Jadeja.</p>
  </body>
</html>
```

Upload from the CLI (with your own profile, not `zidd-dev`, which is read-only):
```bash
aws s3 sync ./site s3://zidd-site-<your-name>
```

**Part A** public-read bucket policy (Bucket → Permissions → Bucket policy):
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadForWebsite",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::zidd-site-<your-name>/*"
    }
  ]
}
```

**Part B** bucket policy for CloudFront only (CloudFront shows a "Copy policy" button after you create the OAC):
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowCloudFrontOnly",
      "Effect": "Allow",
      "Principal": { "Service": "cloudfront.amazonaws.com" },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::zidd-site-<your-name>/*",
      "Condition": {
        "StringEquals": {
          "AWS:SourceArn": "arn:aws:cloudfront::<account-id>:distribution/<distribution-id>"
        }
      }
    }
  ]
}
```

Clear the cache after an update:
```bash
aws cloudfront create-invalidation --distribution-id <distribution-id> --paths "/*"
```
A new distribution takes a few minutes to deploy. Wait until its status is **Enabled** and "Last modified" shows a date.
</details>

**Check your work**

| Test | Expected |
|---|---|
| A: the S3 website endpoint | your page, over `http://` |
| A: a page that doesn't exist | your `error.html` |
| B: `https://<id>.cloudfront.net` | your page, over **HTTPS** 🔒 ✅ |
| B: the S3 website endpoint again (after locking the bucket) | `403 Forbidden` ✅ Only CloudFront can read the bucket now |
| B: after changing `index.html` | the **old** page, until you run the invalidation |

**Think about it:** why is the bucket private now, while the website is still public? Who is actually reading the files from S3?

**Clean up:** **disable** the distribution, wait until it's deployed, then delete it. Empty the bucket and delete it.

---

### Task 3 · Build a VPC from scratch

**The goal:** build the network from the diagram **by hand**, one piece at a time: a VPC across **two AZs**, with **public** and **private** subnets. Prove that a private server can reach the internet **out**, while nobody can reach it **in**.

> In the VPC console, choose **"VPC only"**, not "VPC and more". The wizard builds everything in one click, but the point here is to understand each piece.

**Requirements**
1. **VPC** `zidd-vpc` with CIDR `10.0.0.0/16`.
2. **Four subnets:**

   | Name | AZ | CIDR |
   |---|---|---|
   | `public-a` | ap-south-1a | `10.0.1.0/24` |
   | `public-b` | ap-south-1b | `10.0.2.0/24` |
   | `private-a` | ap-south-1a | `10.0.11.0/24` |
   | `private-b` | ap-south-1b | `10.0.12.0/24` |

3. **Internet Gateway** `zidd-igw`, attached to the VPC.
4. **Public route table:** `0.0.0.0/0 → zidd-igw`, associated with `public-a` and `public-b`. Turn on **auto-assign public IPv4** on both public subnets.
5. **NAT Gateway** in `public-a`, with an **Elastic IP**.
6. **Private route table:** `0.0.0.0/0 → the NAT Gateway`, associated with `private-a` and `private-b`.
7. **Security groups:** `bastion-sg` allows SSH **only from your IP**. `app-sg` allows SSH **only from `bastion-sg`**.
8. **Two EC2 instances** (Amazon Linux, `t3.micro`): a **bastion** in `public-a`, and an **app** server in `private-a` with **no public IP**.

<details>
<summary>💡 Hints (try first, then open)</summary>

- The order matters: VPC → subnets → IGW (create **and attach**) → route tables → NAT Gateway → security groups → EC2.
- A subnet is **public** only because its route table sends `0.0.0.0/0` to an Internet Gateway. Nothing else makes it public.
- The NAT Gateway must sit in a **public** subnet: it needs the IGW to reach the internet.
- In `app-sg`, type `bastion-sg` as the **source** instead of an IP address.

SSH to the private server **through** the bastion. Load your key into the SSH agent, then jump:
```bash
chmod 400 zidd-key.pem
ssh-add zidd-key.pem
ssh -J ec2-user@<bastion-public-ip> ec2-user@<app-private-ip>
```
</details>

**Check your work**

| Test | Where to run it | Expected |
|---|---|---|
| Bastion is reachable | your laptop: `ssh ec2-user@<bastion-public-ip>` | you're logged in ✅ |
| App has no public IP | EC2 console | the **Public IPv4** field is empty |
| App is not reachable directly | your laptop: `ssh ec2-user@<app-private-ip>` | times out (private IPs aren't reachable from outside) ✅ |
| Jump to the app works | your laptop: `ssh -J ec2-user@<bastion-ip> ec2-user@<app-private-ip>` | you're logged in to the app server ✅ |
| App can reach the internet **out** | on the app server: `curl -I https://aws.amazon.com` | `HTTP/2 200` ✅ (through the NAT Gateway) |
| Traffic leaves through the NAT | on the app server: `curl -s https://checkip.amazonaws.com` | the NAT Gateway's **Elastic IP** |

**Think about it:**
1. Delete the private route table's `0.0.0.0/0` route and run the `curl` again. What happens, and why?
2. With only **one** NAT Gateway in `ap-south-1a`, what happens to the private servers in `ap-south-1b` if AZ `a` goes down? How would you fix that?

**Clean up, in this order** (the NAT Gateway costs money every hour):
1. Terminate both EC2 instances.
2. **Delete the NAT Gateway**, wait until it's deleted, then **release the Elastic IP**.
3. Delete the VPC (this also removes its subnets, route tables and security groups). Detach and delete the IGW if it's still there.

---

## 📦 Project #04 · Multi-AZ VPC on AWS

> *Build a VPC across two AZs with public and private subnets, a NAT gateway and an ALB.*

Task 3 is most of this project. The remaining step is to add an **Application Load Balancer** in the two public subnets, sending traffic to app servers in **both** private subnets.

---

## 🎤 Step 3 · Interview questions

Answer each one **out loud** before you open the hint. Interviewers want to hear how you think and which commands you reach for.

### Q1. What is the difference between a region, an Availability Zone and an edge location?
<details>
<summary>What a good answer covers</summary>

- A **region** is a geographic area, like `ap-south-1` (Mumbai) or `us-east-1` (N. Virginia). Each one is independent. You choose it for **latency** to your users, **data residency** laws, **price**, and which services are available.
- An **Availability Zone** is one or more separate data centers inside a region, with their own power and network. A region usually has 3 or more. Spreading across AZs is how you survive a data-center failure (**high availability**).
- An **edge location** is a smaller site, in many more cities, used by **CloudFront** (and Route 53) to cache content close to users.
- One line to remember: *multi-AZ for high availability, multi-region for disaster recovery.*
</details>

### Q2. IAM user vs group vs role vs policy: what is each one?
<details>
<summary>What a good answer covers</summary>

- **User:** one person or application, with long-term credentials (a password and/or access keys).
- **Group:** a set of users. Attach policies to the group, and everyone in it gets them. Groups can't be nested, and a group is not an identity you log in as.
- **Role:** an identity with **no long-term credentials**. It is **assumed** by someone (an EC2 instance, a Lambda, a user from another account) and gives **temporary** credentials.
- **Policy:** a JSON document that says what is allowed or denied: `Effect`, `Action`, `Resource`, and optionally `Condition`.
- Bonus: in real companies, people usually log in through **IAM Identity Center** (SSO) instead of having IAM users.
</details>

### Q3. How does AWS decide whether a request is allowed?
<details>
<summary>What a good answer covers</summary>

1. Everything starts as **denied** (implicit deny).
2. If any policy has an **explicit `Deny`** that matches, the request is denied. **Explicit deny always wins.**
3. Otherwise, if some policy has an `Allow` that matches, the request is allowed.
4. Otherwise it stays denied.

Other layers can also limit access: SCPs in AWS Organizations, permission boundaries, and resource policies like S3 bucket policies.

The principle to mention: **least privilege**. Give only the permissions that are needed, and add more when they are needed.
</details>

### Q4. How do you secure a brand-new AWS account?
<details>
<summary>What a good answer covers</summary>

- Turn on **MFA on the root user**, delete any root access keys, and use root only for the few tasks that need it.
- Create admin access through **IAM Identity Center** or an IAM user/group, **with MFA**.
- Set up **budgets and billing alerts**.
- Turn on **CloudTrail** (who did what) and keep its logs safe.
- Keep **S3 Block Public Access** on at the account level.
- In a company: **AWS Organizations** with separate accounts for dev, staging and prod, and SCPs as guardrails.
</details>

### Q5. Why use an IAM role for an EC2 instance instead of access keys?
<details>
<summary>What a good answer covers</summary>

- Access keys are **long-term**: if they're copied onto a server, into code, or into Git, anyone who finds them can use them until someone notices.
- A role attached to EC2 (through an **instance profile**) gives the instance **temporary credentials** that rotate automatically. The AWS CLI and SDKs pick them up with no configuration.
- Nothing secret is stored on the server, and access is removed by changing the role.
- The same idea applies on EKS with **IRSA** or **EKS Pod Identity** (Module 05).
</details>

### Q6. How do you host a static website on AWS, and why put CloudFront in front of S3?
<details>
<summary>What a good answer covers</summary>

- **S3** stores the files. Its static website hosting gives a website endpoint, but **only over HTTP** and from **one region**.
- **CloudFront** in front adds:
  - **HTTPS** (with a free certificate from ACM, for your own domain),
  - **speed**, by caching at edge locations close to users,
  - **lower cost and load** on S3,
  - **security**: with **Origin Access Control (OAC)** the bucket stays **private** and only CloudFront can read it. You can add AWS WAF too.
- Then point your domain at the distribution with **Route 53**.
</details>

### Q7. You updated your website on S3, but users still see the old version. Why, and how do you fix it?
<details>
<summary>What a good answer covers</summary>

- CloudFront serves the **cached** copy until its **TTL** expires (24 hours by default, unless the cache policy or `Cache-Control` headers say otherwise).
- Quick fix: create an **invalidation**: `aws cloudfront create-invalidation --distribution-id <id> --paths "/*"`.
- Better long-term fix: **versioned file names** (`app.3f9a.js`, `style.v2.css`), so a new release has new URLs and no invalidation is needed. Keep `index.html` on a short TTL.
- The browser can cache too: check the `Cache-Control` headers.
</details>

### Q8. What makes a subnet public or private?
<details>
<summary>What a good answer covers</summary>

- **Only its route table.** A subnet is **public** if its route table has `0.0.0.0/0 → Internet Gateway`. Instances there also need a **public IP** to be reachable.
- A **private** subnet has no route to the IGW. If its servers need to reach the internet (updates, APIs), it gets `0.0.0.0/0 → NAT Gateway`.
- Typical layout: load balancers and the bastion in public subnets. App servers and databases in private subnets.
- Bonus: plan the CIDR blocks so they don't overlap with other VPCs or the office network, or you can't peer or connect them later.
</details>

### Q9. Internet Gateway vs NAT Gateway: what is the difference?
<details>
<summary>What a good answer covers</summary>

- An **Internet Gateway** allows traffic **both ways** between the internet and resources with **public IPs**. One per VPC. Free, and highly available by design.
- A **NAT Gateway** lets resources in **private** subnets start connections **out** to the internet, but **nobody can start a connection in**. It lives in a **public** subnet, uses an **Elastic IP**, and is billed per hour and per GB.
- A NAT Gateway belongs to **one AZ**. For high availability, put **one per AZ**, each with its own private route table.
- To reach AWS services like S3 privately without paying NAT data charges, use **VPC endpoints**.
</details>

### Q10. Security group vs network ACL?
<details>
<summary>What a good answer covers</summary>

| | Security group | Network ACL |
|---|---|---|
| Applies to | an instance (its network interface) | a whole subnet |
| Rules | **allow** only | **allow and deny** |
| State | **stateful**: a reply is allowed automatically | **stateless**: you must allow the reply too (ephemeral ports) |
| Evaluation | all rules together | in **number order**, the first match wins |

- Security groups can use **another security group as the source** (like `app-sg` allowing SSH from `bastion-sg`). That is the everyday tool.
- NACLs are an extra layer, for example to **block** a specific IP range for a whole subnet.
</details>

---

## 🧰 Command cheat sheet

| Topic | Commands to know |
|---|---|
| Setup | `aws configure --profile <name>`, `aws configure list`, `export AWS_PROFILE=<name>` |
| Identity | `aws sts get-caller-identity` |
| IAM | `aws iam list-users`, `aws iam list-groups`, `aws iam list-attached-group-policies --group-name devops-team` |
| Regions | `aws ec2 describe-regions --output table`, `aws ec2 describe-availability-zones --region ap-south-1` |
| S3 | `aws s3 ls`, `aws s3 mb s3://<bucket>`, `aws s3 cp file s3://<bucket>/`, `aws s3 sync ./site s3://<bucket>`, `aws s3 rb s3://<bucket> --force` |
| CloudFront | `aws cloudfront list-distributions`, `aws cloudfront create-invalidation --distribution-id <id> --paths "/*"` |
| VPC | `aws ec2 describe-vpcs`, `aws ec2 describe-subnets`, `aws ec2 describe-route-tables`, `aws ec2 describe-nat-gateways` |
| EC2 | `aws ec2 describe-instances --output table`, `ssh -J user@bastion user@private-ip` |
| Output | `--output table`, `--query 'Reservations[].Instances[].InstanceId'` |

---

## ✅ Check yourself

By the end of the week you should be able to:

- [ ] Explain regions vs AZs vs edge locations, and pick a region for a project
- [ ] Secure a new account: root MFA, no root keys, a budget alert
- [ ] Create a group with least privilege, add a user, and prove what the user can and can't do
- [ ] Read an IAM policy and explain explicit deny
- [ ] Host a static site on S3 behind CloudFront, with a private bucket
- [ ] Explain cache invalidation and why the old page still shows
- [ ] Build a VPC by hand: subnets, IGW, NAT Gateway, route tables
- [ ] Explain what makes a subnet public, and SSH to a private server through a bastion
- [ ] Clean up everything, and know which resources cost money while idle

Stuck on something? Write down the command, what you expected and what you got. Bring it to the **Saturday or Sunday live doubt session**.

---

⬅️ [Module 03: Kubernetes Core](../03-kubernetes-core/README.md) &nbsp;·&nbsp; [Module 05: Amazon EKS & Microservices](../05-eks-microservices/README.md) ➡️

[Back to all modules](../../README.md)

---

<p align="center"><sub>© 2026 <b>DevOps Jadeja</b> (<a href="https://www.instagram.com/devops_jadeja/">@devops_jadeja</a>) · ZiDD 4.0<br>All content, images and code in this repo are for enrolled ZiDD 4.0 students only. Do not copy, resell or republish without written permission. See <a href="../../LICENSE">LICENSE</a>.</sub></p>
