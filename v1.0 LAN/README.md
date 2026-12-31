# v1.0 – Campus LAN & VLAN Segmentation

## 1. Objective
Build a segmented HQ LAN with separate subnets for Management, Users, and Servers, connected via 802.1Q trunking and Router-on-a-Stick.

## 2. Topology Diagram
![v1.0 Topology](./diagrams/v1-topology.png)

## 3. IP Addressing & VLAN Plan
| VLAN ID | Name | Subnet | Default Gateway | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| 10 | MGMT | 10.10.10.0/24 | 10.10.10.1 | Switch/Router management |
| 20 | USERS | 10.10.20.0/24 | 10.10.20.1 | Windows/Linux endpoints |
| 30 | SERVERS | 10.10.30.0/24 | 10.10.30.1 | Internal services |

## 4. Device Configurations
* [R1 Running Config](./configs/R1.txt)
* [SW1 Running Config](./configs/SW1.txt)

## 5. Verification & Testing
* **Inter-VLAN Routing:** Verified ping from VLAN 20 Windows host (`10.10.20.10`) to VLAN 30 server (`10.10.30.10`).
* **Trunking:** Confirmed `show interfaces trunk` shows VLANs 10, 20, 30 forwarding on `Gi0/0`.
* *(Include 1–2 short CLI output code blocks or a Wireshark screenshot here.)*

## 6. Troubleshooting Log
* **Issue:** Windows VM on VLAN 20 could not ping the gateway (`10.10.20.1`).
* **Root Cause:** Native VLAN mismatch between SW1 trunk port and R1 subinterface.
* **Fix:** Aligned native VLAN on both ends and verified ARP resolution via Wireshark.
