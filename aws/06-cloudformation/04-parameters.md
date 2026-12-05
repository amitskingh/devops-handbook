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

> **Secrets:** don't pass real passwords as parameters if you can avoid it. Use AWS Secrets Manager or SSM SecureString via dynamic references, e.g. `'{{resolve:secretsmanager:MySecret:SecretString:password}}'`.
