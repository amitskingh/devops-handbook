# Amazon VPC — Focused Revision Notes

> A focused guide to **Amazon Virtual Private Cloud (VPC)** and the networking components directly around it.
>
> Region for hands-on practice: `ap-south-1` (Mumbai)

![VPC architecture diagram](vpc-architecture.png)

---

## 1. What is an Amazon VPC?

**Amazon VPC (Virtual Private Cloud)** is a logically isolated virtual network in an AWS Region where you launch AWS resources such as EC2 instances.

You control important networking settings, including:

- IPv4/IPv6 address ranges (CIDR blocks)
- Subnets and Availability Zones
- Route tables
- Internet and NAT connectivity
- Network access controls

A VPC is regional. **A subnet belongs to exactly one Availability Zone (AZ)**, while a VPC can span multiple AZs.

### Basic hierarchy

```text
AWS Region
└── VPC (e.g. 10.0.0.0/16)
    ├── Availability Zone A
    │   ├── Public subnet
    │   └── Private subnet
    └── Availability Zone B
        ├── Public subnet
        └── Private subnet
```

---

## 2. CIDR and subnet basics

A VPC and its subnets use CIDR notation to describe IPv4 address ranges.

Example:

```text
VPC CIDR:           10.0.0.0/16
Public subnet A:    10.0.1.0/24
Private subnet A:   10.0.2.0/24
Public subnet B:    10.0.3.0/24
Private subnet B:   10.0.4.0/24
```

- `/16` means 16 bits identify the network portion.
- `/24` means 24 bits identify the network portion.
- A `/24` contains 256 IPv4 addresses.
- AWS reserves **5 IPv4 addresses per subnet**, so a `/24` has 251 addresses available for use by AWS resources.

Avoid overlapping CIDR ranges when designing VPCs that may later connect through peering, VPN, or Transit Gateway.

---

## 3. Availability Zones and subnets

### Availability Zone (AZ)

An AZ is an isolated location within an AWS Region. Using multiple AZs can improve resilience against an AZ-level failure.

### Subnet

A subnet is a smaller IP range inside a VPC, placed in one AZ.

| Subnet type | Typical purpose |
|---|---|
| Public subnet | Resources that need a route to an Internet Gateway, such as a public ALB or bastion |
| Private subnet | Application servers, databases, and internal workloads that should not be directly exposed to the internet |

**Important:** A subnet is not public merely because it is named “public.” Its route table and the resource's public addressing determine whether direct internet connectivity is possible.

---

## 4. VPC components

### 4.1 Internet Gateway (IGW)

An Internet Gateway connects a VPC to the internet for resources with appropriate routing and public addressing.

For direct public IPv4 internet access, an EC2 instance typically needs:

1. A route to the IGW in its subnet's route table.
2. A public IPv4 address or Elastic IP.
3. Security Group and NACL rules that permit the traffic.

An IGW attached to a VPC does **not** automatically make all its subnets public.

### 4.2 Route table

A route table contains rules that determine where traffic from an associated subnet is directed.

Example for a VPC with CIDR `10.0.0.0/16`:

| Destination | Target | Meaning |
|---|---|---|
| `10.0.0.0/16` | `local` | Route traffic within the VPC |
| `0.0.0.0/0` | IGW | Default route to the internet for a public subnet |
| `0.0.0.0/0` | NAT Gateway | Default outbound internet route for a private subnet |

AWS creates a **main route table** when a VPC is created. Subnets without an explicit route-table association use the main route table.

A subnet is associated with one route table at a time. One route table can be associated with multiple subnets.

Routes use **longest-prefix match**: the most specific matching destination route is selected.

### 4.3 Public vs. private subnet

| | Public subnet | Private subnet |
|---|---|---|
| Typical default route | `0.0.0.0/0 → IGW` | `0.0.0.0/0 → NAT Gateway` (if outbound internet is needed) |
| Public IP on EC2 | Usually needed for direct public IPv4 access | Usually not assigned |
| Direct inbound internet access | Possible if routing, public addressing, and filters permit | Not directly available through an IGW |
| Typical resources | Public ALB, bastion | App servers, databases |

A private subnet can still communicate with other VPC resources through local routing, subject to network controls.

### 4.4 NAT Gateway

A NAT Gateway allows resources in private subnets to initiate outbound IPv4 connections to the internet without accepting unsolicited inbound internet connections.

Traditional **zonal NAT Gateway** design:

```text
Private EC2
    |
    v
Private subnet route table
0.0.0.0/0 → NAT Gateway
    |
    v
NAT Gateway in public subnet
    |
    v
Internet Gateway
    |
    v
Internet
```

The NAT Gateway is placed in a public subnet and uses an Elastic IP for internet connectivity.

For availability, a common architecture deploys one NAT Gateway per AZ and routes each private subnet through the NAT Gateway in its own AZ.

**Cost warning:** NAT Gateways are billable by time provisioned and by data processed. Delete them when a lab is finished. Regional NAT Gateway is a newer option with different deployment and pricing behavior; check the current AWS documentation before estimating cost.

### 4.5 VPC Endpoints

VPC Endpoints allow VPC resources to privately access supported AWS services without requiring an Internet Gateway or NAT Gateway for that service path.

Two common types:

- **Gateway Endpoint:** Supported for Amazon S3 and DynamoDB. It adds routes to selected route tables and has no hourly endpoint charge.
- **Interface Endpoint:** Uses AWS PrivateLink and creates network interfaces in selected subnets. It has hourly and data-processing charges.

For example, an S3 Gateway Endpoint can let a private EC2 instance access S3 without sending that S3 traffic through NAT.

### 4.6 DHCP options and DNS

VPC DNS settings include:

- **DNS resolution:** Enables use of the Amazon-provided DNS resolver in the VPC.
- **DNS hostnames:** Allows instances with public IP addresses to receive public DNS hostnames, subject to AWS configuration and instance settings.
- **DHCP option set:** Provides network configuration such as domain name and DNS servers to instances.

For most beginner labs, the default DHCP option set is sufficient.

---

## 5. Network security: NACL vs. Security Group

Both control network traffic, but they work differently.

| Feature | Network ACL (NACL) | Security Group (SG) |
|---|---|---|
| Scope | Subnet level | Network interface / associated resource |
| Stateful? | **Stateless** | **Stateful** |
| Rules | Allow and deny | Allow only |
| Rule evaluation | Numbered rules; lowest number first | All applicable allow rules are evaluated |
| Return traffic | Must be explicitly allowed | Automatically allowed for tracked connections |

### NACL

- Every subnet is associated with one NACL at a time.
- A NACL can be associated with multiple subnets.
- The default NACL generally allows all inbound and outbound traffic.
- A custom NACL starts with deny-all rules.
- Since it is stateless, request and response traffic need separate rules. TCP return traffic often uses ephemeral ports.

### Security Group

- Attached to EC2 network interfaces or other supported resources.
- Stateful: response traffic for an allowed connection is automatically permitted.
- Supports allow rules, not explicit deny rules.
- Prefer referencing another Security Group rather than broad CIDR ranges where possible.

Example application security pattern:

```text
Internet clients
      |
      | HTTP : 80
      v
ALB Security Group
      |
      | TCP : 8000 allowed from ALB SG
      v
Application EC2 Security Group
```

The application instance should allow port 8000 from the ALB Security Group, rather than from `0.0.0.0/0`.

---

## 6. How the components work together

### Public internet request to a public resource

```text
Internet client
    |
    v
Internet Gateway
    |
    v
Public subnet route table
    |
    v
NACL (subnet traffic filter)
    |
    v
Security Group (resource traffic filter)
    |
    v
EC2 / public resource
```

This is a **conceptual path**, not a guarantee of the exact internal AWS packet-processing order.

### Private EC2 outbound internet request

```text
Private EC2
    |
    v
Private subnet route table
0.0.0.0/0 → NAT Gateway
    |
    v
NAT Gateway (public subnet)
    |
    v
Internet Gateway
    |
    v
Internet
```

The return traffic is associated with the outbound connection. NAT does not provide unsolicited inbound access to private EC2 instances.

---

## 7. VPC creation checklist

When creating a VPC manually or using **VPC and more**, verify:

- [ ] VPC CIDR is selected and does not overlap with networks you may connect later.
- [ ] DNS resolution and DNS hostnames are configured as needed.
- [ ] Subnets are placed in the intended AZs.
- [ ] Public subnet route table has `0.0.0.0/0 → IGW`.
- [ ] Private subnet route table has a NAT route only if outbound internet is needed.
- [ ] Each subnet has the correct route-table association.
- [ ] NACL associations and rules are understood.
- [ ] Security Groups follow least privilege.
- [ ] NAT Gateway and public IPv4 costs are considered.
- [ ] Unneeded billable resources are deleted after practice.

---

## 8. Common misconceptions

- **“IGW attached means all subnets are public.”** No. Subnet route table and public addressing matter.
- **“A private subnet cannot access the internet.”** It can have outbound access through NAT or other designed connectivity.
- **“NAT Gateway allows inbound internet connections.”** It is primarily for outbound connections initiated from private resources.
- **“Every subnet must have its own route table.”** No. Multiple subnets can share a route table.
- **“NACL is stateful.”** No. NACLs are stateless.
- **“Security Groups support explicit deny rules.”** No. Security Groups have allow rules only.
- **“A route table is a physical appliance.”** No. It is a set of routing rules associated with subnets.
- **“Private means no VPC communication.”** No. VPC local routes can connect subnet CIDRs, subject to security controls.

---

## 9. Official AWS VPC learning resources

Start with these official resources and follow them in order.

1. [Amazon VPC User Guide — What is Amazon VPC?](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
2. [Getting started with Amazon VPC](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html#getting-started-with-vpc)
3. [VPCs and subnets](https://docs.aws.amazon.com/vpc/latest/userguide/configure-your-vpc.html)
4. [Subnet basics](https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html)
5. [Route tables](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html)
6. [Internet Gateways](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html)
7. [NAT Gateways](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html)
8. [Network ACLs](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html)
9. [Security Groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)
10. [VPC Endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints.html)
11. [VPC DNS attributes](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-dns.html)
12. [VPC pricing](https://aws.amazon.com/vpc/pricing/)

---

## 10. Quick revision questions

1. What is a VPC, and why is it regional?
2. What is the relationship between a VPC CIDR and subnet CIDRs?
3. Why can a subnet exist in only one AZ?
4. What makes a subnet public?
5. What does the VPC `local` route do?
6. What is the difference between an IGW and a NAT Gateway?
7. Why does a NAT Gateway live in a public subnet?
8. What is the difference between a route table and a NACL?
9. Why are NACLs stateless but Security Groups stateful?
10. When would you use an S3 Gateway Endpoint instead of NAT?
11. What happens if a subnet is not explicitly associated with a route table?
12. Why should Security Groups follow least privilege?

---

## Final mental model

```text
VPC = Your isolated AWS network
CIDR = Address range
Subnet = A slice of the VPC in one AZ
Route table = Where traffic should go
IGW = Internet connectivity for appropriately configured public resources
NAT Gateway = Outbound internet access for private IPv4 workloads
NACL = Stateless subnet-level traffic filter
Security Group = Stateful resource/network-interface traffic filter
VPC Endpoint = Private connectivity to supported AWS services
```
