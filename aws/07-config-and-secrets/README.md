# AWS Config & Secrets — Notes

> Learning perspective: Cloud Engineering & DevOps
> Focus: Where an app's settings and secrets live on AWS: Parameter Store, Secrets Manager and AppConfig.

---

## Learning order

| # | Topic | What you learn |
|---|---|---|
| 1 | [Guide (3 levels)](01-config-and-secrets-guide.md) | Which service to use (decision tree), then beginner → intermediate: CLI, boto3, rotation, IAM, CloudFormation, caching, common mistakes |
| 2 | [Detailed Notes](02-config-and-secrets-notes.md) | Reference: where they sit in Systems Manager, tiers and types, AppConfig building blocks, side-by-side comparison, best practices |
| 3 | [Hands-on: DB Secret](03-hands-on-db-secret.md) | Create a secret with a generated password from CloudFormation, read it from the CLI, RDS and Python, then clean up |

**Before this:** [AWS CLI → SSM Parameter Store](../02-cli/commands.md#ssm-parameter-store) and [CloudFormation → Parameters](../06-cloudformation/04-parameters.md), since Level 3 and the CloudFormation sections build on them.

---

## Quick reference

| Kind of setting | Service | CLI |
|---|---|---|
| Plain config (`LOG_LEVEL`, `DB_HOST`) | Parameter Store | `aws ssm` |
| Secret that should rotate (DB password, API key) | Secrets Manager | `aws secretsmanager` |
| Feature flag or live setting | AppConfig | `aws appconfig` / `appconfigdata` |

```bash
aws ssm get-parameter --name /ai-sre/dev/LOG_LEVEL --query Parameter.Value --output text
aws secretsmanager get-secret-value --secret-id ai-sre/dev/db --query SecretString --output text
```
