# 5. Intrinsic Functions

[← Parameters](04-parameters.md) · [Index](README.md) · [Next: Outputs →](06-outputs.md)

---

## What are intrinsic functions?

Small helpers that AWS works out **at deploy time**. You write a placeholder in the template, and CloudFormation fills in the real value when it creates the stack. For example, "the ID of the security group I just created".

Each has a full form (`Fn::GetAtt`) and a YAML short form (`!GetAtt`). Use the short form.

### Example setup

All examples below assume:

- Account `123456789012`, region `ap-south-1` (Mumbai), stack name `ai-sre-dev`
- Parameter `EnvName` = `dev`
- A bucket `AppBucket` that AWS named `ai-sre-dev-appbucket-1x2y3z`
- A server `AppServer` with instance ID `i-0abc123`

---

## 1. `!Ref`: get the main value of something

Returns the value of a **parameter**, or the **default identifier** of a **resource**.

```yaml
Properties:
  PropertyName1:
    Ref: LogicalResourceName                # full form
  PropertyName2: !Ref LogicalResourceName   # short form
```

```yaml
!Ref EnvName          # a parameter
!Ref AppBucket        # a resource
!Ref AppServer
!Ref AWS::Region      # a built-in ("pseudo") parameter
```

Output:

```
dev
ai-sre-dev-appbucket-1x2y3z      ← for a bucket, its name
i-0abc123                        ← for a server, its instance ID
ap-south-1
```

What `!Ref` returns depends on the resource type:

| Resource | `!Ref` returns |
|---|---|
| `AWS::S3::Bucket` | Bucket name |
| `AWS::EC2::Instance` | Instance ID |
| `AWS::EC2::SecurityGroup` | Group ID (in a VPC) |
| `AWS::EC2::VPC` | VPC ID |
| `AWS::EC2::EIP` | The IP address |
| `AWS::SNS::Topic` | Topic ARN |
| A parameter | The parameter's value |

> Check the "Return values" section of each resource's docs page.

---

## 2. `!GetAtt`: get another detail of a resource

`!Ref` gives the main value; `!GetAtt` gives any other attribute (an ARN, DNS name, IP, …). Takes the logical ID and the attribute name.

```yaml
Properties:
  PropertyName1:
    Fn::GetAtt:
      - LogicalResourceName
      - AttributeName                                         # full form
  PropertyName2: !GetAtt LogicalResourceName.AttributeName   # short form
```

```yaml
!GetAtt AppBucket.Arn
!GetAtt AppServer.PublicIp
!GetAtt AppServer.AvailabilityZone
```

Output:

```
arn:aws:s3:::ai-sre-dev-appbucket-1x2y3z
13.233.45.67
ap-south-1a
```

Common attributes:

| Resource | Attribute | Value |
|---|---|---|
| `AWS::S3::Bucket` | `Arn` | Bucket ARN |
| `AWS::S3::Bucket` | `DomainName` | `bucket.s3.amazonaws.com` |
| `AWS::EC2::Instance` | `PublicIp` | Public IPv4 |
| `AWS::EC2::Instance` | `PrivateIp` | Private IPv4 |
| `AWS::EC2::Instance` | `AvailabilityZone` | e.g. `ap-south-1a` |
| `AWS::IAM::Role` | `Arn` | Role ARN |
| `AWS::Lambda::Function` | `Arn` | Function ARN |

---

## 3. `!Sub`: build a string, like a Python f-string

Substitutes `${...}` placeholders with parameters, resources, attributes, or pseudo parameters. The function you'll use most after `!Ref`.

```yaml
!Sub "ai-sre-${EnvName}-logs"
!Sub "${AWS::StackName}-${AWS::Region}"
!Sub "https://${AppServer.PublicIp}:8000/health"
```

Output:

```
ai-sre-dev-logs
ai-sre-dev-ap-south-1
https://13.233.45.67:8000/health
```

It's the same as `f"ai-sre-{env_name}-logs"` in Python. `${Name}` works like `!Ref`, and `${Name.Attribute}` works like `!GetAtt`.

---

## 4. `!Join`: glue a list together with a separator

```yaml
!Join [ "-", [ "ai-sre", !Ref EnvName, "api" ] ]
!Join [ ",", [ "a", "b", "c" ] ]
```

Output:

```
ai-sre-dev-api
a,b,c
```

It's Python's `"-".join([...])`.

> `!Sub` is usually more readable than `!Join`.

---

## 5. `!GetAZs` and `!Select`: pick from a list

```yaml
!GetAZs ""                                  # all availability zones in this region
!Select [ 0, !GetAZs "" ]                   # the first one
!Select [ 1, [ "red", "green", "blue" ] ]
```

Output:

```
[ap-south-1a, ap-south-1b, ap-south-1c]
ap-south-1a
green
```

`!Select [0, list]` is the same as `my_list[0]` in Python.

---

## 6. `!Split`: break a string into a list

```yaml
!Split [ ",", "10.0.1.0/24,10.0.2.0/24" ]
```

Output:

```
[10.0.1.0/24, 10.0.2.0/24]
```

It's Python's `"...".split(",")`.

---

## 7. `!Equals` and `!If`: choose a value based on a condition

```yaml
Conditions:
  IsProd: !Equals [ !Ref EnvName, prod ]

Resources:
  AppServer:
    Type: AWS::EC2::Instance
    Properties:
      InstanceType: !If [ IsProd, t3.large, t3.micro ]
```

Output when `EnvName` = `dev`:

```
IsProd       → false
InstanceType → t3.micro
```

It's like `"t3.large" if is_prod else "t3.micro"` in Python. More in [Conditions](07-mappings-and-conditions.md).

---

## 8. `!FindInMap`: look up a value in a table

```yaml
Mappings:
  EnvSettings:
    dev:  { InstanceType: t3.micro, Disk: 8 }
    prod: { InstanceType: t3.large, Disk: 50 }

# later:
!FindInMap [ EnvSettings, !Ref EnvName, InstanceType ]
```

Output:

```
t3.micro
```

It's like `env_settings["dev"]["InstanceType"]` with a Python dictionary. More in [Mappings](07-mappings-and-conditions.md).

---

## 9. `!Base64`: encode a startup script for EC2

```yaml
UserData: !Base64 |
  #!/bin/bash
  dnf install -y docker
```

Output: the script, encoded as base64 text, which is the format EC2 expects for startup scripts.

---

## Other functions worth knowing

| Function | Purpose | Example |
|---|---|---|
| `!ImportValue` | Use a value exported by another stack | see [Outputs](06-outputs.md) |

---

## Pseudo parameters

Values CloudFormation provides automatically — no need to declare them.

| Pseudo parameter | Value |
|---|---|
| `AWS::Region` | Region being deployed to, e.g. `ap-south-1` |
| `AWS::AccountId` | Your 12-digit account ID, e.g. `123456789012` |
| `AWS::StackName` | Name of the stack, e.g. `ai-sre-dev` |
| `AWS::StackId` | ARN of the stack |
| `AWS::Partition` | `aws` (or `aws-cn`, `aws-us-gov`) |
| `AWS::NoValue` | Removes a property when used with `!If` |

```yaml
Tags:
  - Key: Name
    Value: !Sub '${AWS::StackName}-web'   # ai-sre-dev-web
```

---

## Example: EC2 UserData

`!Base64` and `!Sub` together: fill in values, then encode.

```yaml
WebServer:
  Type: AWS::EC2::Instance
  Properties:
    ImageId: !Ref LatestAmiId
    InstanceType: t3.micro
    UserData:
      Fn::Base64: !Sub |
        #!/bin/bash
        dnf install -y nginx
        echo "Hello from ${AWS::StackName}" > /usr/share/nginx/html/index.html
        systemctl enable --now nginx
```

---

## Quick reference

| Function | Python equivalent | Typical use |
|---|---|---|
| `!Ref` | a variable | Parameter values, resource IDs |
| `!GetAtt` | `obj.attribute` | ARNs, IPs, DNS names |
| `!Sub` | f-string | Names, URLs |
| `!Join` | `"-".join(list)` | Combining values |
| `!Select` | `list[0]` | Picking an AZ |
| `!Split` | `str.split(",")` | Turning text into a list |
| `!If` | `a if cond else b` | dev vs prod values |
| `!FindInMap` | `dict[k1][k2]` | Settings per environment |

> **Try it:** put a few of these in a template's `Outputs` section and deploy it. The stack's **Outputs** tab in the console then shows what each one turned into. It's the quickest way to learn them.
