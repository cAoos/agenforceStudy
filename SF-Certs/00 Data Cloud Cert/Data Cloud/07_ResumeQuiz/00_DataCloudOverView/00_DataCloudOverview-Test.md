![[Pasted image 20250520074904.png]]
8. A financial services company is configuring Salesforce Data Cloud to collect customer data for loan applications. To adhere to data ethics principles, a Salesforce consultant recommends collecting only the information that is absolutely necessary for this application. Which of the following is the best example of this approach?
- [ ] A. Asking for customers' full employment history, including details of previous jobs
- [ ] B. Obtaining customers' browsing history to personalize marketing offers
- [x] C. Requesting customers' credit scores and current income to assess loan eligibility
- [ ] D. Collecting detailed demographic information, including marital status and number of dependents

![[Pasted image 20250520075004.png]]


---


9. Data Deletion requests of individual profiles can be submitted using the Consent API. When are these requests reprocessed to ensure full deletion?
- [ ] A. At 5, 10, and 30 days
- [ ] B. At 30, 60, and 90 days
- [ ] C. At 10, 20, and 30 days
- [x] D. At 15, 30, and 45 days

>[!danger]
>https://help.salesforce.com/s/articleView?id=data.c360_a_data_deletion_request.htm&type=5

- [[Deletion Request]]

10. Cosmic Retail uses Marketing Cloud Engagement to manage its customer communications and Data Cloud to unify customer data. A customer submits a data deletion request under privacy regulations, requiring the removal of their personal data from both systems. What is the correct approach to ensure that the customer's data is properly deleted without unintended reintroduction into Data Cloud?
- [ ] A. Submit the deletion request only to Marketing Cloud Engagement, as deleting a record there will automatically trigger the deletion of the corresponding data in Data Cloud via the Marketing Cloud Connector.
- [ ] B. Submit the data deletion request to both Marketing Cloud Engagement and Data Cloud simultaneously to ensure immediate and complete removal of customer data from both platforms.
- [x] C. Submit data deletion requests to Data Cloud first, then wait 48 hours before submitting deletion requests to Marketing Cloud Engagement to prevent reintroducing subscribers into Data Cloud.
- [ ] D. Submit the data deletion request to Marketing Cloud Engagement first, then delete the corresponding records from Data Cloud after 48 hours to ensure synchronization.
13. A customer of Cosmic Enterprises submits a data deletion request under privacy regulations, asking to be removed from their system. In response, the company deletes the customer's record from Data Cloud. What happens to the related Data Lake Object (DLO) records as a result of this deletion?
- [ ] A. Only DLO records that are mapped to the Individual DMO and Contact Point Address DMO are deleted. Any DLO records not mapped to these DMOs remain intact.
- [x] B. No DLO records are deleted because DMO and DLO records are stored separately and deleting one does not affect the other.
- [ ] C. All DLO records containing any data about the customer are deleted, even if they are not mapped to the deleted DMO record.
- [ ] D. Deleting a DMO record automatically removes all customer data not just from mapped DLOS, but also from the original source system where the data came from.


---


11. To provide a comprehensive view of customer interactions, Salesforce Data Cloud utilizes a specific methodology for integrating and harmonizing data from various sources. Which process is fundamental to achieving this unified customer view?
- [ ] A. Establishing data governance policies to ensure compliance and security
- [x] B. Utilizing [[Zero ETL]] processes to manage data flow into the system
- [ ] C. Leveraging the agile methodology, Data Cloud can segment data flows in specific time frames
- [ ] D. Implementing customer feedback loops to enhance product development

12. Salesforce Data Cloud has several Data Model Objects (DMOs) within its Privacy Data Model. Which of the following DMOs track details about when, where, and how consent was granted for a given form?
- [x] A. [[Authorization Form Consent]]
- [ ] B. Authorization Form
- [ ] C. Contact Point Consent
- [ ] D. Communication Subscription Consent

--- 
14. Cosmic Semiconductors, a global electronics company, has several data lakes across platforms like Snowflake, Google Cloud, AWS, and Databricks, each holding different pieces of information about their expanding client base. Mike, their IT Manager, considered migrating and consolidating all this data into Salesforce. However, a Salesforce consultant suggested leveraging Salesforce Data Cloud instead, as it supports the concept of BYOL Data Sharing, allowing the company to continue using these external databases. What does BYOL stand for?
- [ ] A. Bring Your Open Lakes
- [x] B. Bring Your Own Lake. [[BYOL]]
- [ ] C. Build Your Own Layer
- [ ] D. Build Your Own Lake

---
![[Pasted image 20250520092555.png]]

