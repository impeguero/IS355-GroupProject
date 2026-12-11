
# Cybersecurity Risk Assessment

## Introduction

The purpose of this risk assessment was to identify possible threats and vulnerabilities within the fitness center's network. I wanted to determine which areas of the business were most at risk and what could be done to better protect them.

The fitness center relies on technology to manage memberships, process payments, monitor security cameras, and control who enters the building. If something were to happen to these systems, the fitness center could lose important information, money, or access to the technology it needs to operate.

## Asset Identification

For my risk assessment, I identified 45 assets and organized them into six different categories: data, hardware, software, networks, people, and processes.

Some of the main assets I identified were:

- Membership records
- Member personal information
- Membership server
- Reception computers
- Cloud payment services
- Security cameras
- Router and firewall
- Network switch
- Staff and guest Wi-Fi
- Backup storage
- Keycard entry system
- Employees and gym members

I chose these assets because they are important to the daily operations of the fitness center. I also included employees and business processes because not all cybersecurity issues are caused by technology. Human error can also create security problems.

## Threats and Vulnerabilities

After identifying the assets, I looked at the different threats and vulnerabilities that could affect them.

### Threats

- Ransomware
- Malware
- Phishing
- Unauthorized access
- Equipment failure
- Data theft
- Human error
- Natural disasters
- Vandalism

### Vulnerabilities

- Weak passwords
- Outdated software
- Incorrect firewall settings
- Lack of employee training
- Unprotected backup files
- Poor network separation
- Former employees still having access to accounts

Some of these threats could be prevented by having better security measures in place. However, other threats, such as equipment failure and natural disasters, are harder to prevent. This is why it is important for the fitness center to have a backup and recovery plan.

## Risk Assessment Method

To complete my risk assessment, I used an Excel spreadsheet to organize the assets, threats, and vulnerabilities.

I assigned each risk a likelihood and impact rating. The likelihood rating represents how likely something is to happen, while the impact rating represents how serious the consequences could be.

I then ranked the risks based on which ones I believed would cause the most problems for the fitness center.

## Risk Assessment Results

After completing my risk assessment, I identified 45 potential risks.

| Risk Level | Number of Risks | Percentage |
|---|---:|---:|
| Very High | 0 | 0% |
| High | 17 | 37.8% |
| Moderate | 25 | 55.6% |
| Low | 3 | 6.7% |
| Very Low | 0 | 0% |
| **Total** | **45** | **100%** |

*Percentages are rounded.*

Most of the risks I identified were moderate. However, there were also several high risks that I believe the fitness center should focus on first.

One of my biggest concerns was ransomware affecting the membership records. Since the fitness center uses these records every day, losing access to them could make it difficult for employees to check in members, manage memberships, and make class bookings.

Another concern was someone gaining unauthorized access to members' personal information. Members trust the fitness center with their private information, so it is important that this information is properly protected.

I also identified poor network separation as a major risk. Members using the guest Wi-Fi should not be able to access the staff computers or membership server. This is one of the main reasons I decided to include separate VLANs in my network design.

Lastly, I believe backup protection is extremely important. If the membership server stopped working or experienced a ransomware attack, the fitness center would need a way to recover its information without having to start over.

## Recommended Security Measures

Based on my risk assessment, I would recommend that the fitness center use the following security measures:

- Require strong passwords.
- Use multi-factor authentication.
- Separate staff and guest networks using VLANs.
- Use a firewall to prevent unauthorized access.
- Regularly update software and operating systems.
- Perform regular backups of important information.
- Encrypt confidential information and backup files.
- Train employees on how to recognize phishing emails.
- Remove former employees' access to company accounts.
- Monitor the network for suspicious activity.
- Regularly test backups to make sure information can be recovered.

I believe these security measures would help reduce many of the risks I identified. Although they would not completely eliminate every risk, they would help the fitness center be better prepared if something were to happen.

## Risk Assessment Spreadsheet

The Excel spreadsheet below contains my completed risk assessment, including the assets, threats, vulnerabilities, likelihood ratings, impact ratings, and risk rankings.

[View Completed Risk Assessment](RiskAssessment.xlsx)

## Threat-Vulnerability-Asset Matrix

The Threat-Vulnerability-Asset (TVA) Matrix shows the relationship between the different assets, threats, and vulnerabilities I identified.

This matrix helped me better understand how one threat could affect multiple assets within the fitness center.

![TVA Matrix](images/TVAMatrix.png)
![TVA Matrix](images/TVAMatrix2.png)
![TVA Matrix](images/TVAMatrix3.png)
![TVA Matrix](images/TVAMatrix4.png)
![TVA Matrix](images/TVAMatrix5.png)

## Conclusion

Before completing this risk assessment, I did not realize how many different cybersecurity risks a small business could face. I originally thought cybersecurity was mainly about preventing hackers from accessing a network. However, this activity helped me realize that things like human error, equipment failure, weak passwords, and outdated software can also cause serious problems.

I also learned why it is important to rank risks instead of treating every risk the same. A small business like a fitness center may not have the money or resources to address every issue at once, so it is important to focus on the biggest risks first.

Overall, completing this risk assessment helped me understand why certain security measures were necessary for my network design and how they could help protect the fitness center and its members.

