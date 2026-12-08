# IS355-GroupProject

# IS355 Networking and Cyber Security
## Fitness Center Network Design – Project Draft

**Author(s):** [Isabel Peguerp]  
**Project Status:** In Progress

---

## 1. Project Overview

The purpose of this project is to design a secure and reliable 
network for a fitness center. The network will support membership 
management, class bookings, payment processing, security cameras, 
keycard entry, and wireless internet access.

The main objective is to protect confidential member information 
while allowing staff and gym members to access the appropriate 
network resources.

## 2. Assumptions

- The fitness center operates from one location.
- Staff require access to membership records and class bookings.
- Staff and guests require separate wireless networks.
- Security cameras are connected to a network video recorder.
- The keycard entry system is connected to the internal network.
- Membership records are backed up regularly.
- Payments are processed through an external cloud service.

## 3. Network Requirements

The proposed network includes:

- Router/Firewall
- 24-Port Managed Network Switch
- Two Reception Computers
- Local Membership Server
- Backup Storage
- Staff Wi-Fi Access Point
- Guest Wi-Fi Access Point
- Two IP Security Cameras
- Network Video Recorder (NVR)
- Keycard Entry System
- Cloud Payment Service

## 4. Draft Network Diagram

The following diagram represents the proposed network design 
for the fitness center.

![Fitness Center Network Design](FitnessNetwork.png)

[View Editable Network Diagram](FitnessNetwork.drawio)

## 5. Network Design

The network is divided into four Virtual Local Area Networks 
(VLANs). Each VLAN is represented by a different color in the 
network diagram.

### VLAN 10 – Staff Network (Blue)

- Reception Computer 1
- Reception Computer 2
- Staff Wi-Fi Access Point

This network allows employees to manage memberships, class 
bookings, and payments.

### VLAN 20 – Server Network (Green)

- Local Membership Server
- Backup Storage

This network stores and protects confidential membership 
information, including names, contact details, membership 
records, and class bookings.

### VLAN 30 – Security Network (Purple)

- IP Security Camera 1
- IP Security Camera 2
- Network Video Recorder (NVR)
- Keycard Entry System

This network supports the physical security of the fitness 
center by monitoring activity and controlling member entry.

### VLAN 40 – Guest Network (Orange)

- Guest Wi-Fi Access Point
- Guest Smartphones
- Guest Laptops

This network provides internet access to gym members without 
allowing them to access confidential business information.

## 6. Network Design Decisions

| Component | Reason for Selection |
|---|---|
| Router/Firewall | Controls network traffic and prevents unauthorized access. |
| Managed Switch | Connects network devices and supports VLANs. |
| Separate VLANs | Improves network security and organization. |
| Local Server | Stores confidential membership information. |
| Backup Storage | Helps prevent permanent data loss. |
| Separate Guest Wi-Fi | Prevents guests from accessing internal resources. |
| Cloud Payment Service | Supports external payment processing. |

## 7. Proposed IP Address Allocation

| VLAN | Network | IP Subnet | Default Gateway |
|---|---|---|---|
| 10 | Staff | X.1.10.0/24 | X.1.10.1 |
| 20 | Server | X.1.20.0/24 | X.1.20.1 |
| 30 | Security | X.1.30.0/24 | X.1.30.1 |
| 40 | Guest | X.1.40.0/24 | X.1.40.1 |

**Subnet Mask:** 255.255.255.0

The IP addresses will be finalized using the last two digits 
of a group member's student ID.

## 8. Project Progress Journal

### Initial Network Design

During this stage of the project, I focused on identifying 
the equipment required for the fitness center and creating 
an initial network diagram using diagrams.net.

I organized the network into four separate VLANs based on 
the purpose of each device. I used different colors to 
distinguish the staff, server, security, and guest networks.

One challenge I encountered was determining how to connect 
each device to the network switch. I learned that wired 
devices should have individual connections to the switch, 
while guest devices connect wirelessly to an access point.

The network diagram is currently in the draft stage and 
will be updated as additional project requirements are 
completed.

## 9. Project Progress Checklist

- [x] Create GitHub repository
- [x] Identify network requirements
- [x] Select network equipment
- [x] Create initial network diagram
- [x] Organize devices into VLANs
- [ ] Finalize device connections
- [ ] Complete device labels
- [ ] Assign IP addresses
- [ ] Upload network diagram to GitHub
- [ ] Research hardware specifications
- [ ] Compare cloud service providers
- [ ] Compare backup strategies
- [ ] Conduct cybersecurity risk assessment
- [ ] Recommend security controls
- [ ] Complete project reflection

## 10. References

- IS355 Networking and Cyber Security Project Specification.
- [diagrams.net](https://app.diagrams.net/)
- [OpenAI ChatGPT](https://chatgpt.com/) – Assistance with 
  network design, VLAN organization, and project documentation.
