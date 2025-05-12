>[!important] **Reconciliation rules** determine **which data values are selected** for display in that profile.
>- For example, if two sources provide the same email address, reconciliation rules define which one will appear in the unified profile.

---

## 🧠 Types of Reconciliation Rules

| Rule             | Description |
|------------------|-------------|
| **🕒 Last Updated** | Selects the most recently updated value. Useful when some data (e.g., service interactions or preference updates) changes more frequently. |
| **🔁 Most Frequent** | Selects the most commonly occurring value across all sources. |
| **📊 Source Sequence** | Lets you prioritize sources by preference. For example, prefer **Commerce Cloud** first, and **S3** last. Ideal for controlling data trustworthiness. |

---

## 🎯 Rule Application Levels
- Reconciliation rules can be applied at both:
  - **Object level**
  - **Field level**
![[reconciliation-rules-level.png]]
> 📌 Example:  
> In a profile, **Loyalty Balance** and **Loyalty Tier** may use the **Source Sequence** rule (2) instead of the default **Most Frequent** rule (1).

---

## 🗃️ What Happens to Unselected Data?

Even if a value isn't selected for display, **all unique data points remain stored** in the customer profile.  
✅ So no important data is lost.  
> Example: A user may have two emails — both are retained, even if only one is shown.

---

💡 **Tip:** Choose reconciliation rules based on data freshness, frequency, or source reliability to ensure the most accurate customer profiles.


https://trailhead.salesforce.com/content/learn/modules/data-cloud-connectors-and-integrations

