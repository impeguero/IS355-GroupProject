# IS355 Networking and Cyber Security

## Project Plan

### Project Topic: Fitness Center Network Design and Cybersecurity Assessment

### Group Members

- Isabel Peguero
- Marvin Tchoukouaha Tientch
- Sal Detrano
- Andrew Geary

## 1. Project Description

For this project, our group decided to focus on designing a secure and reliable network for a small fitness center. We chose this topic because fitness centers rely on technology for many of their daily operations, including managing memberships, processing payments, monitoring security cameras, and controlling access to the building.

Although fitness centers may not seem like major targets for cyberattacks, they store confidential information about their members that needs to be protected. This includes names, contact information, membership records, and class bookings.

The purpose of this project is to create a network that supports the daily operations of a fitness center while reducing potential cybersecurity risks and protecting confidential information.

## 2. Project Scenario

The fitness center has two reception computers that employees use to manage memberships and class bookings. A local membership server stores important information about members, while a separate backup storage device maintains copies of important files.

The fitness center provides separate Wi-Fi networks for employees and guests. It also uses IP security cameras connected to a network video recorder and a keycard entry system that controls access to the building.

Membership payments are processed through a third-party cloud payment service. The fitness center will also use a cloud web server to host its public website and a cloud backup server to store encrypted copies of important information.

A router with firewall capabilities and a managed switch will connect the different devices within the network.

## 3. Project Objectives

The main objectives of this project are to:

- Design a functional and secure network for a small fitness center.
- Create a detailed network diagram using diagrams.net.
- Separate staff, servers, security equipment, and guest devices into different VLANs.
- Assign appropriate IP addresses and subnet masks to network devices.
- Identify the necessary networking equipment and recommended hardware specifications.
- Research how other fitness centers protect membership information and manage cybersecurity risks.
- Compare cloud services offered by Microsoft Azure and Amazon Web Services.
- Determine an appropriate backup strategy for confidential membership information.
- Conduct a cybersecurity risk assessment to identify potential threats and vulnerabilities.
- Recommend security controls based on NIST standards and cybersecurity best practices.
- Document the project and its progress using GitHub.

## 4. Proposed Network Structure

The network will be separated into four VLANs to improve security and organization.

| VLAN | Name | Purpose |
|---|---|---|
| VLAN 10 | Staff | Reception computers and employee Wi-Fi |
| VLAN 20 | Servers | Membership server and backup storage |
| VLAN 30 | Security | IP security cameras, network video recorder, and keycard entry system |
| VLAN 40 | Guest | Wireless internet access for members and visitors |

Separating the network into different VLANs will help prevent unauthorized individuals from accessing confidential information or interfering with important equipment.

For example, members connected to the guest Wi-Fi should not be able to access the membership server or security cameras.

## 5. Communication Plan

The proposed communication plan is to communicate at least once a week to discuss project progress, upcoming deadlines, and any challenges that group members may be experiencing.

Communication methods may include:

- Group text messages for quick questions and updates.
- In-person discussions during class and tutorial sessions.
- Virtual meetings when additional time is needed.
- GitHub for sharing documents, updating project sections, and tracking individual contributions.

Group members should communicate when they complete a task or experience difficulties so that the project can continue moving forward.

## 6. Planned Division of Responsibilities

The original plan was for all group members to contribute to the different sections of the project. Responsibilities would be divided based on the amount of work required and each group member's availability.

The main responsibilities include:

- Researching the fitness center scenario and identifying network requirements.
- Creating and updating the network diagram.
- Researching networking equipment and IP address allocation.
- Comparing cloud service providers and backup strategies.
- Completing the cybersecurity risk assessment.
- Researching and recommending cybersecurity controls.
- Organizing the final report and supporting files in GitHub.

Although responsibilities may be divided, all group members should review the different sections to make sure the information is consistent throughout the project.

Any changes to group membership or individual responsibilities will be discussed in the final project reflection.


## 8. Project Tools and Resources

The following tools and resources will be used throughout the project.

| Tool or Resource | Purpose |
|---|---|
| GitHub | Organize project files and track contributions |
| Diagrams.net | Create and update the network diagram |
| Microsoft Excel | Complete the cybersecurity risk assessment |
| Microsoft Azure Pricing Calculator | Estimate cloud server costs |
| AWS Pricing Calculator | Compare cloud server costs |
| NIST SP 800-53 | Research recommended cybersecurity controls |
| IS355 Course Materials | Review networking and cybersecurity concepts |
| Fitness Center Privacy Policies | Research how fitness centers handle member information |

## 9. Potential Project Challenges

Some challenges that may occur throughout the project include:

- Coordinating schedules between group members.
- Making sure responsibilities are divided fairly.
- Understanding how VLANs and IP addresses should be organized.
- Selecting appropriate cloud server specifications.
- Identifying realistic cybersecurity threats and vulnerabilities.
- Making sure all sections of the project are consistent.
- Completing the project before the submission deadline.

To reduce these challenges, group members should communicate regularly, review each other's work, and use GitHub to keep track of completed tasks.

## 10. Expected Project Deliverables

By the end of the project, the following materials should be completed:

- Project plan and communication schedule.
- Preliminary network design.
- Final network diagram.
- Network assumptions and requirements.
- IP address allocation table.
- Recommended hardware specifications.
- Cloud service pricing comparison.
- Cloud pricing calculator exports.
- Comparison of backup strategies.
- Completed cybersecurity risk assessment spreadsheet.
- Threat-Vulnerability-Asset Matrix screenshots.
- Recommended cybersecurity controls.
- Project reflection and statement of contributions.
- Resources and references.
- Completed GitHub repository.

## 11. Expected Outcome

By completing this project, we expect to develop a better understanding of how networking and cybersecurity can be applied to a real business scenario.

The final network design should allow the fitness center to operate efficiently while protecting membership information, maintaining reliable security systems, and providing internet access to employees and guests.

The project will also help demonstrate how cloud services, network segmentation, risk assessments, and cybersecurity controls can work together to create a more secure business environment.

