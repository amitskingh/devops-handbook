# AWS Revision Guide

> Start here when you want to revise. Pick a path by how much time you have.

| Time you have | Do this |
|---|---|
| **1–2 days** (interview soon) | [Quick sheet](#quick-sheet-12-days) |
| **1 week** | [7-day plan](#7-day-plan) |
| **No deadline** | [In-depth path](#in-depth-path) |
| **10 minutes, any day** | Revise the oldest topic in the [tracker](#tracker) |

---

## Quick sheet (1–2 days)

**Day 1:** read this sheet, and answer each question out loud before opening it. Note the ones you miss.
**Day 2:** open the full notes only for what you missed, then go through the questions again.

### IAM and basics · [notes](01-introduction/introduction.md)

- **Region** = geographic area. **AZ** = one or more isolated data centers in a region.
- **User** = long-term identity. **Group** = set of users. **Policy** = JSON permissions. **Role** = assumed temporarily, no permanent keys.
- Denied by default, and an explicit **Deny always wins**.
- AWS secures the cloud itself; you secure what you put **in** it.

<details>
<summary>How should an app on EC2 get access to S3?</summary>

Attach an IAM role to the instance. The SDK picks up temporary credentials that rotate automatically, so no keys sit on the server.
</details>

### CLI · [notes](02-cli/README.md)

- A **profile** is one saved login. Choose it with `--profile`.
- `aws sts get-caller-identity` shows who you're signed in as.
- `aws login` gives short-lived credentials; `aws configure` stores permanent keys.

<details>
<summary>Why give an AI agent its own IAM user and profile?</summary>

It then has only the permissions it needs, and can't fall back to your admin access.
</details>

### EC2 · [notes](03-ec2/ec2.md)

- **EC2** = virtual server. **AMI** = template to launch it. **EBS** = persistent disk.
- **Security group** = stateful firewall with allow rules only.
- **Elastic IP** = fixed public IPv4 address, charged whether in use or idle.
- **Auto Scaling** changes the number of servers; a **load balancer** spreads traffic across them.

<details>
<summary>You can't SSH to an instance. What do you check?</summary>

Public IP, route to an internet gateway, security group (port 22 from your IP), NACL, then the key and username.
</details>

### S3 · [notes](04-s3/s3.md)

- Object storage: **bucket** (globally unique name) → **object** (key + data + metadata).
- 11 nines is **durability** (not losing data), not **availability** (being reachable).
- **Versioning** protects against overwrites and deletes. **Lifecycle rules** move or expire objects.
- **Presigned URL** = temporary access to a private object.

<details>
<summary>How does a private subnet reach S3 without a NAT Gateway?</summary>

Through an S3 Gateway Endpoint, which adds a route to the route table and has no hourly charge.
</details>

### VPC · [notes](05-vpc/vpc-focused-notes.md)

- A **VPC** covers a region; a **subnet** is in exactly one AZ.
- **Public subnet** = its route table sends `0.0.0.0/0` to an internet gateway.
- **NAT Gateway** = outbound internet for private subnets. It sits in a public subnet and uses an Elastic IP.
- **Security group:** resource level, stateful, allow only. **NACL:** subnet level, stateless, allow and deny.
- AWS reserves 5 addresses in every subnet.

<details>
<summary>How do users reach an app running in private subnets?</summary>

Through a public load balancer. The app's security group accepts traffic only from the load balancer's security group.
</details>

### CloudFormation · [notes](06-cloudformation/README.md)

- **Template** = the file. **Stack** = the resources created from it. Only `Resources` is required.
- `!Ref` = main value, `!GetAtt` = another attribute, `!Sub` = build a string.
- **Mapping** = different value per env. **Condition** = whether something exists. **Parameter** = the deployer chooses.
- **Change set** = preview an update. **Drift** = someone changed a resource outside CloudFormation.
- `DeletionPolicy: Retain` keeps a resource when the stack is deleted.

<details>
<summary>A stack is in <code>ROLLBACK_COMPLETE</code>. What happened, and what do you do?</summary>

Its creation failed and was undone. Find the first `*_FAILED` event, fix the cause, delete the stack and create it again.
</details>

<details>
<summary>How do two stacks share a value?</summary>

One adds `Export` to an output and the other reads it with `!ImportValue`, in the same account and region. The export can't be changed or deleted while it's imported.
</details>

### Config and secrets · [notes](07-config-and-secrets/README.md)

- **Parameter Store** = plain config. **Secrets Manager** = credentials, with rotation. **AppConfig** = live changes with gradual rollout.
- Templates point to a secret with `{{resolve:secretsmanager:...}}` and never contain it.

<details>
<summary>Where would you keep a log level, a database password and a feature flag?</summary>

Parameter Store, Secrets Manager and AppConfig, in that order.
</details>

---

## 7-day plan

About 1–2 hours a day. Start each day by answering the previous day's questions from memory.

| Day | Topic | Read | Then do |
|---|---|---|---|
| 1 | IAM and CLI | [Introduction](01-introduction/introduction.md), [CLI](02-cli/README.md) | Write a read-only policy for one bucket from memory |
| 2 | EC2 | [EC2](03-ec2/ec2.md) | Answer its [interview questions](03-ec2/ec2.md#21-important-interview-questions) |
| 3 | S3 | [S3](04-s3/s3.md) | Answer its [interview questions](04-s3/s3.md#21-important-interview-questions) |
| 4 | VPC | [Focused notes](05-vpc/vpc-focused-notes.md) | Draw a two-AZ VPC from memory, then compare |
| 5 | CloudFormation: writing templates | [Chapters 1–7](06-cloudformation/README.md) | Write an EC2 + Elastic IP template without looking |
| 6 | CloudFormation: running stacks; secrets | [Lifecycle](06-cloudformation/08-stack-lifecycle-cli.md), [Config & Secrets](07-config-and-secrets/01-config-and-secrets-guide.md) | Do the [DB secret lab](07-config-and-secrets/03-hands-on-db-secret.md), then delete the stack |
| 7 | Everything | [Quick sheet](#quick-sheet-12-days) | Explain one [project](#explain-a-project) out loud; reread weak topics |

### Explain a project

Practise telling one of these in 2–3 minutes: what you built, why you chose it, what broke, and what you'd improve.

- [Private subnets, NAT, Auto Scaling and ALB](05-vpc/private-subnets-nat-alb.md)
- [Fullstack deployment with EC2, Docker and CI/CD](deployments/fullstack-deployment-ec2-docker-cicd.md)

---

## In-depth path

Follow the numbered folders in the [AWS index](README.md). For each topic:

1. Read the full note.
2. Do the lab, then delete the resources.
3. Close the note and explain the topic out loud.
4. Add what surprised you or broke to the note.
5. Update the tracker.

---

## Tracker

After you revise a topic, set the date and a confidence level, then choose the next date:

| Confidence | Meaning | Revise again in |
|---|---|---|
| 🔴 | Couldn't explain it | 2 days |
| 🟡 | Explained it with gaps | 1 week |
| 🟢 | Explained it clearly | 1 month |

| Topic | Last revised | Confidence | Next |
|---|---|---|---|
| IAM and basics | | | |
| CLI | | | |
| EC2 | | | |
| S3 | | | |
| VPC | | | |
| CloudFormation | | | |
| Config and secrets | | | |

---

## Adding a new topic

Write new notes in layers, so the same file works for a quick look or a full read. [Elastic IP](06-cloudformation/10-elastic-ip.md) is a finished example.

```markdown
# Topic

## ⚡ Quick (2 min)
> **One line:** what it is and why it exists.
- 4–6 facts: main use, cost, limits, biggest gotcha
- The smallest useful example

## 📘 Working knowledge (15 min)
How it works, common uses, a lab with cleanup

## 🔬 Deep dive
Edge cases, trade-offs, when not to use it

## ✅ Test yourself
3–5 questions with hidden answers

**Sources** (checked YYYY-MM-DD): links
```

Then:

1. Add the most important facts and one question to the [quick sheet](#quick-sheet-12-days). If a topic grows past about 5 facts, remove the least useful one.
2. Add a row to the [tracker](#tracker).
3. Link the note from its folder's index.

Older notes don't need rewriting. Add a **⚡ Quick** section to one when you next revise it.
