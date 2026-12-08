IS355 – Networking and Cyber Security
Fitness Center Network Design – Project Draft
1. Project Overview
The purpose of this project is to design a secure and reliable network for a fitness center that supports its daily operations while protecting confidential member information. The fitness center uses two reception computers, a local membership server, staff and guest Wi-Fi, security cameras, a network video recorder, and a keycard entry system. The fitness center also uses a cloud payment service and maintains backups of its membership records.
The main goal of this network design is to allow these devices and services to communicate efficiently while reducing the risk of unauthorized access, data loss, and cybersecurity threats.
2. Assumptions
The following assumptions were made when creating the initial network design:
•	The fitness center operates from a single location.
•	Both reception computers require access to membership records and class bookings.
•	Staff and gym members require separate Wi-Fi networks.
•	Gym members use personal devices such as smartphones and laptops to access guest Wi-Fi.
•	Security cameras are connected to the network and send recordings to a network video recorder.
•	The keycard entry system is connected to the internal network.
•	Membership records are regularly backed up to a local storage device.
•	The fitness center has a reliable internet connection.
•	Payments are processed through an external cloud payment service.
3. Network Requirements
The proposed network must support the following equipment and services:
•	One router with firewall capabilities
•	One 24-port managed network switch
•	Two reception computers
•	One local membership server
•	One backup storage device
•	One staff wireless access point
•	One guest wireless access point
•	Two IP security cameras
•	One network video recorder (NVR)
•	One keycard entry system
•	An external cloud payment service
The network must also protect sensitive membership information, prevent unauthorized access, and provide guests with internet access without allowing them to access internal business resources.
4. Draft Network Design
The initial network diagram was created using diagrams.net. The proposed design uses a router/firewall connected to a managed network switch, which connects the fitness center's internal devices. The cloud payment service is accessed through the internet rather than being hosted within the fitness center.
The network is divided into four Virtual Local Area Networks (VLANs). Each VLAN is represented by a different color in the network diagram to make the design easier to understand.
VLAN 10 – Staff Network (Blue)
The staff network contains the two reception computers and the staff Wi-Fi access point. Employees will use this network to manage memberships, update member information, schedule classes, and process payments.
VLAN 20 – Server Network (Green)
The server network contains the local membership server and backup storage. The membership server stores confidential information, including member names, contact details, membership records, and class bookings. Separating these devices from the guest network helps protect sensitive information.
VLAN 30 – Security Network (Purple)
The security network contains the IP security cameras, network video recorder, and keycard entry system. These devices are responsible for monitoring the fitness center and controlling physical access to the building. Separating security equipment from other devices helps reduce the risk of unauthorized access to these systems.
VLAN 40 – Guest Network (Orange)
The guest network contains the guest Wi-Fi access point and personal devices belonging to gym members. This network will provide internet access without allowing guests to access membership records, staff computers, or security equipment.
5. Initial Network Design Decisions
Design Decision	Reason
Managed network switch	Allows multiple devices to connect and supports separate VLANs.
Router/firewall	Controls network traffic and helps prevent unauthorized access.
Four separate VLANs	Improves network organization and security by separating devices based on their purpose.
Separate staff and guest Wi-Fi	Prevents gym members from accessing confidential business resources.
Local membership server	Allows the fitness center to maintain control over sensitive member information.
Backup storage	Helps recover important records in the event of data loss or equipment failure.
Separate security network	Helps protect security cameras, recordings, and the keycard entry system.
Cloud payment service	Allows the fitness center to process payments without maintaining its own payment processing server.
6. Proposed IP Address Allocation
Each VLAN will use a /24 subnet mask. This provides enough available IP addresses for the fitness center's current equipment and allows room for future expansion.
VLAN	Network	Proposed Network Address	Default Gateway
10	Staff	X.1.10.0/24	X.1.10.1
20	Server	X.1.20.0/24	X.1.20.1
30	Security	X.1.30.0/24	X.1.30.1
40	Guest	X.1.40.0/24	X.1.40.1
All four VLANs will use the subnet mask 255.255.255.0.
The first portion of each IP address will be finalized using the last two digits of a group member's student ID, as required by the project specifications.
7. Project Progress Journal
During the initial stage of this project, I focused on understanding the fitness center's network requirements and identifying the equipment needed to support its daily operations. I began creating a network diagram using diagrams.net and organized the equipment into four separate VLANs based on its purpose.
One of the main decisions I made was to separate the staff, server, security, and guest networks. I chose this approach because the fitness center stores confidential member information and provides public Wi-Fi, which could create security risks if all devices were connected to the same unrestricted network.
While creating the diagram, I learned the importance of connecting individual devices directly to the network switch rather than connecting them through one another. I also worked on selecting appropriate network icons, organizing the devices, and using different colors to distinguish each VLAN.
8. Next Steps
The next stage of the project will focus on:
•	Finalizing the network diagram and device connections.
•	Assigning IP addresses and default gateways.
•	Researching appropriate networking equipment and hardware specifications.
•	Comparing the cost of cloud services from two different providers.
•	Evaluating different backup strategies.
•	Conducting a cybersecurity risk assessment.
•	Recommending security controls based on identified risks.
•	Continuing to document project progress through GitHub commits.
9. References
•	IS355 Networking and Cyber Security Project Specification.
•	diagrams.net. https://app.diagrams.net/
•	OpenAI, ChatGPT. Used to assist with network organization, VLAN design, and drafting the initial project documentation.
<img width="468" height="635" alt="image" src="https://github.com/user-attachments/assets/37540b16-127b-4927-9b5b-ddc0dbdab824" />

