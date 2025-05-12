**Prompt Builder** allows you to create, test, customize, and manage prompt templates **using** your *CRM data* to enhance daily workflows and business operations. It enables **generative AI** experiences across desktop and mobile, automating tasks such as generating lead emails or reviewing customer cases.

### Features of Prompt Builder
- **Prompt Ingredients**: Instructions, participants, context, goals, relationships, constraints, and CRM data.
- **Flow Builder Integration**: Add dynamic prompts with conditional logic.
- **Testing Workspace**: Iterate and refine templates with real-time testing.

---

## Use Cases for Prompt Builder

### 1. **Email Generation**
Use case: **Linda Rosenberg**, a Salesforce admin, creates personalized **lead generation emails** using **CRM data** (e.g., contact names, locations). She integrates **Flow Builder** to dynamically adjust content based on customer events.
  
**Template Example**:

| Field            | Value                                     |
| ---------------- | ----------------------------------------- |
| Sender's Title   | {!$Input:Sender.Title}                    |
| Recipient's Name | {!$Input:Recipient.Name}                  |
| Event Name       | {!$FLOW:Check_Events_In_Lead Area.Prompt} |

**Generated Output**:
```
Subject: Join us at "Floating on Clouds" event on September 18!
Hi [Recipient Name],
You're invited to our upcoming event for Cloud Kicks customers. Join us to network and preview new products.
Best regards,
[Sender Name]
```

---

### 2. **Field Generation**
Generate **summaries of open cases** for sales teams before calls. Integrate with **Flow Builder** to pull up-to-date case data from CRM.

**Field Generation Example**:

| Case Status      | Description                                    |
|------------------|------------------------------------------------|
| Escalated        | Fraudulent activity suspicion in shoe order.   |
| On Hold          | Shipping delays or incorrect product delivery. |

**LLM Generated Summary**:
```
There are 8 open cases, 5 escalated. The issues include fraudulent activity, shipping delays, and incorrect deliveries.
```

---

>[!danger]
>Text Generation template: Text Generation templates do not exist.


>[!important] Field Generation template
>Field generation prompt templates generate content to be used within Lightning Experience fields on desktop or mobile.

>[!danger] Field template
>Generative Field templates do not exist.

>[!important] Sales Email template
>The Sales Email template generates emails based on the prompt template.


