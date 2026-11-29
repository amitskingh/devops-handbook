# AWS Introduction — Notes

> Learning perspective: Cloud Engineering & DevOps
> Focus: What the cloud is, why AWS, how AWS is laid out globally, and IAM basics.

## Contents

1. [What is Cloud Computing?](#1-what-is-cloud-computing)
2. [Cloud Service Models: IaaS, PaaS, SaaS](#2-cloud-service-models-iaas-paas-saas)
3. [Public vs Private vs Hybrid Cloud](#3-public-vs-private-vs-hybrid-cloud)
4. [Why the Public Cloud is Popular](#4-why-the-public-cloud-is-popular)
5. [Why AWS?](#5-why-aws)
6. [AWS Global Infrastructure](#6-aws-global-infrastructure)
7. [Shared Responsibility Model](#7-shared-responsibility-model)
8. [IAM: Identity and Access Management](#8-iam-identity-and-access-management)
9. [Summary](#9-summary)

---

## 1. What is Cloud Computing?

**Cloud computing** is renting IT resources (servers, storage, databases, networking) **over the internet, on demand, and paying only for what you use**, instead of buying and running your own hardware.

### Traditional (on-premises) vs Cloud

| On-premises | Cloud |
|---|---|
| Buy servers upfront (large capital cost) | Pay as you go (operational cost) |
| Weeks to order and set up hardware | Resources ready in minutes |
| Guess capacity, so you over-buy or run out | Scale up and down as needed |
| You manage power, cooling, hardware failures | The provider manages the data centers |
| One location unless you build more | Deploy worldwide in minutes |

### Real-world example

You launch a web app and expect traffic to spike during a sale.

- **On-premises:** you buy enough servers for the peak, and they sit idle the rest of the year.
- **Cloud:** you run 2 servers normally, scale to 20 during the sale, then scale back. You pay for 20 only during the sale.

---

## 2. Cloud Service Models: IaaS, PaaS, SaaS

How much the provider manages for you:

| Model | You manage | Provider manages | AWS example |
|---|---|---|---|
| **IaaS** (Infrastructure as a Service) | OS, runtime, app, data | Hardware, network, virtualization | EC2, VPC, EBS |
| **PaaS** (Platform as a Service) | App and data | Everything underneath, including OS and runtime | Elastic Beanstalk, RDS, Lambda |
| **SaaS** (Software as a Service) | Just using it | Everything | Gmail, Slack, Zoom (end-user software) |

```text
More control  ◄──────────────────────────────►  Less to manage
   IaaS                  PaaS                       SaaS
```

---

## 3. Public vs Private vs Hybrid Cloud

| Type | What it is | Example |
|---|---|---|
| **Public cloud** | Infrastructure owned by a provider and shared by many customers (each isolated). Accessed over the internet. | AWS, Azure, Google Cloud |
| **Private cloud** | Cloud-style infrastructure used by **one organization only**, in its own data center or hosted. | A bank running OpenStack or VMware in-house |
| **Hybrid cloud** | A mix: some workloads on-premises/private, some in the public cloud, connected together. | Customer data stays on-prem; the website runs on AWS |

| | Public | Private |
|---|---|---|
| Upfront cost | None | High (hardware, staff) |
| Scaling | Near-instant, near-unlimited | Limited by hardware you own |
| Control | Less (the provider owns the hardware) | Full |
| Maintenance | Provider | Your team |
| Typical users | Startups to enterprises | Strict compliance / regulated industries |

---

## 4. Why the Public Cloud is Popular

- **No upfront cost:** start for little or nothing, and pay per use.
- **Speed:** a new server takes minutes, not weeks.
- **Elasticity:** scale automatically with traffic.
- **Global reach:** deploy near users in many countries.
- **Managed services:** databases, queues and load balancers without running them yourself.
- **Reliability:** build across multiple data centers for high availability.
- **Focus:** teams spend time on the product, not on hardware.

---

## 5. Why AWS?

- **Market leader** and the longest-running major cloud provider (since 2006), with a huge community, documentation and job market.
- **Broadest set of services:** compute, storage, databases, networking, containers, serverless, AI/ML and more.
- **Large global infrastructure:** many regions and availability zones worldwide.
- **Mature security and compliance** certifications.
- **Free Tier** for learning and experimenting.

### How AWS compares to the others

| | AWS | Microsoft Azure | Google Cloud (GCP) |
|---|---|---|---|
| Strength | Widest service range, most mature, largest market share | Strong with Microsoft/Windows/Office 365 shops and enterprises | Strong in data, analytics, AI/ML and Kubernetes (GKE) |
| Common choice for | Startups to enterprises, most DevOps job postings | Enterprises already on Microsoft | Data-heavy and Kubernetes-first teams |

> No provider is "best" at everything. The concepts (compute, storage, networking, IAM) transfer between all three, so learning AWS well makes the others easier.

---

## 6. AWS Global Infrastructure

| Term | What it is | Why it matters |
|---|---|---|
| **Region** | A geographic area (e.g. `ap-south-1` Mumbai, `us-east-1` N. Virginia) with multiple data center groups. | You choose it for **latency** (close to users), **compliance** (data residency), **price** and **service availability**. |
| **Availability Zone (AZ)** | One or more isolated data centers inside a region (e.g. `ap-south-1a`, `ap-south-1b`). | Spread resources across AZs so one data center failure doesn't take your app down. |
| **Edge Location** | A smaller site used by CloudFront (CDN) and Route 53 to serve content close to users. | Faster content delivery worldwide. |

```text
Region: ap-south-1 (Mumbai)
├── AZ: ap-south-1a  ── data center(s)
├── AZ: ap-south-1b  ── data center(s)
└── AZ: ap-south-1c  ── data center(s)
```

> Most resources are **regional**. If you can't find your EC2 instance in the console, check the region selector first. **IAM is global**: users and roles apply to every region.

---

## 7. Shared Responsibility Model

Security is split between AWS and you:

| AWS is responsible for security **of** the cloud | You are responsible for security **in** the cloud |
|---|---|
| Physical data centers and hardware | Your data and who can access it (IAM) |
| Network infrastructure | Security groups, NACLs, firewall rules |
| Virtualization layer | OS patching on EC2 |
| Managed service infrastructure | Encryption settings, application security |

> Example: AWS keeps the EC2 hardware secure, but if you open SSH to `0.0.0.0/0` with a weak password, that's on you.

---

## 8. IAM: Identity and Access Management

**IAM** is the AWS service that controls **who** can access your AWS account (**authentication**) and **what** they're allowed to do (**authorization**). It's free and global.

| Question | IAM concept |
|---|---|
| Who are you? (Authentication) | Users, roles, credentials (password, access keys, MFA) |
| What can you do? (Authorization) | Policies |

### The building blocks

| Component | What it is | Example |
|---|---|---|
| **Root user** | The email you signed up with. Has full, unrestricted access. | Use only for account-level tasks such as billing. |
| **User** | A long-term identity for **one person or app**, with a password and/or access keys. | `dev-user`, `cli-user` |
| **Group** | A collection of users. Policies attached to a group apply to every user in it. | `Developers`, `Admins` |
| **Policy** | A JSON document listing what's **allowed** or **denied**. | `AmazonS3ReadOnlyAccess` |
| **Role** | An identity with permissions that is **assumed temporarily**. It has no password or long-term keys. | An EC2 instance role that can read S3 |

### How they fit together

```text
          Policy (permissions)
             │ attached to
   ┌─────────┼──────────┐
   ▼         ▼          ▼
 Group      User       Role ◄── assumed by EC2, Lambda, another account, …
   │ contains
   ▼
 Users
```

### Users and groups

1. Create a **user** for each person. Never share logins.
2. Create **groups** by job function, e.g. `Developers` and `Admins`.
3. Attach **policies** to the groups.
4. Add users to groups. A new developer just joins `Developers` and gets the right permissions, without attaching policies one by one.

### Policies

A policy is JSON. This one allows reading a single S3 bucket:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:ListBucket"],
      "Resource": [
        "arn:aws:s3:::my-app-bucket",
        "arn:aws:s3:::my-app-bucket/*"
      ]
    }
  ]
}
```

| Field | Meaning |
|---|---|
| `Effect` | `Allow` or `Deny` |
| `Action` | The API actions (`service:Action`), e.g. `s3:GetObject` |
| `Resource` | Which resources, by ARN |
| `Condition` (optional) | Extra rules, e.g. only from a certain IP |

- **AWS managed policies** are ready-made by AWS (e.g. `AdministratorAccess`, `AmazonEC2ReadOnlyAccess`).
- **Customer managed policies** are ones you write for your exact needs.
- An explicit **Deny always wins** over an Allow. If nothing allows an action, it's denied by default.

### Roles

A role is like a user, but:

- it's **assumed** by whoever needs it (an AWS service, a user, or another account),
- it gives **temporary credentials** that expire automatically,
- it has **no password or permanent access keys** to leak.

Common example: your app on EC2 needs to read from S3.

| ❌ Bad | ✅ Good |
|---|---|
| Put an IAM user's access keys on the server | Attach an **IAM role** to the EC2 instance |
| Keys can leak and never expire | The SDK/CLI picks up temporary credentials automatically and rotates them |

Other uses: Lambda functions accessing DynamoDB, GitHub Actions deploying to AWS (via OIDC), and giving another AWS account access.

### IAM best practices

- **Lock away the root user:** enable MFA on it and don't create access keys for it.
- **Enable MFA** for every human user.
- **Least privilege:** grant only the permissions needed, and add more when required.
- **Use groups** to manage permissions, not individual users.
- **Use roles** for applications and AWS services, not access keys.
- **Never commit access keys** to Git. Rotate or delete unused keys.

---

## 9. Summary

- **Cloud** = rent IT resources on demand and pay for what you use.
- **IaaS / PaaS / SaaS** = how much the provider manages for you.
- **Public / private / hybrid** = who owns and uses the infrastructure.
- **AWS** = market leader with the widest range of services, organized into **regions → AZs**.
- **Shared responsibility:** AWS secures the cloud, you secure what you put in it.
- **IAM:** **users** (people), **groups** (sets of users), **policies** (JSON permissions), **roles** (temporary access for services and apps). Use MFA and least privilege.
