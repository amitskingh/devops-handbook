# 10. Elastic IP (`AWS::EC2::EIP`)

[← Metadata](09-metadata.md) · [Index](README.md) · [Next: Finding Return Values →](11-finding-return-values.md)

---

## ⚡ Quick (2 min)

> **One line:** An Elastic IP is a public IPv4 address that belongs to your account until you release it. `AWS::EC2::EIP` creates one from a template.

- **Why:** an auto-assigned public IP changes when an instance is stopped and started. An Elastic IP stays the same.
- **Used for:** a single server that needs a fixed address, and NAT Gateways.
- `!Ref MyEip` → the **IP address**. `!GetAtt MyEip.AllocationId` → the **`eipalloc-...` ID**.
- **Cost:** $0.005 per hour (about $3.65 a month), the same whether it's in use or idle.
- **Limits:** belongs to one region; 5 per region by default.
- **Gotcha:** if the template also creates the VPC, add `DependsOn` the internet gateway attachment.

```yaml
ServerEip:
  Type: AWS::EC2::EIP
  Properties:
    Domain: vpc
    InstanceId: !Ref AppServer
```

---

## 📘 Working knowledge (15 min)

### The idea

An auto-assigned public IP is like a hotel room number: you get a different one next time. An Elastic IP is like a phone number you own: you can move it to a new phone, and people still reach you.

There are two separate steps:

| Step | Meaning | In CloudFormation |
|---|---|---|
| **Allocate** | Reserve an address for your account | `AWS::EC2::EIP` |
| **Associate** | Point it at an instance or network interface | `InstanceId` on the EIP, or a separate `AWS::EC2::EIPAssociation` |

### Properties worth knowing

All of them are optional.

| Property | Use |
|---|---|
| `Domain` | Set to `vpc` |
| `InstanceId` | Instance to attach the address to |
| `Tags` | Name and track the address |

### `!Ref` or `!GetAtt`?

| Write | Returns | Use it for |
|---|---|---|
| `!Ref ServerEip` | `13.233.45.67` | Outputs, URLs, DNS records |
| `!GetAtt ServerEip.PublicIp` | `13.233.45.67` | Same as `!Ref` |
| `!GetAtt ServerEip.AllocationId` | `eipalloc-0abc123` | NAT Gateway, `EIPAssociation` |

> Common mistake: passing `!Ref` where an `AllocationId` is needed. `!Ref` gives the IP address, not the ID.

### Use 1: a fixed IP for a server

This is a complete template. It needs a default VPC in the region.

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: EC2 instance with an Elastic IP

Parameters:
  LatestAmiId:
    Type: AWS::SSM::Parameter::Value<AWS::EC2::Image::Id>
    Default: /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64

Resources:
  AppServer:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: !Ref LatestAmiId
      InstanceType: t3.micro

  ServerEip:
    Type: AWS::EC2::EIP
    Properties:
      Domain: vpc
      InstanceId: !Ref AppServer
      Tags:
        - Key: Name
          Value: !Sub "${AWS::StackName}-eip"

Outputs:
  InstanceId:
    Value: !Ref AppServer
  PublicIp:
    Description: Fixed public IP
    Value: !Ref ServerEip
  AllocationId:
    Value: !GetAtt ServerEip.AllocationId
```

### Use 2: a NAT Gateway

These resources go in a template that also defines `MyVpc`, `InternetGateway` and `PublicSubnet`.

```yaml
Resources:
  GatewayAttachment:
    Type: AWS::EC2::VPCGatewayAttachment
    Properties:
      VpcId: !Ref MyVpc
      InternetGatewayId: !Ref InternetGateway

  NatEip:
    Type: AWS::EC2::EIP
    DependsOn: GatewayAttachment        # the VPC is in this template
    Properties:
      Domain: vpc

  NatGateway:
    Type: AWS::EC2::NatGateway
    Properties:
      SubnetId: !Ref PublicSubnet
      AllocationId: !GetAtt NatEip.AllocationId   # the ID, not the IP
```

Private servers behind this NAT Gateway all reach the internet from that one address, so a partner can add it to an allowlist.

### Try it

Save Use 1 as `eip.yaml`, then:

```bash
aws cloudformation deploy --stack-name eip-lab \
  --template-file eip.yaml --profile cfn-workshop

# note the InstanceId and PublicIp
aws cloudformation describe-stacks --stack-name eip-lab \
  --query "Stacks[0].Outputs" --output table --profile cfn-workshop

# stop and start the instance
aws ec2 stop-instances --instance-ids <instance-id> --profile cfn-workshop
aws ec2 wait instance-stopped --instance-ids <instance-id> --profile cfn-workshop
aws ec2 start-instances --instance-ids <instance-id> --profile cfn-workshop
aws ec2 wait instance-running --instance-ids <instance-id> --profile cfn-workshop

# the public IP is still the same
aws ec2 describe-instances --instance-ids <instance-id> \
  --query "Reservations[0].Instances[0].PublicIpAddress" --output text --profile cfn-workshop

# clean up: this also releases the Elastic IP
aws cloudformation delete-stack --stack-name eip-lab --profile cfn-workshop
```

---

## 🔬 Deep dive

### When to use `AWS::EC2::EIPAssociation`

`InstanceId` on the EIP is the simplest option. Use a separate association in two cases.

**1. The address already exists**, for example because a customer has allowlisted it. The stack attaches it but doesn't own it, so deleting the stack doesn't release it.

```yaml
Parameters:
  ExistingAllocationId:
    Type: String                        # eipalloc-...

Resources:
  EipAssociation:
    Type: AWS::EC2::EIPAssociation
    Properties:
      AllocationId: !Ref ExistingAllocationId
      InstanceId: !Ref AppServer
```

**2. The instance needs to know its own Elastic IP**, for example in `UserData`. Otherwise the two resources wait for each other:

```text
AppServer  ── UserData uses !Ref ServerEip ──►  ServerEip
ServerEip  ── InstanceId: !Ref AppServer  ──►  AppServer      ✗ circular dependency

ServerEip  ◄── AppServer                                      ✓ EIP first, then the server,
    ▲              ▲                                            then the association
    └─ EipAssociation ─┘
```

### What happens on update and delete

| Change | Result |
|---|---|
| Change the EIP's `InstanceId` | The address stays the same and moves to the new instance |
| CloudFormation replaces the instance (e.g. new `ImageId`) | Same: the address moves to the replacement |
| Change anything on an `EIPAssociation` | The association is replaced; the address stays |
| Delete the stack | The address is released, and you may not get it back |
| Delete the stack with `DeletionPolicy: Retain` on the EIP | You keep the address, and **keep paying for it** |

### When not to use one

- **Web app with several servers:** use a load balancer and point DNS at it.
- **Server in a private subnet that only needs outbound access:** use a NAT Gateway.
- **Admin access to a server:** use SSM Session Manager, which needs no public IP.

---

## ✅ Test yourself

Answer out loud before opening each one.

<details>
<summary>1. Why use an Elastic IP instead of an auto-assigned public IP?</summary>

The auto-assigned address changes after a stop and start. An Elastic IP stays yours until you release it, and can be moved to another instance.
</details>

<details>
<summary>2. What does <code>!Ref</code> return for an EIP, and what does a NAT Gateway need?</summary>

`!Ref` returns the IP address. A NAT Gateway needs the allocation ID: `!GetAtt NatEip.AllocationId`.
</details>

<details>
<summary>3. Is an Elastic IP free while it's attached to a running instance?</summary>

No. Every public IPv4 address costs $0.005 per hour, in use or idle. Older articles that say attached ones are free are out of date.
</details>

<details>
<summary>4. When do you need <code>DependsOn</code> on an EIP?</summary>

When the same template creates the VPC. The EIP must wait for the `VPCGatewayAttachment`, and nothing in its properties tells CloudFormation that.
</details>

<details>
<summary>5. The instance's UserData needs its own Elastic IP. How do you avoid a circular dependency?</summary>

Leave `InstanceId` off the EIP and connect the two with a separate `AWS::EC2::EIPAssociation`.
</details>

---

**Related:** [EC2 → Elastic IP](../03-ec2/ec2.md#12-elastic-ip) · [VPC → NAT Gateway](../05-vpc/vpc-focused-notes.md#44-nat-gateway) · [Outputs](06-outputs.md)

**Sources** (checked 2026-12-26): [`AWS::EC2::EIP`](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ec2-eip.html) · [`AWS::EC2::EIPAssociation`](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ec2-eipassociation.html) · [Elastic IP user guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/elastic-ip-addresses-eip.html) · [VPC pricing](https://aws.amazon.com/vpc/pricing/)
