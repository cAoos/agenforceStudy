A **data source brought into Data Cloud**, for example, a _Marketing Cloud Engagement customer data extension_. These data streams can be based on **batched data** or **real-time data streams**.
## 🧠 Review Data Terminology

| **Term**                                | **Definition**                                                                               |
| --------------------------------------- | -------------------------------------------------------------------------------------------- |
| **Data Stream**                         | A data source ingested into Data Cloud.                                                      |
| **[[Data lake]] Object (DLO)**          | A storage container for the data ingested into data streams.                                 |
| **Data Model Object ([[03 DMO\|DMO]])** | A Data Cloud object created from data streams, insights, and other sources.                  |
| **Customer 360 Data Model**             | Data Cloud’s standard canonical data model. Ingested data is mapped to DMOs from this model. |
| **Starter Data Bundles**                | Salesforce-defined data streams that include mapping to the Data Cloud DMO structure.        |

> 🔎 Refer to the *Data Cloud Glossary of Terms* for a complete list of definitions.

---
## 🔗 Create a Data Stream

### 1. Connect Your Data Sources

Before ingesting data into Data Cloud:
- An **admin must configure** the data sources.
- Supported sources include:
  - Other Salesforce orgs
  - Marketing Cloud Engagement business units
  - External platforms
  - CSV files

✅ For this guide, a Service Cloud org is already connected to your Developer org.

---

### 2. Navigate to Data Cloud

- Open the **App Launcher** (grid icon).
- Search for and select **Data Cloud**.

---

### 3. Create a Data Stream from a Data Bundle

Follow these steps to add a data stream:

1. Go to the **Data Streams** tab.
2. Click **New**.
3. Under **Connected Sources**, select **Salesforce CRM**, then click **Next**.
4. The **Salesforce Org** is pre-selected.
5. Choose the **Sales Data Bundle** → Click **Next**.
6. Keep the default selections and click **Next**.
7. Click **Deploy**.

✅ **Three new data streams** are created.

> ⏳ These may take a few minutes to process. If issues occur, wait and retry.

---

## 🧮 Create a Formula Field

Starter Data Bundles are pre-mapped to the **Customer 360 Data Model**, and you can extend them by adding **formula fields** to:
- Standardize data formats
- Add join keys
- Add flags for specific conditions (e.g., "Has Birthday before 1991")

---

### ➕ Add a Formula Field: *Identify US-Based Leads*

1. In **Data Stream** tab, find and click `Lead_Home`.
2. Click **New Formula Field**.
3. Configure the field as follows:

| **Field** | **Value** |
|-----------|-----------|
| Field Label | `Is US Based` |
| Field API Name | `Is_US_Based` |
| Formula Return Type | `Text` |
| Transformation Formula | See below |

```js
IF(sourceField['Country'] == "USA" || sourceField['Country'] == "United States", "TRUE", "FALSE")
```

