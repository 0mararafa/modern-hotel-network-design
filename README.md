# Modern Hotel Network Design

This project simulates a 3-floor hotel network using Cisco Packet Tracer, focusing on VLAN segmentation, dynamic routing, and secure remote access.

## 🏨 Overview
The network is designed for a hotel with 3 floors:
- 1st Floor: Reception, Store, Logistics
- 2nd Floor: Finance, HR, Sales
- 3rd Floor: IT, Admin

Each department is isolated using VLANs and has its own subnet.

## ⚙️ Technologies Used
- OSPF (Dynamic Routing)
- VLANs (Network Segmentation)
- Inter-VLAN Routing (Router-on-a-Stick)
- DHCP (Dynamic IP Assignment)
- SSH (Secure Remote Access)
- Port Security (Sticky MAC)

## 🌐 Network Design
- 3 routers connected via serial links:
  - 10.10.10.0/30
  - 10.10.10.4/30
  - 10.10.10.8/30
- Each floor has its own switch
- Wireless access for mobile devices
- Printers in each department

## 🔐 Security
- Port security configured on IT switch
- Only Test-PC allowed on Fa0/1
- Violation mode: shutdown

## 🧪 Testing
- Verified OSPF adjacency and routing
- Tested SSH access from Test-PC
- Ensured full connectivity between all VLANs

## 📸 Topology
![Topology](Modern Hotel Network Design.png)

## 📂 Files
- `hotel.pkt` → Full Packet Tracer project
- `Modern Hotel Network Design.png` → Network topology

## 📌 Notes
Open the `.pkt` file using Cisco Packet Tracer to explore the full configuration.
