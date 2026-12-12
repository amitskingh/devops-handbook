# AWS CLI — Notes

> Learning perspective: Cloud Engineering & DevOps
> Focus: Install and set up the AWS CLI, use it every day, and connect AI agents to AWS safely.

---

## Where to start

New to the CLI? Read **1 → 2** and stop there until you're comfortable.
Come back for **3 → 4** when you want to connect an AI agent (Claude Code, Cursor, Gemini CLI) to your AWS account.

## Learning order

| # | Topic | What you learn |
|---|---|---|
| 1 | [AWS CLI](aws-cli.md) | Install, set up with an IAM user, what the CLI is, CLI vs IaC, command structure, common issues |
| 2 | [Commands](commands.md) | Everyday commands grouped by service: EC2, S3, SSM Parameter Store |
| 3 | [Profiles & AI Agents (access keys)](profiles-and-ai-agents.md) | Multiple profiles, a limited IAM user for an agent, removing the `default` profile, Agent Toolkit + AWS MCP Server, pinning `AWS_PROFILE`. Includes Python equivalents and what `.mcpServers["aws-mcp"].env` means |
| 4 | [`aws login` & AI Agents (recommended)](aws-login-and-ai-agents.md) | The same setup with **short-lived credentials** via `aws login` instead of access keys, the `SignInLocalDevelopmentAccess` permission, and how to prove which identity the agent uses |

> **3 vs 4:** both give an agent its own limited identity. Read 3 to understand the idea, then use 4 for your real setup: no permanent secret is stored on disk, and the session expires on its own.

**Before this:** [Introduction](../01-introduction/introduction.md) for IAM users, groups, policies and roles.
**After this:** [EC2](../03-ec2/ec2.md), where you'll use these commands.

---

## Quick reference

```bash
aws --version                                 # check install
aws configure --profile my-profile            # sign in with access keys
aws login --profile my-profile                # sign in with short-lived credentials (CLI 2.32.0+)
aws configure list-profiles                   # list profiles
aws sts get-caller-identity --profile my-profile   # "who am I?"
export AWS_PROFILE=my-profile                 # use a profile for the whole terminal
```
