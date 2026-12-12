# AWS CLI — Notes

> Learning perspective: Cloud Engineering & DevOps  
> Focus: Setup, what the CLI is, and when to use it. Commands live in [commands.md](commands.md).

## Contents

1. [Installation](#1-installation)
2. [Setup with an IAM User](#2-setup-with-an-iam-user)
3. [What is the AWS CLI?](#3-what-is-the-aws-cli)
4. [CLI vs IaC](#4-cli-vs-iac)
5. [When to Use the CLI — and When Not To](#5-when-to-use-the-cli--and-when-not-to)
6. [Command Structure](#6-command-structure)
7. [Commands](#7-commands) → [commands.md](commands.md)
8. [Common Issues](#8-common-issues)
9. [Summary](#9-summary)

---

## 1. Installation

### Linux

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
aws --version
```

Docs: https://docs.aws.amazon.com/cli/latest/reference/

---

## 2. Setup with an IAM User

### Step 1: Create an IAM user

1. Open AWS Console → **IAM** → **Users** → **Create user**.
2. Enter a username (e.g. `cli-user`).
3. Attach permissions (e.g. `AdministratorAccess` for learning, or only what you need).
4. Create the user.

### Step 2: Create an access key

1. Open the user → **Security credentials** tab.
2. **Create access key** → choose **Command Line Interface (CLI)**.
3. Copy the **Access Key ID** and **Secret Access Key**.

The secret key is shown only once. Download the `.csv` or save it securely.

### Step 3: Configure the CLI

```bash
aws configure
```

```text
AWS Access Key ID:     AKIA................
AWS Secret Access Key: ****************************
Default region name:   ap-south-1
Default output format: json
```

This saves:

```text
~/.aws/credentials   -> access key + secret key
~/.aws/config        -> region + output format
```

### Step 4: Verify

```bash
aws sts get-caller-identity
```

```json
{
  "UserId": "AIDA................",
  "Account": "111122223333",
  "Arn": "arn:aws:iam::111122223333:user/cli-user"
}
```

### Important

- Never use **root account** access keys.
- Never commit `~/.aws/credentials` or keys to Git.
- If a key leaks, deactivate and delete it in IAM immediately.
- Give the IAM user only the permissions it needs.

---

## 3. What is the AWS CLI?

The **AWS CLI** is a command-line tool for managing AWS services from your terminal.

Every action in AWS is an **API call**. The Console, CLI, SDKs, and IaC tools are just different ways of making those calls.

```text
   Console    CLI    SDK    Terraform / CloudFormation / CDK
      |        |      |               |
      +--------+------+---------------+
                      |
                      v
            AWS Service APIs (EC2, S3, IAM, ...)
```

When you run a command, the CLI:

1. Reads your credentials and Region.
2. Sends a signed HTTPS request to the service (e.g. `https://s3.us-east-1.amazonaws.com`).
3. AWS checks your IAM permissions.
4. The CLI prints the response.

> AWS CLI v1 was a Python package. **v2** (current) bundles its own Python — no separate install needed.

---

## 4. CLI vs IaC

| CLI | IaC (Terraform, CloudFormation, CDK) |
|---|---|
| Imperative: "create an instance" | Declarative: "there should be 1 instance" |
| Run twice → 2 instances | Apply twice → still 1 instance |
| No state tracking | Tracks state and changes |
| Fast for one-off tasks | Reproducible, reviewable, version-controlled |

---

## 5. When to Use the CLI — and When Not To

### Use the CLI for

- Inspecting resources (list instances, check a bucket policy)
- Debugging (`aws sts get-caller-identity`)
- Quick one-off tasks (upload a file, stop an instance)
- Scripts and CI/CD steps (`aws s3 sync`, deployments)
- Bulk operations (tag 50 instances, delete old snapshots)
- Temporary experiments you delete right after

### Don't use the CLI for

| Situation | Use instead |
|---|---|
| Long-lived infrastructure (VPC, DB, load balancer) | IaC |
| Production environments | IaC |
| Same setup across dev / staging / prod | IaC |
| Resources already managed by Terraform/CloudFormation | Change the IaC code |
| AWS calls inside application code | SDK (boto3, JS SDK) |

Changing IaC-managed resources with the CLI causes **configuration drift** — reality no longer matches the code.

### Rule of thumb

```text
Inspect / debug / one-off   ->  CLI
Infrastructure that stays   ->  IaC
Inside an application       ->  SDK
```

---

## 6. Command Structure

```text
aws <service> <operation> [parameters] [options]

aws ec2 describe-instances --region ap-south-1 --output table
```

| Option | Purpose |
|---|---|
| `--region` | Override the Region |
| `--profile` | Use a named profile |
| `--output` | `json`, `text`, `table` |
| `--query` | Filter output fields |
| `--dry-run` | Check permissions without making changes (EC2) |

---

## 7. Commands

The commands I'm learning, grouped by service (EC2, S3, SSM, ...), are kept in a separate file: **[commands.md](commands.md)**.

---

## 8. Common Issues

| Error | Check |
|---|---|
| `Unable to locate credentials` | Run `aws configure` |
| `InvalidClientTokenId` | Access key is wrong, deactivated, or deleted |
| `AccessDenied` | `aws sts get-caller-identity`, IAM user permissions |
| Resource not found | Wrong `--region` |

---

## 9. Summary

- **Install** → **create IAM user + access key** → **`aws configure`** → **verify**.
- **AWS CLI** = Terminal client for AWS APIs.
- **Credentials + Region** decide where and as whom a command runs.
- **CLI** = Inspect, debug, one-off tasks, scripts.
- **IaC** = Infrastructure that needs to last.
- **SDK** = AWS calls from application code.
