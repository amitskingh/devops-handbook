# 6. Outputs

[← Intrinsic Functions](05-intrinsic-functions.md) · [Index](README.md) · [Next: Mappings & Conditions →](07-mappings-and-conditions.md)

---

My notes on the `Outputs` section of a CloudFormation template: what it is, how to write it, where to see it, and where it's used.

> **One line:** Outputs are the values a stack hands back after it's deployed (names, IDs, IPs, URLs) so you, your scripts, or other stacks can use them.

---

## 1. The idea: a function's `return`

| Template section | Python equivalent |
|---|---|
| `Parameters` | Function arguments (inputs) |
| `Resources` | The function body (the work) |
| `Outputs` | The `return` value |

```python
def deploy_stack(env_name="dev"):          # Parameters
    bucket = create_bucket(...)            # Resources
    return {"BucketName": bucket.name}     # Outputs
```

Outputs are most useful for values **AWS generates** and you can't know in advance: an auto-generated bucket name, a new server's public IP, an ARN.

---

## 2. Syntax

```yaml
Outputs:
  BucketName:                              # output name (you choose it)
    Description: Name of the app bucket    # optional help text
    Value: !Ref AppBucket                  # required: the value

  ServerUrl:
    Description: API URL
    Value: !Sub "http://${AppServer.PublicIp}:8000"
```

| Part | Meaning |
|---|---|
| `Outputs:` | Top-level section, same level as `Parameters` and `Resources` |
| `BucketName:` | The output's name (its **Key**) |
| `Description:` | Optional, shown in the console |
| `Value:` | **Required**. Usually built with `!Ref`, `!GetAtt`, `!Sub` |
| `Export:` | Optional. Makes the value importable by other stacks ([section 4](#3-other-stacks-cross-stack-references)) |
| `Condition:` | Optional. Only return the output if a [condition](07-mappings-and-conditions.md) is true |

Common values:

| Write | Returns (example) |
|---|---|
| `!Ref AppBucket` | Bucket name: `ai-sre-dev-appbucket-1x2y3z` |
| `!GetAtt AppBucket.Arn` | `arn:aws:s3:::ai-sre-dev-appbucket-1x2y3z` |
| `!Ref AppServer` | Instance ID: `i-0abc123...` |
| `!GetAtt AppServer.PublicIp` | `13.233.45.67` |
| `!Ref AppElasticIP` | The Elastic IP address itself |
| `!GetAtt DemoRole.Arn` | Role ARN |
| `!Ref AWS::Region` | `us-east-1` |

---

## 3. Where to see outputs

### AWS Console

1. **CloudFormation** (check the region, top right: N. Virginia = `us-east-1`)
2. **Stacks** → click the stack name
3. **Outputs** tab → table of **Key / Value / Description / Export name**

Empty? The template has no `Outputs:` section, or the stack hasn't finished creating.

### CLI

```bash
# all outputs as a table
aws cloudformation describe-stacks \
  --stack-name <stack-name> \
  --query "Stacks[0].Outputs" \
  --output table \
  --profile cfn-workshop
```

```
-------------------------------------------------------------
|  OutputKey   |  OutputValue                               |
|--------------|--------------------------------------------|
|  BucketName  |  ai-sre-dev-appbucket-1x2y3z               |
|  ServerUrl   |  http://13.233.45.67:8000                  |
-------------------------------------------------------------
```

```bash
# just one value (handy in scripts)
aws cloudformation describe-stacks \
  --stack-name <stack-name> \
  --query "Stacks[0].Outputs[?OutputKey=='BucketName'].OutputValue" \
  --output text \
  --profile cfn-workshop
```

### Exported outputs

- Console: **CloudFormation → Exports** (left menu): every export in the region and which stack made it
- CLI: `aws cloudformation list-exports --profile cfn-workshop`

---

## 4. Where outputs are used

### 1. You, reading values

Instead of hunting through the S3/EC2/IAM consoles for a generated name or IP, open the stack's **Outputs** tab.

### 2. Scripts and CI pipelines

Read an output, then use it in the next step:

```bash
BUCKET=$(aws cloudformation describe-stacks --stack-name ai-sre-dev \
  --query "Stacks[0].Outputs[?OutputKey=='BucketName'].OutputValue" \
  --output text --profile cfn-workshop)

aws s3 cp app.zip "s3://$BUCKET/" --profile cfn-workshop
```

Typical pipeline: deploy stack → read output → upload code / run tests against the URL.

### 3. Other stacks (cross-stack references)

The exporting stack adds `Export`:

```yaml
# network stack
Outputs:
  VpcId:
    Value: !Ref MyVpc
    Export:
      Name: !Sub "${AWS::StackName}-VpcId"   # unique within account + region
```

The importing stack uses `!ImportValue`:

```yaml
# app stack
Resources:
  AppSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: App SG
      VpcId: !ImportValue ai-network-VpcId   # <exporting stack name>-VpcId
```

This is how bigger setups are split: one **network** stack, several **app** stacks on top. Both stacks must be in the **same account and region**.

> ⚠️ While any stack imports an export, you **can't delete** the exporting stack or **change** that output's value. CloudFormation refuses, to protect the dependent stacks. Remove the imports first.

---

## 5. Gotchas

1. **Never output secrets.** Anyone who can view the stack can read its Outputs. For a secret, output its **ARN** (`!Ref DbSecret`), never the password.
2. **Outputs don't create anything.** They only report values.
3. **Export names must be unique** per account + region. Use `!Sub "${AWS::StackName}-Name"` so deploying the template twice doesn't clash.
4. **Outputs appear only after the stack finishes** creating or updating.
5. **Learning trick:** add outputs just to see what `!Ref` / `!GetAtt` / pseudo parameters return, then check the Outputs tab.

---

## 6. Try it: add outputs to the pseudo-parameters lab

Append to `code/workspace/pseudo-parameters/pseudo-parameters.yaml` in the [cfn101-workshop repo](https://github.com/aws-samples/cfn101-workshop):

```yaml
Outputs:
  ParameterName:
    Description: SSM parameter created by this stack
    Value: !Ref BasicParameter
  RoleArn:
    Description: IAM role used by the Lambda function
    Value: !GetAtt DemoRole.Arn
  FunctionName:
    Description: AWS-generated Lambda function name
    Value: !Ref DemoLambdaFunction
  ParameterArn:
    Description: ARN built with pseudo parameters
    Value: !Sub "arn:${AWS::Partition}:ssm:${AWS::Region}:${AWS::AccountId}:parameter/${BasicParameter}"
```

Update the stack, then check the **Outputs** tab or run the `describe-stacks` command above.

---

## Key takeaways

1. `Outputs` = what the stack **returns**: Parameters in, Resources built, Outputs out.
2. Each output needs a name and a `Value` (usually `!Ref`, `!GetAtt` or `!Sub`).
3. See them in **Console → Stack → Outputs tab** or with `aws cloudformation describe-stacks`.
4. Used by **you**, by **scripts/CI**, and by **other stacks** (`Export` + `!ImportValue`).
5. Never put secrets in outputs.
