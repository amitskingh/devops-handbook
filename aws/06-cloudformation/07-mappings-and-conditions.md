# 7. Mappings & Conditions

[← Outputs](06-outputs.md) · [Index](README.md) · [Next: Stack Lifecycle & CLI →](08-stack-lifecycle-cli.md)

---

## Why these exist

One template, slightly different behaviour per environment:

- dev gets a **small** server, prod a **big** one → **Mappings** (pick a value)
- only prod gets a **backup bucket** → **Conditions** (create something or not)

All examples use this parameter:

```yaml
Parameters:
  EnvName:
    Type: String
    AllowedValues: [dev, prod]
    Default: dev
```

---

## Mappings: a lookup table

A mapping is a fixed table with two levels of keys, like a nested dictionary in Python.

```yaml
Mappings:
  EnvConfig:                   # 1. map name (you choose it)
    dev:                       # 2. top-level key
      InstanceType: t3.micro   # 3. second-level key: value
    prod:
      InstanceType: t3.large
```

```python
EnvConfig = {
    "dev":  {"InstanceType": "t3.micro"},
    "prod": {"InstanceType": "t3.large"},
}
```

Read a value with `!FindInMap [MapName, TopLevelKey, SecondLevelKey]`:

```yaml
!FindInMap [EnvConfig, dev, InstanceType]    # → t3.micro
!FindInMap [EnvConfig, prod, InstanceType]   # → t3.large
```

### How does `EnvConfig` connect to `EnvName`?

**The mapping doesn't mention `EnvName` at all.** `EnvConfig` is just a name you chose for the table. The connection is made in one place, the `!FindInMap` call:

```yaml
InstanceType: !FindInMap [EnvConfig, !Ref EnvName, InstanceType]
```

Step by step, when you deploy with `EnvName=dev`:

```text
!Ref EnvName                          → "dev"
!FindInMap [EnvConfig, "dev", InstanceType]
EnvConfig → dev → InstanceType        → t3.micro
```

In Python: `EnvConfig[env_name]["InstanceType"]`.

So the only rule is: **the top-level keys (`dev`, `prod`) must match the values `EnvName` can have** (its `AllowedValues`). If `EnvName` were `staging` and the map had no `staging` row, the deployment would fail.

### Per-region example

The key can also come from a pseudo parameter:

```yaml
Mappings:
  RegionConfig:
    ap-south-1:
      LogBucket: ai-sre-logs-mumbai
    ap-southeast-1:
      LogBucket: ai-sre-logs-singapore

# later:
!FindInMap [RegionConfig, !Ref AWS::Region, LogBucket]
# in ap-south-1 → ai-sre-logs-mumbai
```

### Rules

- **Values are fixed.** No `!Ref` or `!Sub` inside `Mappings`. Only the keys you pass to `!FindInMap` can change.
- **Always two levels** of keys.
- **A missing key fails the deployment.**

---

## Conditions: true or false

A condition is a named true/false value, worked out from parameters at deploy time.

```yaml
Conditions:
  IsProd: !Equals [!Ref EnvName, prod]
```

In Python: `is_prod = env_name == "prod"`.

| `EnvName` | `IsProd` |
|---|---|
| `dev` | `false` |
| `prod` | `true` |

### Condition functions

| Function | Meaning |
|---|---|
| `!Equals [a, b]` | true if `a` equals `b` |
| `!Not [cond]` | the opposite |
| `!And [c1, c2]` | all are true |
| `!Or [c1, c2]` | at least one is true |
| `!If [cond, a, b]` | pick `a` or `b` (used in resources and outputs) |

### Three ways to use a condition

```yaml
Resources:
  # 1. Create the whole resource only in prod
  BackupBucket:
    Type: AWS::S3::Bucket
    Condition: IsProd

  # 2. Pick a property value
  AppServer:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: !Ref LatestAmiId
      InstanceType: !If [IsProd, t3.large, t3.micro]
      Monitoring: !If [IsProd, true, !Ref AWS::NoValue]   # dev: property left out

Outputs:
  # 3. Show an output only in prod
  BackupBucketName:
    Condition: IsProd
    Value: !Ref BackupBucket
```

| `EnvName` | `BackupBucket` | `InstanceType` | `Monitoring` | Output |
|---|---|---|---|---|
| `dev` | not created | `t3.micro` | left out | none |
| `prod` | created | `t3.large` | `true` | bucket name |

### Rules

- Anything that uses a conditional resource needs **the same condition** (like the output above). Otherwise dev fails, because the bucket doesn't exist.
- Conditions can only use parameters, pseudo parameters and mappings, not resource attributes. They're worked out before anything is created.
- **On update, conditions are checked again.** Updating a prod stack to `EnvName=dev` **deletes** `BackupBucket`. Preview with a change set first (see [Stack Lifecycle & CLI](08-stack-lifecycle-cli.md)).

---

## Mapping or condition?

| You need… | Use |
|---|---|
| A **different value** per env or region | Mapping |
| Something to **exist or not** | Condition |
| A value the deployer **chooses** | Parameter |
