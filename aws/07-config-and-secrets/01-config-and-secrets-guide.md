# Parameter Store, Secrets Manager & AppConfig — Guide

> A guide in three levels: read Level 1 first, and come back to Levels 2 and 3 as you need them.

[Index](README.md) · [Next: Detailed Notes →](02-config-and-secrets-notes.md)

---

## Which service should I use?

Start with the question that decides which service to use:

![Decision tree: secret that should rotate → Secrets Manager; change live, safely → AppConfig; otherwise → Parameter Store](config-service-decision-tree.svg)

1. **Is it a secret** (password, API key, token)? Use **Secrets Manager**.
2. **Do you need to change it live, safely** (feature flag, gradual rollout)? Use **AppConfig**.
3. **Everything else** (plain config): use **Parameter Store**.

---

# Level 1: Beginner

### Why these services exist

Your app needs settings: a database host, log level, API keys. Putting them in code or in a `.env` file on each server causes problems. Secrets end up in Git, every server needs its own copy, and changing a value means redeploying. These three services keep settings **in AWS**, where your app reads them at runtime and IAM controls who can read what.

### Parameter Store: the simple key-value store

```bash
# save a value
aws ssm put-parameter --name /ai-sre/dev/LOG_LEVEL --value info --type String

# read it
aws ssm get-parameter --name /ai-sre/dev/LOG_LEVEL --query Parameter.Value --output text

# save an encrypted value
aws ssm put-parameter --name /ai-sre/dev/SLACK_WEBHOOK --value "https://..." --type SecureString

# read it decrypted
aws ssm get-parameter --name /ai-sre/dev/SLACK_WEBHOOK --with-decryption

# delete
aws ssm delete-parameter --name /ai-sre/dev/LOG_LEVEL
```

### Secrets Manager: the vault for credentials

```bash
# save a secret, usually as JSON with several fields
aws secretsmanager create-secret --name ai-sre/dev/db \
  --secret-string '{"username":"sre_user","password":"S3cure!pass"}'

# read it
aws secretsmanager get-secret-value --secret-id ai-sre/dev/db \
  --query SecretString --output text
```

Unlike standard Parameter Store parameters, each secret has a monthly cost. Delete practice secrets when you're done:

```bash
aws secretsmanager delete-secret --secret-id ai-sre/dev/db --force-delete-without-recovery
```

### AppConfig: settings that change while the app is running

A typical AppConfig value is a feature flag file:

```json
{ "use_new_agent": { "enabled": true }, "max_tokens": 2000 }
```

You change it in AppConfig, and it **rolls out gradually** to your app, rolling back automatically if errors go up. It takes more setup than the other two, which Level 2 explains.

### Comparison

| | Parameter Store | Secrets Manager | AppConfig |
|---|---|---|---|
| Best for | Plain config, simple secrets | Passwords, API keys | Feature flags, live config |
| Encryption | Optional (`SecureString`) | Always | Optional |
| Automatic rotation | No | **Yes** | No |
| Gradual rollout and rollback | No | No | **Yes** |
| Cost | Standard tier free | Per secret per month | Per configuration request |
| CLI name | `aws ssm` | `aws secretsmanager` | `aws appconfig` / `appconfigdata` |

---

# Level 2: Getting comfortable

### Parameter Store: names as folders

Use paths, so you can read a whole environment at once and grant permissions per folder:

```
/ai-sre/dev/LOG_LEVEL
/ai-sre/dev/DB_HOST
/ai-sre/prod/LOG_LEVEL
/ai-sre/prod/DB_HOST
```

```bash
aws ssm get-parameters-by-path --path /ai-sre/dev --recursive --with-decryption
```

Other things to know:

- **Versions:** every change creates a new version, and you can read an old one with `--name /ai-sre/dev/LOG_LEVEL:3`.
- **Tiers:** Standard (free, 4 KB values) is enough. Advanced (paid, 8 KB, expiry policies) can't be downgraded back.
- **Types:** `String`, `StringList` (comma-separated) and `SecureString` (encrypted with KMS).

### Reading them from Python (boto3)

```python
import boto3, json

ssm = boto3.client("ssm")
log_level = ssm.get_parameter(Name="/ai-sre/dev/LOG_LEVEL")["Parameter"]["Value"]

# a whole folder at once
resp = ssm.get_parameters_by_path(Path="/ai-sre/dev", Recursive=True, WithDecryption=True)
config = {p["Name"].split("/")[-1]: p["Value"] for p in resp["Parameters"]}
# {'LOG_LEVEL': 'info', 'DB_HOST': '...'}

sm = boto3.client("secretsmanager")
db = json.loads(sm.get_secret_value(SecretId="ai-sre/dev/db")["SecretString"])
# db["username"], db["password"]
```

For large folders, `get_parameters_by_path` returns results in pages; use a paginator (`ssm.get_paginator("get_parameters_by_path")`).

### Secrets Manager: versions and rotation

Each secret keeps versions marked with **labels**:

| Label | Meaning |
|---|---|
| `AWSCURRENT` | The version apps should use now |
| `AWSPREVIOUS` | The last one, kept in case you need to roll back |
| `AWSPENDING` | A new one being created during rotation |

**Rotation** means Secrets Manager changes the password on a schedule, updates the database, and moves `AWSCURRENT` to the new version. For RDS databases this is built in. For anything else, you write a Lambda function that does the rotation steps.

### AppConfig: the four building blocks

| Block | What it is | ai-sre example |
|---|---|---|
| **Application** | Your app | `ai-sre` |
| **Environment** | Where it runs | `dev`, `prod` |
| **Configuration profile** | The settings (feature flags, or free-form JSON/YAML) | `agent-flags` |
| **Deployment strategy** | How fast changes go out | Linear, 50% every 30 seconds |

Flow: you edit the profile → **start a deployment** into an environment → AppConfig rolls it out → if a **CloudWatch alarm** fires during rollout, it rolls back automatically. You can attach a **validator** (a JSON Schema or a Lambda function) to reject bad config before it's deployed.

Apps read it with the `appconfigdata` API, or more easily through the **AppConfig Agent** or **Lambda extension**, which poll and cache for you.

### Permissions (IAM)

Give each app only what it needs, by path:

```yaml
- Effect: Allow
  Action:
    - ssm:GetParameter
    - ssm:GetParametersByPath
  Resource: !Sub "arn:${AWS::Partition}:ssm:${AWS::Region}:${AWS::AccountId}:parameter/ai-sre/prod/*"
```

This uses pseudo parameters (`AWS::Partition`, `AWS::Region`, `AWS::AccountId`) to build the ARN, and grants access to a whole folder at once.

Reading a `SecureString` or a secret also needs **`kms:Decrypt`** permission on the encryption key. With the default AWS-managed key this is usually handled for you; with your own KMS key, you must add it explicitly.

---

# Level 3: Intermediate

### Using them from CloudFormation (dynamic references)

Templates can pull values in at deploy time, so the template only stores a **pointer**:

```yaml
# plain parameter
InstanceType: "{{resolve:ssm:/ai-sre/prod/INSTANCE_TYPE}}"

# a field from a secret: the password never appears in the template
MasterUserPassword: "{{resolve:secretsmanager:ai-sre/prod/db:SecretString:password}}"

# encrypted parameter (only some resource properties support it)
Value: "{{resolve:ssm-secure:/ai-sre/prod/SOME_KEY}}"
```

You can also **create** them in a template:

```yaml
DbSecret:
  Type: AWS::SecretsManager::Secret
  Properties:
    Name: !Sub "ai-sre/${EnvName}/db"
    GenerateSecretString:                       # AWS makes up a strong password
      SecretStringTemplate: '{"username": "sre_user"}'
      GenerateStringKey: password
      PasswordLength: 24
      ExcludeCharacters: '"@/\'
```

For RDS specifically, there's an easier option: set `ManageMasterUserPassword: true` on the database, and RDS creates and rotates the secret in Secrets Manager for you.

### Performance: cache, don't call on every request

Calling `get_parameter` on every API request is slow and can hit **throttling limits**, where AWS rejects calls that come too fast. Common patterns:

- Read config **once at startup** and keep it in memory.
- Or cache with a timeout, for example refreshing every 5 minutes.
- In Lambda, use the **Parameters and Secrets Lambda Extension**, which caches for you.
- On ECS or Fargate, inject values as **environment variables** from Parameter Store or Secrets Manager when the task starts.

### Reacting to changes

- Parameter Store and Secrets Manager changes produce **EventBridge events**, so you could trigger a Lambda function or Slack alert when a prod setting changes.
- **CloudTrail** records who read or changed what, which is useful for audits.

### Common mistakes

1. **Secrets in `String` parameters.** Use at least `SecureString`, and preferably Secrets Manager.
2. **Secret values in CloudFormation `Parameters` or in Git.** Use dynamic references instead.
3. **Editing CloudFormation-managed values by hand.** That causes drift; change the template.
4. **One shared path for every environment.** Separate `/dev/` and `/prod/` so permissions can be separated too.
5. **Forgetting `kms:Decrypt`** when using your own encryption key.
6. **Leaving practice secrets around.** They keep costing money each month until deleted.

### A suggested setup for ai-sre

| Setting | Where |
|---|---|
| `LOG_LEVEL`, `DB_HOST`, `REDIS_URL` | Parameter Store, `/ai-sre/<env>/...` |
| Postgres password | Secrets Manager (managed by RDS, with rotation) |
| `OPENAI_API_KEY`, Slack token | Secrets Manager |
| "Enable new LangGraph agent", "max tokens" | AppConfig feature flags |

That gives you one example of each service in a real project, which is also something you can talk through in interviews.
