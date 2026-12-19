# 9. Metadata

[← Stack Lifecycle & CLI](08-stack-lifecycle-cli.md) · [Index](README.md) · [Next: Elastic IP →](10-elastic-ip.md)

---

## What is the Metadata section?

`Metadata` is an **optional** top-level section that holds **additional information about the template**, written as JSON or YAML objects. It doesn't create anything. It adds context, or changes how the console shows your parameters.

## Types of template-level metadata

| Type | Purpose |
|---|---|
| **Custom metadata** | Your own key-value pairs, e.g. about the infrastructure, the team or the deployment. Doesn't affect how resources are created. |
| **`AWS::CloudFormation::Interface`** | Groups and orders input parameters in the CloudFormation console. By default the console sorts parameters **alphabetically by logical ID**. |
| **`AWS::CloudFormation::Designer`** | Layout data for CloudFormation Designer, which reached **end of life on February 5, 2025**. You'll only see it in old templates. |

---

## Custom metadata

```yaml
Metadata:
  Instances:
    Description: "Information about the instances"
  Databases:
    Description: "Information about the databases"
```

JSON equivalent:

```json
"Metadata" : {
  "Instances" : {"Description" : "Information about the instances"},
  "Databases" : {"Description" : "Information about the databases"}
}
```

---

## AWS::CloudFormation::Interface

Without this, the console lists parameters A→Z, which is rarely the order a user needs. `Interface` lets you:

- **`ParameterGroups`**: put parameters under labelled headings, in the order you choose.
- **`ParameterLabels`**: show a friendly label instead of the logical ID.

```yaml
Parameters:
  EnvName:
    Type: String
    AllowedValues: [dev, prod]
  InstanceType:
    Type: String
    Default: t3.micro
  VpcId:
    Type: AWS::EC2::VPC::Id
  SubnetId:
    Type: AWS::EC2::Subnet::Id

Metadata:
  AWS::CloudFormation::Interface:
    ParameterGroups:
      - Label:
          default: "Environment"
        Parameters:
          - EnvName
          - InstanceType
      - Label:
          default: "Network"
        Parameters:
          - VpcId
          - SubnetId
    ParameterLabels:
      EnvName:
        default: "Which environment is this?"
      VpcId:
        default: "VPC to deploy into"
```

### What you see in the console

**Without Metadata**: raw logical IDs, sorted alphabetically (so `SubnetId` comes before `VpcId`):

```
┌─ Specify stack details ─────────────────────────────┐
│ Parameters                                          │
│                                                     │
│ EnvName                                             │
│ [ Choose a value                                ▾ ] │
│                                                     │
│ InstanceType                                        │
│ [ t3.micro                                        ] │
│                                                     │
│ SubnetId                                            │
│ [ Select a subnet                               ▾ ] │
│                                                     │
│ VpcId                                               │
│ [ Select a VPC                                  ▾ ] │
└─────────────────────────────────────────────────────┘
  ✗ Raw names, alphabetical order: Subnet before VPC.
```

**With the Metadata above**: grouped under headings, in your order, with friendly labels:

```
┌─ Specify stack details ─────────────────────────────┐
│ Parameters                                          │
│                                                     │
│ Environment                                         │  ◄─ ParameterGroups label
│ ─────────────────────────────────────────────────── │
│ Which environment is this?                          │  ◄─ ParameterLabels
│ EnvName                                             │  ◄─ logical ID shown below
│ [ Choose a value                                ▾ ] │
│                                                     │
│ InstanceType                                        │  ◄─ no label → logical ID
│ [ t3.micro                                        ] │
│                                                     │
│ Network                                             │  ◄─ ParameterGroups label
│ ─────────────────────────────────────────────────── │
│ VPC to deploy into                                  │  ◄─ ParameterLabels
│ VpcId                                               │
│ [ Select a VPC                                  ▾ ] │
│                                                     │
│ SubnetId                                            │  ◄─ VPC now comes before subnet
│ [ Select a subnet                               ▾ ] │
└─────────────────────────────────────────────────────┘
  ✓ Grouped, in your order, with friendly labels.
```

| | Without Metadata | With Metadata |
|---|---|---|
| Order | Alphabetical by logical ID | The order you list in `ParameterGroups` |
| Headings | None, just one flat list | One per group (`Environment`, `Network`) |
| Field names | Logical IDs (`VpcId`) | Friendly label + logical ID underneath |

> Parameters not listed in any group appear at the bottom under **Other parameters**.

> This only changes the **console** display. CLI deployments with `--parameter-overrides` behave the same either way.

Full syntax: [Organizing CloudFormation parameters with AWS::CloudFormation::Interface metadata](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-cloudformation-interface.html)

---

## Important rules

- **You can't update `Metadata` on its own.** A stack update that changes only the Metadata section is not applied. The update must also add, modify or delete a resource.
- **Never put secrets here.** CloudFormation doesn't transform, modify or redact anything in `Metadata`, and anyone who can view the template can read it. Keep passwords and secrets in Secrets Manager or SSM Parameter Store.

Source: [CloudFormation Metadata syntax](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/metadata-section-structure.html)
