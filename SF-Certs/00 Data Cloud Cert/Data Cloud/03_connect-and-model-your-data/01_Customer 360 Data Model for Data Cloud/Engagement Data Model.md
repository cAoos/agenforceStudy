In **Data Cloud**, *engagement data* refers to the actions individuals take. At its core, each **engagement** should include:

- **Who** the engagement is for  
- **Why** the engagement occurred  
- **How** the engagement took place  

📌 Example: *"The engagement took place with Rachel Rodriguez via an email message as part of a marketing campaign."*

This information is stored within the **Engagement Subject Area**, which helps answer the core marketing question:

> “Who are my customers and what do they do?”

---
## DMOs in the Engagement Subject Area

The **Engagement Subject Area** includes several **Data Model Objects (DMOs)**, each representing a unique type of engagement:

| Engagement DMOs |
|-----------------|
| Device Application Engagement |
| Email Engagement |
| Engagement Channel Type |
| Engagement Channel Type Consent |
| Engagement Topic |
| Message Engagement |
| Product Browse Engagement |
| Product Order Engagement |
| Sales Order Product Engagement |
| Shopping Cart Engagement |
| Shopping Cart Product Engagement |
| Web Search Engagement |
| Website Engagement |

---

## 📧 Email Engagement DMO

The **Email Engagement DMO** contains general information such as:

- Identifying data
- Related fields
- Over **50 attributes** per engagement

### Attributes Include:
- Person's identity
- Email name
- Timestamp and location
- Interaction details (clicks, opens, etc.)

### Example Use Case:
> Pia segments NTO customers by interaction:
> - Those who clicked a specific link  
> - Those who haven’t received an email in a long time

---

## 🔌 Pre-Mapped Data Bundles

**Data Platform** offers **[[bundles]]** that automatically map to engagement data. These prebuilt DMOs simplify modeling:

| Bundle | Description |
|--------|-------------|
| SFMC Email Engagement Bounce | Email bounces |
| SFMC Email Engagement Click | Clicks within email |
| SFMC Email Engagement Complaint | Spam complaints |
| SFMC Email Engagement Open | Email opens |
| SFMC Email Engagement Send | Emails sent |
| SFMC Email Engagement Unsubscribe | Unsubscribes |

---

## 🔗 Tie Engagement to Party

The **Individual Id** attribute in the **Email Engagement DMO** links engagements back to a specific person.

### Why It Matters:
- Enables **360° view** of the individual
- Provides **contextual** insights into behavior
- Helps **personalize** marketing efforts

🎯 Keep the **person and their actions** at the center of your data model to create relevant and productive relationships.

---

