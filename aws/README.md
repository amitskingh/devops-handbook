# AWS — Learning Notes

> Learning perspective: Cloud Engineering & DevOps
> Folders are numbered in the suggested learning order.

**Revising?** Use the [Revision Guide](REVISION.md): a 1–2 day quick sheet, a 7-day plan, or the in-depth path.

---

## Structure

```
aws/
├── 01-introduction/     # Cloud basics, IAM
├── 02-cli/              # AWS CLI setup & everyday commands
├── 03-ec2/              # Virtual servers
├── 04-s3/               # Object storage
├── 05-vpc/              # Networking: VPC, subnets, NAT, ALB
├── 06-cloudformation/   # Infrastructure as Code
├── 07-config-and-secrets/ # Parameter Store, Secrets Manager, AppConfig
├── deployments/         # Separate project: a basic EC2 + Docker + CI/CD deployment (not part of the numbered path)
├── REVISION.md          # Revision paths by time available, and a tracker
└── README.md
```

---

## Contents

### 1. Introduction
- [Introduction](01-introduction/introduction.md): cloud basics, IAM users, groups, policies and roles

### 2. AWS CLI
- [AWS CLI](02-cli/aws-cli.md): what the CLI is, install, configure, command structure, when to use it
- [Commands](02-cli/commands.md): commands I'm learning, grouped by service (EC2, S3, SSM)
- [Profiles & AI Agents](02-cli/profiles-and-ai-agents.md): multiple CLI profiles, a limited IAM user for AI agents, the Agent Toolkit and AWS MCP Server

### 3. EC2
- [EC2](03-ec2/ec2.md): fundamentals, instance types, networking, security, best practices

### 4. S3
- [S3](04-s3/s3.md): buckets, objects, storage classes, security, hands-on

### 5. VPC
- [VPC Basics](05-vpc/vpc-basics.md): quick first notes on VPC, subnets and NAT
- [VPC Focused Notes](05-vpc/vpc-focused-notes.md): VPC and its components in depth, with an architecture diagram
- [Private Subnets, NAT, Auto Scaling & ALB](05-vpc/private-subnets-nat-alb.md): hands-on lab notes (`ap-south-1`)

### 6. CloudFormation
- [CloudFormation index](06-cloudformation/README.md): templates, stacks, resources, parameters, functions, outputs, mappings, conditions, CLI, metadata, Elastic IP

### 7. Config & Secrets
- [Config & Secrets index](07-config-and-secrets/README.md): Parameter Store, Secrets Manager and AppConfig: guide in three levels, detailed notes, and a hands-on DB secret lab

---

## Separate project: Deployments

A basic hands-on deployment I learned over two days, separate from the topic-by-topic path above. It deploys a fullstack app on EC2 with Docker, Nginx and CI/CD.

- [Fullstack Deployment (EC2 + Docker + CI/CD)](deployments/fullstack-deployment-ec2-docker-cicd.md): end-to-end EC2, Docker, Nginx and CI/CD guide
- [Production Architecture (Docker + CI/CD)](deployments/production-architecture-docker-cicd.md): evolution to a fully containerized EC2 setup
- [Nginx Deployment Permissions](deployments/nginx-deployment-permissions.md): fixing Nginx / GitHub Actions frontend permissions on EC2
