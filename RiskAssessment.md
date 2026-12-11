# Cybersecurity Risk Assessment

## 1. Introduction

The purpose of this risk assessment was to identify potential threats and weaknesses within my fitness center's network.

Since the fitness center uses technology to manage memberships, process payments, monitor security cameras, and allow members to enter the building, it is important to make sure these systems are protected.

I used the Excel template provided in class to identify important assets and determine the risks associated with them.

## 2. Asset Identification

For my risk assessment, I identified 36 assets and separated them into six different categories.

| Asset Category | Number of Assets |
|---|---:|
| Data | 7 |
| Hardware | 11 |
| Software | 4 |
| Network | 6 |
| People | 6 |
| Processes | 2 |
| **Total** | **36** |

### Data

- Member personal information
- Membership records
- Class bookings
- Payment records
- Security camera footage
- Keycard access records
- Backup files

### Hardware

- Reception computer 1
- Reception computer 2
- Local membership server
- Router and firewall
- Network switch
- Staff wireless access point
- Guest wireless access point
- Security cameras
- Network video recorder
- Keycard entry system
- Backup storage

### Software

- Windows operating system
- Membership management software
- Keycard management software
- Backup software

### Network

- Staff network
- Guest network
- Security camera network
- Keycard network
- Server network
- Internet connection

### People

- Fitness center manager
- Reception employees
- IT administrator
- Fitness instructors
- Gym members
- Payment service provider

### Processes

- Membership registration
- Member check-in

I chose these assets because they are all involved in running the fitness center. Some are more important than others, but each could cause problems for the business if something went wrong.

## 3. Threats and Vulnerabilities

After identifying my assets, I looked at the different threats and weaknesses that could affect them.

| Asset | Threat | Vulnerability or Concern |
|---|---|---|
| Member personal information | Espionage and trespass | Weak passwords |
| Membership records | Software attacks | Ransomware |
| Class bookings | People errors | Accidental deletion of bookings |
| Payment records | Espionage and trespass | Weak login security |
| Router and firewall | People errors | Incorrect firewall settings |
| Guest wireless access point | Espionage and trespass | Poor network separation |
| Backup storage | Forces of nature | Fire or water damage |
| Windows operating system | Technological obsolescence | Outdated software |
| Keycard management software | Technical software failures or errors | Incorrect access permissions |
| Backup software | Technical software failures or errors | Failure to save important files |
| Staff network | Software attacks | Malware spreading between devices |
| Reception employees | People errors | Accidentally sharing private information |
| Fitness center manager | Software attacks | Phishing emails |
| Internet connection | Changing quality of services | Internet outages |

Something I noticed while completing this assessment was that not every cybersecurity threat comes from a hacker. Employees making mistakes, equipment breaking, and software becoming outdated can also create problems for the fitness center.

## 4. Risk Assessment Method and Results

To determine the risk level of each asset, I considered two factors:

- **Likelihood:** How likely the threat is to happen.
- **Impact:** How much damage the threat could cause.

I entered these ratings into the Excel template, which determined the overall risk level.

Some of the risks that received a high rating in my assessment are shown below.

| Asset | Risk | Likelihood | Impact | Risk Level |
|---|---|---|---|---|
| Membership records | Ransomware locks membership records | High | High | High |
| Member personal information | Weak passwords allow unauthorized access | High | High | High |
| Payment records | Weak login security | High | High | High |
| Backup files | Ransomware damages backup files | High | High | High |
| Guest wireless access point | Guests gain access to private systems | High | High | High |
| Router and firewall | Incorrect firewall settings | High | High | High |
| Server network | Malware spreads to the membership server | High | High | High |
| Staff network | Malware spreads between devices | High | High | High |
| Windows operating system | Outdated software | High | High | High |
| Reception employees | Accidentally sharing private information | High | High | High |

One of my biggest concerns is protecting members' personal information and membership records. If this information was stolen or lost, employees could have trouble doing their jobs, and members might not feel comfortable sharing their personal information anymore.

I also think separating the guest network from the other networks is important because gym members should not be able to access the same systems as employees.

## 5. Threat-Vulnerability-Asset Matrix

The Threat-Vulnerability-Asset (TVA) Matrix shows the relationship between the threats, vulnerabilities, and assets identified in my spreadsheet.

Each code represents a different combination of a threat, vulnerability, and asset.

For example, T2V1A2 represents Threat 2, Vulnerability 1, and Asset 2. In my spreadsheet, this represents ransomware affecting membership records.

Some other examples from my TVA Matrix include:

| TVA Code | Asset | Threat |
|---|---|---|
| T4V1A1 | Member personal information | Espionage and trespass |
| T2V1A2 | Membership records | Software attacks |
| T2V1A7 | Backup files | Software attacks |
| T1V1A11 | Router and firewall | People errors |
| T4V1A14 | Guest wireless access point | Espionage and trespass |
| T7V1A18 | Backup storage | Forces of nature |
| T6V1A19 | Windows operating system | Technological obsolescence |
| T9V1A25 | Backup software | Technical software failures or errors |
| T2V1A30 | Server network | Software attacks |

### TVA Matrix Screenshots

Below are screenshots of my completed TVA Matrix.

![TVA Matrix](images/RiskAssesment.png)
![TVA Matrix](images/RiskAssesment2.png)
![TVA Matrix](images/RiskAssesment3.png)
![TVA Matrix](images/RiskAssesment4.png)



### Risk Assessment Spreadsheet

My completed Excel spreadsheet contains all 36 assets, their vulnerabilities, likelihood and impact ratings, and the TVA Matrix.

[View my completed Risk Assessment Spreadsheet](RiskAssessment.xlsx)

## 6. Recommended Improvements

Based on the risks I identified, I would recommend that the fitness center:

- Separate the staff, guest, server, and security networks using VLANs.
- Require strong passwords and multifactor authentication.
- Regularly update computers and software.
- Keep local and encrypted cloud backups.
- Test backups to make sure they are working.
- Teach employees how to recognize phishing emails.
- Limit who can access confidential membership information.
- Regularly check firewall settings.

I chose these recommendations because they address several of the risks that received high ratings in my assessment.

More information about these recommendations can be found in my [Recommended Security Controls](SecurityControls.md) section.

## 7. Conclusion

Completing this risk assessment helped me realize how many different things need to be considered when designing a secure network.

Before this assignment, I did not really think about how something as simple as an employee making a mistake or forgetting to update a computer could affect an entire business.

Since my fitness center is based on a proposed network, my risk ratings are estimates rather than results from an actual business.

Overall, I think separating the networks, protecting membership information, updating software, and keeping secure backups would be some of the most important steps in protecting the fitness center.

