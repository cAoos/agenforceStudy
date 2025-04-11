# 📘 Data Cloud Standard Permission Sets

A **permission set** defines the access and visibility Salesforce users have to data and features in **Data Cloud**. There are **six standard permission sets** provided. These can be **combined** with other Salesforce permission sets, though creating **custom Data Cloud permission sets** is not recommended.

> 💡 **Tip**  
> To determine your org's Data Cloud license, go to `Setup > Permission Sets`, and check the **license field** of your standard permission sets.  
> - If the license is `Data Cloud`, this guide applies.  
> - If the license is `Customer Data Platform`, refer to the **Customer Data Platform Standard Permission Sets** documentation.

> ⚠️ **Important**  
> Naming may differ during the **Enhanced Security Migration Period**. See the relevant documentation on **Data Cloud Permission Set Names**.

---

## 👤 System Administrator

A **System Administrator profile** or equivalent permissions are required to:

- Manage and assign users via Setup
- Access Data Cloud Setup

>You **do not** need the `Data Cloud Admin` permission set to access Data Cloud Setup. Anyone with access to Salesforce Setup can configure Data Cloud.

---

## 🔐 Standard Data Cloud Permission Sets

These sets can be combined with other Salesforce permissions.

| Permission Set | Description |
|----------------|-------------|
| **Data Cloud Admin** | Full access to all Data Cloud functionality, including data model mapping, data streams, identity resolution, and insights. |
| **Data Cloud User** | View-only access to Data Cloud features. |

---

## 📈 Marketing-Specific Permission Sets

Available to orgs with the **Segmentation and Activation Add-On License**, commonly used with **Marketing Cloud Engagement** and **third-party apps**. These can be combined with other permission sets.

| Permission Set | Description |
|----------------|-------------|
| **Data Cloud Marketing Admin** | Handles configuration, support, maintenance, and internal audits. |
| **Data Cloud Data Aware Specialist** | Maps data to the model, creates data streams, resolution rulesets, and insights. |
| **Data Cloud Marketing Manager** | Manages segmentation strategies and creates activation targets and activations. |
| **Data Cloud Marketing Specialist** | Creates segments. |

---

## 📊 Feature Access Matrix

| Feature | System Admin | DC Admin | DC User | Mkt Admin | Data Aware Specialist | Mkt Manager | Mkt Specialist |
|--------|:-------------:|:--------:|:-------:|:---------:|:----------------------:|:-----------:|:--------------:|
| **Data Cloud Setup** | ✅ Full |  |  |  |  |  |  |
| **Data Space Management** | ✅ Full |  |  |  |  |  |  |
| **Data Additions to a Data Space** |  | ✅ Full |  | ✅ Full | ✅ Full |  |  |
| **Data Streams** |  | ✅ Full | 👁 View | ✅ Full | ✅ Full | 👁 View | 👁 View |
| **Data Shares** |  | ✅ Full | 👁 View | 👁 View | ✅ Full | 👁 View | 👁 View |
| **Data Lake Objects** |  | ✅ Full | 👁 View | ✅ Full | ✅ Full | 👁 View | 👁 View |
| **Data Transforms** |  | ✅ Full | 👁 View | ✅ Full | ✅ Full | 👁 View | 👁 View |
| **Data Model** |  | ✅ Full | 👁 View | ✅ Full | ✅ Full | 👁 View | 👁 View |
| **Data Graphs** |  | ✅ Full | 👁 View | ✅ Full | ✅ Full | 👁 View | 👁 View |
| **Identity Resolution** |  | ✅ Full | 👁 View | ✅ Full | ✅ Full | 👁 View | 👁 View |
| **Data Explorer** |  | ✅ Full | 👁 View | ✅ Full | ✅ Full |  |  |
| **Profile Explorer** |  | ✅ Full | 👁 View | ✅ Full | ✅ Full |  |  |
| **Calculated Insights** |  | ✅ Full | 👁 View | ✅ Full | ✅ Full | 👁 View | 👁 View |
| **Einstein Studio AI Models** |  | ✅ Full | 👁 View | ✅ Full | ✅ Full | 👁 View | 👁 View |
| **Data Action + Targets** |  | ✅ Full | 👁 View | ✅ Full | ✅ Full | 👁 View | 👁 View |
| **Segments** |  |  | ✅ Full | 👁 View | ✅ Full | ✅ Full |
| **Activation + Targets** |  |  | ✅ Full | 👁 View | ✅ Full | 👁 View |
| **Communication Capping Setup** | ✅ Full |  |  |  |  |  |  |
| **Communication Capping Configuration** |  | ✅ Full |  |  |  |  |  |
| **Unstructured Data** |  | ✅ Full | 👁 View | ✅ Full | ✅ Full | 👁 View | 👁 View |
| **Search Index Configurations** |  | ✅ Full | 👁 View | ✅ Full | ✅ Full | 👁 View | 👁 View |

---

## 🔑 Legend

- ✅ Full — Full Access  
- 👁 View — View Only  
- Blank — No Access

---

Let me know if you'd like this version in a downloadable `.md` file or integrated into another note!
