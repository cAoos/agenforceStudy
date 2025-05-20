
## What Is BYOL Data Sharing?

**Bring Your Own Lake (BYOL) Data Sharing** allows you to share selected **Data Cloud objects** with **third-party ecosystems** (e.g., Snowflake, BigQuery, Redshift) via a **zero-copy** approach.  
- 🔁 **No data is moved** — data is **shared and queried directly**.
- 📊 Enables **live access** to accurate, up-to-date Salesforce data.

---

## How Does Zero-Copy Data Sharing Work?

Zero-copy integration provides near real-time access to Data Cloud data **without loading it into the partner system**.

- Direct access to data in Data Cloud.
- Maintains **security** and **governance** standards.
- Connection is managed through a **Data Share Target**.

**Supported Partner Systems**:
- Snowflake
- Google BigQuery
- Amazon Redshift

---

## Shareable Data Cloud Objects

| Object Type | Description |
|-------------|-------------|
| **DLO** - Data Lake Object | Raw ingested data that is cleansed, transformed, and stored for computation and analysis. |
| **DMO** - Data Model Object | Harmonized data model composed of attributes from multiple sources (e.g., DLOs, data streams). Supports standard and custom DMOs. |
| **CIO** - Calculated Insight Object | DMOs created after insights are processed; useful for metrics and analytics. |

---

## Use Cases for Data Sharing

### 🔍 Analytical Use Cases
- Sales projection reports
- Cross-sell and up-sell analytics
- Marketing campaign performance
- Customer retention analysis
- Customer segmentation

### 🤖 AI and ML Use Cases
- Predictive models
- Recommendation engines
- Dynamic pricing and forecasting models

---

## Accessing Data Cloud from a Third-Party Partner

### Step-by-Step Setup

#### ✅ Step 1: Plan Your Data Strategy
- Identify required **DMOs**, **DLOs**, and **CIOs**.
- Example: For modeling pricing strategies, include objects like `Contact`, `Individual`, `OrderDetails`, and `MobileAppBehavioralEvents`.

#### 🔐 Step 2: Set Up Your Credentials
- Coordinate with both **Data Cloud** and **third-party partner** admins.
- Create necessary **users and credentials**.

#### 🧱 Step 3: Build Your Data Shares
- Assemble selected objects.
- Assign a **name** and a **data space** (logical data categorization).
- Save the share to set it to **active**.

#### 🌐 Step 4: Create Data Share Targets
- Establish connectivity with the third-party system by creating a **Data Share Target**.

#### 🔗 Step 5: Link Data Share to Target
- Ensure the share is **active** before linking.
- Link the **data share** to the **data share target**.

#### 👁️ Step 6: View Shared Data
- Access Data Cloud objects **directly** in the third-party platform.

---

## Permission Management

| Role Required | Description |
|---------------|-------------|
| **Data Cloud Admin** | Full management and creation capabilities |
| **Data Aware Specialist** | Limited access with awareness to shared data |

> ❗ **License Requirement**: Enterprise, Performance, or Unlimited Salesforce Editions.

---

