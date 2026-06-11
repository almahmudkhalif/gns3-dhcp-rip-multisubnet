# gns3 dhcp rip multisubnet

A hands-on GNS3 network lab demonstrating DHCP configuration across two subnets using Cisco IOS routers, with RIP v2 for dynamic routing and VPCS nodes as end devices.

---

## Topology

![Topology Overview](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/f9wwk4o8gopp8ti50zv2.png)

| Device | Interface | IP Address | Role |
|--------|-----------|------------|------|
| R1 | fa0/0 | 192.168.0.1/24 | Gateway for PC1 & PC2 |
| R1 | fa2/0 | 192.168.2.1/24 | Link to R2 |
| R2 | fa0/0 | 192.168.2.2/24 | Link to R1 |
| R2 | fa2/0 | 192.168.1.1/24 | Gateway for PC3 & PC4 |
| PC1–PC2 | e0 | DHCP (192.168.0.x) | End devices on left LAN |
| PC3–PC4 | e0 | DHCP (192.168.1.x) | End devices on right LAN |

---

## What This Covers

- Static IP assignment on router interfaces
- DHCP pool configuration on Cisco IOS routers
- RIP version 2 for inter-subnet routing
- VPCS `ip dhcp` command and DDORA handshake
- Cross-subnet ping verification (PC1 → PC4, PC3 → PC2)

---

## Step 1 — R1 Interface Configuration

```
R1(config)# interface fa0/0
R1(config-if)# ip address 192.168.0.1 255.255.255.0
R1(config-if)# no shutdown

R1(config)# interface fa2/0
R1(config-if)# ip address 192.168.2.1 255.255.255.0
R1(config-if)# no shutdown
```

![R1 Interface Config](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/9jyvlobkvne6ocmjnb4v.png)

---

## Step 2 — R2 Interface Configuration

```
R2(config)# interface fa0/0
R2(config-if)# ip address 192.168.2.2 255.255.255.0
R2(config-if)# no shutdown

R2(config)# interface fa2/0
R2(config-if)# ip address 192.168.1.1 255.255.255.0
R2(config-if)# no shutdown
```

![R2 Interface Config](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/yg7zwo72r5ij3fujw43k.png)

---

## Step 3 — RIP Configuration on R1

```
R1(config)# router rip
R1(config-router)# version 2
R1(config-router)# network 192.168.0.0
R1(config-router)# network 192.168.2.0
R1(config-router)# no auto-summary
```

![R1 RIP Config](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/11zrygce7knea7zs673u.png)

---

## Step 4 — RIP Configuration on R2

```
R2(config)# router rip
R2(config-router)# version 2
R2(config-router)# network 192.168.1.0
R2(config-router)# network 192.168.2.0
R2(config-router)# no auto-summary
```

![R2 RIP Config](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/f4n4nb00vlpz5k1fhmlh.png)

---

## Step 5 — Routing Tables

```
R1# show ip route
R2# show ip route
```

![R1 Routing Table](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/hv4zzdcj93yriainkonw.png)

![R2 Routing Table](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/gr9qfwar9uiiowuhud1v.png)

---

## Step 6 — DHCP Pool on R1

```
R1(config)# ip dhcp pool SUBNET1
R1(dhcp-config)# network 192.168.0.0 255.255.255.0
R1(dhcp-config)# default-router 192.168.0.1
R1(dhcp-config)# dns-server 8.8.8.8

R1(config)# ip dhcp excluded-address 192.168.0.1
```

![R1 DHCP Config](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/4w6lhm241lobbe34amhz.png)

---

## Step 7 — DHCP Pool on R2

```
R2(config)# ip dhcp pool SUBNET2
R2(dhcp-config)# network 192.168.1.0 255.255.255.0
R2(dhcp-config)# default-router 192.168.1.1
R2(dhcp-config)# dns-server 8.8.8.8

R2(config)# ip dhcp excluded-address 192.168.1.1
```

![R2 DHCP Config](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/bvw319g3wau4kch4p4iw.png)

---

## Step 8 — PCs Request IP via DHCP

```
PC1> ip dhcp
PC2> ip dhcp
PC3> ip dhcp
PC4> ip dhcp
```

![PC1 DHCP](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/yxff7up5pjhr47800p2r.png)

![PC2 DHCP](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/xhzeref5x1gvmcbkt68v.png)

![PC3 DHCP](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/heyd0pcdv9umz2pm9y3j.png)

![PC4 DHCP](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/92946h3fye04q3dpnl70.png)

---

## Step 9 — Ping Tests

**PC1 → PC4 (cross-subnet):**

```
PC1> ping 192.168.1.3
```

![Ping PC4 from PC1](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/lnkt3bgjkx3ya6frpozh.png)

**PC3 → PC2 (reverse direction):**

```
PC3> ping 192.168.0.3
```

![Ping PC2 from PC3](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/2yampzjzasupn7w00e52.png)

---

## Verification Checklist

| Check | Command | Expected Result |
|-------|---------|----------------|
| Interface status | `show ip int br` | All active interfaces `up/up` |
| RIP routes | `show ip route` | `R` entries for remote subnets |
| DHCP leases | `show ip dhcp binding` | MAC-to-IP entries for all PCs |
| PC IP assignment | `ip dhcp` on VPCS | `DDORA IP x.x.x.x/24` response |
| Cross-subnet ping | `ping <remote IP>` | Replies with TTL=62 |

---

## Key Takeaways

- `no auto-summary` is required in RIP v2 to avoid classful summarization issues
- Always use `ip dhcp excluded-address` to protect gateway IPs from being assigned to PCs
- Wait 30–60 seconds after configuring RIP before testing — convergence takes time
- `DDORA` in VPCS confirms a successful full DHCP handshake (Discover → Offer → Request → Acknowledge)
- TTL=62 on a ping confirms the packet passed through exactly two routers

---

## Tools Used

- GNS3 (network emulator)
- Cisco IOS routers (c3725 or equivalent)
- VPCS (Virtual PC Simulator)
- Solar-PuTTY (terminal client)

---

## 📖 Full Article

Read the full step-by-step writeup on Dev.to:
[How I Built a Multi-Router DHCP Network in GNS3 with RIP Routing](https://dev.to/almahmudkhalif/lab-task-6-how-i-built-a-multi-router-dhcp-network-in-gns3-with-rip-routing-23c5)

---

## 🌐 Connect With Me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?logo=linkedin)](https://www.linkedin.com/in/almahmudkhalif/)
[![Dev.to](https://img.shields.io/badge/Dev.to-Articles-black?logo=devdotto)](https://dev.to/almahmudkhalif/)
