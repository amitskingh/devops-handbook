# IP Address Classes (Classful Addressing)

> The **old system** for dividing IPv4 addresses, used before `/prefix` (CIDR) notation existed.
> Mostly history now, but still used in interviews, exams and casual talk ("a Class C network").
> Back to: [Readme.md](Readme.md) · Practice: [subnetting-practice.md](subnetting-practice.md)

## Contents

1. [The Idea](#1-the-idea)
2. [The Five Classes](#2-the-five-classes)
3. [Identifying the Class](#3-identifying-the-class)
4. [Private Ranges](#4-private-ranges)
5. [Real Addresses by Class](#5-real-addresses-by-class)
6. [Why Classes Were Replaced](#6-why-classes-were-replaced)
7. [What You Need From This](#7-what-you-need-from-this)

---

## 1. The Idea

Before 1993 there was no `/26` or `/20`, so you couldn't pick a network size. The **first octet** of the address set the size, and there were only three sizes for devices: A, B and C.

| Standard | Year | What it defined |
|---|---|---|
| RFC 791 | 1981 | IPv4 with Classes **A, B, C** |
| RFC 1112 | 1989 | Class **D** for **multicast** |
| — | — | Class **E** reserved (experimental), never used on the public internet |
| RFC 1518 / 1519 | 1993 | **CIDR** replaces classes |

---

## 2. The Five Classes

| Class | First octet | Default mask | Same as | Network / host split | Addresses per network | Usable hosts | Networks |
|---|---|---|---|---|---|---|---|
| **A** | 1 – 126 | `255.0.0.0` | `/8` | N.H.H.H | 16,777,216 | 16,777,214 | 126 |
| **B** | 128 – 191 | `255.255.0.0` | `/16` | N.N.H.H | 65,536 | 65,534 | 16,384 |
| **C** | 192 – 223 | `255.255.255.0` | `/24` | N.N.N.H | 256 | 254 | 2,097,152 |
| **D** | 224 – 239 | — | — | Multicast | — | — | — |
| **E** | 240 – 255 | — | — | Reserved / experimental | — | — | — |

`N` = network octet, `H` = host octet.

In "lane" terms (see [subnetting-practice.md](subnetting-practice.md)):

- **Class A** is a country.
- **Class B** is a city (a `/16`).
- **Class C** is a street (a `/24`).

**Only A, B and C are assigned to devices.**

- **D (multicast):** one sender, many receivers.
- **E:** reserved, never assigned.

---

## 3. Identifying the Class

Look only at the **first octet**:

```text
10.0.1.37      → 10  is in 1–126    → Class A
172.16.5.200   → 172 is in 128–191  → Class B
192.168.1.130  → 192 is in 192–223  → Class C
230.1.1.1      → 230 is in 224–239  → Class D (multicast)
```

### Why the ranges are where they are

They come from the **leading bits** of the first octet:

```text
Class A → starts with 0      → 0xxxxxxx = 0–127
Class B → starts with 10     → 10xxxxxx = 128–191
Class C → starts with 110    → 110xxxxx = 192–223
Class D → starts with 1110   → 1110xxxx = 224–239
Class E → starts with 1111   → 1111xxxx = 240–255
```

### Reserved addresses inside these ranges

| Address | Why it's excluded |
|---|---|
| `0.x.x.x` | Means "this network". Not assigned to hosts. |
| `127.x.x.x` | **Loopback**: `127.0.0.1` = "this machine itself" (`localhost`). That's why usable Class A is 1–126, not 0–127. |
| `255.255.255.255` | Limited broadcast: "everyone on this local network". |

---

## 4. Private Ranges

Each of A, B and C has a block set aside for **private networks** (RFC 1918). These addresses aren't routed on the public internet, so you use them inside VPCs, Docker networks and home networks.

| Class | Private range | CIDR | Size in classful terms |
|---|---|---|---|
| A | `10.0.0.0` – `10.255.255.255` | `10.0.0.0/8` | 1 Class A network |
| B | `172.16.0.0` – `172.31.255.255` | `172.16.0.0/12` | 16 Class B networks |
| C | `192.168.0.0` – `192.168.255.255` | `192.168.0.0/16` | 256 Class C networks |

---

## 5. Real Addresses by Class

```text
8.8.8.8          → Class A   Google Public DNS
17.0.0.0/8       → Class A   held by Apple, an original Class A allocation
10.0.0.0/16      → Class A   private range, common choice for your own AWS VPC
172.31.0.0/16    → Class B   AWS default VPC
172.17.0.0/16    → Class B   Docker default bridge network
192.168.1.1      → Class C   typical home router
224.0.0.5        → Class D   OSPF routing protocol multicast
224.0.0.251      → Class D   mDNS (local device discovery)
```

> The class only tells you the **historical default size**. `10.0.0.0/16` is in Class A space but uses `/16`, which classful addressing never allowed. Real networks today follow CIDR, not their class.

---

## 6. Why Classes Were Replaced

The three fixed sizes wasted addresses, and the internet was running out. For example, an organization needing **300 addresses**:

```text
Class C → 256 addresses     ✗ too small
Class B → 65,536 addresses  ✓ but ~65,000 unused
```

In **1993**, **CIDR** (Classless Inter-Domain Routing) replaced classes. It allows any prefix length, so the same organization gets a `/23`: 512 addresses (510 usable), with little waste.

---

## 7. What You Need From This

| Context | What matters |
|---|---|
| **Day-to-day work** (AWS, Docker, CloudFormation, Kubernetes) | Only **CIDR** prefixes. Classes don't affect any calculation. |
| **Interviews and exams** | The five classes, their first-octet ranges, default masks, the three private ranges, and that `127` is loopback. |

**The one link to remember:**

```text
Class A = /8     Class B = /16     Class C = /24
```
