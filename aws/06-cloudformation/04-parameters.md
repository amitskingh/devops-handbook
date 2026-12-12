# 4. Parameters

[← Resources](03-resources.md) · [Index](README.md) · [Next: Intrinsic Functions →](05-intrinsic-functions.md)

---

## What are parameters?

> **Parameters enable you to input custom values to your template each time you create or update a stack.**

## Why parameters?

Parameters are **inputs** you pass at deploy time, so one template can serve many environments (dev, staging, prod) without editing it.

## Syntax

```yaml
Parameters:
  EnvName:
    Type: String
    Default: dev
    AllowedValues: [dev, staging, prod]
    Description: Deployment environment

  InstanceType:
    Type: String
    Default: t3.micro
    AllowedValues: [t3.micro, t3.small, t3.medium]

  DbPassword:
    Type: String
    NoEcho: true            # hides the value in console/CLI output
    MinLength: 8
```

Use a parameter with `!Ref`:

```yaml
Resources:
  WebServer:
    Type: AWS::EC2::Instance
    Properties:
      InstanceType: !Ref InstanceType
```

---

## Common parameter types

| Type | Example value | Notes |
|---|---|---|
| `String` | `dev` | Most common. |
| `Number` | `3` | Passed as a string internally. |
| `CommaDelimitedList` | `a,b,c` | Becomes a list. |
| `AWS::EC2::KeyPair::KeyName` | `my-key` | Console shows a dropdown and validates it exists. |
| `AWS::EC2::VPC::Id` | `vpc-0abc...` | Validated against your account. |
| `AWS::EC2::Subnet::Id` | `subnet-0abc...` | |
| `List<AWS::EC2::Subnet::Id>` | `subnet-a,subnet-b` | |
| `AWS::SSM::Parameter::Value<AWS::EC2::Image::Id>` | SSM path | Fetch the latest AMI from SSM. |

> Prefer **AWS-specific types** over `String` — CloudFormation validates the value before creating anything.

## Useful constraint properties

| Property | Purpose |
|---|---|
| `Default` | Value used if none is supplied. |
| `AllowedValues` | Restrict to a fixed list. |
| `AllowedPattern` | Regex the value must match. |
| `MinLength` / `MaxLength` | String length limits. |
| `MinValue` / `MaxValue` | Number limits. |
| `NoEcho` | Mask sensitive values. |
| `ConstraintDescription` | Message shown when validation fails. |

---

## Always getting the latest AMI

Hard-coded AMI IDs differ per region and go stale. Pull the latest from SSM instead:

```yaml
Parameters:
  LatestAmiId:
    Type: AWS::SSM::Parameter::Value<AWS::EC2::Image::Id>
    Default: /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64

Resources:
  WebServer:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: !Ref LatestAmiId
      InstanceType: t3.micro
```

> That `Default` path (`/aws/service/...`) is a **public SSM parameter** published by AWS. To find other paths, see [AWS CLI → SSM Parameter Store](../02-cli/commands.md#ssm-parameter-store).

---

## Passing parameters from the CLI

```bash
aws cloudformation deploy \
  --stack-name my-app-dev \
  --template-file template.yaml \
  --parameter-overrides EnvName=dev InstanceType=t3.small
```

> **Secrets:** don't pass real passwords as parameters if you can avoid it. Use AWS Secrets Manager or SSM SecureString via dynamic references, e.g. `'{{resolve:secretsmanager:MySecret:SecretString:password}}'`. See [Config & Secrets](../07-config-and-secrets/02-config-and-secrets-notes.md) for when to use Parameter Store vs Secrets Manager.

---

## Input & supplied values: examples

All examples use this `Parameters` section (the input):

```yaml
Parameters:
  EnvName:
    Type: String
    Default: dev
    AllowedValues: [dev, staging, prod]

  InstanceType:
    Type: String
    Default: t3.micro
    AllowedValues: [t3.micro, t3.small, t3.medium]

  SubnetCidrs:
    Type: CommaDelimitedList
    Default: "10.0.1.0/24,10.0.2.0/24"

  DbPassword:
    Type: String
    NoEcho: true
    MinLength: 8
```

### 1. Nothing supplied: defaults are used

```bash
aws cloudformation deploy --stack-name ai-sre-dev --template-file template.yaml \
  --parameter-overrides DbPassword=Sup3rSecret
```

| Parameter | Supplied | Value used |
|---|---|---|
| `EnvName` | *(nothing)* | `dev` |
| `InstanceType` | *(nothing)* | `t3.micro` |
| `SubnetCidrs` | *(nothing)* | `[10.0.1.0/24, 10.0.2.0/24]` |
| `DbPassword` | `Sup3rSecret` | `Sup3rSecret` |

`DbPassword` has no `Default`, so it must always be supplied.

### 2. Overriding defaults

```bash
aws cloudformation deploy --stack-name ai-sre-prod --template-file template.yaml \
  --parameter-overrides EnvName=prod InstanceType=t3.medium DbPassword=Sup3rSecret
```

| Parameter | Supplied | Value used |
|---|---|---|
| `EnvName` | `prod` | `prod` |
| `InstanceType` | `t3.medium` | `t3.medium` |
| `SubnetCidrs` | *(nothing)* | `[10.0.1.0/24, 10.0.2.0/24]` |

### 3. Supplying a value that isn't allowed

```bash
--parameter-overrides InstanceType=t3.large
```

Output: the deploy fails before anything is created.

```
Parameter 'InstanceType' must be one of AllowedValues
```

Same for `DbPassword=abc`: it's shorter than `MinLength: 8`, so it's rejected.

### 4. Supplying a list

```bash
--parameter-overrides SubnetCidrs="10.0.10.0/24,10.0.20.0/24,10.0.30.0/24"
```

| In the template | Value |
|---|---|
| `!Ref SubnetCidrs` | `[10.0.10.0/24, 10.0.20.0/24, 10.0.30.0/24]` |
| `!Select [0, !Ref SubnetCidrs]` | `10.0.10.0/24` |
| `!Select [2, !Ref SubnetCidrs]` | `10.0.30.0/24` |

### 5. `NoEcho`: the value is used but hidden

```bash
aws cloudformation describe-stacks --stack-name ai-sre-dev \
  --query "Stacks[0].Parameters" --output text
```

Output:

```
EnvName       dev
InstanceType  t3.micro
DbPassword    ****
```

The real password is passed to the resource, but the console and CLI only show `****`.

### 6. `create-stack` uses a different syntax

`deploy` takes `Key=Value`. `create-stack` and `update-stack` need the longer form:

```bash
aws cloudformation create-stack --stack-name ai-sre-dev --template-body file://template.yaml \
  --parameters ParameterKey=EnvName,ParameterValue=staging \
               ParameterKey=DbPassword,ParameterValue=Sup3rSecret
```

---

## Pseudo parameters

**Pseudo parameters are parameters AWS gives you for free.** You don't declare them in `Parameters:`, and nobody types a value at deploy time. CloudFormation already knows the values and fills them in.

"Pseudo" means "not quite real": they work like parameters, but you never define them.

### Closest thing you know: preset environment variables

On Linux, `$HOME` and `$USER` exist without you setting them:

```bash
echo $USER    # shoyo
echo $HOME    # /home/shoyo
```

Pseudo parameters are CloudFormation's version of these. They're facts about where the stack is being deployed.

### The common ones

Example deployment: account `123456789012`, region `ap-south-1` (Mumbai), stack `ai-sre-dev`, and a bucket `AppBucket` that AWS named `ai-sre-dev-appbucket-1x2y3z`:

| Pseudo parameter | Output | Meaning |
|---|---|---|
| `AWS::AccountId` | `123456789012` | Your AWS account number |
| `AWS::Region` | `ap-south-1` | The region the stack is deployed in |
| `AWS::StackName` | `ai-sre-dev` | The name you gave the stack |
| `AWS::StackId` | `arn:aws:cloudformation:ap-south-1:123456789012:stack/ai-sre-dev/...` | The stack's full unique ID |
| `AWS::Partition` | `aws` | `aws` normally, but `aws-cn` in China and `aws-us-gov` in GovCloud |
| `AWS::URLSuffix` | `amazonaws.com` | The domain ending for AWS addresses |
| `AWS::NoValue` | *(removes the property)* | Special: "act as if I never wrote this line" |

All of them start with `AWS::`. That's how you can tell them apart from your own parameters.

### How you use them

The same way as normal parameters, with `!Ref` or inside `!Sub` (both covered in [Intrinsic Functions](05-intrinsic-functions.md)):

```yaml
BucketName: !Sub "ai-sre-${AWS::StackName}-${AWS::AccountId}"
# → ai-sre-ai-sre-dev-123456789012

AvailabilityZone: !Select [0, !GetAZs !Ref AWS::Region]
# → ap-south-1a
```

### More examples: input → output

```yaml
# Name tag
Value: !Sub "${AWS::StackName}-web"
# → ai-sre-dev-web

# ARN of everything in the bucket (works in China/GovCloud too)
Resource: !Sub "arn:${AWS::Partition}:s3:::${AppBucket}/*"
# → arn:aws:s3:::ai-sre-dev-appbucket-1x2y3z/*

# IAM policy: only this account's log groups, in this region
Resource: !Sub "arn:aws:logs:${AWS::Region}:${AWS::AccountId}:log-group:/ai-sre/*"
# → arn:aws:logs:ap-south-1:123456789012:log-group:/ai-sre/*

# Regional S3 URL
Url: !Sub "https://s3.${AWS::Region}.${AWS::URLSuffix}/${AppBucket}"
# → https://s3.ap-south-1.amazonaws.com/ai-sre-dev-appbucket-1x2y3z
```

### Same input, different supplied values

You write the template line once. CloudFormation supplies the values from wherever you deploy it.

```yaml
BucketName: !Sub "ai-sre-${AWS::StackName}-${AWS::Region}-${AWS::AccountId}"
```

| Deployed as | Account | Region | Output |
|---|---|---|---|
| Your dev stack | `123456789012` | `ap-south-1` | `ai-sre-ai-sre-dev-ap-south-1-123456789012` |
| Your prod stack | `123456789012` | `ap-southeast-1` | `ai-sre-ai-sre-prod-ap-southeast-1-123456789012` |
| A teammate's stack | `999988887777` | `us-east-1` | `ai-sre-ai-sre-test-us-east-1-999988887777` |

Normal parameters vs pseudo parameters, side by side:

| | Normal parameter (`EnvName`) | Pseudo parameter (`AWS::Region`) |
|---|---|---|
| Declared in `Parameters:`? | Yes | No |
| Who supplies the value? | You, at deploy time | AWS, automatically |
| How you supply it | `--parameter-overrides EnvName=prod` | Deploy with `--region ap-southeast-1` |
| How you use it | `!Ref EnvName` / `${EnvName}` | `!Ref AWS::Region` / `${AWS::Region}` |

### Why they're useful

Your template **never needs your account number or region written into it**. The same file works:

- in any region (Mumbai, Singapore, US),
- in any account (yours, a teammate's, your company's),
- with any stack name (`ai-sre-dev`, `ai-sre-prod`).

That's how you get one template that deploys anywhere.

### The special one: `AWS::NoValue`

It's used with `!If` to leave a property out entirely in some cases:

```yaml
KeyName: !If [IsProd, !Ref AWS::NoValue, my-ssh-key]
```

In dev the server gets your SSH key. In prod, the `KeyName` line is ignored as if you'd never written it, so there's no SSH key and the server is more locked down.
