# Subnetting Practice — Step by Step

> Worked examples and exercises for finding a subnet's network, broadcast and usable range.
> Formulas and theory: [Readme.md](Readme.md)

## Contents

1. [The Idea: Lanes](#1-the-idea-lanes)
2. [The 4-Step Recipe](#2-the-4-step-recipe)
3. [Small Subnets: /25 to /30](#3-small-subnets-25-to-30)
4. [Bigger Networks: /8 to /24](#4-bigger-networks-8-to-24)
5. [Exercises](#5-exercises)

---

## 1. The Idea: Lanes

A subnet is a **lane** of consecutive addresses. Split a street of houses `0–255` into lanes of 64:

```text
Lane A: 0–63   |   Lane B: 64–127   |   Lane C: 128–191   |   Lane D: 192–255
```

- Devices in the **same lane** talk directly.
- Reaching **another lane** goes through a **router**.

Given `10.0.1.37/26`, the question is: **which lane is house 37 on, and where does that lane start and end?**

| Term | Meaning |
|---|---|
| **Prefix** (`/26`) | Sets the lane size. Each +1 halves it. |
| **Network address** | First address of the lane. Identifies the subnet itself, not usable. |
| **Broadcast address** | Last address of the lane. Reaches every device, not usable. |
| **Usable range** | Everything in between. |

> **Why it matters:** in CloudFormation, Docker and VPC design you pick subnet ranges yourself. You need to know how many machines fit, and that ranges don't overlap.

---

## 2. The 4-Step Recipe

1. **Lane size** = `2^(32 − prefix)`
2. **Lane start** = divide the address number by the lane size, **round down**, multiply back
3. **Lane end** = lane start + lane size − 1
4. **Boundaries:** first = network, last = broadcast, between = usable

| Prefix | Lane size | Usable (general) | Usable (AWS) |
|---|---|---|---|
| /24 | 256 | 254 | 251 |
| /25 | 128 | 126 | 123 |
| /26 | 64 | 62 | 59 |
| /27 | 32 | 30 | 27 |
| /28 | 16 | 14 | 11 |
| /29 | 8 | 6 | — |
| /30 | 4 | 2 | — |

Usable = lane size − 2 (network + broadcast). AWS reserves 5 per subnet, and its smallest subnet is `/28`.

---

## 3. Small Subnets: /25 to /30

The lane fits inside the **4th octet**, so only the last number matters.

### `10.0.1.37/26`

```text
Lane size  = 64              → lanes 0–63 | 64–127 | 128–191 | 192–255
Lane start = 37 ÷ 64 = 0.5   → 0 × 64 = 0
Network    = 10.0.1.0
Broadcast  = 10.0.1.63
Usable     = .1 – .62        (62)
```

### `192.168.1.130/25`

```text
Lane size  = 128             → lanes 0–127 | 128–255
Lane start = 130 ÷ 128 = 1.0 → 1 × 128 = 128
Network    = 192.168.1.128
Broadcast  = 192.168.1.255
Usable     = .129 – .254     (126)
```

### `172.16.5.200/26`

```text
Lane size  = 64
Lane start = 200 ÷ 64 = 3.1  → 3 × 64 = 192
Network    = 172.16.5.192
Broadcast  = 172.16.5.255
Usable     = .193 – .254     (62)
```

### `10.0.0.77/27`

```text
Lane size  = 32
Lane start = 77 ÷ 32 = 2.4   → 2 × 32 = 64
Network    = 10.0.0.64
Broadcast  = 10.0.0.95
Usable     = .65 – .94       (30)
```

### `192.168.10.50/28`

```text
Lane size  = 16
Lane start = 50 ÷ 16 = 3.1   → 3 × 16 = 48
Network    = 192.168.10.48
Broadcast  = 192.168.10.63
Usable     = .49 – .62       (14)
```

### `10.1.1.9/30`

```text
Lane size  = 4
Lane start = 9 ÷ 4 = 2.25    → 2 × 4 = 8
Network    = 10.1.1.8
Broadcast  = 10.1.1.11
Usable     = .9 – .10        (2)
```

`/30` fits exactly two devices, which is typical for a link between two routers.

### Trap: `10.0.0.64/26`

```text
Lane size  = 64
Lane start = 64 ÷ 64 = 1     → 1 × 64 = 64
Network    = 10.0.0.64       ← the given address itself
```

The given address **is** the network address, so it's not usable. Always check whether the address lands exactly on a lane boundary.

---

## 4. Bigger Networks: /8 to /24

Same recipe. The difference is **which octet you do the math in** (the working octet).

| Prefix range | Working octet | Block size |
|---|---|---|
| /25 – /32 | 4th | `2^(32 − prefix)` |
| /17 – /24 | 3rd | `2^(24 − prefix)` |
| /9 – /16 | 2nd | `2^(16 − prefix)` |

- Octets **before** the working octet: copy them unchanged.
- Octets **after** it: all `0` for the network, all `255` for the broadcast.

### Clean boundaries: /8, /16, /24

The boundary falls between octets, so there's nothing to divide. Keep 1, 2 or 3 octets.

```text
172.16.45.200/16
Network    = 172.16.0.0        (keep 2 octets, zero the rest)
Broadcast  = 172.16.255.255    (keep 2 octets, 255 the rest)
Usable     = 172.16.0.1 – 172.16.255.254
Size       = 2^16 = 65,536     (65,534 usable)
```

> A `/24` is a street (256 addresses) and a `/16` is a city of 256 streets. That's why an AWS VPC is often `10.0.0.0/16` with `/24` subnets inside it.

### 3rd-octet prefixes: /17 to /23

| Prefix | Block (3rd octet) | Total addresses |
|---|---|---|
| /17 | 128 | 32,768 |
| /18 | 64 | 16,384 |
| /19 | 32 | 8,192 |
| /20 | 16 | 4,096 |
| /21 | 8 | 2,048 |
| /22 | 4 | 1,024 |
| /23 | 2 | 512 |

Total addresses = block × 256.

### `10.0.77.5/20`

```text
Working octet = 3rd, block = 2^(24−20) = 16
Lane start    = 77 ÷ 16 = 4.8   → 4 × 16 = 64   → 64–79
Network       = 10.0.64.0
Broadcast     = 10.0.79.255
Usable        = 10.0.64.1 – 10.0.79.254   (4,094)
```

The last octet (`5`) doesn't matter. Only the working octet decides the lane.

### `172.16.130.9/18`

```text
Working octet = 3rd, block = 2^(24−18) = 64
Lane start    = 130 ÷ 64 = 2.03 → 2 × 64 = 128  → 128–191
Network       = 172.16.128.0
Broadcast     = 172.16.191.255
Usable        = 172.16.128.1 – 172.16.191.254   (16,382)
```

### Trap: `192.168.5.10/23`

```text
Working octet = 3rd, block = 2^(24−23) = 2
Lane start    = 5 ÷ 2 = 2.5     → 2 × 2 = 4     → 4–5
Network       = 192.168.4.0
Broadcast     = 192.168.5.255
Usable        = 192.168.4.1 – 192.168.5.254   (510)
```

`192.168.4.255` and `192.168.5.0` look like boundaries but are **usable**: they're in the middle of the lane. Only the very first and very last addresses are reserved.

### `10.200.3.4/12` (2nd octet)

```text
Working octet = 2nd, block = 2^(16−12) = 16
Lane start    = 200 ÷ 16 = 12.5 → 12 × 16 = 192 → 192–207
Network       = 10.192.0.0
Broadcast     = 10.207.255.255
```

---

## 5. Exercises

For each address, find the **network**, **broadcast**, **usable range**, and whether the address itself is usable.

### Set A: small subnets

1. `192.168.1.100/27`
2. `10.0.0.200/28`
3. `10.0.0.130/26`
4. `172.16.0.15/29`

<details>
<summary>Answers</summary>

| # | Block | Network | Broadcast | Usable | Address usable? |
|---|---|---|---|---|---|
| 1 | 32 | `.96` | `.127` | `.97 – .126` | ✅ |
| 2 | 16 | `.192` | `.207` | `.193 – .206` | ✅ |
| 3 | 64 | `.128` | `.191` | `.129 – .190` | ✅ |
| 4 | 8 | `.8` | `.15` | `.9 – .14` | ❌ it's the broadcast |

</details>

### Set B: bigger networks

1. `10.0.45.100/16`
2. `172.31.100.1/22`
3. `10.10.33.7/19`

<details>
<summary>Answers</summary>

| # | Block | Network | Broadcast | Usable count |
|---|---|---|---|---|
| 1 | clean /16 | `10.0.0.0` | `10.0.255.255` | 65,534 |
| 2 | 4 (3rd octet) | `172.31.100.0` | `172.31.103.255` | 1,022 |
| 3 | 32 (3rd octet) | `10.10.32.0` | `10.10.63.255` | 8,190 |

</details>

---

**Next:**
- Choosing a prefix for N machines: [Readme.md → Calculating Hosts](Readme.md#5-calculating-hosts)
- Carving a `/16` into non-overlapping subnets: [Readme.md → Splitting a Network](Readme.md#7-splitting-a-network-into-subnets) and [Subnetting in AWS](Readme.md#8-subnetting-in-aws)
