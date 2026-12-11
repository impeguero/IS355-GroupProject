
# Fitness Center Network Design

## 1. Introduction

The purpose of this network design is to create a secure and reliable network for a small fitness center. The fitness center relies on technology to manage memberships, process payments, monitor security cameras, control access to the building, and provide wireless internet access to employees and members.

When designing the network, I wanted to make sure that employees could complete their daily responsibilities while protecting confidential membership information. I also wanted to make sure that members could access the guest Wi-Fi without having access to the fitness center's internal systems.

## 2. Network Assumptions

When developing the network design, I made the following assumptions:

- The fitness center operates in one building.
- The fitness center has two reception computers.
- Employees use the reception computers to manage memberships and class bookings.
- Membership records are stored on a local server.
- The fitness center provides separate Wi-Fi networks for employees and guests.
- Two IP security cameras are used to monitor the building.
- Security camera recordings are stored on a network video recorder.
- Members use a keycard system to enter the fitness center.
- Membership payments are processed through a third-party cloud payment service.
- A cloud web server hosts the fitness center's public website.
- Important information is backed up locally and to an encrypted cloud backup server.
- The fitness center has a reliable internet connection.
- Only authorized employees should have access to confidential membership information.

These assumptions helped me determine which devices and security features should be included in the network.

## 3. Network Requirements

### Functional Requirements

The network must allow the fitness center to:

- Manage membership records and class bookings.
- Process membership payments through a cloud payment service.
- Provide internet access to employees and guests.
- Monitor and record security camera footage.
- Control access to the building through a keycard entry system.
- Host a public website containing information about the fitness center.
- Store and recover important business information.
- Allow authorized devices to communicate with each other.

### Security Requirements

The network must also:

- Protect confidential membership information.
- Prevent guests from accessing internal network resources.
- Restrict access to security cameras and recordings.
- Protect employee and administrator accounts.
- Prevent unauthorized access to the membership server.
- Maintain secure backups of important information.
- Reduce the chances of network interruptions and cyberattacks.

## 4. Network Diagram

The following diagram represents the proposed network design for the fitness center.

![Fitness Center Network Design](images/NetworkDesign.png)

[Download the editable network diagram](NetworkDesign.drawio)

## 5. Network Design Explanation

I decided to use a star network topology because it allows the different devices to connect through a central network switch. This makes the network easier to organize, manage, and troubleshoot.

The router connects the fitness center's local network to the internet. The firewall helps control the traffic entering and leaving the network and prevents unauthorized connections.

The managed switch connects the different devices within the fitness center. I selected a managed switch because it supports VLANs, which allows different groups of devices to be separated.

Instead of placing every device on the same network, I separated the network into four VLANs based on the purpose of each device.

This helps improve security because not every device needs access to the same information or resources.

## 6. Virtual Local Area Networks (VLANs)

### VLAN 10 - Staff Network

The staff VLAN contains:

- Reception Computer 1
- Reception Computer 2
- Staff Wireless Access Point

This network is used by employees to manage memberships, schedule classes, process payments, and complete other daily responsibilities.

Employees should be able to access the membership server and cloud payment service when necessary. However, employees should only have access to the information and systems needed for their jobs.

### VLAN 20 - Server Network

The server VLAN contains:

- Local Membership Server
- Local Backup Storage

The membership server stores confidential information, including member names, contact information, membership records, and class bookings.

The backup storage device maintains copies of important information in case the membership server experiences equipment failure, accidental deletion, or a cybersecurity incident.

I decided to place these devices in a separate VLAN because they contain some of the most important information within the fitness center.

Access to this VLAN should be limited to authorized employees and administrators.

### VLAN 30 - Security Network

The security VLAN contains:

- IP Security Camera 1
- IP Security Camera 2
- Network Video Recorder (NVR)
- Keycard Entry System

The security cameras are used to monitor activity within the fitness center. The network video recorder stores footage collected by the cameras.

The keycard entry system controls access to the building and helps prevent unauthorized individuals from entering.

I placed these devices in a separate VLAN because security footage and building access systems should not be available to everyone connected to the network.

### VLAN 40 - Guest Network

The guest VLAN contains:

- Guest Wireless Access Point
- Guest Devices

This network provides wireless internet access to members and visitors.

Guest devices may include smartphones, laptops, tablets, and other personal devices.

The guest network should only provide access to the internet. Guests should not be able to access membership records, reception computers, security cameras, or other internal resources.

I decided to separate the guest network because the fitness center cannot control the security of every personal device that connects to its Wi-Fi.

## 7. VLAN Summary

| VLAN | Network Name | Devices | Purpose |
|---|---|---|---|
| 10 | Staff | Reception computers and staff access point | Daily employee operations |
| 20 | Servers | Membership server and backup storage | Store and protect important information |
| 30 | Security | Cameras, NVR, and keycard system | Physical security and monitoring |
| 40 | Guest | Guest access point and personal devices | Internet access for members and visitors |

## 8. Cloud Services

### Cloud Payment Service

The fitness center will use a third-party cloud payment service to process membership payments.

Using an external payment service reduces the need for the fitness center to store sensitive payment card information on its local membership server.

Employees will access the payment service through a secure internet connection.

### Cloud Web Server

The cloud web server will host the fitness center's public website.

The website will provide information about:

- Membership options
- Class schedules
- Operating hours
- Fitness center services
- Contact information

I selected a Linux operating system for the cloud web server because Linux is commonly used for web hosting and can help reduce operating system licensing costs.

Hosting the website in the cloud also allows the fitness center to keep its public website separate from its internal membership server.

### Encrypted Cloud Backup Server

The cloud backup server will store encrypted copies of important membership information and business records.

Information will be encrypted before being uploaded to the cloud to reduce the chances of unauthorized individuals accessing confidential information.

Having an additional backup outside of the building will help the fitness center recover its information if its local equipment is damaged, stolen, or affected by ransomware.

Additional information about cloud services and pricing can be found in the [Cloud Services](CloudServices.md) section.

## 9. IP Address Allocation

Each VLAN will have its own IP address range using a /24 subnet.

A /24 subnet uses the subnet mask 255.255.255.0 and provides 254 usable IP addresses. This provides enough addresses for the fitness center's current devices while allowing room for future growth.

Following the project requirements, the first octet of the IP addresses will be based on the last two digits of my student ID.

| VLAN | Network Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| Staff | 28.1.10.0/24 | 255.255.255.0 | 28.1.10.1 |
| Servers | 28.1.20.0/24 | 255.255.255.0 | 28.1.20.1 |
| Security | 28.1.30.0/24 | 255.255.255.0 | 28.1.30.1 |
| Guest | 28.1.40.0/24 | 255.255.255.0 | 28.1.40.1 |

### Device IP Address Allocation

| Device | VLAN | IP Address | Address Type |
|---|---|---|---|
| Reception Computer 1 | 10 | 28.1.10.10 | Static |
| Reception Computer 2 | 10 | 28.1.10.11 | Static |
| Staff Wireless Access Point | 10 | 28.1.10.2 | Static |
| Membership Server | 20 | 28.1.20.10 | Static |
| Backup Storage | 20 | 28.1.20.11 | Static |
| IP Security Camera 1 | 30 | 28.1.30.10 | Static |
| IP Security Camera 2 | 30 | 28.1.30.11 | Static |
| Network Video Recorder | 30 | 28.1.30.12 | Static |
| Keycard Entry System | 30 | 28.1.30.13 | Static |
| Guest Wireless Access Point | 40 | 28.1.40.2 | Static |
| Staff Wireless Devices | 10 | 28.1.10.50 - 28.1.10.254 | DHCP |
| Guest Devices | 40 | 28.1.40.50 - 28.1.40.254 | DHCP |

Static IP addresses will be assigned to important devices so that their addresses remain consistent. This will make it easier to manage and troubleshoot devices such as the membership server and security cameras.

DHCP will be used for personal devices connecting to the staff and guest Wi-Fi networks. This allows devices to automatically receive an available IP address without requiring employees to manually configure each device.

These IP addresses follow the requirements of the class project. In a real business environment, private IP address ranges would normally be used for the internal network.

## 10. Recommended Hardware

The following equipment is recommended based on the size and needs of the fitness center.

| Equipment | Quantity | Recommended Specifications | Purpose |
|---|---:|---|---|---|
| Router/Firewall | 1 | Gigabit Ethernet, VLAN support, firewall capabilities | Internet connection and network protection |
| Managed Switch | 1 | 24 ports, Gigabit Ethernet, PoE+ and VLAN support | Connect and separate network devices |
| Reception Computers | 2 | Intel Core i5 or equivalent, 8 GB RAM, 256 GB SSD | Manage memberships and daily operations |
| Membership Server | 1 | 4-core processor, 16 GB RAM, 1 TB SSD | Store membership information |
| Local Backup Storage | 1 | 2 TB storage capacity | Store backup copies of important information |
| Wireless Access Points | 2 | Wi-Fi 6, WPA3 support | Provide staff and guest Wi-Fi |
| IP Security Cameras | 2 | 1080p resolution, PoE support | Monitor the fitness center |
| Network Video Recorder | 1 | 4 channels, 2 TB storage | Store security camera footage |
| Keycard Entry System | 1 | Network connectivity and access management | Control building access |
| UPS Battery Backup | 1 | 1500 VA, subject to equipment power requirements | Provide temporary power during outages |
| Ethernet Cables | As needed | Cat6 | Connect wired network devices |

## 11. Hardware Justification

### Router and Firewall

A router with firewall capabilities was selected because the fitness center needs a secure connection to the internet.

The firewall will help prevent unauthorized traffic from entering the network and control communication between different VLANs.

### Managed Switch

I selected a 24-port managed switch because it provides enough connections for the current devices and allows the fitness center to add more equipment in the future.

The switch supports VLANs, which is important for separating staff, servers, security equipment, and guest devices.

PoE+ support also allows compatible security cameras and wireless access points to receive power through their Ethernet cables.

### Reception Computers

The reception computers do not require extremely powerful hardware because they will mainly be used for managing memberships, class bookings, payments, and other administrative tasks.

A computer with 8 GB of RAM and a 256 GB SSD should be sufficient for these responsibilities.

### Membership Server

The membership server will require more storage and memory than the reception computers because it will store important information and respond to employee requests.

I selected 16 GB of RAM and 1 TB of storage to provide enough resources for the fitness center's current needs and possible future growth.

### Backup Storage

The local backup storage device will have approximately 2 TB of storage. I selected a larger storage capacity so that the fitness center can maintain multiple copies of important information.

### Wireless Access Points

Two wireless access points will be used to provide separate Wi-Fi networks for employees and guests.

I selected Wi-Fi 6 because it supports multiple connected devices and provides reliable wireless performance.

WPA3 will also provide additional protection for wireless connections when supported by connected devices.

### Security Cameras and Network Video Recorder

The fitness center will use two IP security cameras with 1080p resolution.

The cameras will connect to a network video recorder that stores security footage. A four-channel recorder will allow the fitness center to add additional cameras in the future.

### Keycard Entry System

The keycard entry system will allow the fitness center to manage who has access to the building.

Employees should be able to deactivate keycards when memberships expire or when employees no longer work at the fitness center.

### UPS Battery Backup

A UPS will provide temporary power to important network equipment during a power outage.

This will give the fitness center time to safely shut down important systems and reduce the chances of losing information.

### Ethernet Cables

Cat6 Ethernet cables were selected because they support Gigabit Ethernet and provide reliable wired connections between network devices.

## 12. Network Security and Access Restrictions

The fitness center will use firewall rules and access restrictions to control communication between the different VLANs.

| Source | Destination | Access |
|---|---|---|
| Staff Network | Membership Server | Allow authorized access |
| Staff Network | Cloud Payment Service | Allow secure connections |
| Staff Network | Internet | Allow |
| Staff Network | Security Network | Restrict |
| Guest Network | Internet | Allow |
| Guest Network | Staff Network | Deny |
| Guest Network | Server Network | Deny |
| Guest Network | Security Network | Deny |
| Security Cameras | Network Video Recorder | Allow required connections |
| Authorized Administrators | Security Equipment | Allow necessary management access |
| Backup Storage | Cloud Backup Server | Allow secure backup connections |
| Internet | Internal Membership Server | Deny unauthorized connections |

The VLANs will help separate the different groups of devices, while firewall rules or access control lists will determine which devices are actually allowed to communicate.

This will help prevent unauthorized individuals from accessing confidential information and reduce the chances of a cybersecurity incident spreading throughout the network.

## 13. Fitness Industry Research

While developing the network design, I researched how other fitness centers handle membership information and cybersecurity.

Planet Fitness discusses cybersecurity risk management, employee training, and security monitoring. This helped me understand the importance of regularly monitoring network activity and preparing for potential cybersecurity threats.

PureGym collects information related to memberships, class bookings, building access, and security camera recordings. These are similar to the systems included in my proposed fitness center network.

I also researched a data exposure incident involving Total Fitness in 2024. This incident demonstrated how confidential member information could become exposed when databases are not properly secured.

These examples helped me understand why it is important to separate network devices, restrict access to membership information, and maintain secure backups.

Additional information about these companies can be found in the [Resources and References](References.md) section.

## 14. Future Network Improvements

If the fitness center expands in the future, additional improvements could include:

- Installing additional wireless access points.
- Adding more security cameras.
- Increasing server and backup storage capacity.
- Installing a second internet connection in case the primary connection fails.
- Implementing more advanced network monitoring tools.
- Adding additional reception computers.
- Improving employee cybersecurity training.

The proposed network allows for future growth without requiring the fitness center to completely redesign its existing network.

## 15. Conclusion

The proposed network design provides the fitness center with the technology needed to complete its daily operations while protecting confidential information.

Separating the network into four VLANs helps organize the different devices and reduces the chances of unauthorized access. The use of a firewall, managed switch, secure cloud services, and backup storage provides additional protection.

Overall, I believe this network design is appropriate for a small fitness center because it balances security, functionality, cost, and the possibility of future growth.

