1. A customer wants to use the transactional data from their data warehouse in Data Cloud.  
They are only able to export the data via an SFTP site.  
How should the file be brought into Data Cloud?
- [x] Ingest the file with the SFTP Connector.
- [ ] Ingest the file through the Cloud Storage Connector.
- [ ] Manually import the file using the Data Import Wizard.
- [ ] Use Salesforce's Dataloader application to perform a bulk upload from a desktop.

2. When performing segmentation or activation, which time zone is used to publish and refresh data?
- [ ] Time zone specified on the activity at the time of creation
- [ ] Time zone of the user creating the activity
- [ ] Time zone of the Data Cloud Admin user
- [x] Time zone set by the Salesforce Data Cloud org

>[!danger] 
>The **time zone** that is used to _publish_ and _refresh data_ when performing segmentation or activation is D. ==Time zone set by the Salesforce Data Cloud org==. 
>This time zone **determines when the segments are scheduled** to refresh and when the _activations are scheduled to publish_. Therefore, it is important to consider the time zone difference between the Data Cloud org and the destination systems or channels when planning the segmentation and activation strategies.


3. Cumulus Financial is currently using Data Cloud and ingesting transactional data from its backend system via an S3 Connector in upsert mode. During the initial setup six months ago, the company created a formula field in Data Cloud to create a custom classification. It now needs to update this formula to account for more classifications.  
What should the consultant keep in mind with regard to formula field updates when using the S3 Connector?
- [ ] Data Cloud will initiate a full refresh of data from S3 and will update the formula on all records.
- [ ] Data Cloud will only update the formula on a go-forward basis for new records.
- [ ] Data Cloud does not support formula field updates for data streams of type upsert.
- [x] Data Cloud will update the formula for all records at the next incremental upsert refresh.

4. Luxury Retailers created a segment targeting high value customers that it activates through Marketing Cloud for email communication. The company notices that the activated count is smaller than the segment count.  
What is a reason for this?
- [ ] Marketing Cloud activations apply a frequency cap and limit the number of records that can be
- [ ] Data Cloud enforces the presence of Contact Point for Marketing Cloud activations. If the
- [ ] Marketing Cloud activations automatically suppress individuals who are unengaged and have not
- [ ] Marketing Cloud activations only activate those individuals that already exist in Marketing Cloud.

> [!danger] 
> **Data Cloud requires a Contact Point for Marketing Cloud activations**, which is a _record that links an individual to an email address_. This ensures that the individual has given consent to receive email communications and that the email address is valid. If the individual does not have a related Contact Point, they will not be activated in Marketing Cloud. This may result in a lower activated count than the segment count. Data Cloud Activation, Contact Point for Marketing Cloud

5. Northern Trail Outfitters wants to implement Data Cloud and has several use cases in mind.  
Which two use cases are considered a good fit for Data Cloud?  
*Choose 2 answers*
- [x] To ingest and unify data from various sources to reconcile customer identity
- [ ] To create and orchestrate cross-channel marketing messages
- [x] To use harmonized data to more accurately understand the customer and business impact
- [ ] To eliminate the need for separate business intelligence and IT data management tools

6. What does it mean to build a trust-based, first-party data asset?
- [x] To provide transparency and security for data gathered from individuals who provide consent
- [ ] To provide trusted, first-party data in the Data Cloud Marketplace that follows all compliance
- [ ] To ensure opt-in consents are collected for all email marketing as required by law
- [ ] To obtain competitive data from reliable sources through interviews, surveys, and polls
7. What is the result of a segmentation criteria filtering on City | Is Equal To | 'San José'?
- [ ] Cities containing 'San José’, 'San Jose’, 'san jose’, or 'san jose’
- [ ] Cities only containing 'San Jose' or 'san jose’
- [ ] Cities only containing 'San Jose' or 'San Jose'
- [x] Cities only containing 'San José’ or 'san josé'
>[!danger]
>This is because the **segmentation criteria is case-sensitive** and **accent-sensitive**, meaning that it will only match the exact value that is entered in the filter1. Therefore, cities containing 'San Jose’, 'san jose’, or ‘San Jose’ will not be included in the result, as they do not match the filter value exactly.


8. During a privacy law discussion with a customer, the customer indicates they need to honor requests for the right to be forgotten. The consultant determines that Consent API will solve this business need.  
*Choose 2 answers*
- [ ] Data deletion requests are reprocessed at 30, 60, and 90 days.
- [ ] Data deletion requests are processed within 1 hour.
- [x] Data deletion requests are submitted for Individual profiles.
- [x] Data deletion requests submitted to Data Cloud are passed to all connected Salesforce clouds.

>[!danger]
>(Answer C): **The Consent API in Salesforce is designed to handle data deletion requests specifically for individual profiles**. This means that when a request is made to delete data, **it is targeted at the personal data associated with an individual's profile in the Salesforce system.**

>[!danger]
>(Answer D): When a data **deletion request** is made through the ==Consent API== in Salesforce Data Cloud, the request is _not limited to the Data Cloud alone_. Instead, **it propagates through all connected Salesforce clouds, such as Sales Cloud, Service Cloud, Marketing Cloud, etc.**

9. To import campaign members into a campaign in Salesforce CRM, a user wants to export the segment to Amazon S3. The resulting file needs to include the Salesforce CRM Campaign ID in the name.  
*Choose 2 answers*
- [x] Include campaign identifier in the activation name.
- [ ] Hard code the campaign identifier as a new attribute in the campaign activation.
- [x] Include campaign identifier in the filename specification.
- [ ] Include campaign identifier in the segment name.

>[!danger]
>==The activation name== and the ==filename specification== are both configurable settings in the **activation wizard**, where the user can enter the campaign identifier as a text or a variable. The activation name is used as the prefix of the filename, and the filename specification is used as the suffix of the filename. For example, if the activation name is “Campaign_123” and the filename specification is “{segmentName}_{date}”, the resulting file name will be “Campaign_123_SegmentA_2023-12-18.csv”. This way, the user can easily identify the file that corresponds to the campaign and import it into Salesforce CRM.


10. How can a consultant modify attribute names to match a naming convention in Cloud File Storage targets?
- [ ] Use a formula field to update the field name in an activation.
- [ ] Update attribute names in the data stream configuration.
- [x] Set preferred attribute names when configuring activation.
- [ ] Update field names in the data model object.
