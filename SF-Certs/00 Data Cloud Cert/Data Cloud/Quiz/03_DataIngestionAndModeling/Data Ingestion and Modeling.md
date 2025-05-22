1. When working with individuals' data in Data Cloud, why is it mandatory to map at least one contact point?
- [ ] It is required to merge duplicate records in the system.
- [ ] It ensures compliance with all global privacy regulations.
- [ ] It is required to segment customers for targeted campaigns
- [x] Because contact points are required for unification and activation

--- 

2. Cosmic Hospitals, a healthcare facility with multiple locations in the Asia Pacific region, has set up Data Cloud to ingest patient information from various sources, such as landing pages and external healthcare providers. One external provider uses the birthdate format DD/MM/YY, while the Data Cloud instance uses MM/DD/YY. What formula can be used to transform the date information to match the target format during ingestion?
- [ ] date_add
- [ ] now
- [ ] datediff
- [x] date_format

---

3. A Data Cloud Admin is setting up a new data stream to pull individual people's data from an external commerce site. The data includes email address, phone number, full name, address, and username. What is the best stream category for mapping individuals' data?
- [ ] Personal Data
- [ ] Individual Data
- [x] Profile Data
- [ ] Identifiable Data

---

4. When personalizing the data view in Data Explorer to show the most relevant data, what is the maximum number of columns that can be added?
- [ ] 15
- [x] 10
- [ ] 8
- [ ] 5


---

5. Which of the following is a capability of transforming data within Data Cloud?  
- [ ] Validating code test coverage  
- [ ] Deploying metadata streams  
- [ ] Orchestrating data integrations  
- [x] Merging multiple data streams  

---

6. Anne, a Salesforce System Administrator is trying to analyze the profiles that were unified within Data Cloud. As she navigates the Data Explorer tab, she cannot find information related to profiles. What is causing the issue?
- [ ] She doesn't have the standard View Profiles permission set assigned to her.
- [x] Profile unification information is not located under the Data Explorer tab.
- [ ] She needs the Data Cloud Marketing Manager permission set.
- [ ] No profiles have been unified yet in Data Cloud.

---

7. What is true regarding the relationship between individuals and contact points in the Data Cloud data model?
- [ ] The relationship is always M:M
- [x] The relationship is always 1:M
- [ ] The relationship is always M:1
- [ ] There is no relationship between the two

---

8. Mia, a Salesforce admin, has hired a Data Cloud consultant to assist in implementing Data Cloud in her existing Salesforce org. After setting up her data streams and mappings, she wants to review whether they were configured correctly. Which tool should the Data Cloud consultant recommend for this purpose?
- [ ] Activations
- [x] Data Explorer
- [ ] Data Streams
- [ ] Profile Explorer

---
![[Pasted image 20250521074359.png]]

---
>[!danger]

9. Cosmic Shoes has configured an Amazon S3 connection in their Data Cloud instance, but the data stream is not functioning correctly. What could be one possible cause for this issue?
- [ ] The system admin is missing the Data Cloud Admin permission set
- [ ] The company has not purchased the Amazon S3 Connector license
- [x] Amazon S3 Bucket Policies and Permissions are not properly setup
- [ ] The Amazon S3 storage is full

---
10. Rahul, a Data Cloud admin, wants to analyze data from a Data Lake object using Data Explorer. However, the query criteria are quite complex, and he found that using Data Explorer filters became difficult to manage and understand. What other tool within Data Cloud could he use to perform this task more effectively?
- [x] Query Editor
- [ ] Segments
- [ ] Developer Console
- [ ] Metadata Explorer

---
11. Cosmic Flowers is bringing data from Marketing Cloud into a Salesforce instance that has Data Cloud. A Data Cloud consultant is recommending the marketing team to normalize the incoming data first. Why is the consultant making this recommendation?
- [ ] Because the incoming data needs to be transformed before being ingested
- [ ] Because Data Cloud needs to ensure that proper names are capitalized
- [x] Because the incoming data needs to match the Data Cloud data model objects
- [ ] Because Data Cloud does not support special characters when ingesting data

---
12. Brad, the Data Cloud Admin at Cosmic Machinery, is using Data Explorer to analyze CRM leads. He needs to identify all customers whose email domain is '@cosmicmachines.com', as this domain belongs to a major enterprise the company is keen to partner with. What is the most efficient way for him to accomplish this task, if he knows beforehand that there are fewer than 100 records?
- [x] Use a filter with the operator 'like' and add the wildcard '%'
- [ ] Use a filter with the operator 'in'
- [ ] Split the email address into a new 'Domain' field and use the 'equals' operator
- [ ] Export all the data and use Excel to filter only the rows that contain @cosmicmachines.com

---
13. Cosmic Chemicals, a company specializing in chemical mixtures, operates in three regions: the Americas, Europe, and Australia. Each region maintains its own Salesforce CRM instance. The company engaged a Data Cloud consultant to implement Data Cloud within the Americas instance, as it serves as the primary hub. During the business requirements gathering phase, the consultant discovered that data analysis across all three regions is needed within Data Cloud. What should the consultant recommend to meet this requirement?
- [ ] Create two additional connections to support Europe and Australia
- [ ] Spin up Data Cloud in each region
- [ ] Create three connections to support all three regions
- [ ] Migrate the Europe and Australia orgs into the America org

![[Pasted image 20250521074919.png]]

---
>[!danger]

14. Cosmic Tech is experiencing issues with unstructured file updates not appearing in Data Cloud, even after uploading documents to the correct Amazon S3 bucket. They're using a connected app with OAuth and a Lambda function for notifications.  
Which two misconfigurations could be causing the issue?  
- [x] The OAuth scopes only included api and refresh_token, but not cdp_ingest_api.
- [x] The connected app was created with the correct scopes but is missing a properly associated .crt certificate file.
- [ ] The private key (.pem) was uploaded instead of the public key (.crt) to the connected app certificate field.
- [ ] The AWS Lambda function was built using the GCS zip package instead of the S3-specific installer script.

---

15. What two file types are available when creating a new Amazon S3 Data Stream?  
*Choose 2 answers*
- [ ] JSON  
- [x] CSV  
- [ ] XML  
- [x] Parquet  

---
16. When normalizing customer data for setting up Data Cloud in a new organization, a Data Cloud admin discovered that all customers have mailing address information that needs to be mapped according to the Customer 360 Data Model.  
*Choose 1 answer*
- [ ] Contact Point Address  
- [ ] Individual  
- [ ] Party Identification  
- [ ] Contact Point OTT Service  

---
17. Cosmic Enterprises has been using Data Streams in Data Cloud to bring in customer engagement data from various sources. They now need to remove a Data Stream that is no longer required. However, they want to ensure that deleting it does not negatively impact other downstream processes.  
*Choose 2 answers*
- [ ] If a Data Stream is associated with a Data Kit, it can still be deleted without any restrictions.  
- [x] Before deleting a Data Stream, they must ensure that its underlying Data Lake Object (DLO) is not mapped to a Data Model Object (DMO).  
- [ ] Deleting a Data Stream removes only the configuration settings, but the underlying Data Lake Object (DLO) and its data records remain intact.  
- [x] The underlying Data Lake Object (DLO) must be freed of all dependencies, including any references in Data Transforms, before deleting the Data Stream.  

>[!danger]
>
**Before deleting a Data Stream**, its _Data Lake Object (DLO) must not be mapped to a Data Model Object (DMO)_. ==If it is still mapped, the deletion will not be allowed==. The DLO must not have any dependencies, including references in Data Transforms. If the DLO is still in use, the Data Stream cannot be deleted.
==Deleting a Data Stream does not just remove the configuration==; _it also deletes the underlying DLO and all its associated records_. 
==A Data Stream cannot be deleted if it is associated with a Data Kit==. It must first be removed from the Data Kit before deletion.

---
14. Rick, the marketing head at Cosmic Flowers, is reaching out to the Data Cloud Admin, as he needs permissions specifically to set up identity resolution rulesets as part of a marketing campaign analysis.  
*Choose 1 answer*
- [ ] Data Cloud Admin  
- [ ] Data Cloud User  
- [x] Data Cloud Marketing Admin  
- [ ] Data Cloud Marketing Specialist  

---
15. What are the two available options for authenticating into Amazon S3 when setting up a new Amazon S3 connection in Salesforce Data Cloud?  
*Choose 2 answers*
- [ ] Unique Key Based  
- [x] Access Key/Secret Based  
- [ ] MFA Based  
- [x] Identity Provider Based  

>[!danger]
When setting up a new Amazon S3 Connection, there are two authentication options that the user can select: ==Access Key/Secret Based== and ==Identity Provider Based==.
If the user selects Access Key/Secret Based, then the programmatic username and password need to be provided. On the other hand, if Identity Provider Based is selected, the user must provide the IAM Role Name and the External ID.
Neither Unique Key Based or MFA Based are available options.

---
16. Cosmic Headphones uses Marketing Cloud Engagement for their digital channels strategy, such as email, mobile, social media and web customer engagements. They hired a Data Cloud Consultant to set up several connectors to analyze data across different sources, including Marketing Cloud Engagement. The head of marketing is asking the consultant if it is possible to pull Standard Data Engagements from Marketing Cloud Engagement in real time with the existing connector.  
*Choose 1 answer*
- [ ] Clarify that there is no connector for Marketing Cloud Engagement  
- [ ] Accept the requirement, as the connector allows for real-time refreshes on Standard Data Engagements  
- [x] Clarify that the standard connector allows for hourly refreshes on Standard Data Engagements  
- [ ] Clarify that the standard connector allows for daily refreshes on Standard Data Engagements  

> B2C Commerce

|Data Stream Name|Data Type|REFRESH MODE|REFRESH SCHEDULE|
|---|---|---|---|
|BundleProduct|Other|Full Refresh|Daily|
|GoodsProduct|Other|Full Refresh|Daily|
|MasterProduct|Other|Full Refresh|Daily|
|ProductCatalog|Other|Full Refresh|Daily|
|ProductCategory|Other|Full Refresh|Daily|
|ProductCategoryProduct|Other|Full Refresh|Daily|
|ProductOption|Other|Full Refresh|Daily|
|ProductOptionValue|Other|Full Refresh|Daily|
|ProductProductOption|Other|Full Refresh|Daily|
|SalesOrder|Engagement|Upsert|Hourly|
|SalesOrderCustomer|Profile|Full Refresh|Hourly|
>  Marketing Cloud Engagement

|Data Type|Refresh Schedule|
|---|---|
|Standard|Daily|
|Standard Data Engagements|Hourly|
|Data Extension Full Extract|Daily|
|Data Extension Delta Extract|Hourly|
> Salesforce CRM

| Type        | Schedule         |
| ----------- | ---------------- |
| Full        | Every other week |
| Incremental | Every 10 minutes |

---
23. Cosmic Car Rentals has set up Data Cloud as part of their customer data unification strategy. They have identified that they can use the ==driver license number== of all their customers as a means for identity resolution. What Data Cloud feature can be used in this case?  
*Choose 1 answer*
- [x] Party Identifier  
- [ ] SKU  
- [ ] Foreign Key  
- [ ] Primary Key  

---
24. Maya, a Data Cloud consultant, is tasked with ensuring that each customer record ingested from various external sources has a unique identifier for effective tracking and management within Data Cloud. What function should she recommend to fulfill this requirement?  
*Choose 1 answer*
- [x] UUID  
- [ ] Unique ID  
- [ ] case  
- [ ] sequence  



