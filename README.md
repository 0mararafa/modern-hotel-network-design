# 🏨 Modern Hotel Network Design

This project simulates a **3-floor hotel enterprise network** using Cisco Packet Tracer.  
It focuses on **network segmentation, dynamic routing, security, and scalability**.

---

## 📌 Project Overview

The hotel consists of three floors, each containing multiple departments:

- **1st Floor:** Reception, Store, Logistics  
- **2nd Floor:** Finance, HR, Sales/Marketing  
- **3rd Floor:** IT, Admin  

Each department is isolated using VLANs with dedicated subnets and full interconnectivity.

---

## 🧩 Network Architecture

- 3 Routers interconnected using **serial links**
- **OSPF (Area 0)** for dynamic routing
- **Router-on-a-Stick** for inter-VLAN routing
- One **access switch per floor**
- Wireless connectivity for laptops and mobile devices
- Printers available in each department

---

## 📊 VLAN Table

| Floor | Department        | VLAN ID | Subnet            | Default Gateway   |
|------|------------------|--------|-------------------|-------------------|
| 1st  | Reception         | 80     | 192.168.8.0/24    | 192.168.8.1       |
| 1st  | Store             | 70     | 192.168.7.0/24    | 192.168.7.1       |
| 1st  | Logistics         | 60     | 192.168.6.0/24    | 192.168.6.1       |
| 2nd  | Finance           | 50     | 192.168.5.0/24    | 192.168.5.1       |
| 2nd  | HR                | 40     | 192.168.4.0/24    | 192.168.4.1       |
| 2nd  | Sales/Marketing   | 30     | 192.168.3.0/24    | 192.168.3.1       |
| 3rd  | Admin             | 20     | 192.168.2.0/24    | 192.168.2.1       |
| 3rd  | IT                | 10     | 192.168.1.0/24    | 192.168.1.1       |

---

## 🌐 IP Addressing Summary

### Inter-Router Links (/30)

| Link            | Network        | Devices                |
|----------------|---------------|------------------------|
| F2-R ↔ F3-R     | 10.10.10.0/30 | .1 (F2-R), .2 (F3-R)   |
| F3-R ↔ F1-R     | 10.10.10.4/30 | .5 (F3-R), .6 (F1-R)   |
| F2-R ↔ F1-R     | 10.10.10.8/30 | .9 (F1-R), .10 (F2-R)  |

---

### VLAN Gateway Design

- Each VLAN uses `.1` as the default gateway  
- Gateways are configured on router subinterfaces  

---

### DHCP Configuration

- Each router acts as a **DHCP server**
- Devices receive IP addresses dynamically
- Default gateway and DNS are assigned automatically

---

## ⚙️ Key Features

- ✔ VLAN segmentation per department  
- ✔ Inter-VLAN routing (Router-on-a-Stick)  
- ✔ OSPF dynamic routing  
- ✔ DHCP for automatic IP assignment  
- ✔ Full network connectivity between all devices  
- ✔ Wireless access integration  

---

## 🔐 Security Implementation

- **SSH configured** on all routers for secure remote access  
- **Port Security (Sticky MAC)** on IT switch:
  - Only **Test-PC** allowed on Fa0/1  
  - Violation mode: **Shutdown**  

---

## 🧪 Testing & Validation

- Verified **OSPF neighbor adjacency**  
- Checked routing tables and path selection  
- Tested **SSH remote login** from Test-PC  
- Confirmed communication between all VLANs  
- Validated DHCP address assignment  

---

## 📸 Network Topology

![Topology](Modern Hotel Network Design.png)

---

## 📂 Project Files

- `hotel.pkt` → Full Cisco Packet Tracer project  
- `Modern Hotel Network Design.png` → Network topology diagram  

---

## 📌 Notes

- Open the `.pkt` file using **Cisco Packet Tracer**  
- The design supports scalability and can be extended easily  
- Loopback interfaces are recommended for stable management access  

---

## 🚀 Key Takeaways

- Designed a scalable multi-floor enterprise network  
- Implemented VLAN segmentation and inter-VLAN routing  
- Configured OSPF in a multi-path topology  
- Applied basic network security using port security and SSH  
- Gained hands-on experience with real-world network design concepts  

---

## 🔗 Author

**Omar Arafa**  
Network Security Engineer
