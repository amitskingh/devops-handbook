# Config & Secrets: Parameter Store, Secrets Manager, AppConfig

> Learning perspective: Cloud Engineering & DevOps  
> Focus: Where an app's settings and secrets should live on AWS, and how to choose between the three services.

[← Guide](01-config-and-secrets-guide.md) · [Index](README.md) · [Next: Hands-on DB Secret →](03-hands-on-db-secret.md)

---

## 1. The problem these services solve

These are three AWS services for **storing settings your app reads at runtime**, instead of hardcoding them or keeping them in a `.env` file. They overlap, which is why AWS publishes a comparison of them.

Why not just a `.env` file?

- It gets copied to every server by hand, and the copies drift apart.
- Secrets in it end up in Git, in Docker images, or in chat messages.
- There's no history of who changed what, and no way to tell who read a secret.
- Changing a value means redeploying.

### Where they sit in AWS

**AWS Systems Manager (SSM)** is a toolbox of services for running servers and apps. Two of the three services here are part of it:

| Service | Part of Systems Manager? |
|---|---|
| **Parameter Store** | Yes (which is why its CLI commands start with `aws ssm`) |
| **AppConfig** | Yes (it has its own CLI commands, `aws appconfig`) |
| **Secrets Manager** | No, it's a separate service (`aws secretsmanager`) |

Other Systems Manager tools you'll meet later:

| Tool | What it does |
|---|---|
| **Session Manager** | Opens a shell on an EC2 instance from the browser or CLI, with no SSH key and no open port 22 |
| **Run Command** | Runs a script on many instances at once |
| **Patch Manager** | Installs OS updates on a schedule |
| **Automation** | Runs step-by-step operational workflows (runbooks) |

### Placing them, using the ai-sre project's settings

| Your setting | Kind | Best service |
|---|---|---|
| `LOG_LEVEL=info`, `S3_BUCKET=ai-sre-logs` | Plain config | **Parameter Store** |
| `POSTGRES_PASSWORD`, `OPENAI_API_KEY` | Secret | **Secrets Manager** (or Parameter Store as `SecureString`) |
| "Turn on the new LangGraph agent for 10% of users" | Feature flag or live setting | **AppConfig** |

---

## 2. Parameter Store (part of AWS Systems Manager)

A simple **key-value store**, like a dictionary in the cloud, organised in folder-like paths:

```
/ai-sre/dev/LOG_LEVEL      → info
/ai-sre/dev/DB_HOST        → mydb.xxxx.rds.amazonaws.com
/ai-sre/dev/DB_PASSWORD    → ******  (SecureString: stored encrypted)
```

- **Standard parameters are free**, which makes it the default choice for config.
- It can store secrets encrypted (`SecureString`), but it **doesn't rotate them** automatically.
- You've already used it: the latest AMI ID lives there, at `/aws/service/...` (see [CLI → SSM Parameter Store](../02-cli/commands.md#ssm-parameter-store)).

### Parameter types

| Type | Example | Notes |
|---|---|---|
| `String` | `info` | Plain text |
| `StringList` | `10.0.1.0/24,10.0.2.0/24` | Comma-separated values |
| `SecureString` | `******` | Encrypted with a KMS key; you need `--with-decryption` to read the real value |

### Tiers

| | Standard | Advanced |
|---|---|---|
| Cost | Free | Paid, per parameter per month |
| Max value size | 4 KB | 8 KB |
| Parameters per account per region | 10,000 | 100,000 |
| Parameter policies (e.g. expire on a date) | No | Yes |

Standard is enough for almost everything.

### Why the paths matter

- **Read a whole environment in one call:** `get-parameters-by-path --path /ai-sre/dev/` returns every dev setting.
- **Permissions by path:** an IAM policy can allow a dev server to read only `/ai-sre/dev/*` and never `/ai-sre/prod/*`.
- **Same code, different environment:** the app reads `/ai-sre/${ENV}/...`, so only `ENV` changes between dev and prod.

### Other things worth knowing

- **Versions:** every change creates a new version, and the history is kept, so you can see old values.
- **Reading Secrets Manager through Parameter Store:** the path `/aws/reference/secretsmanager/<secret-name>` returns a Secrets Manager secret. That's handy when your code only knows how to talk to Parameter Store.

### CLI

```bash
# Create or update
aws ssm put-parameter --name /ai-sre/dev/LOG_LEVEL --type String --value info --overwrite
aws ssm put-parameter --name /ai-sre/dev/DB_PASSWORD --type SecureString --value 'Sup3rSecret' --overwrite

# Read one
aws ssm get-parameter --name /ai-sre/dev/LOG_LEVEL --query "Parameter.Value" --output text
# → info

aws ssm get-parameter --name /ai-sre/dev/DB_PASSWORD --with-decryption \
  --query "Parameter.Value" --output text
# → Sup3rSecret     (without --with-decryption you get the encrypted blob)

# Read a whole environment
aws ssm get-parameters-by-path --path /ai-sre/dev/ --recursive --with-decryption \
  --query "Parameters[].[Name,Value]" --output text
```

### From Python (boto3)

```python
import boto3

ssm = boto3.client("ssm", region_name="ap-south-1")

log_level = ssm.get_parameter(Name="/ai-sre/dev/LOG_LEVEL")["Parameter"]["Value"]
db_password = ssm.get_parameter(
    Name="/ai-sre/dev/DB_PASSWORD", WithDecryption=True
)["Parameter"]["Value"]
```

---

## 3. Secrets Manager

Built **for secrets only**: passwords, API keys, tokens.

- **Automatic rotation:** it can change your database password on a schedule (say, every 30 days) and update RDS at the same time, without you touching anything.
- It keeps track of secret versions and can copy secrets to other regions. Every read is logged in **CloudTrail**, so you can see who read a secret and when. (Parameter Store reads are logged in CloudTrail too.)
- It **costs money per secret per month**, plus a small charge per API call, unlike standard Parameter Store parameters.

### More points

- **One secret can hold several values.** A secret is usually a small JSON document, so one secret holds a whole set of credentials:

  ```json
  { "username": "ai_sre_app", "password": "Sup3rSecret", "host": "mydb.xxxx.rds.amazonaws.com", "port": 5432 }
  ```

- **Generated passwords:** it can create a random password for you, so no human ever sees or types it.
- **Deletion is delayed:** deleting a secret schedules it for deletion after a recovery window (7 to 30 days, 30 by default). You can cancel the deletion during that time.
- **How rotation works:** a Lambda function sets a new password on the database and then saves it in the secret. For RDS, AWS provides that function, so you don't write it yourself.
- **Your app must read the secret at runtime,** not copy it into a file once. Otherwise it keeps using the old password after a rotation.

### CLI

```bash
# Create
aws secretsmanager create-secret --name ai-sre/db \
  --secret-string '{"username":"ai_sre_app","password":"Sup3rSecret"}'

# Read
aws secretsmanager get-secret-value --secret-id ai-sre/db \
  --query SecretString --output text
# → {"username":"ai_sre_app","password":"Sup3rSecret"}
```

### From Python (boto3)

```python
import json
import boto3

sm = boto3.client("secretsmanager", region_name="ap-south-1")

secret = json.loads(sm.get_secret_value(SecretId="ai-sre/db")["SecretString"])
db_password = secret["password"]
```

---

## 4. AppConfig (part of AWS Systems Manager)

For settings you want to **change while the app is running, safely**.

- **Feature flags:** turn a feature on or off without redeploying.
- **Gradual rollout:** apply a change to 10% of servers first, then more.
- **Validation:** rejects a bad config before it goes out.
- **Automatic rollback:** if an error alarm fires during the rollout, it reverts the change.

The point is to stop a bad config change from taking down production, which is a core SRE concern.

### The pieces

| Piece | What it is | ai-sre example |
|---|---|---|
| **Application** | The app the config belongs to | `ai-sre` |
| **Environment** | Where it's deployed | `dev`, `prod` |
| **Configuration profile** | One set of settings, plus its validators | `feature-flags` |
| **Deployment strategy** | How fast the change rolls out | 10% every 2 minutes, with a 10-minute watch afterwards |
| **Deployment** | Pushing one version of a profile to one environment | "Turn on `langgraph_agent` in prod" |

### Things worth knowing

- **Validators:** a JSON Schema, or a Lambda function, that checks the config before it's deployed. A typo like `"enabled": "ture"` is stopped here.
- **Where the config lives:** AppConfig's own store (the usual choice for feature flags), or an S3 object, or a Parameter Store parameter.
- **The app pulls the config.** It polls AppConfig every so often, usually through the **AppConfig Agent** running next to the app, so a change shows up without a restart.
- **Rollback needs alarms.** It only rolls back automatically if you connect CloudWatch alarms to the environment.

A feature flag config looks like this:

```json
{
  "langgraph_agent": { "enabled": true, "rollout_percent": 10 },
  "verbose_logging": { "enabled": false }
}
```

---

## 5. Choosing between them

1. **Is it a secret that should be rotated?** Use **Secrets Manager**.
2. **Do you need to change it live, safely, maybe as a feature flag?** Use **AppConfig**.
3. **Everything else, plain config or simple secrets:** use **Parameter Store**.

### Side by side

| | Parameter Store | Secrets Manager | AppConfig |
|---|---|---|---|
| Built for | Config, simple secrets | Secrets | Live config, feature flags |
| Cost | Standard tier free | Per secret per month, plus API calls | Per config request |
| Encryption | Optional (`SecureString`) | Always | Optional |
| Automatic rotation | No | **Yes** | No |
| Gradual rollout and rollback | No | No | **Yes** |
| Validation before release | No (only `AllowedPattern`) | No | **Yes** |
| Version history | Yes | Yes | Yes |
| CLI | `aws ssm` | `aws secretsmanager` | `aws appconfig` |

---

## 6. How they connect to CloudFormation

### Reading values at deploy time

Templates can read from them directly. You've seen the first one already:

```yaml
# from Parameter Store, as a parameter type
ImageId: !Ref LatestAmiId     # type AWS::SSM::Parameter::Value<...>

# from Parameter Store, inline (a "dynamic reference")
Value: "{{resolve:ssm:/ai-sre/dev/LOG_LEVEL}}"

# from Secrets Manager, without the password ever appearing in the template
MasterUserPassword: "{{resolve:secretsmanager:ai-sre/db:SecretString:password}}"
```

That last line is the safe way to give RDS a password: the template only contains a **pointer** to the secret, so you can commit it to Git.

See [CloudFormation → Parameters](../06-cloudformation/04-parameters.md) for the parameter type and the latest AMI example.

### Creating them in a template

```yaml
Resources:
  LogLevelParam:
    Type: AWS::SSM::Parameter
    Properties:
      Name: /ai-sre/dev/LOG_LEVEL
      Type: String
      Value: info

  DbSecret:
    Type: AWS::SecretsManager::Secret
    Properties:
      Name: ai-sre/db
      GenerateSecretString:
        SecretStringTemplate: '{"username": "ai_sre_app"}'
        GenerateStringKey: password
        PasswordLength: 32
        ExcludeCharacters: '"@/\'
```

- `GenerateSecretString` creates a random password, so the password is never written anywhere by a human.
- Step-by-step walkthrough of this example: [Hands-on: A Database Secret with CloudFormation](03-hands-on-db-secret.md).
- CloudFormation **can't create a `SecureString` parameter** (`AWS::SSM::Parameter` supports only `String` and `StringList`). Create those from the CLI or console, or use Secrets Manager instead.

---

## 7. Best practices

- **Never commit secrets to Git**, including in `.env` files, CloudFormation templates and Docker images.
- **Use one path or name prefix per app and environment** (`/ai-sre/dev/...`, `ai-sre/prod/...`), and grant IAM access by prefix.
- **Give the app an IAM role** (an EC2 instance profile or an ECS task role) to read its settings. Don't use access keys.
- **Read secrets at runtime**, so rotation works.
- **Start with Parameter Store.** Move a value to Secrets Manager when it needs rotation, and to AppConfig when it needs safe live changes.
