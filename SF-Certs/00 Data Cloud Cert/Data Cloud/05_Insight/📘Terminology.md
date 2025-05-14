Understanding these key terms is essential for effective use of **segmentation** in Data Cloud.

## [[1_🔍Segment]]

## 🎯 Segment On
**Segment on** defines the **target object** used as the base for building the segment.  
Example: Customers, Accounts, Devices, etc.

## [[2_📤Publish|📤Publish]]
## [[3_🚀 Activate|🚀 Activate]]


![[segment-canvas.png]]

## 🧬 Attribute Types (1)

| Attribute Type     | Description                                                                                      | Example                 |
|--------------------|--------------------------------------------------------------------------------------------------|-------------------------|
| Direct Attributes  | One-to-one relationship with the segment target. Each entity has a single value for the attribute. | Postal Code, First Name |
| Related Attributes | One-to-many relationship. The entity can have **multiple values** for the same attribute.         | Purchase History, Devices|

---

> 💡 **Tip:** Understanding the distinction between **direct** and **related attributes** is critical when filtering and designing effective segments.

## 📊 Population (2)

- **Population** refers to the number of records within your current segment.
- This number updates:
  - After a **publish** action
  - Or when performing an **on-demand count**

---

## 🧱 Containers (3)

**Containers** allow you to structure filter logic using **AND/OR** relationships between attributes.

- You can **drag attributes into containers** to control how they're related.
- **Attributes in the same container**: Evaluated together (AND/OR logic applies within the group).
- **Attributes in separate containers**: Treated as separate conditions, not directly related.

> ⚠️ **Note**: Values are **not case sensitive**.

---

## 🔁 Container Logic Overview

| Scenario                | Description                                                                |
| ----------------------- | -------------------------------------------------------------------------- |
| **One Container**       | All attributes are evaluated together (typically using AND).               |
| **Multiple Containers** | Each container's logic is evaluated separately, combined by top-level AND. |

---

## 🧪 Container Example
![[container-example.png]]
Northern Trail Outfitters (NTO) wants to send an email to customers who purchased a **yellow scarf**.

### ✅ Using **One Container** (Exact match: Yellow Scarf)

**Container 1**
- `Product_Category` = "scarf"
- `Product_Description` = "yellow"
- **Logic**: AND

➡️ **Result**: Customers who bought a **yellow scarf**

---

### ⚠️ Using **Two Containers** (Broader logic)

**Container 1**
- `Product_Category` = "scarf"

**Container 2**
- `Product_Description` = "yellow"

➡️ **Result**: Customers who bought **a scarf of any color** AND **any yellow product**

---
1. **Where can you publish segments to?**
- [ ] The Segment Canvas Interface  
- [ ] Related attributes  
- [ ] Containers  
- [x] Activation targets  

2. **What are the one-to-one building blocks to create an audience segment?**
- [x] Direct attributes  
- [ ] Related attributes  
- [ ] Containers  
- [ ] Activation targets  
