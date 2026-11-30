# Networking Essentials — Notes

> Learning perspective: Cloud Engineering & DevOps
> Focus: The networking you need for AWS: IP addresses, CIDR, subnetting, calculating hosts, and common ports.
> AWS-specific VPC notes: [aws/05-vpc/](../aws/05-vpc/)
> Step-by-step practice with worked examples and exercises: [subnetting-practice.md](subnetting-practice.md)
> IP address classes (A, B, C, D, E): [ip-classes.md](ip-classes.md)

## Contents

1. [What is an IP Address?](#1-what-is-an-ip-address)
2. [IPv4 Structure and Binary](#2-ipv4-structure-and-binary)
3. [Public vs Private IP Addresses](#3-public-vs-private-ip-addresses)
4. [CIDR Notation and Subnet Masks](#4-cidr-notation-and-subnet-masks)
   - [Before CIDR: IP Address Classes](#before-cidr-ip-address-classes) → [ip-classes.md](ip-classes.md)
5. [Calculating Hosts](#5-calculating-hosts)
6. [Subnetting: Network, Broadcast and Host Range](#6-subnetting-network-broadcast-and-host-range)
7. [Splitting a Network into Subnets](#7-splitting-a-network-into-subnets)
8. [Subnetting in AWS](#8-subnetting-in-aws)
9. [Ports and Protocols](#9-ports-and-protocols)
10. [Other Core Concepts: DNS, NAT, Routing](#10-other-core-concepts-dns-nat-routing)
11. [IPv6 in Brief](#11-ipv6-in-brief)
12. [Cheat Sheet](#12-cheat-sheet)

---

## 1. What is an IP Address?

An **IP address** is a unique address for a device on a network, like a house address for mail. Every server, laptop and phone on a network needs one so data knows where to go.

- **Assigned** either manually (**static**) or automatically by a **DHCP** server (**dynamic**).
- **Unique** within its network. Two devices with the same IP on one network cause a conflict.

| Type | Behaviour | AWS example |
|---|---|---|
| **Static** | Never changes unless you change it | **Elastic IP**: a fixed public IP you allocate and attach |
| **Dynamic** | Can change, e.g. after a restart | EC2's **auto-assigned public IP** changes on stop/start |

> An EC2 instance's **private IP stays the same** for its lifetime. Its auto-assigned **public IP changes** when you stop and start it. Use an Elastic IP if you need a public IP that doesn't change.

---

## 2. IPv4 Structure and Binary

An IPv4 address is **32 bits**, written as **4 octets** (8 bits each) in decimal, separated by dots. Each octet ranges from **0 to 255**.

```text
   192   .   168   .    1    .   10
11000000 . 10101000 . 00000001 . 00001010
 8 bits     8 bits     8 bits     8 bits   = 32 bits
```

### Decimal ↔ binary

Each bit in an octet has a place value:

```text
Bit:    128  64  32  16   8   4   2   1
192  =   1    1   0   0   0   0   0   0   (128 + 64)
168  =   1    0   1   0   1   0   0   0   (128 + 32 + 8)
10   =   0    0   0   0   1   0   1   0   (8 + 2)
255  =   1    1   1   1   1   1   1   1   (all bits on)
```

> You rarely convert by hand at work, but understanding the bits is what makes CIDR and subnetting make sense.

---

## 3. Public vs Private IP Addresses

| | Public IP | Private IP |
|---|---|---|
| Reachable from the internet | Yes | No |
| Unique | Globally | Only within its network |
| Cost / supply | Limited, and AWS charges for public IPv4 | Free, reusable in every network |
| Used for | Load balancers, bastion hosts, websites | Servers, databases inside a VPC |

### Private ranges (RFC 1918)

These can be used freely inside any network, including AWS VPCs:

| Range | CIDR | Size |
|---|---|---|
| `10.0.0.0` – `10.255.255.255` | `10.0.0.0/8` | 16,777,216 addresses |
| `172.16.0.0` – `172.31.255.255` | `172.16.0.0/12` | 1,048,576 addresses |
| `192.168.0.0` – `192.168.255.255` | `192.168.0.0/16` | 65,536 addresses |

### Special addresses worth recognizing

| Address | Meaning |
|---|---|
| `0.0.0.0/0` | "Anywhere / all IPv4 addresses", used in route tables and security groups |
| `127.0.0.1` | Localhost: the machine itself |
| `169.254.169.254` | EC2 **instance metadata** service (link-local range `169.254.0.0/16`) |

---

## 4. CIDR Notation and Subnet Masks

### Before CIDR: IP Address Classes

Before 1993, the **first octet** fixed the network size: **Class A = `/8`** (1–126), **Class B = `/16`** (128–191), **Class C = `/24`** (192–223), plus **D** (224–239, multicast) and **E** (240–255, reserved). CIDR replaced this.

> Full notes (identifying classes, private ranges, real addresses, why they were replaced): **[ip-classes.md](ip-classes.md)**

### CIDR

**CIDR** (Classless Inter-Domain Routing) writes a network as `IP/prefix`, e.g. `10.0.0.0/16`.

- The **prefix** (`/16`) is the number of bits that are **fixed**: the **network part**.
- The remaining bits (`32 − 16 = 16`) are free: the **host part**.

```text
10.0.0.0/16

00001010.00000000 . 00000000.00000000
└── network (16) ──┘ └─── hosts (16) ───┘
   fixed: 10.0          free: .0.0 → .255.255
```

**Smaller prefix = bigger network. Bigger prefix = smaller network.**

### Subnet mask

The same thing written as an IP: network bits are `1`, host bits are `0`.

| CIDR | Subnet mask | Total IPs |
|---|---|---|
| `/8` | `255.0.0.0` | 16,777,216 |
| `/16` | `255.255.0.0` | 65,536 |
| `/20` | `255.255.240.0` | 4,096 |
| `/24` | `255.255.255.0` | 256 |
| `/25` | `255.255.255.128` | 128 |
| `/26` | `255.255.255.192` | 64 |
| `/27` | `255.255.255.224` | 32 |
| `/28` | `255.255.255.240` | 16 |
| `/32` | `255.255.255.255` | 1 (a single host) |

> `/32` means exactly one IP. In a security group, `203.0.113.10/32` means "only this one address".

---

## 5. Calculating Hosts

### The formulas

```text
Total IPs        = 2 ^ (32 − prefix)
Usable (general) = 2 ^ (32 − prefix) − 2     ← minus network + broadcast address
Usable (AWS)     = 2 ^ (32 − prefix) − 5     ← AWS reserves 5 per subnet
```

### Examples

| CIDR | Host bits | Total IPs | Usable (general) | Usable (AWS subnet) |
|---|---|---|---|---|
| `/16` | 16 | 65,536 | 65,534 | 65,531 |
| `/20` | 12 | 4,096 | 4,094 | 4,091 |
| `/24` | 8 | 256 | 254 | 251 |
| `/26` | 6 | 64 | 62 | 59 |
| `/27` | 5 | 32 | 30 | 27 |
| `/28` | 4 | 16 | 14 | 11 |

**Worked example:** how many hosts fit in `/26`?

```text
Host bits = 32 − 26 = 6
Total     = 2^6     = 64
Usable    = 64 − 2  = 62   (general)
Usable    = 64 − 5  = 59   (AWS)
```

### Working backwards: "I need N hosts, which prefix?"

Find the smallest power of 2 that covers **N + reserved**, then `prefix = 32 − bits`.

**Example:** you need **50 servers** in an AWS subnet.

```text
50 + 5 reserved = 55
2^5 = 32   ✗ too small
2^6 = 64   ✓
prefix = 32 − 6 = /26   → 59 usable in AWS
```

> In real AWS designs, leave room to grow. `/24` (251 usable) is a common, simple default for subnets.

---

## 6. Subnetting: Network, Broadcast and Host Range

For any `IP/prefix` you can work out:

| Term | Meaning |
|---|---|
| **Network address** | First IP of the block. Identifies the subnet itself, so it's not usable by a host. |
| **Broadcast address** | Last IP of the block. Sends to every host, so it's not usable by a host. |
| **Host range** | Everything in between: the usable IPs. |

### The block-size shortcut

For prefixes in the last octet (`/24` to `/32`):

```text
Block size = 256 − (last octet of the subnet mask)
           = 2 ^ (32 − prefix)
```

Subnets start at multiples of the block size: `0, 64, 128, 192` for a block of 64.

### Worked example 1: `10.0.1.37/26`

```text
Block size   = 2^(32−26) = 64       → blocks: .0  .64  .128  .192
37 falls in  0–63
Network      = 10.0.1.0
Broadcast    = 10.0.1.63
Host range   = 10.0.1.1 – 10.0.1.62   (62 usable)
```

### Worked example 2: `172.16.5.200/27`

```text
Block size   = 2^(32−27) = 32       → blocks: .0 .32 .64 .96 .128 .160 .192 .224
200 falls in 192–223
Network      = 172.16.5.192
Broadcast    = 172.16.5.223
Host range   = 172.16.5.193 – 172.16.5.222   (30 usable)
```

> **Practice:** more worked examples (`/8` to `/30`) and exercises with answers are in [subnetting-practice.md](subnetting-practice.md).

### Check your answer with a tool

```bash
sudo apt install ipcalc      # Debian/Ubuntu
ipcalc 10.0.1.37/26
```

---

## 7. Splitting a Network into Subnets

Taking bits from the host part makes more, smaller subnets.

```text
Number of subnets = 2 ^ (new prefix − old prefix)
```

**Example:** split `10.0.0.0/16` into `/24` subnets.

```text
2^(24 − 16) = 2^8 = 256 subnets, each with 256 IPs

10.0.0.0/24    → 10.0.0.0   – 10.0.0.255
10.0.1.0/24    → 10.0.1.0   – 10.0.1.255
10.0.2.0/24    → 10.0.2.0   – 10.0.2.255
...
10.0.255.0/24  → 10.0.255.0 – 10.0.255.255
```

**Example:** split `192.168.1.0/24` into 4 equal subnets.

```text
4 subnets = 2^2 → borrow 2 bits → /24 + 2 = /26 (64 IPs each)

192.168.1.0/26    → .0   – .63
192.168.1.64/26   → .64  – .127
192.168.1.128/26  → .128 – .191
192.168.1.192/26  → .192 – .255
```

> Subnets in the same network must **not overlap**. This also applies across VPCs you plan to connect (peering, VPN).

---

## 8. Subnetting in AWS

### Rules

- A **VPC** CIDR can be between **`/16`** (65,536 IPs) and **`/28`** (16 IPs).
- Each **subnet** is a slice of the VPC CIDR and lives in **one Availability Zone**.
- AWS **reserves 5 IPs** in every subnet:

| Address (in `10.0.1.0/24`) | Reserved for |
|---|---|
| `10.0.1.0` | Network address |
| `10.0.1.1` | VPC router |
| `10.0.1.2` | Amazon DNS |
| `10.0.1.3` | Reserved for future use |
| `10.0.1.255` | Broadcast (not supported in a VPC, so AWS reserves it) |

So the first IP you can give an instance in `10.0.1.0/24` is **`10.0.1.4`**.

### A typical beginner VPC design

```text
VPC: 10.0.0.0/16   (65,536 IPs)
│
├── ap-south-1a
│   ├── public-subnet-a    10.0.1.0/24    → load balancer, bastion
│   └── private-subnet-a   10.0.11.0/24   → app servers, databases
│
└── ap-south-1b
    ├── public-subnet-b    10.0.2.0/24
    └── private-subnet-b   10.0.12.0/24
```

- **Public subnet** = its route table sends `0.0.0.0/0` to an **Internet Gateway**.
- **Private subnet** = no direct route to the internet. Outbound traffic goes through a **NAT Gateway**.
- Using one subnet per AZ, in at least 2 AZs, gives **high availability**.
- A `/16` VPC with `/24` subnets leaves plenty of room to add more later.

---

## 9. Ports and Protocols

An IP address finds the **machine**. A **port** (0–65535) finds the **application** on it.

```text
203.0.113.10:443   →   machine 203.0.113.10, HTTPS service
```

### TCP vs UDP

| TCP | UDP |
|---|---|
| Connection-based, reliable, ordered | Connectionless, fast, no delivery guarantee |
| Web, SSH, databases | DNS lookups, streaming, gaming |

### Common ports (you'll open these in security groups)

| Port | Protocol | Service |
|---|---|---|
| 22 | TCP | SSH |
| 80 | TCP | HTTP |
| 443 | TCP | HTTPS |
| 53 | UDP/TCP | DNS |
| 3389 | TCP | RDP (Windows remote desktop) |
| 3306 | TCP | MySQL / MariaDB |
| 5432 | TCP | PostgreSQL |
| 6379 | TCP | Redis |
| 27017 | TCP | MongoDB |
| 2049 | TCP | NFS (Amazon EFS) |

> Open ports only to who needs them. SSH (22) should allow your IP (`x.x.x.x/32`), not `0.0.0.0/0`. A database port should allow only the app servers' security group.

---

## 10. Other Core Concepts: DNS, NAT, Routing

| Concept | What it does | In AWS |
|---|---|---|
| **DNS** | Turns names into IPs (`example.com` → `93.184.216.34`) | **Route 53**; each VPC also has a built-in DNS resolver |
| **Router / route table** | Decides where traffic goes next, based on the destination CIDR | **Route tables** attached to subnets |
| **Gateway** | The exit point from a network | **Internet Gateway** (public), **NAT Gateway** (private outbound) |
| **NAT** | Lets private IPs reach the internet by sharing a public IP. Hides the private IPs. | **NAT Gateway** in a public subnet |
| **Firewall** | Allows or blocks traffic by IP, port and protocol | **Security groups** (instance level, stateful), **NACLs** (subnet level, stateless) |

### How a request reaches your app

```text
User → DNS lookup → Internet → Internet Gateway → Route table
     → NACL (subnet) → Security group (instance) → App on port 443
```

---

## 11. IPv6 in Brief

- **128-bit** addresses written in hex: `2001:0db8:85a3::8a2e:0370:7334`.
- Has so many addresses that there's no shortage, and no need for NAT.
- In AWS, a VPC can get an IPv6 block (typically `/56`), and each subnet gets a `/64`.
- AWS IPv6 addresses are **globally unique**. Whether they're reachable is controlled by routing and security groups, not by being private.

> Start with IPv4. Most beginner labs and existing setups still use it.

---

## 12. Cheat Sheet

```text
IPv4             = 32 bits = 4 octets (0–255)
Prefix /n        = n network bits, (32 − n) host bits
Total IPs        = 2^(32 − n)
Usable (general) = 2^(32 − n) − 2
Usable (AWS)     = 2^(32 − n) − 5
Block size       = 256 − last mask octet
Subnets          = 2^(new prefix − old prefix)
Private ranges   = 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16
Classes (1st octet) = A 1–126 (/8) · B 128–191 (/16) · C 192–223 (/24) · D 224–239 multicast · E 240–255 reserved
AWS VPC size     = /16 (largest) to /28 (smallest)
Anywhere         = 0.0.0.0/0     One IP = /32
```

| Prefix | Total | AWS usable | Typical use |
|---|---|---|---|
| `/16` | 65,536 | 65,531 | A whole VPC |
| `/20` | 4,096 | 4,091 | Large subnet |
| `/24` | 256 | 251 | Standard subnet |
| `/26` | 64 | 59 | Small subnet |
| `/28` | 16 | 11 | Smallest AWS subnet |
| `/32` | 1 | — | One IP in a security group rule |
