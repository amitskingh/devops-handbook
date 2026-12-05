# 3. Resources

[← Template Anatomy](02-template-anatomy.md) · [Index](README.md) · [Next: Parameters →](04-parameters.md)

---

## What is the Resources section?

`Resources` is the **only required** section. It declares the AWS resources CloudFormation should create and configure as part of the stack.

## Syntax

```yaml
Resources:
  LogicalResourceName1:
    Type: AWS::ServiceName::ResourceType
    Properties:
      PropertyName1: PropertyValue1

  LogicalResourceName2:
    Type: AWS::ServiceName::ResourceType
    Properties:
      PropertyName1: PropertyValue1
```

---

## The parts of a resource

### Logical ID

- The name you give the resource in the template (`MyBucket`, `WebServer`).
- Must be **alphanumeric** (`A-Za-z0-9`) and **unique** within the template.
- Used to reference the resource from elsewhere in the template.

### Type

- Required. Format: `AWS::ServiceName::ResourceType`.

| Resource | Type |
|---|---|
| S3 bucket | `AWS::S3::Bucket` |
| EC2 instance | `AWS::EC2::Instance` |
| Security group | `AWS::EC2::SecurityGroup` |
| VPC | `AWS::EC2::VPC` |
| IAM role | `AWS::IAM::Role` |
| Lambda function | `AWS::Lambda::Function` |

Full list: [AWS resource and property types reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-template-resource-type-ref.html).

### Properties

- Configuration options for the resource. Some are required, some optional, some have defaults.
- Each resource type's reference page lists its properties.

Property values can be:

```yaml
Properties:
  String: A string value
  Number: 123
  Boolean: true
  List:
    - first-value
    - second-value
  FromParameter: !Ref EnvName          # parameter reference
  FromResource: !GetAtt MyBucket.Arn   # function return value
```

### Physical ID

After creation, AWS assigns the real identifier — the **physical ID** (e.g. EC2 `i-1234567890abcdef0`, or the actual bucket name). Use it *outside* the template (console, CLI). Inside the template, always use the logical ID.

---

## Example: a single S3 bucket

```yaml
Resources:
  MyBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: amzn-s3-demo-bucket   # must be globally unique
```

> **Tip:** Omit `BucketName` and CloudFormation generates a unique name for you. Hard-coded names block you from deploying the same template twice and from replacing the resource during updates.

---

## Example: EC2 instance + security group

`Ec2Instance` references `InstanceSecurityGroup` with `!Ref`, and also uses an existing security group by its literal ID.

```yaml
Resources:
  Ec2Instance:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: ami-1234567890abcdef0
      InstanceType: t3.micro
      KeyName: MyKey
      SecurityGroupIds:
        - !Ref InstanceSecurityGroup   # defined in this template
        - sg-12a4c434                  # existing SG, referenced by literal ID

  InstanceSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: Enable SSH access via port 22
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 22
          ToPort: 22
          CidrIp: 203.0.113.10/32      # your IP — avoid 0.0.0.0/0 for SSH
```

CloudFormation sees the `!Ref` and creates the security group **before** the instance automatically.

---

## Example: CloudFront distribution in front of S3

`MyDistribution` needs the bucket's DNS name, so it uses `!GetAtt` (see [Intrinsic Functions](05-intrinsic-functions.md)).

```yaml
Resources:
  MyBucket:
    Type: AWS::S3::Bucket

  MyDistribution:
    Type: AWS::CloudFront::Distribution
    Properties:
      DistributionConfig:
        Enabled: true
        Origins:
          - Id: MyS3Origin
            DomainName: !GetAtt MyBucket.DomainName
            S3OriginConfig: {}
        DefaultCacheBehavior:
          TargetOriginId: MyS3Origin
          ViewerProtocolPolicy: redirect-to-https
          ForwardedValues:
            QueryString: false
```

---

## Useful resource attributes

These sit alongside `Type` and `Properties` (not inside `Properties`).

| Attribute | Purpose |
|---|---|
| `DependsOn` | Force creation order when there's no `!Ref`/`!GetAtt` linking resources. |
| `DeletionPolicy` | What happens on stack delete: `Delete` (default for most), `Retain`, `Snapshot`. |
| `UpdateReplacePolicy` | What happens to the old resource when an update replaces it. |
| `Condition` | Only create the resource if a condition is true (see [Conditions](07-mappings-and-conditions.md)). |

```yaml
Resources:
  DataBucket:
    Type: AWS::S3::Bucket
    DeletionPolicy: Retain        # keep the bucket and its data if the stack is deleted
    UpdateReplacePolicy: Retain

  AppServer:
    Type: AWS::EC2::Instance
    DependsOn: DataBucket         # explicit ordering
    Properties:
      ImageId: ami-1234567890abcdef0
      InstanceType: t3.micro
```

> Use `DeletionPolicy: Retain` on anything holding data you can't lose (S3 buckets, RDS databases, DynamoDB tables).
