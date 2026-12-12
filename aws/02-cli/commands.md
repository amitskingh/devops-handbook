# AWS CLI — Commands

> Commands I pick up while learning, grouped by service.
> Setup, command structure and general CLI notes: [aws-cli.md](aws-cli.md)

## Contents

- [EC2](#ec2)
- [S3](#s3)
- [SSM Parameter Store](#ssm-parameter-store)

---

## EC2

```bash
aws ec2 describe-instances --output table
aws ec2 start-instances --instance-ids i-0abc123
aws ec2 stop-instances  --instance-ids i-0abc123

# List running instances: ID, type, public IP
aws ec2 describe-instances \
  --filters Name=instance-state-name,Values=running \
  --query 'Reservations[].Instances[].[InstanceId,InstanceType,PublicIpAddress]' \
  --output table
```

### Creating multiple instances

```bash
aws ec2 run-instances \
  --image-id ami-0abc123 \
  --instance-type t3.micro \
  --count 3 \
  --subnet-id subnet-0abc123 \
  --security-group-ids sg-0abc123 \
  --key-name my-key
```

Fine for labs. For servers that should stay, use IaC, because running this twice gives you 6 instances.

---

## S3

```bash
aws s3 ls
aws s3 cp file.txt s3://my-bucket/
aws s3 sync ./dist s3://my-bucket/
```

---

## SSM Parameter Store

AWS publishes **public parameters** under `/aws/service/...`, such as the latest AMI IDs and ECS/EKS-optimized images, and keeps them up to date. You can read them from the CLI, or reference them in CloudFormation (see [CloudFormation → Parameters](../06-cloudformation/04-parameters.md#always-getting-the-latest-ami)).

> For storing **your own** settings and secrets in Parameter Store, see [Config & Secrets](../07-config-and-secrets/02-config-and-secrets-notes.md).

### Finding a parameter: drill down like folders

You don't need to memorize parameter paths. **Search for them first**, drilling down like folders on your laptop.

**Step 1: see which folders AWS publishes**

```bash
aws ssm get-parameters-by-path \
  --path /aws/service/list \
  --query "Parameters[].Value" --output text | tr '\t' '\n'
```

This lists the top-level folders. One of them is `ami-amazon-linux-latest`. If this returns nothing in your region, skip to Step 2, because that folder name is the same everywhere.

**Step 2: look inside that folder**

```bash
aws ssm get-parameters-by-path \
  --path /aws/service/ami-amazon-linux-latest \
  --query "Parameters[].Name" --output text | tr '\t' '\n'
```

You'll get a list of full paths, something like:

```
/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64
/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-arm64
/aws/service/ami-amazon-linux-latest/al2023-ami-minimal-kernel-default-x86_64
...
```

**Step 3: narrow the list down with `grep`**

```bash
aws ssm get-parameters-by-path \
  --path /aws/service/ami-amazon-linux-latest \
  --query "Parameters[].Name" --output text | tr '\t' '\n' \
  | grep al2023 | grep x86_64
```

That leaves only Amazon Linux 2023 for normal (x86_64) servers. Pick the one **without** `minimal`. That's the standard version.

**Step 4: read its value**

```bash
aws ssm get-parameter --name <paste the path here> --query "Parameter.Value" --output text

# e.g. the current Amazon Linux 2023 AMI ID
aws ssm get-parameter \
  --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
  --query "Parameter.Value" --output text
```

> **The idea to keep:** remember only the starting point, `/aws/service/`, and the pattern **list → filter → pick → copy**. The same approach works for many AWS lookups: list the options first, then filter.

### What each part of the command does

| Part | What it does |
|---|---|
| `get-parameters-by-path --path <path>` | Returns the parameters under that path |
| `--query "Parameters[].Value"` / `.Name` | Keeps only the values (or names) |
| `--output text` | Plain text, but all on one tab-separated line |
| `tr '\t' '\n'` | Swaps tabs for newlines, one item per line |

> Public parameters differ per region. Add `--region <region>` to check a region other than your default.
