# Recommended Cybersecurity Controls

## Introduction

After completing the risk assessment for the fitness center, I identified several cybersecurity controls that could help protect its network. Since the fitness center stores personal membership information, processes payments, and uses technology for security, it is important to make sure these systems are protected.

I used the NIST SP 800-53 security control catalog to select controls that would help reduce the risks identified in my assessment.

## Control 1: Network Segmentation

**NIST Reference:** SC-7 - Boundary Protection

I recommend separating the fitness center's network into four VLANs:

- Staff VLAN
- Server VLAN
- Security VLAN
- Guest VLAN

This allows different groups of devices to be separated instead of having everything on the same network.

Firewall rules should also be set up so that members using the guest Wi-Fi cannot access membership information, security cameras, or other private systems. This would allow members to use the internet without putting the fitness center's private information at risk.

## Control 2: Multifactor Authentication

**NIST Reference:** IA-2 - Identification and Authentication

Employees should use multifactor authentication when logging into the cloud payment service and administrative accounts.

Instead of only entering a password, employees would need another form of verification, such as a code from an authentication app.

This would make it more difficult for someone to access an employee's account if their password was stolen.

## Control 3: Regular Software Updates

**NIST Reference:** SI-2 - Flaw Remediation

The fitness center should regularly update its reception computers, membership server, security cameras, and network equipment.

Outdated software can have security weaknesses that hackers may take advantage of. Keeping these devices updated would help reduce the chances of a cyberattack.

## Control 4: Encrypted Backups

**NIST References:**

- CP-9 - System Backup
- SC-28 - Protection of Information at Rest

I recommend that the fitness center keep both local and cloud backups of important information, especially membership records and class bookings.

Information should be encrypted before being uploaded to the cloud backup server so that unauthorized individuals cannot read it.

At least one backup should be protected from being changed or deleted by regular employees or infected computers. The backups should also be tested regularly to make sure the information can be recovered.

Having backups would be helpful if the fitness center experienced a ransomware attack, equipment failure, or accidental deletion of information.

## Control 5: Least Privilege

**NIST Reference:** AC-6 - Least Privilege

Employees should only have access to the information and systems they need to complete their jobs.

For example, reception employees need access to membership records and class bookings, but they do not need access to firewall settings or other network equipment.

Limiting employee access would help prevent unauthorized access and accidental changes to important information.

## Control 6: Security Awareness Training

**NIST Reference:** AT-2 - Literacy Training and Awareness

The fitness center should provide basic cybersecurity training to its employees.

Some topics that should be covered include:

- Recognizing phishing emails
- Creating strong passwords
- Avoiding suspicious links and attachments
- Reporting suspicious activity
- Protecting confidential membership information

Since reception employees work with personal information and payments, it is important for them to understand how their actions could affect the security of the business.

Providing regular training could help employees avoid common mistakes.

## Control 7: Network Monitoring

**NIST Reference:** SI-4 - System Monitoring

The fitness center should regularly monitor its router, membership server, and security equipment for unusual activity.

Some examples of suspicious activity include:

- Multiple failed login attempts
- Unknown devices connecting to the network
- Unexpected network connections
- Unauthorized access to membership information

Monitoring the network would help the fitness center identify potential problems before they become more serious.

## Control 8: Physical Access Controls

**NIST Reference:** PE-3 - Physical Access Control

Cybersecurity is not only about protecting information online. It is also important to physically protect the equipment that stores that information.

The membership server, backup storage, router, and network switch should be kept in a locked room or cabinet that only authorized employees can access.

The fitness center should also deactivate keycards when employees leave their jobs or members cancel their memberships.

This would help prevent unauthorized entry, equipment theft, and damage to the network.

## Conclusion

Overall, I believe these cybersecurity controls would help make the fitness center's network more secure. Even though the fitness center is a small business, it still handles confidential information and depends on technology for its daily operations.

While completing this part of the project, I learned that cybersecurity does not always require expensive or complicated technology. Simple things like updating software, training employees, limiting access, and backing up information can make a big difference.

Although these controls cannot prevent every possible threat, they can help reduce the risks and allow the fitness center to be better prepared if a security incident occurs.

## References

- [NIST SP 800-53 Rev. 5 - Security and Privacy Controls for Information Systems and Organizations](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)
