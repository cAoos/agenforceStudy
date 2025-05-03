# 🧠 Customer 360 Data Model Terminology

The **Customer 360 Data Model** helps unify and organize customer data across Salesforce apps and external sources, making it accessible, standardized, and usable for marketing, analytics, and automation.

![[customer360-data-model.png]]

---

## 🗂️ Key Concepts

| Term                                  | Description                                                              |
| ------------------------------------- | ------------------------------------------------------------------------ |
| **[[00 Subject Area\|Subject Area]]** | Business concept grouping similar DMOs (e.g., Sales Orders, Engagement)  |
| **[[01 Data Stream\|Data Stream]]**   | Ingested data source (batch or real-time) like a customer data extension |
| **[[02 DLO\|DLO]]**                   | Data Lake Object – container for data from streams                       |
| **[[03 DMO\|DMO]]**                   | Data Model Object – structure organizing data (standard or custom)       |
| **[[04 Attribute]]**                     | A specific field within a DMO (e.g., First Name)                         |
| **[[Foreign Key]]**                   | Link that relates data sources (e.g., Customer ID)                       |

---

## 🧰 Why Use the Customer 360 Data Model?

- 🔄 Standardizes and connects data from different Salesforce clouds and external sources.
- 🧩 Supports **self-service data management**, even with complex pipelines.
- 🧠 Simplifies **data modeling** for marketers through pre-built **data bundles**.
- 🛠️ Enables **custom data models** tailored to your business needs.

---

## 🧱 Marketing Cloud Engagement Compatibility

> ⚠️ **No disruption** to your existing **Marketing Cloud Contact Model**.

- Your **Contact Builder model** remains unchanged.
- Data Cloud integrates **across all Salesforce clouds**, including Marketing Cloud.

---

## 🧬 Data Modeling in Action

### 🧩 Data Bundles
- Pre-built models for common marketing use cases (e.g., **customer engagement**, **loyalty**).
- Allow marketers to **standardize data** without deep technical knowledge.

---

## 🔗 Data Relationships and Identity Resolution

### 🔑 **Individual ID** is the key linking field

- It connects all contact points and identifiers to the core individual.
    
- Examples:
    
    - Many `Contact Point Email` → One `Individual`
        
    - Many `Contact Point Phone` → One `Individual`
        
    - One `Unified Link Individual` ↔ One `Individual` (1:1 relationship after identity resolution)
        

> Identity resolution ensures all data fragments (e.g., Rachel, Liz, Beth) are unified into a single profile.

