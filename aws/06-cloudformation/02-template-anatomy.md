# 2. Template Anatomy

[← Introduction](01-introduction.md) · [Index](README.md) · [Next: Resources →](03-resources.md)

---

## Top-level sections

A template is made of top-level sections. **Only `Resources` is required.**

```yaml
AWSTemplateFormatVersion: 'version date'   # (optional) version of the template format. Only accepted value is '2010-09-09'

Description: 'String'                      # (optional) a text description of the template

Metadata: 'template metadata'              # (optional) objects that provide additional information about the template

Parameters: 'set of parameters'            # (optional) inputs used to customize the template at deploy/update time

Rules: 'set of rules'                      # (optional) rules that validate the parameters provided at deploy/update time

Mappings: 'set of mappings'                # (optional) lookup tables of keys and associated values

Conditions: 'set of conditions'            # (optional) conditions that control whether resources are created or properties are set

Transform: 'set of transforms'             # (optional) macros applied to the template, e.g. AWS SAM for serverless applications

Resources: 'set of resources'              # (REQUIRED) the components of your infrastructure

Hooks: 'set of hooks'                      # (optional) used for ECS blue/green deployments

Outputs: 'set of outputs'                  # (optional) values returned whenever you view your stack's properties
```

| Section | Required | Purpose | Beginner priority |
|---|---|---|---|
| [`Resources`](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/resources-section-structure.html) | **Yes** | The core of the template — the AWS resources the stack creates. | **Learn first** |
| [`Parameters`](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/parameters-section-structure.html) | No | Inputs supplied at create/update time, so one template can be reused. | **Learn first** |
| [`Outputs`](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/outputs-section-structure.html) | No | Values returned when you view the stack's properties; can be exported to other stacks. | **Learn first** |
| [`Mappings`](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/mappings-section-structure.html) | No | Lookup tables for conditional values, read with `Fn::FindInMap`. | Learn next |
| [`Conditions`](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/conditions-section-structure.html) | No | Control whether resources are created or properties are assigned a value. | Learn next |
| [`Metadata`](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/metadata-section-structure.html) | No | Additional information about the template (e.g. console parameter grouping). See [Metadata notes](10-metadata.md). | Later |
| [`Rules`](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/rules-section-structure.html) | No | Validate a parameter or a combination of parameters during stack create/update. | Later |
| [`Transform`](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/transform-section-structure.html) | No | Apply macros while the template is processed — e.g. the AWS SAM version for serverless apps, or `AWS::Include` to pull in snippets stored separately. | Later |
| [`AWSTemplateFormatVersion`](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/format-version-structure.html) | No | Template format version. Only accepted value is `'2010-09-09'`. | Always include |
| [`Description`](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/template-description-structure.html) | No | Free-text description of the template. | Always include |
| `Hooks` | No | Used for ECS blue/green deployments via CodeDeploy. | Later |

Source: [AWS CloudFormation template sections](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/template-anatomy.html)

> Sections can appear in any order, but the order above is the convention and the easiest to read.

---

## Minimal valid template

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: Creates a single S3 bucket

Resources:
  MyBucket:
    Type: AWS::S3::Bucket
```

That's a complete template. Each later file adds one section to this skeleton.

---

## Template and stack

### Template

- A **template** is a text file in **YAML or JSON** that declares the AWS resources you want and how they're configured.
- It's the **blueprint**. On its own it creates nothing.
- The same template can be deployed many times: in different accounts or regions, or with different parameters.

### Stack

- A **stack** is what you get when you deploy a template. It's the collection of AWS resources that CloudFormation created from that template.
- All resources in a stack are managed as **a single unit**: you create, update, and delete them together.
- Every stack has a **name**, which must be unique in the region for your account. It also has a **status** (e.g. `CREATE_COMPLETE`) and a record of **events**, **resources**, **parameters**, and **outputs**.

```
template.yaml  ──deploy──►  Stack "my-bucket-stack"
 (blueprint)                 ├─ Resources: MyBucket → amzn-s3-demo-bucket-abc123
                             ├─ Status:    CREATE_COMPLETE
                             ├─ Events:    step-by-step creation log
                             └─ Outputs:   values the template returns
```

### Template vs stack

| | Template | Stack |
|---|---|---|
| What it is | A file (YAML/JSON) | Live, deployed resources in your account |
| Where it lives | Your laptop / Git / S3 | AWS, in one account + region |
| How many | One file | Can deploy it as many stacks as you like (`app-dev`, `app-prod`) |
| Changing it | Edit the file | **Update** the stack with the edited template |
| Removing it | Delete the file — nothing in AWS changes | **Delete** the stack — its resources are deleted too |

### Stack operations

| Operation | What happens |
|---|---|
| **Create** | CloudFormation reads the template and creates each resource. If any resource fails, the whole stack rolls back. |
| **Update** | You submit an edited template or new parameter values. CloudFormation changes only what's different. Preview the changes first with a **change set**. |
| **Delete** | CloudFormation deletes every resource in the stack, except those marked `DeletionPolicy: Retain`. |

### Creating a stack in the Console

1. Open **CloudFormation** in the AWS Console and choose **Create stack → With new resources (standard)**.
2. Under **Prepare template**, choose **Choose an existing template**. Under **Template source**, choose **Upload a template file** and select your `.yaml` file.
3. Enter a **Stack name** (e.g. `cfn-workshop-template-and-stack`) and fill in any parameters.
4. Leave the stack options at their defaults, then **Submit**.
5. Watch the **Events** tab until the status is `CREATE_COMPLETE`. The **Resources** tab shows the physical ID of each resource that was created.

To **update** it, choose **Update** and replace the template with the edited file. To **delete** it, choose **Delete**.

### Same thing from the CLI

Run these from the folder that contains `template-and-stack.yaml`.

```bash
# Create
aws cloudformation create-stack --stack-name cfn-workshop-template-and-stack --template-body file://template-and-stack.yaml

# Wait, then check the status
aws cloudformation wait stack-create-complete --stack-name cfn-workshop-template-and-stack
aws cloudformation describe-stacks --stack-name cfn-workshop-template-and-stack \
  --query "Stacks[0].StackStatus"

# Update after editing the template
aws cloudformation update-stack --stack-name cfn-workshop-template-and-stack --template-body file://template-and-stack.yaml

# Delete
aws cloudformation delete-stack --stack-name cfn-workshop-template-and-stack
```

More on change sets, rollback and drift: [Stack Lifecycle & CLI](08-stack-lifecycle-cli.md).
