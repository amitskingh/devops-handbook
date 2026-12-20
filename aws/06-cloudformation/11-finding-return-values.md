# 11. Finding Return Values

[← Elastic IP](10-elastic-ip.md) · [Index](README.md) · [Next: Linting and Testing →](12-linting-and-testing.md) · Related: [Intrinsic Functions](05-intrinsic-functions.md)

---

Before using `!Ref` or `!GetAtt` on a resource, look up **what its type gives back**. There are three ways.

## Way 1: the AWS docs

1. **Open the type's page.** Search for `AWS::S3::Bucket CloudFormation`, or browse the [resource and property types reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-template-resource-type-ref.html).
2. **If browsing, pick the service, then the type:** Amazon Simple Storage Service → `AWS::S3::Bucket`.
3. **Jump to "Return values"** using the page's table of contents. It has two parts:

   ```text
   Ref
     Returns the bucket name.

   Fn::GetAtt
     Arn          The bucket's ARN
     DomainName   The bucket's IPv4 DNS name
     WebsiteURL   The S3 website endpoint
     ...
   ```

4. **Turn it into template code.** The pattern is always `!GetAtt <logical ID>.<attribute>`:

   | Docs say | You write |
   |---|---|
   | `Ref` returns the bucket name | `!Ref S3Bucket` |
   | `Fn::GetAtt` → `Arn` | `!GetAtt S3Bucket.Arn` |
   | `Fn::GetAtt` → `DomainName` | `!GetAtt S3Bucket.DomainName` |

5. **Not listed?** Then you can't `!GetAtt` it. Build it with `!Sub` and [pseudo parameters](04-parameters.md#pseudo-parameters), like the SSM parameter ARN in the [Outputs exercise](06-outputs.md#6-try-it-add-outputs-to-the-pseudo-parameters-lab).

## Way 2: VS Code

With the **CloudFormation Linter** extension, an attribute that doesn't exist, like `!GetAtt S3Bucket.Size`, gets a red squiggle. That's `cfn-lint` checking it against the resource type's schema. Depending on your extensions, typing `!GetAtt S3Bucket.` may also suggest attributes.

> **Shortcut:** the error lists every valid attribute, so a deliberate typo is a quick lookup. It also works in the terminal with `cfn-lint template.yaml`:
>
> ```text
> E6101 'Size' is not one of ['Arn', 'DomainName', 'DualStackDomainName', 'RegionalDomainName', ..., 'WebsiteURL']
> ```

## Way 3: the CLI (a bit advanced)

CloudFormation can describe any resource type's **schema**:

```bash
aws cloudformation describe-type \
  --type RESOURCE --type-name AWS::S3::Bucket \
  --query Schema --output text --profile cfn-workshop \
  | jq '.readOnlyProperties'
```

`readOnlyProperties` are values AWS sets, not you. They mostly match what `!GetAtt` offers:

```text
["/properties/Arn", "/properties/DomainName", "/properties/WebsiteURL", ...]
```

---

## Lab: finding return values

From the AWS CloudFormation workshop, **Basics → Resource return values**. File: `code/workspace/resource-return-values/resource-return-values.yaml` in the [cfn101-workshop repo](https://github.com/aws-samples/cfn101-workshop).

The template creates a bucket and a policy that denies any request not using HTTPS. One bucket is referenced in four ways:

```yaml
Resources:
  S3Bucket:
    Type: AWS::S3::Bucket

  S3BucketPolicy:
    Type: AWS::S3::BucketPolicy
    Properties:
      Bucket: !Ref S3Bucket                  # the policy needs the bucket name
      PolicyDocument:
        Version: "2012-10-17"
        Statement:
          - Effect: Deny
            Principal: "*"
            Action: "s3:*"
            Resource:
              - !GetAtt S3Bucket.Arn         # the bucket itself
              - !Sub "${S3Bucket.Arn}/*"     # every object in it
            Condition:
              Bool:
                aws:SecureTransport: false

Outputs:
  S3BucketDomainName:
    Value: !GetAtt S3Bucket.DomainName       # see the generated value
```

## Practise it for the challenge

Look up these two types (Way 1, steps 1–4) and write down what you find. The answers solve `resource-return-values-challenge.yaml`, in the same folder.

- **`AWS::EC2::Instance`**: what does `Ref` return? Is there a public IP attribute?
- **`AWS::EC2::SecurityGroup`**: what does `Ref` return, and which `GetAtt` attribute gives its ID?

---

## What to take away

| Skill | Why it matters |
|---|---|
| **Find return values in the docs** | Every resource type returns different things, so you look them up instead of guessing |
| **Use them to connect resources** | Almost every real template links things: server to security group, Lambda to role, policy to bucket |
| **Choose `!Ref`, `!GetAtt` or `!Sub`** | `!Ref` for the main value, `!GetAtt` for other details, `!Sub` to add text to them |
| **Output them** | See generated values, or pass them to scripts or other stacks (see [Outputs](06-outputs.md)) |
