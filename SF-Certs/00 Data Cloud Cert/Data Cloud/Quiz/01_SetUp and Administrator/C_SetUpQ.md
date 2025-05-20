1. Noel is the Data Cloud Administrator at Cosmic Clothing, a global retail company with two main clothing brands: Cosmic Shirts and Cosmic Pants. He has set up Data Cloud within the company's Salesforce instance and needs to ensure that data is segregated by brand. This way, users associated with each brand can only view and work with data relevant to their specific brand. Which Data Cloud feature will enable Noel to achieve this?
- [x] Data Spaces
- [ ] Data Areas
- [ ] Data Partitioning
- [ ] Data Segregations

2. Which of the following object types are available for viewing in Data Explorer?
- [ ] Identity Resolutions, Segments, Data Transforms
- [ ] Data Shares, Data Spaces, Activations
- [ ] Opportunities, Leads, Quotes
- [x] Data Lake, Data Model, Calculated Insights


2. Cosmic Bank is using Data Cloud to track customer interactions with their new, revamped website. They have created a calculated insight to track customer interaction with the new site, with information such as how often their users are logging in. The bank's Data Cloud Admin has been requested to perform certain automated actions when the number of logins reaches a certain, critically low threshold. What automation tool could the admin use to fulfill this business requirement?
- [ ] Set up an external tool to monitor login thresholds and integrate it with Salesforce for triggering actions.
- [ ] Use a Calculated Insight to track customer logins and manually monitor when a threshold is reached.
- [x] Set up Data Cloud-Triggered Flows to automatically trigger actions when a threshold is reached in a Calculated Insight
- [ ] Subscribe to a standard report on the Calculated Insight so the admin receives an automated email with the results periodically.

4. A Data Cloud Admin is managing a Salesforce Data Cloud instance for a company that has multiple brands and departments around the globe. The company needs to segregate data for the different departments in different countries. Which feature should the admin use to accomplish this?
- [ ] Create multiple Data Cloud instances for each department.
- [x] Use Data Spaces to organize and segregate data by department.
- [ ] Rely on reports for filtering by department.
- [ ] Utilize separate permission sets for each department without any additional segregation.

5. Cosmic Finance set up an Amazon S3 data stream in Data Cloud using a specific folder and wildcard file name. Later, they decided to update the stream to point to a new folder containing historical records. Which two actions are true regarding how Data Cloud handles file ingestion in this updated scenario?
- [x] Wildcards can be used in file names to retrieve multiple matching files each time the stream runs.
- [ ] If no specific file name is entered, Data Cloud will ignore the directory until a file name is specified.
- [x] To ingest historical files from the new folder, the team must manually perform a one-time refresh of all files.
- [ ] Data Cloud will automatically ingest all files in the new folder regardless of their last modified timestamp.

6. A Data Cloud admin needs to bring sales data into an org that has Data Cloud. The sales data resides in another Salesforce instance that utilizes Sales Cloud. What is the most efficient way she can use to create this data stream?
- [ ] With an orchestration platform
- [x] With CRM Starter Bundle
- [ ] With manual data loads
- [ ] With the Sales Cloud To Data Cloud API

7. To ensure proper data governance, Cosmic Engines, a global company that rents aircraft engines, wants to directly integrate operational and performance data from their engines—collected through proprietary software—into their Data Cloud instance. What method could a Data Cloud consultant recommend to ensure no errors or inaccuracies are introduced during the integration process?
- [ ] Data Loader  
- [x] Ingestion API  
- [ ] Change Sets  
- [ ] Data Spaces  

---

8. Cosmic Makeup's Data Cloud Admin has been collaborating with the marketing team to unify customer profiles using various Data Cloud features. After an evaluation, the marketing head needs to review the unified profile of a specific individual to check for potential discrepancies. Which Data Cloud feature should the Data Cloud Admin recommend to locate and assess this individual's profile?
- [x] Profile Explorer  
- [ ] Data Explorer  
- [ ] Data Streams  
- [ ] Identity Resolutions  

---

9. A company operates several brands and needs to unify customer profiles across all brands while ensuring that each brand's data remains separated for reporting and access control. What is the most effective solution using Salesforce Data Cloud?
- [ ] Store brand data in different objects within a single instance and manually link customer profiles across objects  
- [ ] Combine all brand data into a single space and rely on user roles to limit access to each brand's data  
- [x] Use Data Spaces to segment the data by brand while unifying customer profiles across brands  
- [ ] Create separate Data Cloud instances for each brand and use external tools for profile unification  

---

10. Angel, the Data Cloud Admin at Cosmic Computers, has configured and mapped Data Streams within his Salesforce instance, where they have commissioned Data Cloud. The company has acquired a smaller electronics firm, which has another Salesforce instance that will also contain Data Cloud and that will require the exact, same Data Streams that are already configured. What is the best approach Angel can take to use the same Data Streams in the new org?
- [ ] Use an orchestration tool such as Boomi or Zapier to move streaming metadata from one org to the other  
- [ ] Use a data migration tool such as Workbench, Data Loader, or Ant Migration Tool  
- [ ] Manually configure and map the Data Streams to ensure no mistakes are made  
- [x] Create a Data Kit with the configured Data Streams and use Package Manager to distribute it to the new org  

---
11. Lisa is a Data Cloud Admin at Cosmic TV, a streaming services company located in East Asia. Lisa is about to create a new stream of data for their company's customer base, which resides in an external data lake, and will contain demographic information such as email, phone, address, etc. What data stream category should she choose for this use case?
- [ ] Engagement Data  
- [x] Profile Data  
- [ ] Other Data  
- [ ] Demographic Data  

---
12. Mike, the system admin for Cosmic Hospitals, is setting up Data Cloud for his Salesforce instance for the first time. What permission set does he need to assign to himself first so he can access all functionality within Data Cloud?
- [ ] A. Data Cloud User
- [x] B. Data Cloud Admin
- [ ] C. Data Cloud Marketing Admin
- [ ] D. Data Cloud Aware Specialist

---

13. Cosmic Legal is building an internal Agentforce assistant powered by unstructured legal documents stored in Amazon S3. They want to ingest these files into Data Cloud to power their RAG and automation workflows. Which two actions must they complete to ensure the unstructured data is successfully available to Agentforce through Data Cloud?
- [x] A. Create a UDLO and map it to a UDMO, ensuring file types are supported and directory paths are properly aligned.
- [ ] B. Upload files into a nested folder structure within the S3 bucket so Agentforce can index subcategories.
- [x] C. Leave the search index checkbox enabled to automatically chunk and prepare the unstructured data for use in Agentforce.
- [ ] D. Store the private/public RSA key pair directly in the UDLO configuration to enable OAuth with Agentforce.

---
