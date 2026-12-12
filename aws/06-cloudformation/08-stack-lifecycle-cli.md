# 8. Stack Lifecycle & CLI

[← Mappings & Conditions](07-mappings-and-conditions.md) · [Index](README.md) · [Next: Metadata →](09-metadata.md)

---

## Lifecycle at a glance

```
validate ─► create ─► update (via change set) ─► delete
               │            │
               └─ failure ──┴─► automatic rollback
```

---

## 1. Validate

Catches syntax errors before you deploy.

```bash
aws cloudformation validate-template --template-body file://template.yaml
```

For deeper checks (wrong property names, bad values), install **cfn-lint**:

```bash
pip install cfn-lint
cfn-lint template.yaml
```

---

## 2. Create / update — `deploy`

`deploy` creates the stack if it doesn't exist, or updates it if it does. It uses a change set under the hood.

```bash
aws cloudformation deploy \
  --stack-name my-app-dev \
  --template-file template.yaml \
  --parameter-overrides EnvName=dev \
  --capabilities CAPABILITY_NAMED_IAM \
  --tags Project=my-app Env=dev
```

| Flag | Why |
|---|---|
| `--parameter-overrides` | Pass parameter values. |
| `--capabilities CAPABILITY_IAM` / `CAPABILITY_NAMED_IAM` | Required if the template creates IAM resources (an explicit acknowledgement). |
| `--no-execute-changeset` | Create the change set but don't apply it — review first. |
| `--tags` | Tag the stack and propagate tags to supported resources. |

Watch progress:

```bash
aws cloudformation describe-stack-events --stack-name my-app-dev \
  --query "StackEvents[].[Timestamp,LogicalResourceId,ResourceStatus,ResourceStatusReason]" \
  --output table
```

---

## 3. Change sets — preview before you change

Updates can **modify in place**, **interrupt**, or **replace** a resource (replace = delete + recreate, e.g. changing an EC2 `ImageId`). Always preview risky updates.

```bash
aws cloudformation deploy --stack-name my-app-dev \
  --template-file template.yaml --no-execute-changeset

aws cloudformation describe-change-set \
  --stack-name my-app-dev --change-set-name <name-from-previous-output>

aws cloudformation execute-change-set \
  --stack-name my-app-dev --change-set-name <name>
```

In the output, look at `Action` (`Add`/`Modify`/`Remove`) and `Replacement` (`True` means the resource will be recreated).

---

## 4. Rollback

If any resource fails, CloudFormation **rolls back** the whole operation:

- **Create fails** → everything created is deleted; stack ends in `ROLLBACK_COMPLETE`. You must delete it before retrying with the same name.
- **Update fails** → stack returns to the previous working state (`UPDATE_ROLLBACK_COMPLETE`).

Find the cause in the stack events — the **first** `*_FAILED` event is the real error; later ones are usually side effects.

---

## 5. Delete

```bash
aws cloudformation delete-stack --stack-name my-app-dev
aws cloudformation wait stack-delete-complete --stack-name my-app-dev
```

- Removes every resource in the stack, except those with `DeletionPolicy: Retain`.
- **Non-empty S3 buckets can't be deleted** — empty them first, or delete fails.
- Enable **termination protection** on important stacks:

```bash
aws cloudformation update-termination-protection \
  --enable-termination-protection --stack-name my-app-prod
```

---

## 6. Drift detection

**Drift** = someone changed a stack resource outside CloudFormation (e.g. edited a security group in the console).

```bash
aws cloudformation detect-stack-drift --stack-name my-app-dev
aws cloudformation describe-stack-resource-drifts --stack-name my-app-dev
```

Fix drift by updating the template to match, or redeploying to overwrite the manual change.

---

## Common stack statuses

| Status | Meaning |
|---|---|
| `CREATE_IN_PROGRESS` / `UPDATE_IN_PROGRESS` | Working on it |
| `CREATE_COMPLETE` / `UPDATE_COMPLETE` | Success |
| `ROLLBACK_COMPLETE` | Create failed and was rolled back — delete and retry |
| `UPDATE_ROLLBACK_COMPLETE` | Update failed, back to previous state — stack is usable |
| `UPDATE_ROLLBACK_FAILED` | Rollback itself failed — needs `continue-update-rollback` |
| `DELETE_FAILED` | Usually a non-empty bucket or a resource still in use |

---

## Command cheat sheet

| Task | Command |
|---|---|
| Validate | `aws cloudformation validate-template --template-body file://t.yaml` |
| Create/update | `aws cloudformation deploy --stack-name S --template-file t.yaml` |
| List stacks | `aws cloudformation list-stacks --stack-status-filter CREATE_COMPLETE UPDATE_COMPLETE` |
| Stack details/outputs | `aws cloudformation describe-stacks --stack-name S` |
| Events | `aws cloudformation describe-stack-events --stack-name S` |
| Resources in stack | `aws cloudformation list-stack-resources --stack-name S` |
| Delete | `aws cloudformation delete-stack --stack-name S` |
