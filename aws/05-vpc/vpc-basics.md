# Amazon VPC — Basics

> Learning perspective: Cloud Engineering & DevOps  
> Focus: My first notes on VPC: what it is, how a request reaches a server, and what a NAT Gateway does. For the full picture, see [VPC Focused Notes](vpc-focused-notes.md).

---

## 1. What is a VPC?

A **VPC (Virtual Private Cloud)** is **your own private network inside AWS**. AWS runs it on shared hardware, but it's logically isolated: other customers can't see into it, and nothing gets in unless you allow it.

Inside a VPC you can run many servers (EC2 instances), databases and load balancers, and you decide:

- which IP addresses they get (the VPC's **CIDR block**, e.g. `10.0.0.0/16`)
- which of them can be reached from the internet, and which can't
- which traffic is allowed in and out

### The building blocks

| Component | What it is | Everyday comparison |
|---|---|---|
| **VPC** | Your private network in one region | Your office building |
| **Subnet** | A slice of the VPC's IP range, in one Availability Zone | A floor of the building |
| **Public subnet** | A subnet whose route table sends internet traffic to an Internet Gateway | Floor with a door to the street |
| **Private subnet** | A subnet with no direct route from the internet | Floor with no street door |
| **Internet Gateway (IGW)** | Connects the VPC to the internet | The building's main entrance |
| **Route table** | Rules that say where traffic for each IP range goes | Signs in the corridor |
| **NACL** | Firewall for a **subnet** | Security guard at each floor |
| **Security Group** | Firewall for an **instance** (its network interface) | Lock on each office door |
| **NAT Gateway** | Lets private servers reach the internet without being reachable from it | A mailroom that sends letters out under the building's address |

---

## 2. How a request reaches a server

A typical setup: the load balancer is in a **public** subnet, and the app servers are in **private** subnets.

```text
Your computer
   │
   ▼
Internet
   │
   ▼
Internet Gateway            ← entry point into the VPC
   │   (route table: the public subnet routes 0.0.0.0/0 to the IGW)
   ▼
NACL of the public subnet   ← subnet-level firewall
   │
   ▼
Load balancer (ALB)         ← in the public subnet; its Security Group allows 80/443
   │   (route table: local VPC traffic stays inside the VPC)
   ▼
NACL of the private subnet
   │
   ▼
Security Group of the EC2   ← allows traffic only from the ALB's Security Group
   │
   ▼
EC2 app server              ← in a private subnet, no public IP
```

Route tables aren't a stop on the way. They're consulted at each step to decide where a packet goes next.

---

## 3. NACL vs Security Group

| | NACL | Security Group |
|---|---|---|
| Applies to | A **subnet** (every instance in it) | An **instance** (its network interface) |
| Rules | Allow **and** deny | Allow only |
| State | **Stateless**: return traffic needs its own rule | **Stateful**: return traffic is allowed automatically |
| Rule order | Checked in number order; first match wins | All rules checked together |
| Default | The default NACL allows everything | A new Security Group allows all outbound, no inbound |

- **One Security Group can be attached to many instances**, and one instance can have several Security Groups. That's done on the instance, not through the NACL.
- In practice, most filtering is done with Security Groups. NACLs are an extra layer, e.g. to block one IP range for a whole subnet.

---

## 4. NAT Gateway: private servers reaching the internet

Servers in a private subnet often need to **download** things: OS updates, Docker images, `pip install` packages. But they have no public IP, and you don't want to give them one, because then anything on the internet could try to connect to them.

A **NAT Gateway** solves this:

```text
Private EC2 (10.0.3.25)
   │   route table of the private subnet: 0.0.0.0/0 → NAT Gateway
   ▼
NAT Gateway                  ← in a public subnet, has an Elastic IP (e.g. 13.233.45.67)
   │   rewrites the source address 10.0.3.25 → 13.233.45.67
   ▼
Internet Gateway
   │
   ▼
xyz.com                      ← sees a request from 13.233.45.67, never 10.0.3.25
```

- **It masks the private IP.** When the server downloads from `xyz.com`, the site only sees the NAT Gateway's public IP. This address rewriting is called **SNAT (Source NAT)**, because it changes the **source** address of outgoing packets.
- **Outbound only.** Replies to requests the server made come back through the NAT Gateway, but nobody on the internet can **start** a connection to the private server.
- **It lives in a public subnet** and uses an **Elastic IP**, so it can reach the internet through the IGW.
- **For high availability,** use one NAT Gateway per Availability Zone.
- **It costs money** per hour and per GB, even when idle. Delete it when a lab is finished.

### NAT Gateway vs load balancer

They handle opposite directions:

| | NAT Gateway | Load balancer |
|---|---|---|
| Direction | **Outbound**: private server → internet | **Inbound**: internet → servers |
| Who starts the connection | The private server | A user on the internet |
| Example | EC2 runs `dnf update` | A user opens your website |

A load balancer isn't used for outbound downloads.

---

## 5. Why not give every server a public IP?

It's bad practice to expose a server's IP address directly:

- Anything on the internet can find it and try to attack it (port scans, SSH brute force).
- One wrong Security Group rule exposes the server.
- The address changes if the instance is stopped and started (unless it has an Elastic IP).

The safer pattern: **only the load balancer (and, if needed, a bastion host) is public.** App servers and databases stay in private subnets, and reach the internet only through a NAT Gateway.

See the hands-on version in [Private Subnets, NAT, Auto Scaling & ALB](private-subnets-nat-alb.md).
