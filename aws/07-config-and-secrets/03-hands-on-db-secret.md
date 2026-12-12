# Hands-on: A Database Secret with CloudFormation

> Learning perspective: Cloud Engineering & DevOps  
> Focus: Create a Secrets Manager secret with a generated password from a CloudFormation template, then read it from the CLI, from another resource, and from Python.

[← Detailed Notes](02-config-and-secrets-notes.md) · [Index](README.md)

---

## 1. The template, line by line

```yaml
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

| Line | Plain meaning |
|---|---|
| `DbSecret:` | Your nickname for it inside the template (the logical ID) |
| `Type: AWS::SecretsManager::Secret` | Create a secret in Secrets Manager |
| `Name: ai-sre/db` | Its name in AWS. The `/` is just part of the name, for tidiness. |
| `GenerateSecretString:` | "AWS, make up the secret for me" |
| `SecretStringTemplate: '{"username": "ai_sre_app"}'` | Start with this JSON. The username is fixed because you chose it. |
| `GenerateStringKey: password` | Add a field called `password` with a random value |
| `PasswordLength: 32` | The random password is 32 characters long |
| `ExcludeCharacters: '"@/\'` | Never use these four characters in it (see below) |

### What AWS actually stores

```json
{"username": "ai_sre_app", "password": "k7Q#mZ2!pX9vR4wL...(32 chars)"}
```

Nobody typed that password, and it never appears in the template, in Git, or in your terminal history.

### Why exclude those characters

| Character | Problem it causes |
|---|---|
| `"` | Would break the JSON |
| `@` | Breaks connection URLs like `postgresql://user:pass@host`, because `@` separates the password from the host |
| `/` | Also breaks URLs |
| `\` | An escape character in JSON and in many languages |

> Postgres on RDS also refuses `/`, `@` and `"` in passwords. Excluding them avoids confusing errors later.

---

## 2. Step 1: Create it

Save the template as `db-secret.yaml`:

```yaml
Resources:
  DbSecret:
    Type: AWS::SecretsManager::Secret
    Properties:
      Name: ai-sre/db
      GenerateSecretString:
        SecretStringTemplate: '{"username": "ai_sre_app"}'
        GenerateStringKey: password
        PasswordLength: 32
        ExcludeCharacters: '"@/\'

Outputs:
  SecretArn:
    Value: !Ref DbSecret
```

Deploy it:

```bash
aws cloudformation deploy --template-file db-secret.yaml --stack-name ai-sre-secret
```

- No `--capabilities` flag is needed, because the template creates no IAM resources.
- `!Ref DbSecret` gives the secret's **ARN**, not the password.

> **Never output a password.** Outputs are visible to anyone who can view the stack.

---

## 3. Step 2: Read it

### From the CLI

```bash
# the whole JSON
aws secretsmanager get-secret-value --secret-id ai-sre/db \
  --query SecretString --output text
```

Output:

```json
{"username":"ai_sre_app","password":"k7Q#mZ2!pX9vR4wL..."}
```

To get just one field, pipe it to `jq`, a JSON tool for the terminal (`sudo apt install jq`):

```bash
aws secretsmanager get-secret-value --secret-id ai-sre/db \
  --query SecretString --output text | jq -r .password
```

To see its details (ARN, rotation, dates) without the value:

```bash
aws secretsmanager describe-secret --secret-id ai-sre/db
```

### From another CloudFormation resource (deploy time)

For example, giving the password to an RDS database in the **same template**:

```yaml
  Database:
    Type: AWS::RDS::DBInstance
    Properties:
      Engine: postgres
      MasterUsername: !Sub '{{resolve:secretsmanager:${DbSecret}:SecretString:username}}'
      MasterUserPassword: !Sub '{{resolve:secretsmanager:${DbSecret}:SecretString:password}}'
      # ...other settings
```

The dynamic reference, piece by piece:

```text
{{resolve:secretsmanager : ${DbSecret} : SecretString : password}}
          ↓                  ↓               ↓             ↓
   use Secrets Manager   which secret    the JSON text   which field
```

`${DbSecret}` inside `!Sub` gives the ARN, so CloudFormation knows to create the secret **before** the database. This is the same automatic ordering you get with `!Ref` (see [CloudFormation → Intrinsic Functions](../06-cloudformation/05-intrinsic-functions.md)).

### From Python (runtime), in the ai-sre app

```python
import json
import boto3

sm = boto3.client("secretsmanager")
secret = json.loads(sm.get_secret_value(SecretId="ai-sre/db")["SecretString"])

DATABASE_URL = (
    f"postgresql://{secret['username']}:{secret['password']}"
    f"@{DB_HOST}:5432/ai_sre"
)
```

This is where excluding `@` and `/` pays off: the URL stays valid.

The app's IAM role needs permission to read it:

```yaml
- Effect: Allow
  Action: secretsmanager:GetSecretValue
  Resource: !Ref DbSecret
```

---

## 4. Step 3: Clean up

Secrets cost money every month, so delete practice ones:

```bash
aws cloudformation delete-stack --stack-name ai-sre-secret
```

A deleted secret may stay in a "scheduled for deletion" state for a recovery period. If you redeploy and get an error saying `ai-sre/db` already exists or is scheduled for deletion, remove it immediately:

```bash
aws secretsmanager delete-secret --secret-id ai-sre/db --force-delete-without-recovery
```

---

## 5. Quick revision

- **What does `!Ref DbSecret` return?** The secret's ARN, not its value.
- **Why `ExcludeCharacters`?** So the password works in JSON, in connection URLs and as an RDS master password.
- **How does RDS get the password without it appearing in the template?** Through a `{{resolve:secretsmanager:...}}` dynamic reference.
- **What IAM action does the app need?** `secretsmanager:GetSecretValue` on that secret.
