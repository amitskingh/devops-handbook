# AWS CLI: profiles, and giving an AI agent its own profile

My notes from setting up a separate, limited AWS profile for AI agents (Claude Code, Cursor, Gemini CLI) using the AWS CLI's Agent Toolkit.

> **Main idea:** never give an AI agent your own admin keys. Give it its own IAM user and its own CLI profile, with only the permissions it needs.

---

## 1. What a profile is

A **profile** is one saved AWS login inside the AWS CLI: its own keys, region and output format. One CLI install can hold many profiles.

They live in two files in your home folder:

**`~/.aws/credentials`** holds the keys:

```ini
[cfn-workshop]
aws_access_key_id = AKIA...
aws_secret_access_key = ...

[claude-ai-agent]
aws_access_key_id = AKIA...
aws_secret_access_key = ...
```

**`~/.aws/config`** holds the settings:

```ini
[profile cfn-workshop]
region = us-east-1
output = json

[profile claude-ai-agent]
region = us-east-1
output = json
```

> Quirk: in `config`, named profiles are written `[profile name]`; in `credentials`, just `[name]`. A profile named `default` is written `[default]` in both.

---

## 2. Create a limited IAM user for the agent (AWS Console)

1. **IAM → Users → Create user**
2. Name: `claude-ai`. **Don't** tick "Provide user access to the AWS Management Console" (CLI only).
3. **Attach policies directly** → pick only what's needed, e.g. `AmazonEC2FullAccess`
   (safer first test: `AmazonEC2ReadOnlyAccess`).
4. **Create user**.
5. Open the user → **Security credentials → Create access key → Command Line Interface (CLI)**.
6. **Download the .csv.** The secret is shown only once. Never paste it into chat, Git or screenshots.

---

## 3. Create the profile

```bash
aws configure --profile claude-ai-agent
```

It asks four questions:

```
AWS Access Key ID:      ← from the .csv
AWS Secret Access Key:  ← from the .csv
Default region name:    us-east-1        ← N. Virginia
Default output format:  json
```

If the region was skipped (error `NoRegion: You must specify a region`):

```bash
aws configure set region us-east-1 --profile claude-ai-agent
aws configure set output json --profile claude-ai-agent
```

---

## 4. Useful profile commands

```bash
aws configure list-profiles                    # list all profile names
aws configure list --profile claude-ai-agent   # keys (masked) and region for one profile
aws sts get-caller-identity --profile claude-ai-agent   # "who am I?" with this profile
```

### Choosing a profile for a command

| How | Example | Lasts for |
|---|---|---|
| Nothing | `aws s3 ls` | Uses `default` (if one exists) |
| `--profile` flag | `aws s3 ls --profile cfn-workshop` | That one command |
| `AWS_PROFILE=` in front | `AWS_PROFILE=cfn-workshop aws s3 ls` | That one command, and programs it starts |
| `export AWS_PROFILE=` | `export AWS_PROFILE=cfn-workshop` | Every command in that terminal |

Undo an export: `unset AWS_PROFILE`

---

## 5. Test the limits before involving any AI

```bash
aws sts get-caller-identity --profile claude-ai-agent
# → arn:aws:iam::<account>:user/claude-ai

aws ec2 describe-instances --profile claude-ai-agent
# → works (EC2 allowed)   e.g. { "Reservations": [] }

aws s3 ls --profile claude-ai-agent
# → AccessDenied  ✅ proof the limit works
```

---

## 6. Remove the default profile (safety net)

Tools that use "default credentials" (like the Agent Toolkit's MCP proxy) would otherwise pick up your admin keys. With no default, they fail instead.

```bash
cp ~/.aws/credentials ~/.aws/credentials.bak
cp ~/.aws/config ~/.aws/config.bak
code ~/.aws/credentials ~/.aws/config
```

- `credentials`: `[default]` → `[cfn-workshop]`
- `config`: `[default]` → `[profile cfn-workshop]`

Check:

```bash
aws sts get-caller-identity
# → NoCredentials: Unable to locate credentials   ✅ no default anymore

aws sts get-caller-identity --profile cfn-workshop   # my own (admin) user
```

From now on, my own commands use `--profile cfn-workshop` (or `export AWS_PROFILE=cfn-workshop` in a lab terminal; never start an agent from that terminal).

---

## 7. AWS Agent Toolkit: connect AI agents to AWS

Newer AWS CLI versions (2.35.0+) can set up AI coding agents:

```bash
aws --version                      # needs 2.35.0 or later
aws configure agent-toolkit        # interactive wizard
```

The wizard:

1. **Detects agents** by their config folders (`~/.claude`, `~/.cursor`, `~/.gemini`, ...). An agent must be installed (and opened once) to be detected.
2. **Installs skills**: Markdown notes from AWS that teach the agent about AWS services. Harmless on their own.
3. **Configures the AWS MCP Server**: lets the agent list resources, search AWS docs and call AWS APIs, using your AWS credentials.

> ⚠️ The MCP proxy signs requests with your **default** credentials. Running `AWS_PROFILE=x aws configure agent-toolkit` only affects the wizard's own run; it is **not saved**. So pin the profile into each agent's MCP entry (next section).

Run it as the agent profile and select only the agents you'll use:

```bash
AWS_PROFILE=claude-ai-agent aws configure agent-toolkit
```

### What the wizard writes into each agent's config

```json
"aws-mcp": {
  "command": "uvx",
  "args": [
    "mcp-proxy-for-aws@latest",
    "https://aws-mcp.us-east-1.api.aws/mcp",
    "--metadata", "INSTALL_SOURCE=aws-cli"
  ]
}
```

- The **AWS MCP Server is hosted by AWS** (`https://aws-mcp.us-east-1.api.aws/mcp`).
- Locally, `uvx` runs a small **proxy** (`mcp-proxy-for-aws`) that forwards the agent's requests and **signs them with AWS credentials**.
- Needs `uvx`: check with `uvx --version`, install with `pipx install uv`.

| Agent | Config file |
|---|---|
| Claude Code | `~/.claude.json` |
| Cursor | `~/.cursor/mcp.json` |
| Gemini CLI | `~/.gemini/settings.json` |

---

## 8. Pin the profile into each agent's MCP entry

### What `.mcpServers["aws-mcp"].env` means

Each agent's config file is JSON. The `jq` path is directions for reaching one spot inside it, read left to right:

| Part | Meaning |
|---|---|
| `.` | the whole JSON file |
| `.mcpServers` | the `mcpServers` key: every MCP server the agent knows |
| `["aws-mcp"]` | the entry named `aws-mcp`. Brackets are needed because the name has a `-` (`.aws-mcp` would be read as a subtraction) |
| `.env` | that entry's **environment variables**: extra settings handed to the proxy process when the agent starts it |

So `env` works like typing `AWS_PROFILE=claude-ai-agent uvx mcp-proxy-for-aws ...` yourself: the proxy starts with `AWS_PROFILE` set, signs requests as `claude-ai-agent` instead of the default profile, and uses the region in `AWS_REGION`.

The same path in Python: `data["mcpServers"]["aws-mcp"]["env"]`

Before:

```json
{
  "mcpServers": {
    "aws-mcp": {
      "command": "uvx",
      "args": ["mcp-proxy-for-aws@latest", "https://aws-mcp.us-east-1.api.aws/mcp", "--metadata", "INSTALL_SOURCE=aws-cli"]
    }
  }
}
```

After (only `env` is new):

```json
{
  "mcpServers": {
    "aws-mcp": {
      "command": "uvx",
      "args": ["mcp-proxy-for-aws@latest", "https://aws-mcp.us-east-1.api.aws/mcp", "--metadata", "INSTALL_SOURCE=aws-cli"],
      "env": {
        "AWS_PROFILE": "claude-ai-agent",
        "AWS_REGION": "us-east-1"
      }
    }
  }
}
```

> In Claude Code's `~/.claude.json`, the user-level `mcpServers` sits at the top of the file, which is where the wizard writes it. If the file has no `mcpServers.aws-mcp`, the command below creates a half-empty entry, so check the file first with `jq '.mcpServers | keys' ~/.claude.json`.

### Add it (Bash + jq)

Needs `jq` (`sudo apt install -y jq`).

```bash
for f in ~/.claude.json ~/.cursor/mcp.json ~/.gemini/settings.json; do
  cp "$f" "$f.bak"
  jq '.mcpServers["aws-mcp"].env += {"AWS_PROFILE": "claude-ai-agent", "AWS_REGION": "us-east-1"}' \
    "$f" > /tmp/mcp.json && mv /tmp/mcp.json "$f"
done
```

How it works:

- `for f in A B C; do ... done`: repeat for each file (`$f` = current file).
- `cp "$f" "$f.bak"`: back up first.
- `jq '... .env += {...}'`: add the two settings to the `aws-mcp` entry's `env` (like Python `dict.update()`; creates `env` if missing).
- `> /tmp/mcp.json && mv /tmp/mcp.json "$f"`: write to a temp file, and replace the original **only if jq succeeded**. (Never `jq ... file > file`: that empties the file before reading it.)

### Same thing in Python (no jq needed)

```python
import json
import shutil
from pathlib import Path

files = ["~/.claude.json", "~/.cursor/mcp.json", "~/.gemini/settings.json"]

for name in files:                                   # for f in ...; do
    f = Path(name).expanduser()                      # turn ~ into /home/<you>
    shutil.copy(f, f.with_name(f.name + ".bak"))     # cp "$f" "$f.bak"

    data = json.loads(f.read_text())                 # read the JSON
    server = data["mcpServers"]["aws-mcp"]           # .mcpServers["aws-mcp"]
    server.setdefault("env", {})                     # create env if missing
    server["env"].update({                           # .env += {...}
        "AWS_PROFILE": "claude-ai-agent",
        "AWS_REGION": "us-east-1",
    })

    tmp = f.with_name(f.name + ".tmp")               # temp file, then replace
    tmp.write_text(json.dumps(data, indent=2))
    tmp.replace(f)                                   # mv /tmp/mcp.json "$f"
```

Save it as `pin_profile.py` and run `python3 pin_profile.py`. If a file is missing or has no `aws-mcp` entry, Python stops with an error (`FileNotFoundError` / `KeyError`) before changing that file.

### Check

```bash
for f in ~/.claude.json ~/.cursor/mcp.json ~/.gemini/settings.json; do
  echo "$f"; jq '.mcpServers["aws-mcp"].env' "$f"
done
```

```python
import json
from pathlib import Path

for name in ["~/.claude.json", "~/.cursor/mcp.json", "~/.gemini/settings.json"]:
    f = Path(name).expanduser()
    data = json.loads(f.read_text())
    print(f, data["mcpServers"]["aws-mcp"].get("env"))
```

Expected for each:

```json
{ "AWS_PROFILE": "claude-ai-agent", "AWS_REGION": "us-east-1" }
```

---

## 9. Verify inside the agent (don't skip)

Restart the agent. In Claude Code, `/mcp` should show `aws-mcp` connected. Then ask:

1. "Which AWS account, IAM user and region are you using?" → must say **claude-ai** and **us-east-1**
2. "List my EC2 instances." → works
3. "List my S3 buckets." → **AccessDenied** ✅

Notes:

- `AmazonEC2FullAccess` doesn't include SSM Parameter Store, so an AMI lookup through `/aws/service/...` is denied. The agent can use `ec2 describe-images` instead. (Least privilege in action.)
- EC2 full access can also **create** (costs money) and **delete**. Ask the agent to show each step before running it; terminate test instances (stopped instances still cost money for their disk).

---

## 10. Cleanup and undo

**Remove all installed skills:**

```bash
aws agent-toolkit list-installed-skills --query "skills[].name" --output text \
  | tr '\t' '\n' | sort -u \
  | while read s; do aws agent-toolkit remove-skill --skill-name "$s"; done

aws agent-toolkit list-installed-skills    # → "skills": []
```

How it works: list the skill names → put one name per line (`tr '\t' '\n'`) → remove duplicates (`sort -u`) → `while read s` runs `remove-skill` once per name.

Python version:

```python
import subprocess

out = subprocess.run(
    ["aws", "agent-toolkit", "list-installed-skills",
     "--query", "skills[].name", "--output", "text"],
    capture_output=True, text=True, check=True,
).stdout

for skill in sorted(set(out.split())):     # split on tabs/newlines, remove duplicates
    subprocess.run(["aws", "agent-toolkit", "remove-skill", "--skill-name", skill], check=True)
```

**Remove the AWS MCP entry from an agent:**

```bash
jq '.mcpServers | keys' ~/.cursor/mcp.json        # see server names first

jq 'del(.mcpServers["aws-mcp"])' ~/.cursor/mcp.json > /tmp/cursor.json \
  && mv /tmp/cursor.json ~/.cursor/mcp.json
```

Python version:

```python
import json
from pathlib import Path

f = Path("~/.cursor/mcp.json").expanduser()
data = json.loads(f.read_text())
print(list(data["mcpServers"]))            # see server names first

data["mcpServers"].pop("aws-mcp", None)    # del(.mcpServers["aws-mcp"]); no error if missing
f.write_text(json.dumps(data, indent=2))
```

(Claude Code alternative: `claude mcp remove aws-mcp -s user`)

**Delete the agent's IAM user when finished:**

```bash
aws iam list-access-keys --user-name claude-ai --profile cfn-workshop
aws iam delete-access-key --user-name claude-ai --access-key-id <id> --profile cfn-workshop
aws iam detach-user-policy --user-name claude-ai \
  --policy-arn arn:aws:iam::aws:policy/AmazonEC2FullAccess --profile cfn-workshop
aws iam delete-user --user-name claude-ai --profile cfn-workshop
```

---

## Key takeaways

1. One AWS CLI, many profiles: `aws configure --profile <name>`.
2. Give AI agents **their own IAM user and profile** with least privilege.
3. **Remove the default profile** so nothing silently falls back to admin keys.
4. `aws configure agent-toolkit` sets up skills + the AWS MCP Server, but uses default credentials, so **pin `AWS_PROFILE` into each agent's MCP config**.
5. **Always verify:** ask the agent who it is, and confirm something outside its permissions gets `AccessDenied`.
6. Next step to learn: short-lived credentials (`aws login` / IAM Identity Center) instead of long-lived access keys.