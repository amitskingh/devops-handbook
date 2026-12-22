# AWS CloudFormation — Notes

> Learning perspective: Cloud Engineering & DevOps
> Focus: The essentials a beginner needs to start writing and deploying CloudFormation templates.

---

## Learning order

| # | Topic | What you learn |
|---|---|---|
| 1 | [Introduction](01-introduction.md) | What CloudFormation is, templates, stacks, how it works |
| 2 | [Template Anatomy](02-template-anatomy.md) | Top-level sections of a template and which ones matter |
| 3 | [Resources](03-resources.md) | Declaring AWS resources — the only required section |
| 4 | [Parameters](04-parameters.md) | Making templates reusable with inputs, supplying values, pseudo parameters |
| 5 | [Intrinsic Functions](05-intrinsic-functions.md) | `Ref`, `GetAtt`, `Sub`, `Join`, `Select`, `If`, `FindInMap`, `Base64` |
| 6 | [Outputs](06-outputs.md) | Returning values and sharing them across stacks |
| 7 | [Mappings & Conditions](07-mappings-and-conditions.md) | Lookup tables and conditional resource creation |
| 8 | [Stack Lifecycle & CLI](08-stack-lifecycle-cli.md) | Deploy, update, change sets, rollback, delete, drift |
| 9 | [Metadata](09-metadata.md) | Custom metadata and grouping parameters in the console |
| 10 | [Elastic IP](10-elastic-ip.md) | `AWS::EC2::EIP`: a fixed public IP for a server or NAT Gateway |
| 11 | [Finding Return Values](11-finding-return-values.md) | Looking up what `!Ref` and `!GetAtt` return for any resource, with a lab |
| 12 | [Linting and Testing](12-linting-and-testing.md) | Catching template mistakes with `cfn-lint`, test deployments with `taskcat` |

---

## Quick reference

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: What this template creates

Metadata:       # extra info, e.g. console parameter grouping
Parameters:     # inputs
Mappings:       # static lookup tables
Conditions:     # true/false logic
Resources:      # REQUIRED — the AWS resources to create
Outputs:        # values to return
```

```bash
# Validate
aws cloudformation validate-template --template-body file://template.yaml

# Create or update
aws cloudformation deploy --stack-name my-stack --template-file template.yaml

# Delete
aws cloudformation delete-stack --stack-name my-stack
```
