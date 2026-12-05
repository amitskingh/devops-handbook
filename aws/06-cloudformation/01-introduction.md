# 1. Introduction to CloudFormation

[← Index](README.md) · [Next: Template Anatomy →](02-template-anatomy.md)

---

## What is CloudFormation?

**AWS CloudFormation** is AWS's **Infrastructure as Code (IaC)** service. You describe the AWS resources you want (EC2, S3, VPC, IAM, …) in a text file called a **template**, and CloudFormation creates, updates, and deletes them for you.

### Clicking in the console vs CloudFormation

| Manual (Console) | CloudFormation |
|---|---|
| Click through screens each time | Write the setup once in a file |
| Hard to repeat exactly in another account/region | Same template → identical environment every time |
| No history of changes | Template lives in Git — reviewed and versioned |
| Cleanup means hunting down every resource | Delete the stack → all its resources are removed |
| You work out the creation order | CloudFormation works out dependencies |

---

## Core concepts

| Term | Meaning |
|---|---|
| **Template** | A YAML or JSON file describing resources. The blueprint. |
| **Stack** | A deployed instance of a template. All resources in it are managed as one unit. |
| **Logical ID** | The name you give a resource *inside* the template (e.g. `MyBucket`). |
| **Physical ID** | The real name/ID AWS assigns once created (e.g. `i-0abc123...`, `my-bucket-xyz`). |
| **Change set** | A preview of what an update will add, modify, or delete before you apply it. |

---

## How it works

```
template.yaml ──► CloudFormation ──► Stack
                       │
                       ├─ creates resources in dependency order
                       ├─ on failure → rolls back automatically
                       └─ tracks every resource it created
```

1. Write a template.
2. Create a **stack** from it (Console, CLI, or CI/CD).
3. CloudFormation calls the AWS APIs for you and records each resource.
4. To change infrastructure, edit the template and **update** the stack.
5. To remove everything, **delete** the stack.

> **Rule of thumb:** once a resource is managed by a stack, change it through the template — not by hand in the console. Manual changes cause **drift** (see [Stack Lifecycle](08-stack-lifecycle-cli.md)).

---

## YAML or JSON?

Both are supported. **Use YAML** — it's shorter, allows comments, and supports short-form functions like `!Ref`. These notes use YAML throughout.

```yaml
Resources:
  MyBucket:
    Type: AWS::S3::Bucket
```

```json
{
  "Resources": {
    "MyBucket": { "Type": "AWS::S3::Bucket" }
  }
}
```

---

## Cost

CloudFormation itself is free for AWS resource types. You pay only for the resources it creates.
