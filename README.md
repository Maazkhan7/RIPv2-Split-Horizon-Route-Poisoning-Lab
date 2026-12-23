# 🌐RIPv2 – Split Horizon & Route Poisoning Lab

![Cisco](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![RIP](https://img.shields.io/badge/Protocol-RIPv2-orange?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-CCNA-blue?style=for-the-badge)

> A hands-on Cisco Packet Tracer lab exploring two of RIP's core loop-prevention and convergence mechanisms — **Split Horizon** and **Route Poisoning** — using live `debug ip rip` captures and routing table analysis.

---

## 📖 Overview

This lab builds on a 3-router RIPv2 topology to demonstrate **how a distance-vector routing protocol detects and reacts to a network failure**. A LAN subnet is deliberately withdrawn from RIP on one router, and the resulting behavior is traced in real time — from the poisoned advertisement (metric 16 = infinity) all the way to full network convergence.

**Goals of this lab:**
- Understand and observe **Split Horizon** behavior on serial links
- Simulate a network failure and observe **Route Poisoning**
- Analyze RIPv2 debug output to understand update, build, and receive events
- Confirm convergence by validating the routing table before and after the failure

---

## 🗺️ Network Topology

![Network topology](images/topology.png)

```
                    10.1.1.0/24              20.1.1.0/24
   [PC-PT]        S0/0/0        S0/0/0   S0/0/1        S0/0/1        [PC-PT]
   192.168.1.2 ─┐                                                  ┌─ 192.168.2.2
   192.168.1.3 ─┼─[Switch0]──[  R1  ]══════════[  R2  ]══════════[  R3  ]──[Switch2]─┼─ 192.168.2.3
   192.168.1.4 ─┘   Gi0/0      2911              2911              2911     Gi0/0    └─ 192.168.2.4
                192.168.1.1/24                                  192.168.2.1/24
                     (LAN1)                                          (LAN2)

   Routing Protocol : RIPv2 (no auto-summary)
   R1 <--S0/0/0--> R2 <--S0/0/1--> R3
```

| Device | Role                          |
|--------|-------------------------------|
| R1     | Edge router – LAN1 (192.168.1.0/24) |
| R2     | Core/transit router – no LAN, pure routing |
| R3     | Edge router – LAN2 (192.168.2.0/24) |

---

## 🧾 IP Addressing Table

| Device | Interface | IP Address     | Subnet Mask       | Connected To     |
|--------|-----------|----------------|--------------------|------------------|
| R1     | Gi0/0     | 192.168.1.1    | 255.255.255.0      | Switch0 (LAN1)   |
| R1     | S0/0/0    | 10.1.1.1       | 255.255.255.0      | R2 (S0/0/0)      |
| R2     | S0/0/0    | 10.1.1.2       | 255.255.255.0      | R1 (S0/0/0)      |
| R2     | S0/0/1    | 20.1.1.1       | 255.255.255.0      | R3 (S0/0/1)      |
| R3     | S0/0/1    | 20.1.1.2       | 255.255.255.0      | R2 (S0/0/1)      |
| R3     | Gi0/0     | 192.168.2.1    | 255.255.255.0      | Switch2 (LAN2)   |
| PC1–3  | NIC       | 192.168.1.2–4  | 255.255.255.0      | DHCP via R1      |
| PC4–6  | NIC       | 192.168.2.2–4  | 255.255.255.0      | DHCP via R3      |

---

## ⚙️ Full CLI Configuration

### 🔹 Router R1
```
Router(config)#hostname R1
R1(config)#interface serial 0/0/0
R1(config-if)#clock rate 64000
R1(config-if)#ip address 10.1.1.1 255.255.255.0
R1(config-if)#no shutdown

R1(config)#interface gigabitEthernet 0/0
R1(config-if)#ip address 192.168.1.1 255.255.255.0
R1(config-if)#no shutdown

R1(config)#ip dhcp pool 192.168.1.1
R1(dhcp-config)#network 192.168.1.0 255.255.255.0
R1(dhcp-config)#default-router 192.168.1.1
R1(dhcp-config)#dns-server 8.8.8.8

R1(config)#router rip
R1(config-router)#version 2
R1(config-router)#no auto-summary
R1(config-router)#network 192.168.1.0
R1(config-router)#network 10.1.1.0
```

### 🔹 Router R2 (Core)
```
Router(config)#hostname R2
R2(config)#interface serial 0/0/0
R2(config-if)#ip address 10.1.1.2 255.255.255.0

R2(config)#interface serial 0/0/1
R2(config-if)#clock rate 64000
R2(config-if)#ip address 20.1.1.1 255.255.255.0

R2(config)#router rip
R2(config-router)#version 2
R2(config-router)#no auto-summary
R2(config-router)#network 10.1.1.0
R2(config-router)#network 20.1.1.0
```

### 🔹 Router R3
```
Router(config)#hostname R3
R3(config)#interface serial 0/0/1
R3(config-if)#ip address 20.1.1.2 255.255.255.0
R3(config-if)#no shutdown

R3(config)#interface gigabitEthernet 0/0
R3(config-if)#ip address 192.168.2.1 255.255.255.0

R3(config)#ip dhcp pool 192.168.2.0
R3(dhcp-config)#network 192.168.2.0 255.255.255.0
R3(dhcp-config)#default-router 192.168.2.1
R3(dhcp-config)#dns-server 8.8.8.8

R3(config)#router rip
R3(config-router)#version 2
R3(config-router)#no auto-summary
R3(config-router)#network 20.1.1.0
R3(config-router)#network 192.168.2.0
```

---

## 🔍 Verification & Debug Analysis

### 1️⃣ Baseline routing table on R1 — before failure
```
R1#show ip route
     10.1.1.0/24 is directly connected, Serial0/0/0
R    20.1.1.0/24 [120/1] via 10.1.1.2, Serial0/0/0
     192.168.1.0/24 is directly connected, GigabitEthernet0/0
R    192.168.2.0/24 [120/2] via 10.1.1.2, Serial0/0/0
```
Both remote networks (`20.1.1.0/24` and `192.168.2.0/24`) are learned via RIP with correct hop counts (1 and 2 respectively).

### 2️⃣ Split Horizon in action
```
RIP: sending v2 update to 224.0.0.9 via Serial0/0/0 (10.1.1.1)
RIP: build update entries
     192.168.1.0/24 via 0.0.0.0, metric 1, tag 0
RIP: received v2 update from 10.1.1.2 on Serial0/0/0
     20.1.1.0/24 via 0.0.0.0 in 1 hops
     192.168.2.0/24 via 0.0.0.0 in 2 hops
```
> **Observation:** Out of Serial0/0/0, R1 only advertises `192.168.1.0/24` — its own directly connected LAN. It does **not** re-advertise `20.1.1.0/24` or `192.168.2.0/24` back out the same interface it learned them from. This is **Split Horizon**, preventing routing loops between R1 and R2.

### 3️⃣ Simulating a failure — removing the LAN network on R3
```
R3#configure terminal
R3(config)#router rip
R3(config-router)#no network 192.168.2.0
```
> This withdraws `192.168.2.0/24` from RIP on R3, simulating a downed LAN/interface.

### 4️⃣ Route Poisoning propagation
```
RIP: received v2 update from 10.1.1.2 on Serial0/0/0
     20.1.1.0/24 via 0.0.0.0 in 1 hops
     192.168.2.0/24 via 0.0.0.0 in 16 hops   ← poisoned (infinity metric)
```
```
R1#show ip route
R    192.168.2.0/24 is possibly down, routing via 10.1.1.2, Serial0/0/0
```
> **Observation:** RIP marks the dead route with a metric of **16 (infinity)** instead of silently dropping it, and floods this poisoned update to all neighbors. This is **Route Poisoning** — it speeds up convergence by explicitly telling neighbors "this route is unreachable" instead of waiting for it to time out silently.

### 5️⃣ Final convergence — route purged
```
R1#show ip route
     10.1.1.0/24 is directly connected, Serial0/0/0
R    20.1.1.0/24 [120/1] via 10.1.1.2, Serial0/0/0
     192.168.1.0/24 is directly connected, GigabitEthernet0/0
```
> `192.168.2.0/24` is completely removed from R1's routing table — confirming the network has fully converged after the poisoned route aged out (holddown/flush timers expired).

---

## 🎯 Key Learnings

- **Split Horizon** stops a router from advertising a route back out the same interface it was learned on — the primary defense against two-router routing loops.
- **Route Poisoning** actively marks a failed route as unreachable (metric 16 for RIP) rather than waiting for silent timeout, dramatically speeding up network-wide convergence.
- `debug ip rip` is an essential tool for visualizing exactly what a distance-vector protocol advertises, receives, and suppresses per interface.
- RIP's 16-hop limit doubles as its "infinity" metric — the mechanism that makes poisoning possible.
- Manually removing a `network` statement is a safe, repeatable way to simulate a LAN/link failure in a lab environment without physically shutting down interfaces.

---

## ✅ Outcomes

- Built and verified a fully functional 3-router RIPv2 network with DHCP-served LANs
- Captured and interpreted live RIP debug output for update, build, and poisoning events
- Demonstrated practical understanding of two key CCNA-level distance-vector concepts
- Added another fully documented project to my Cisco Packet Tracer lab portfolio

---

## 🛠️ Tools Used

- Cisco Packet Tracer
- Cisco IOS (RIPv2)
- `debug ip rip`, `show ip route`, `show ip protocols`

---

## 📸 Screenshots

**R1 IP route**

![R1 IP route](images/01-r1-ip-route.png)

**R1 IP route**

![R1 IP route](images/02-r1-ip-route.png)

**R3 IP protocols**

![R3 IP protocols](images/03-r3-ip-protocols.png)

**R1 IP route**

![R1 IP route](images/04-r1-ip-route.png)

**R1 IP route**

![R1 IP route](images/05-r1-ip-route.png)

---

## 👤 Author

**Maaz Khan**
CCNA Certified | Network & NOC Engineer
📍 Lower Dir, KPK, Pakistan
🔗 [LinkedIn](https://www.linkedin.com/in/maazkhanms) · [GitHub](https://github.com/maazkhanms)

---

⭐ If you found this lab useful, consider starring the repo — more RIP, OSPF, EIGRP, IPv6, and security labs coming in this series!
