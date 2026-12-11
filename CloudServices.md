# Cloud Services

## Purpose of Cloud Services

The fitness center will use cloud services to host its public website and store backups of important information. I decided to include cloud services because they allow the fitness center to access additional computing resources without having to purchase more physical equipment.

Using cloud services will also help the fitness center recover important information if something happens to its local server, such as equipment failure, a cyberattack, or accidental data loss.

## Cloud Web Server

The purpose of the cloud web server is to host the fitness center's public website. The website will allow current and potential members to view membership options, class schedules, operating hours, and contact information.

I selected Linux as the operating system because it is commonly used for web servers, and free versions of Linux do not require an additional operating system licensing fee. This can help the fitness center reduce its expenses.

### Web Server Specifications

| Specification | Configuration |
|---|---|
| Operating System | Linux |
| Virtual CPUs | 2 |
| RAM | 4 GB |
| Storage | 64 GB |
| Number of Servers | 1 |
| Usage | Full month |

I chose these specifications because the fitness center is a small business and its website will mainly be used to provide information. I do not think it would be necessary to pay for a larger or more powerful server at this time. However, the fitness center can increase its resources in the future if the business grows.

## Cloud Backup Server

The purpose of the cloud backup server is to store copies of important information from the fitness center's local membership server. This includes member names, contact information, membership records, and class bookings.

Having a backup server is important because losing this information could affect the fitness center's daily operations. If the local server stops working, the fitness center would have another place where it could recover its information.

### Backup Server Specifications

| Specification | Configuration |
|---|---|
| Operating System | Linux |
| Virtual CPUs | 2 |
| RAM | 8 GB |
| Storage | 1 TB |
| Number of Servers | 1 |
| Usage | Full month |

I selected more RAM and storage for the backup server because it will be responsible for storing and managing multiple backups over time. Unlike the web server, the backup server will need more storage as the fitness center gains more members and collects more information.

## Cloud Security

Since the fitness center will be storing personal information in the cloud, it is important to make sure that the information is protected.

The following security measures should be implemented:

- **Encryption:** Backup files should be encrypted to protect members' personal information.
- **Access Control:** Only authorized staff should have access to the backup server.
- **Multi-Factor Authentication (MFA):** Staff should be required to complete an additional verification step when accessing cloud accounts.
- **Firewall:** A firewall should be used to prevent unauthorized access to the cloud servers.
- **Regular Backups:** Backups should be scheduled regularly so that important information is not lost.
- **Software Updates:** Both servers should be updated regularly to reduce security vulnerabilities.
- **Monitoring:** Server activity should be monitored to identify unusual behavior or unauthorized access.
- **Backup Recovery Testing:** Backups should be tested to make sure information can actually be recovered when needed.

The public website and backup server should also be kept separate. People visiting the fitness center's website should not be able to access private membership records or backup files.

## Cloud Provider Comparison

For this part of the project, I compared Microsoft Azure and Amazon Web Services (AWS). I used the pricing calculators provided by both companies to determine how much it would cost to run the web server and backup server.

I tried to select similar specifications for both providers so that the comparison would be as fair as possible.

### Microsoft Azure Configuration

| Specification | Web Server | Backup Server |
|---|---|---|
| Virtual Machine | B2als v2 | B2as v2 |
| Region | East US | East US |
| Operating System | Linux | Linux |
| Virtual CPUs | 2 | 2 |
| RAM | 4 GB | 8 GB |
| Storage | 64 GB | 1 TB |
| Managed Disk | S6 | S30 |
| Storage Type | Standard HDD | Standard HDD |
| Pricing Option | Pay as you go | Pay as you go |
| Monthly Usage | 730 Hours | 730 Hours |

### Amazon Web Services (AWS) Configuration

| Specification | Web Server | Backup Server |
|---|---|---|
| Virtual Machine | t3.medium | t3a.large |
| Region | US East (N. Virginia) | US East (N. Virginia) |
| Operating System | Linux | Linux |
| Virtual CPUs | 2 | 2 |
| RAM | 4 GB | 8 GB |
| Storage | 64 GB | 1 TB |
| Pricing Option | On-Demand | On-Demand |
| Monthly Usage | 100% | 100% |

## Cost Comparison

The following table shows the estimated monthly and annual costs of using Microsoft Azure and AWS.

| Server | Azure Monthly | Azure Annual | AWS Monthly | AWS Annual |
|---|---:|---:|---:|---:|
| Web Server | $30.46 | $365.47 | $35.49 | $425.88 |
| Backup Server | $95.86 | $1,150.27 | $136.82 | $1,641.84 |
| **Total** | **$126.31** | **$1,515.74** | **$172.31** | **$2,067.72** |

*Annual costs were calculated by multiplying the monthly costs by 12. Azure's totals were calculated using the original, unrounded prices.*

### Cost Savings

| Category | Savings with Azure |
|---|---:|
| Monthly Savings | $46.00 |
| Annual Savings | $551.98 |
| Percentage Saved | 26.7% |

Neither estimate requires an upfront payment.

## Recommended Cloud Provider

After comparing both cloud providers, I would recommend Microsoft Azure for the fitness center. Azure has an estimated monthly cost of $126.31, while AWS has an estimated monthly cost of $172.31.

By choosing Azure, the fitness center could save approximately $551.98 each year. This is about 27% less than the AWS estimate.

Since the fitness center is a small business, I think it is important to consider how much money is being spent on technology. The money saved by choosing Azure could be used for other expenses, such as improving network security, replacing equipment, or maintaining the fitness center.

Azure also provides the CPU, RAM, and storage capacity that I selected for both servers. If the fitness center grows in the future, it can increase its resources without having to purchase an entirely new physical server.

Although AWS is also a good option, I believe Azure is the better choice based on the current needs and estimated budget of the fitness center.

## Limitations

Although I tried to make both configurations as similar as possible, there were some differences in the storage and data transfer settings.

The Azure estimate uses Standard HDD storage and includes 5 GB of outbound data transfer per server. The AWS estimate does not include data transfer costs, and its exact disk type is not shown in the exported summary.

These differences could affect the overall cost of each provider. The actual cost could also change depending on how much storage is used, how much data is transferred, and whether additional security or monitoring services are needed.

The security measures discussed in this section are recommendations and have not been implemented on actual cloud servers.

## Pricing Evidence

The following files contain the pricing estimates that I created using the Microsoft Azure and AWS pricing calculators.

- [Microsoft Azure Pricing Estimate](AzureEstimate.xlsx)
- [Amazon Web Services Pricing Estimate](images/AWSEstimate.pdf.png)

### Resources

- [Microsoft Azure Pricing Calculator](https://azure.microsoft.com/en-us/pricing/calculator/)
- [AWS Pricing Calculator](https://calculator.aws/)

## Conclusion

Overall, I believe using cloud services would benefit the fitness center because it would provide a place to host its website and safely store backups of important information.

Before completing this part of the project, I did not realize how many different factors needed to be considered when choosing a cloud server. I learned that the cost depends on more than just storage and that factors such as RAM, CPU, location, and data transfers can also affect the price.

Based on my research and pricing estimates, Microsoft Azure would be the more affordable option for the fitness center's current needs.

## Backup Strategies

### Local Backup Only

The fitness center could store backups on a separate storage device within the building. This would allow employees to recover information quickly without needing an internet connection. The fitness center would also have more control over its confidential information.

However, if the building experienced a fire, flood, theft, or ransomware attack, both the original information and the backup could be affected.

### Cloud Backup with Encryption

The fitness center could encrypt its membership information before sending it to a cloud backup server. This would protect confidential information and allow the business to recover its files if something happened to its local equipment.

The disadvantages include monthly cloud storage costs, dependence on an internet connection, and the responsibility of managing encryption keys.

### Cloud Backup Without Client-Side Encryption

Backing up information without encrypting it before uploading would be easier to manage and would still allow the fitness center to recover information from another location.

However, this would give the fitness center less control over the protection of confidential membership information. If the cloud account was compromised, unauthorized individuals could potentially access the files.

### Recommended Backup Strategy

I would recommend that the fitness center use both local backups and encrypted cloud backups.

The fitness center could follow the 3-2-1 backup strategy by maintaining three copies of important information, using two different types of storage media, and keeping one copy in a separate location.

This would help the fitness center recover information after equipment failure, theft, accidental deletion, or a cyberattack.

## Personal University Backup Strategies

For my university work, I could use Google Drive and Microsoft OneDrive to store important assignments, presentations, and documents.

If my laptop was stolen, I would still be able to access my assignments by signing into my account on another device.

I could also use an external hard drive with Apple's Time Machine to maintain an additional backup of my files. Having multiple backup methods would reduce the chances of losing important schoolwork.
