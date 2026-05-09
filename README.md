Project: Microsoft Azure Cloud Foundations Setup
1. Project Overview
This project demonstrates the successful configuration of a Microsoft Azure environment. The objective was to move from theoretical cloud concepts to a practical, secure, and cost-governed deployment using the Azure Free Tier.

2. Resource Deployment (PaaS) (Tasks 1-3)
Subscription:I identified and utilized "Azure Subscription 1".

Resource Group:I created a logical container to manage all project assets.
Service Model: Platform-as-a-Service (PaaS).

Resource Type: Azure Storage Account (Blob Storage).

Governance:I ensured all resources are grouped together for easier management and deletion after the lab.

3. Location & Data Redundancy (Tasks 4-5)
Region Selection: Resources were deployed in North Europe. This region was selected to provide low latency for users in Nigeria.

Redundancy:I configured the Storage Account with Locally-redundant storage (LRS). This is the most cost-effective redundancy option, protecting data against a single data center failure while minimizing credit usage.

4. Storage & Data Management (Task 6)
Service: Azure Blob Storage (Paas).

Container:I created a private container named mytestfiles.

Deployment: I successfully uploaded a test file to the cloud, verifying that the storage service is active and accessible.

5. Cost Management & Governance (Task 7)
Budget Alert: I established a monthly budget of $1.00 USD (₦1,361).

Monitoring:I configured automated email alerts at 50% and 100% thresholds. This ensures I stay within the Free Tier limits and demonstrates an understanding of the Shared Responsibility Model regarding cloud billing.

6. Shared Responsibility Model
Applying the Shared Responsibility Model to the Storage Account deployed:

Microsoft’s Responsibility: Microsoft is responsible for the physical security of the data centers, the underlying hardware, and the uptime of the storage service.

My Responsibility: As the user, I am responsible for managing the data itself, configuring identity and access management (IAM), and ensuring that the storage container is set to "Private" to maintain data security.

7. Conclusion
This lab successfully validates the ability to provision, secure, and monitor core cloud services within the Microsoft Azure ecosystem.# Azure_Cloud_Setup_Project
Microsoft Azure Foundational Environment Setup
