# AWS CLI: profiles, `aws login`, and giving an AI agent its own identity

My notes from connecting AI agents (Claude Code, Cursor, Gemini CLI) to AWS without giving them my admin keys.

> **Main idea:** AI agents are just another identity. Give each one its own IAM user, its own CLI profile and only the permissions it needs. Prefer short-lived credentials (`aws login`) over access keys.

**My final setup**

| Profile | Signs in as | How | Used by |
|---|---|---|---|
| `cfn-workshop` | My admin IAM user | Access keys (`aws configure`) | Me (CloudFormation workshop) |
| `claude-ai-login` | IAM user `claude-ai-agent` (EC2 only) | `aws login` (short-lived) | AI agents via the AWS MCP Server |
| *(no `default`)* | – | – | Nothing can fall back to admin |

---

## 1. What a profile is

A **profile** is one saved AWS login inside the AWS CLI: its own credentials, region and output format. One CLI install can hold many profiles.

| File | Holds |
|---|---|
| `~/.aws/credentials` | Access keys, for `aws configure` profiles only |
| `~/.aws/config` | Region, output, and `login_session` for `aws login` profiles |

```ini
# ~/.aws/credentials
[cfn-workshop]
aws_access_key_id = AKIA...
aws_secret_access_key = ...

# ~/.aws/config
[profile cfn-workshop]
region = us-east-1
output = json

[profile claude-ai-login]
login_session = arn:aws:iam::<account-id>:user/claude-ai-agent
region = us-east-1
```

> Quirk: in `config`, named profiles are `[profile name]`; in `credentials`, just `[name]`.

---

## 2. Two ways to sign in to the CLI

| | `aws configure` (access keys) | `aws login` (console sign-in) |
|---|---|---|
| How | Paste an access key + secret once | Sign in through the browser |
| Stored on disk | Permanent secret in `~/.aws/credentials` | No secret; temporary credentials cached separately |
| Lifetime | Until the key is deleted | Refresh every **15 min**, session up to **12 h** |
| If leaked | Works until someone deletes the key | Stops working within hours |
| Best for | Scripts/servers without a browser | **Me, on my own laptop** (AWS's recommended option) |
| Needs | IAM access key | AWS CLI **2.32.0+**, console password, `SignInLocalDevelopmentAccess` policy (non-admin users) |

---

## 3. Create a limited IAM user for the agent (AWS Console)

1. **IAM → Users → Create user** → name `claude-ai-agent`.
2. **Attach policies directly:**
   - `AmazonEC2FullAccess`: what the agent may do (safer first test: `AmazonEC2ReadOnlyAccess`)
   - `SignInLocalDevelopmentAccess`: lets this user use `aws login`
3. **Security credentials → Console sign-in → Enable console access** with a custom password (needed for `aws login`).
4. Note the **account sign-in URL** (contains the account ID).

> Why `SignInLocalDevelopmentAccess`? `aws login` is itself an IAM-checked action (`signin:AuthorizeOAuth2Access` and `signin:CreateOAuth2Token`). With only EC2 access, the login failed with **400 Bad Request** / **Authentication failed: Invalid request**. Admin users never notice because `AdministratorAccess` allows everything.

---

## 4. Sign in with `aws login`

```bash
aws --version                                   # needs 2.32.0 or later
aws login --profile claude-ai-login --remote
```

1. If asked, region: `us-east-1`.
2. Copy the printed link into a **private/incognito window** (avoids an existing admin console session and stale cookies).
3. Sign in at the account sign-in URL as **`claude-ai-agent`** (not root, not admin).
4. Paste the code back into the terminal.

> ⚠️ **Mistake I made:** the browser offered my existing admin session and I signed the new profile in as admin. Always check the identity right after logging in.

Check:

```bash
aws sts get-caller-identity --profile claude-ai-login
# → arn:aws:iam::<account-id>:user/claude-ai-agent

grep "claude-ai-login" ~/.aws/credentials
# → nothing: no keys stored for this profile ✅
```

Sign out (cached credentials removed; already-loaded tokens expire within 15 min):

```bash
aws logout --profile claude-ai-login
```

Daily: when credentials expire (after up to 12 h), run `aws login --profile claude-ai-login --remote` again.

---

## 5. Remove the default profile (safety net)

Tools that use "default credentials" would otherwise pick up admin keys. With no default, they fail instead.

```bash
cp ~/.aws/credentials ~/.aws/credentials.bak
cp ~/.aws/config ~/.aws/config.bak
code ~/.aws/credentials ~/.aws/config
```

- `credentials`: `[default]` → `[cfn-workshop]`
- `config`: `[default]` → `[profile cfn-workshop]`

```bash
aws sts get-caller-identity
# → NoCredentials: Unable to locate credentials   ✅

aws sts get-caller-identity --profile cfn-workshop   # my own admin user
```

### Choosing a profile for a command

| How | Example | Lasts for |
|---|---|---|
| `--profile` flag | `aws s3 ls --profile cfn-workshop` | That one command |
| `AWS_PROFILE=` in front | `AWS_PROFILE=cfn-workshop aws s3 ls` | That command and programs it starts |
| `export AWS_PROFILE=` | `export AWS_PROFILE=cfn-workshop` | The whole terminal (`unset AWS_PROFILE` to undo) |

> Never start an AI agent from a terminal where an admin profile is exported; it inherits it.

---

## 6. Test the limits before involving any AI

```bash
aws sts get-caller-identity --profile claude-ai-login   # → user/claude-ai-agent
aws ec2 describe-instances  --profile claude-ai-login   # → works (EC2 allowed)
aws s3 ls                   --profile claude-ai-login   # → AccessDenied ✅
```

If you see `NoRegion: You must specify a region`:

```bash
aws configure set region us-east-1 --profile claude-ai-login
```

---

## 7. AWS Agent Toolkit: connect AI agents to AWS

```bash
aws --version                                        # needs 2.35.0 or later
AWS_PROFILE=claude-ai-login aws configure agent-toolkit
```

The wizard:

1. **Detects agents** by their config folders (`~/.claude`, `~/.cursor`, `~/.gemini`, ...). An agent must be installed and opened once.
2. **Installs skills**: Markdown notes from AWS that teach the agent about AWS services (harmless on their own).
3. **Configures the AWS MCP Server** in each agent's config.

> ⚠️ The MCP proxy signs requests with **default credentials**. `AWS_PROFILE=...` in front of the wizard only applies to that run; it is **not saved**. Pin the profile (next section).

What it writes for each agent:

```json
"aws-mcp": {
  "command": "uvx",
  "args": ["mcp-proxy-for-aws@latest", "https://aws-mcp.us-east-1.api.aws/mcp",
           "--metadata", "INSTALL_SOURCE=aws-cli"]
}
```

- The **AWS MCP Server is hosted by AWS**; locally, `uvx` runs a small **proxy** that signs requests with AWS credentials.
- Needs `uvx` (`uvx --version`; install with `pipx install uv`).

| Agent | Config file |
|---|---|
| Claude Code | `~/.claude.json` (or `claude mcp get aws-mcp`) |
| Cursor | `~/.cursor/mcp.json` |
| Gemini CLI | `~/.gemini/settings.json` |

---

## 8. Pin the profile into each agent's MCP entry

Needs `jq` (`sudo apt install -y jq`).

```bash
for f in ~/.claude.json ~/.cursor/mcp.json ~/.gemini/settings.json; do
  cp "$f" "$f.bak"
  jq '.mcpServers["aws-mcp"].env += {"AWS_PROFILE": "claude-ai-login", "AWS_REGION": "us-east-1"}' \
    "$f" > /tmp/mcp.json && mv /tmp/mcp.json "$f"
done
```

- `for f in ...; do ... done`: repeat for each file.
- `.env += {...}`: add/merge settings (like Python `dict.update()`); `.env.AWS_PROFILE = "x"` replaces just the profile.
- `> /tmp/mcp.json && mv ...`: write to a temp file, replace the original **only if jq succeeded** (never `jq ... file > file`; it empties the file first).

Check:

```bash
claude mcp get aws-mcp          # Environment: AWS_PROFILE=claude-ai-login, AWS_REGION=us-east-1
```

---

## 9. Verify inside the agent

1. Restart the agent. In Claude Code, `/mcp` → `aws-mcp` ✔ Connected.
2. Ask: "Using the aws-mcp tool, which IAM user and region are you using?" → `claude-ai-agent`, `us-east-1`.
3. "List my EC2 instances." → works. "List my S3 buckets." → AccessDenied.

> The agent reports the **IAM user**, not the profile name. Two profiles for the same user look identical.
> **Decisive test:** deactivate the old access key (IAM → user → Security credentials). If the agent still works, it must be using `aws login`. ✅ Then delete the key and remove its profile blocks.

Notes:

- `AmazonEC2FullAccess` doesn't include SSM Parameter Store, so AMI lookups via `/aws/service/...` are denied; the agent can use `ec2 describe-images` instead.
- EC2 full access can **create** (costs money) and **delete**. Review each action before approving; terminate test instances.

---

## 10. Cleanup and undo

```bash
# Remove all installed AWS skills
aws agent-toolkit list-installed-skills --query "skills[].name" --output text \
  | tr '\t' '\n' | sort -u \
  | while read s; do aws agent-toolkit remove-skill --skill-name "$s"; done

# Remove the AWS MCP entry from an agent
jq 'del(.mcpServers["aws-mcp"])' ~/.cursor/mcp.json > /tmp/c.json && mv /tmp/c.json ~/.cursor/mcp.json
claude mcp remove aws-mcp -s user          # Claude Code

# End the agent's AWS session now
aws logout --profile claude-ai-login
```

---

## Key takeaways

1. One AWS CLI, many profiles. Two ways to sign in: `aws configure` (keys) and `aws login` (short-lived, recommended).
2. Give AI agents **their own IAM user and profile**, least privilege.
3. With a limited user, even `aws login` needs a permission: `SignInLocalDevelopmentAccess`.
4. **Remove the default profile** so nothing silently falls back to admin.
5. `aws configure agent-toolkit` uses default credentials, so **pin `AWS_PROFILE`** into each agent's MCP config.
6. **Always verify:** check the identity after every login, and prove it by switching off the old key.