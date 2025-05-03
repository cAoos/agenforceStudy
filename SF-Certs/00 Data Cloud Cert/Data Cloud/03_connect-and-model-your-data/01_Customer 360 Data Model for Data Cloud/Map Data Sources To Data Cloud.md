
In the **Northern Trail Outfitters (NTO)** example, Pia begins modeling by identifying all data sources and confirming data interpretations with stakeholders. Once planned, she logs in to **Data Cloud** to map relationships between data sources and **Data Model Objects (DMOs)**.

---

## ✅ Best Practices for Data Modeling

When creating your data model, keep the following in mind:

- 🔑 **Understand the Primary Key**  
  Each data source must have a unique identifier for its rows.


- 🧬 **Preserve Individual ID Integrity**  
  This is vital for the **identity resolution process**.


- 🔗 **Identify Foreign Keys**  
  Example: `product_id` in `sales_order_details` links to a product table.


- 🔁 **Determine Mutability**  
  Is the data static or does it require future updates?


- 🧮 **Consider Transformations**  
  Apply formulas or calculated fields if needed.


- 📋 **Review Attributes**  
  - Resolve overlaps between sources.  
  - Define trusted sources for overlapping fields.


- 🔐 **Gather Authentication Info**  
  Required to connect each data stream.


- ⏱️ **Note Data Update Frequency**  
  Helps in setting refresh strategies.

---

## 🔄 Take Everything Into Account

### Pia’s Mapping Steps (Website Engagement DMO):

1. Go to **Data Streams** tab.
2. Select the relevant data stream.
3. Click **Start Data Mapping**.
4. Click **Select Objects**, then **+ Individual**.
5. Click **Done** to return.
6. Map fields:
   - `First Name` → `First Name`
   - `Last Name` → `Last Name`
7. Add all needed mappings.
8. Click **Save & Close**.

> 🔁 **Key Mapping**: `Individual Id` is mandatory for **Identity Resolution**.

This allows NTO to:
- Track interactions on their **online store**
- Use insights for **segmentation**
- Understand the customer journey

---
