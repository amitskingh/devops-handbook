# 6. Outputs

[← Intrinsic Functions](05-intrinsic-functions.md) · [Index](README.md) · [Next: Mappings & Conditions →](07-mappings-and-conditions.md)

---

## What are outputs?

Values the stack returns after deployment — e.g. a website URL, an instance's IP, a bucket name. They appear in the console's **Outputs** tab and in `describe-stacks`.

## Syntax

```yaml
Outputs:
  BucketName:
    Description: Name of the assets bucket
    Value: !Ref MyBucket

  WebsiteURL:
    Description: Public URL of the web server
    Value: !Sub 'http://${WebServer.PublicDnsName}'
```

| Field | Required | Purpose |
|---|---|---|
| `Value` | Yes | The value to return. |
| `Description` | No | Human-readable explanation. |
| `Export` | No | Make the value available to other stacks. |
| `Condition` | No | Only output if a condition is true. |

---

## Reading outputs from the CLI

```bash
aws cloudformation describe-stacks \
  --stack-name my-stack \
  --query "Stacks[0].Outputs" \
  --output table
```

---

## Cross-stack references: Export + ImportValue

Split infrastructure into layers (e.g. a **network** stack and an **app** stack) and share values between them.

**Network stack** — exports the VPC ID:

```yaml
Outputs:
  VpcId:
    Value: !Ref MyVPC
    Export:
      Name: !Sub '${AWS::StackName}-VpcId'
```

**App stack** — imports it:

```yaml
Resources:
  AppSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: App SG
      VpcId: !ImportValue network-stack-VpcId
```

Rules to remember:

- Export names must be **unique per region** in the account.
- You **can't delete** a stack (or change an export) while another stack imports it.
- Exports only work **within the same region**.
