 GREENSVILLE ACADEMY Enterprise Network Lab

This project demonstrates the design and configuration of a **secure and scalable High School enterprise network**.  
The network emulates a real-world educational institution with **segmentation, security,redundancy, cost efficiency and external connectivity**.  

It showcases my ability to handle **complex topologies** while applying best practices for enterprise networking.

---

Case Study Scenario

The school required a reliable and secure network supporting:
- **Computer Labs** (students)  
- **Library Systems** (research & resources)  
- **Administration Department** (staff and management)  
- **External Internet Connectivity** (through an ISP router)  

The design ensures:  
✔️ **Segmentation** via VLANs  
✔️ **Secure inter-VLAN communication** through router-on-a-stick (ROAS)  
✔️ **Scalability** with trunking between access and core switches  
✔️ **Redundancy readiness** for future WAN expansion  

---

 Topology Overview

- **Access Layer:** Cisco Catalyst 2960 (VLAN assignment for end devices)  
- **Distribution/Core Layer:** Cisco Catalyst 3560 (trunking, VLAN handling, interconnection)  
- **Edge Router:** Cisco 2911 (sub-interfaces, MD5 authentication, and default routing towards ISP)  
- **ISP Cloud:** External connection simulating internet access  

---

## 🔑 Technologies Implemented
- **VLAN Segmentation** (Student Lab, Library, Administration, Faculty)  
- **Trunk Links** between Access & Core switches  
- **Router-on-a-Stick (ROAS)** on Cisco 2911 with **sub-interfaces per VLAN**  
- **MD5 Authentication** for routing protocol security  
- **Default Route** to ISP for outbound traffic  
- **IP Subnetting (/26 networks)** for efficient address allocation  


 IP Addressing Scheme
| VLAN | Department       | Subnet        | Example Host |
|------|-----------------|---------------|--------------|
| 10   | Computer Lab    | 10.0.0.0/26   | 10.0.0.2     |
| 20   | Administration  | 10.0.0.64/26  | 10.0.0.66    |
| 30   | Library         | 10.0.0.128/26 | 10.0.0.130   |
| 40   | Faculty/Extra   | 10.0.0.192/26 | 10.0.0.194   |

---

## 🚀 Key Highlights
- Designed with **scalability and modularity** (ready for WAN and multi-campus expansion).  
- Secured control plane with **MD5 encrypted routing sessions**.  
- Used **trunking and sub-interfaces** to reduce hardware costs while maintaining segmentation.  
- Integrated **default static routing** for seamless internet access.  

---

 📂 Files in this Repository
- **README.md** → Project documentation (this file)  
- **commands.txt** → Raw Cisco IOS configuration commands  

---

## ✨ Why This Project Matters

This lab demonstrates my **practical skills** in:  
- Enterprise-level Cisco configurations  
- VLANs and Inter-VLAN routing  
- Routing security best practices  
- Designing scalable topologies  

It proves I can take **real business requirements** and translate them into **robust technical solutions**.  

---

👤 **Author:** - Bradley Giovanni  

 *Aspiring Network Engineer | Network Administrator | NOC Technician

 EMAIL - giovanniibradley@gmail.com


 [![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/bradley-giovanniii293) 
