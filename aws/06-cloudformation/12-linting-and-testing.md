# CloudFormation: Linting and Testing (cfn-lint + taskcat)

How to check CloudFormation templates before trusting them: **lint** them with cfn-lint, then **test** them by deploying real stacks with taskcat.

> **One line:** lint first (fast, offline, catches template mistakes), then test (deploys real stacks, catches what only AWS can reveal). Do both locally, then in CI as a gate before changes are promoted.

---

## 1. Linting compared with testing

| | **Linting** (cfn-lint) | **Testing** (taskcat) |
|---|---|---|
| Checks | The template **file**: typos, invalid properties/values, wrong attributes, circular dependencies, best practices | That the template **actually deploys** in AWS |
| Needs AWS? | No, offline | Yes, creates real stacks |
| Speed | Seconds | Minutes |
| Python comparison | `flake8` / `pylint` | `pytest` integration tests |
| When | Before every deploy (and live in the editor) | Before trusting a template; in CI |

AWS's own `aws cloudformation validate-template` only checks basic structure (valid YAML/JSON, known sections). It misses most mistakes, which is why cfn-lint exists.

---

## 2. cfn-lint

Validates templates against the AWS CloudFormation resource specification, plus best-practice rules.

### Install

```bash
pipx install cfn-lint        # recommended on Ubuntu/Debian
# or: pip install cfn-lint   (inside a virtualenv)
cfn-lint --version
```

> On recent Ubuntu, system-wide `pip install` is blocked. `pipx` installs each CLI tool in its own environment and puts it on your PATH (`~/.local/bin`).

**Editor integration (VS Code):** install the **CloudFormation Linter** extension. It runs cfn-lint as you type. The extension doesn't include cfn-lint itself. If you see `spawn cfn-lint ENOENT`, install cfn-lint and point the extension at it:

```json
"cfnLint.path": "/home/<user>/.local/bin/cfn-lint"
```

(Find the path with `which cfn-lint`.)

### Run

```bash
cfn-lint template.yaml
cfn-lint templates/*.yaml        # several files
```

No output means no problems found.

### Reading results

```
E3004 Circular Dependencies for resource SecurityGroup. Circular dependency with [SecurityGroup]
template.yaml:12:7
```

| Prefix | Meaning | Action |
|---|---|---|
| **E** | Error: the template will fail | Must fix |
| **W** | Warning: may work but looks wrong (e.g. `W2001` unused parameter) | Should fix |
| **I** | Info / suggestion | Optional |

`:12:7` = line 12, column 7.

### Example mistakes cfn-lint catches

| Mistake | Example |
|---|---|
| Misspelled property | `InstanceTyp: t3.micro` |
| Attribute that doesn't exist | `!GetAtt MyBucket.Size` |
| Invalid value | Unknown instance type, wrong data type |
| Unused parameter | Declared in `Parameters`, never referenced |
| Circular dependency | A resource that references itself |

---

## 3. Example: fixing a circular dependency (E3004)

**Problem:** a security group whose own ingress rule references the security group itself:

```yaml
  SecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: Example Security Group
      SecurityGroupIngress:
        - FromPort: 443
          ToPort: 443
          IpProtocol: tcp
          SourceSecurityGroupId: !Ref SecurityGroup   # ← refers to ITSELF
```

To create `SecurityGroup`, CloudFormation needs `!Ref SecurityGroup` (its ID), which only exists **after** it's created. No valid order → `E3004`.

**Fix:** move the ingress rule into a **separate resource** (`AWS::EC2::SecurityGroupIngress`):

```yaml
  SecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: Example Security Group
      SecurityGroupEgress:
        - Description: Limit egress traffic to 127.0.0.1/32
          CidrIp: 127.0.0.1/32      # only to itself = effectively no outbound traffic
          IpProtocol: "-1"          # -1 = all protocols
      VpcId: !Ref Vpc

  SecurityGroupIngress:
    Type: AWS::EC2::SecurityGroupIngress
    Properties:
      Description: Allow tcp/443 traffic from members of SecurityGroup
      FromPort: 443
      ToPort: 443
      GroupId: !Ref SecurityGroup             # which group the rule belongs to
      IpProtocol: tcp
      SourceSecurityGroupId: !Ref SecurityGroup
```

New order: `Vpc` → `SecurityGroup` → `SecurityGroupIngress`. Nothing refers back to itself.

> **Lesson:** a resource can't `!Ref` itself. On `E3004`, look for a self-reference or two resources pointing at each other, and split the part that needs the reference into its own resource. ("Servers in this group may talk to each other" is a common real-world pattern.)

---

## 4. taskcat

A testing tool that deploys your templates as real stacks in the regions you choose.

### What `taskcat test run` does

1. Reads its config files (which templates, which regions, which parameter values)
2. **Uploads templates to an S3 bucket**
3. **Creates a real stack in each region**, in parallel
4. Waits and checks each reaches `CREATE_COMPLETE`
5. Writes an **HTML report**: `taskcat_outputs/index.html`
6. **Deletes the test stacks** (also on failure, by default)

Useful flags: `--no-delete` (keep all test stacks), `--keep-failed` (keep only failed ones).

### Which file does it run?

It doesn't run a script. It reads `.taskcat.yml` **in the current folder** (plus `~/.taskcat.yml`) and deploys each template listed under `tests:`:

```
taskcat test run
   └─ ./.taskcat.yml (+ ~/.taskcat.yml)
        └─ tests → template: vpc-and-security-group.yaml
             └─ deployed as a stack in every listed region
```

- One entry under `tests:` = one template tested (in every region).
- taskcat **uploads the whole project folder** to S3 but **deploys only** templates listed under `tests:`.
- No `.taskcat.yml` in the folder → error (it doesn't know what to test).

**Why multiple regions?** A template can work in one region and fail in another: hardcoded AMI IDs, services or instance types that aren't available everywhere. Pseudo parameters (`AWS::Region`, `AWS::AccountId`) and SSM public parameters for AMIs make templates portable; taskcat proves it.

### Why S3?

CloudFormation can receive a template two ways:

| Way | Limits |
|---|---|
| `--template-body file://...` | Small templates; sent separately for every stack |
| `--template-url https://...s3...` | Larger templates; **one upload serves many stacks/regions**; required for nested stacks and assets such as Lambda code |

taskcat uploads once and deploys everywhere from S3.

- If you **don't** set `s3_bucket`, taskcat **creates and deletes** a bucket itself.
- If you **create** the bucket yourself, taskcat leaves it alone:

  ```
  [INFO] : Will not delete bucket created outside of taskcat ...
  ```

### Install

```bash
pipx install taskcat
pipx inject taskcat "setuptools<81"     # only if you see the error below
taskcat --version
```

- `ModuleNotFoundError: No module named 'pkg_resources'`: taskcat imports the old `pkg_resources` module (part of `setuptools`), which newer Python environments don't include. `pipx inject` adds a package into **one tool's** private environment. Newer `setuptools` versions are removing `pkg_resources`, hence `<81`.
- A `UserWarning: pkg_resources is deprecated` message afterwards is harmless.
- taskcat isn't supported on native Windows (use WSL).
- Docker is only needed if taskcat builds Lambda packages (`package_lambda: true`).

---

## 5. taskcat configuration: two files

| File | Location | Holds | In Git? |
|---|---|---|---|
| **Project** `.taskcat.yml` | Project root | **What** to test: project name, templates, regions, tests | ✅ Yes |
| **Global** `~/.taskcat.yml` | Home folder | **Your** settings: bucket (often contains your account ID), parameter values, AWS profile | ❌ No |

- **One** global file per user, at a fixed location, used by **every** taskcat project. One project file per project.
- taskcat reads **both** and combines them.
- Same idea as `.env` (personal, not committed) vs `settings.py` (shared), or `~/.gitconfig` vs a repo's own config.

**Precedence:** more specific scopes win (`tests` > `project` > `general`), **except `parameters`**, where the **general (global)** value wins.

### Project file

```yaml
project:
  name: my-project                    # also the folder name inside the S3 bucket
  regions:
  - us-east-1
  - us-east-2
  package_lambda: false               # no Lambda builds → no Docker needed
tests:
  vpc-test:
    template: templates/vpc-and-security-group.yaml
```

### Global file (`~/.taskcat.yml`)

```yaml
general:
  auth:
    default: <aws-profile>            # AWS CLI profile to use for all regions
  s3_bucket: taskcat-<project>-<account-id>
  parameters:
    VpcIpv4Cidr: 172.16.0.0/16        # value for a template parameter
```

> Never put secrets in either file. For real secrets, use **SSM Parameter Store `SecureString`** or **AWS Secrets Manager**, referenced from the template with dynamic references (`{{resolve:ssm-secure:...}}`, `{{resolve:secretsmanager:...}}`).

---

## 6. Workflow

```bash
# 1. lint
cfn-lint templates/*.yaml

# 2. credentials (if there's no default AWS profile)
export AWS_PROFILE=<aws-profile>
aws sts get-caller-identity

# 3. one-time: bucket for templates (optional; taskcat can create its own)
aws sts get-caller-identity --query Account --output text      # account ID
aws s3 mb s3://taskcat-<project>-<account-id>

# 4. test
taskcat test run

# 5. report
xdg-open taskcat_outputs/index.html      # Linux; `open` on macOS
```

### Common error

`NoCredentialsError: Unable to locate credentials`: taskcat uses the standard AWS credential chain and found none. Either `export AWS_PROFILE=<profile>` **in the same terminal** (`export` only lasts in that terminal), or set `auth: default: <profile>` in `~/.taskcat.yml`.

### S3 commands

| Command | Does |
|---|---|
| `aws s3 ls` | List all buckets |
| `aws s3 ls s3://name` | List files in a bucket (creates nothing) |
| `aws s3 mb s3://name` | Make a bucket |
| `aws s3 rm s3://name --recursive` | Remove all files in it |
| `aws s3 rb s3://name` | Remove the (empty) bucket |

---

## 7. Cleanup

```bash
# confirm taskcat deleted its stacks (names start with tcat-)
aws cloudformation list-stacks --stack-status-filter CREATE_COMPLETE \
  --region us-east-1 --query "StackSummaries[].StackName"

# remove a bucket you created (empty it first)
aws s3 rm s3://taskcat-<project>-<account-id> --recursive
aws s3 rb s3://taskcat-<project>-<account-id>

rm -rf taskcat_outputs       # local report, optional
unset AWS_PROFILE
```

Add the local report folder to `.gitignore`:

```
taskcat_outputs/
```

---

## 8. In CI

A typical pipeline gate for template changes:

1. **cfn-lint**: fail the build on any `E` (optionally `W`)
2. **taskcat test run**: deploy to the target regions; fail if any stack fails
3. Only then merge or promote the change

---

## Key takeaways

1. **Lint, then test**: cfn-lint (seconds, offline) before taskcat (minutes, real stacks).
2. cfn-lint codes: **E** must fix, **W** should fix, **I** optional.
3. **E3004 circular dependency** = a resource referring to itself; split it into a separate resource.
4. taskcat deploys to **many regions**, reports, and **cleans up its stacks**.
5. Templates go through **S3** so one upload serves every region and stack.
6. **Project** `.taskcat.yml` (shared, in Git) vs **global** `~/.taskcat.yml` (personal: bucket, profile, parameters).
7. Never store secrets in config files or templates; use dynamic references.