A **data model object** is a _grouping or way to organize data from data streams, insights, and other sources_. 
DMOs can be standard or can be custom, based on business need. 

## Common DMOs

Let’s take a look at some data model objects you can run into as you begin mapping out your data model. This list isn’t exhaustive, but it gives you a good idea of the more common data model objects.

| DMO                   | Description                                                                                                                                                                                                         | Attribute Example Used in Segmentation                                                                          |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| Contact Point Email   | Email address for an individual and additional information related to that address, including deliverability status, purpose, time zone, and preferences.                                                           | jdoe@example.com                                                                                                |
| Contact Point Phone   | Phone number for an individual and additional information related to that number, including, purpose, time zone, and whether it can receive SMS messages.                                                           | 15555551212                                                                                                     |
| Contact Point Address | Physical mailing address for an individual and additional information related to that address, includes business or personal use, country, region, and preferences.                                                 | 123 Main St, Big City, CA 12345, USA                                                                            |
| Individual            | Attributes that represent a person, including first and last names, birthday, and data and privacy preferences.                                                                                                     | First Name of customer                                                                                          |
| Party Identification  | Defines a way to identify a person or organization, depending on the channel or method used to highlight that information. Use this information to help identify people, typically customers using some type of ID. | Driver’s license, Customer ID, Loyalty number, or a Salesforce CRM Contact ID value, such as 0033000000D8cuIQAA |
| Product Catalog       | Defines anything you plan to sell or any part of a product to track for service purposes, including internal and external IDs and last modified date.                                                               | Women’s shoes over $50                                                                                          |
| Sales Order           | Defines revenue, purchases, and sales orders, including purchase totals, IDs, and shipping information.                                                                                                             | Cart value over $500                                                                                            |
| Email Engagement      | Defines details around a specific action, such as a person opening a message at a specific date and time.                                                                                                           | Email open on March 1, 2022                                                                                     |
| Case                  | Defines any logged issues or support tickets, including an associated account or user, when the issue was created, and a description.                                                                               | Open tickets >1 this past year                                                                                  |
## Key DMOs:

|Data Model Object|Purpose|
|---|---|
|**Individual**|Core identity for a person|
|**Party Identification**|Handles alternate names, nicknames, variations|
|**Contact Point Email**|Stores multiple email addresses|
|**Contact Point Phone**|Handles phone numbers|
|**Contact Point Address**|Stores addresses (work, home, etc.)|
