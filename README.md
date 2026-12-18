# University Academic & Residential Network (Cisco Packet Tracer)

A scalable, segmented, and fault-tolerant university campus network designed and implemented in **Cisco Packet Tracer** for the **Computer Networking Sessional (NEM 482)** course.

---

## Course & Team Details
- **Course:** Computer Networking Sessional (NEM 482)
- **Instructor:** Saurav Chandra Das, Lecturer
- **Group:** RANDOM 385
- **Team Members:**
  - Nafisa Akter (2401014)
  - Md. Shafin Ahmed (2401003)
  - Konika Sarker (2401044)

---

## What It Is & How It Works
This project simulates a real-world university campus where Academic labs (CSE, EEE), Administration offices, Campus Servers, and Residential/Staff Wi-Fi all operate on one interconnected network:
- **Optimized IP Addressing (VLSM):** Uses the `10.10.0.0/23` base block divided into `/26`, `/27`, `/28`, and `/30` subnets to eliminate IP wastage.
- **Traffic Isolation (VLANs):** Separates departments across 6 VLANs using IEEE 802.1Q trunking and Router-on-a-Stick subinterfaces.
- **High Availability (OSPFv2):** Three core/distribution routers (`R1`, `R2`, `R3`) form a triangle topology running OSPFv2 (Area 0). If a primary link fails, traffic automatically reroutes via the backup path (`3 hops` → `4 hops`).
- **Department Security (ACL & WPA2):** Secures wireless access with WPA2-PSK and enforces an inbound Extended ACL (`STUDENT_RESTRICTION`) on `R3` to block Student Wi-Fi users from accessing Admin PCs while allowing access to campus servers.
- **Network Services (DHCP, DNS, HTTP):** Automatically assigns IP addresses via router-based DHCP pools and hosts a custom University Portal accessible via `http://www.university.local`.

---

## VLSM IPv4 Addressing Plan (`10.10.0.0/23`)

| Subnet / Link | VLAN / Interface | Network Address | Mask | Default Gateway | Allocation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Student Wi-Fi** | VLAN 40 (`R3 Gi0/0.40`) | `10.10.0.0` | `/26` (`255.255.255.192`) | `10.10.0.1` | DHCP (`10.10.0.6 – .62`) |
| **CSE Department** | VLAN 10 (`R2 Gi0/0.10`) | `10.10.0.64` | `/27` (`255.255.255.224`) | `10.10.0.65` | DHCP (`10.10.0.70 – .94`) |
| **EEE Department** | VLAN 20 (`R2 Gi0/0.20`) | `10.10.0.96` | `/27` (`255.255.255.224`) | `10.10.0.97` | DHCP (`10.10.0.102 – .126`) |
| **Administration** | VLAN 30 (`R1 Gi0/0.30`) | `10.10.0.128` | `/28` (`255.255.255.240`) | `10.10.0.129` | DHCP (`10.10.0.133 – .142`) |
| **Staff Wi-Fi** | VLAN 50 (`R3 Gi0/0.50`) | `10.10.0.144` | `/28` (`255.255.255.240`) | `10.10.0.145` | DHCP (`10.10.0.150 – .158`) |
| **Campus Servers** | VLAN 60 (`R1 Gi0/0.60`) | `10.10.0.160` | `/28` (`255.255.255.240`) | `10.10.0.161` | Static (`.162` DNS, `.163` HTTP) |
| **WAN: R1 – R2** | `R1 Gi0/1` ↔ `R2 Gi0/1` | `10.10.1.0` | `/30` (`255.255.255.252`) | Point-to-Point | Static (`R1: .1`, `R2: .2`) |
| **WAN: R2 – R3** | `R2 Gi0/2` ↔ `R3 Gi0/2` | `10.10.1.4` | `/30` (`255.255.255.252`) | Point-to-Point | Static (`R2: .5`, `R3: .6`) |
| **WAN: R1 – R3** | `R1 Gi0/2` ↔ `R3 Gi0/1` | `10.10.1.8` | `/30` (`255.255.255.252`) | Point-to-Point | Static (`R1: .9`, `R3: .10`) |

---

## Network Topology & Verification
*(Add your uploaded screenshots here using Markdown image syntax, e.g.:)*
- `![Full Topology](topology.png)`
- `![University Portal](portal.png)`

---

## How to Run Locally
1. Download `University_Network_project.pkt` from this repository.
2. Open it using **Cisco Packet Tracer** (v8.2+ or v9.0+).
3. Verify DHCP on `CSE-PC1` and `Student_Laptop1` via `ipconfig`.
4. Test DNS/HTTP by visiting `http://www.university.local` from any client browser.
5. Test ACL security on `Student_Laptop1`:
   - `ping 10.10.0.133` → Blocked (`Destination host unreachable`)
   - `ping 10.10.0.163` → Permitted (`Reply`)
6. Test OSPF failover by shutting down `R2 GigabitEthernet0/1` and running `tracert 10.10.0.163` from `CSE-PC1`.
