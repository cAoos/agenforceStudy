# 📘 Data Cloud Implementation: Initial Steps

## 🧭 Implementation Overview

| **Step** | **What You Do**                             | **Additional Info**                                                                                  |
| -------- | ------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| 1️       | **Create users and assign permission sets** | Permission sets define user access levels in Data Cloud.                                             |
| 2️       | **Connect to Salesforce data**              | Install **data bundles** and create **data streams**. Bundles are pre-modeled standardized datasets. |
| 3️       | **Connect to other sources**                | Integrate external data via connectors or data federation.                                           |
| 4️       | **Create data spaces (if applicable)**      | Default data space is included. Additional data spaces require purchase.                             |
| 5️       | **Prepare for ongoing maintenance**         | Set up **auditing** and **troubleshooting** procedures for sustainable management.                   |

---

## 👤 User Management

In **Data Cloud**, user access is controlled via **permission sets**. These determine what features and actions are available per user.

- You must be a **System Administrator** or have permissions that grant access to **Salesforce Setup** to assign permission sets and manage users.
    
- After creating users, assign them a **Data Cloud standard permission set** based on their role.
    

---

## 📑 Data Cloud Standard Permission Sets

|**Permission Set**|**Description**|
|---|---|
|`Data Cloud Admin`|Full access to all Data Cloud features, including data mapping, streams, identity resolution, and insights.|
|`Data Cloud User`|View-only access to Data Cloud features.|

---

## 🎯 Additional Segmentation and Activation Permission Sets

These are available if your org has the **Segmentation and Activation Add-on License**.

|**Permission Set**|**Description**|
|---|---|
|`Data Cloud Marketing Admin`|Full access, similar to Data Cloud Admin, with emphasis on marketing needs.|
|`Data Cloud Marketing Manager`|Manages segmentation strategy, activation targets, and activations.|
|`Data Cloud Marketing Data Aware Specialist`|Maps data, creates streams, identity resolution, and insights.|

> 📌 For **Customer Data Platform license users**, refer to the [Customer Data Platform Standard Permission Sets](https://help.salesforce.com/s/articleView?id=sf.c360_a_perm_sets.htm&type=5).

---

## ➕ Add Users and Assign Permission Sets

> ⚠️ This process is for **System Admins**. If you're not an admin, review for understanding only.

### 🔧 Steps to Assign Permission Sets

1. Navigate to **Data Cloud Setup**.
2. Under **User Management**, click **Users**.
3. Add new users or edit existing ones.
4. Select a user and click **Permission Set Assignments**.
5. Click **Edit Assignments**.
6. Select the appropriate **Data Cloud permission set** and click **Add**.
7. Click **Save**.

Once saved, users receive an email notification with login details. Make sure their accounts are ready before they log in.

> 🔁 Repeat the process for all additional users.