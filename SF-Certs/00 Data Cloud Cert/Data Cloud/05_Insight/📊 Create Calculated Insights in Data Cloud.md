
Salesforce Data Cloud offers **four methods** to build new insights, each with different levels of technical complexity and flexibility.

---

## 🛠️ Insight Creation Methods

| **Method**                    | **Description**                                                                                                       |
| ----------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| **Create with Builder**       | Ideal for users not familiar with SQL. A drag-and-drop tool to build both calculated and streaming insights visually. |
| **Create from a Package**     | Use a pre-built calculated insight from a Salesforce package (e.g., created by your team or downloaded).              |
| **Create with SQL**           | Directly write SQL expressions to define metrics and dimensions using mapped objects and fields.                      |
| **Create Streaming Insights** | Use a similar SQL interface to calculated insights, but working with real-time data (engagement sources).             |

---

## ✍️ Build a SQL Expression (Create with SQL)

The SQL interface for creating calculated insights provides various tools to support query construction:

### 🔹 Interface Elements

- **Fields**: Browse your data model and insert field API names into the expression.
- **Insights**: Reference previously created insights within new expressions.
- **Functions**: Choose from:
  - `Aggregation`: e.g., `SUM()`, `AVG()`, `COUNT()`
  - `Datetime`: e.g., `DATE_DIFF()`, `CURRENT_DATE()`
  - `Other`: e.g., `CASE`, `ROUND()`

- **Examples**: See examples of SQL insights for inspiration.
- **Check Syntax**: Validate your SQL directly within the interface before saving.

---

## 🧩 Recommended Usage

- Use **Builder** if you're new to SQL.
- Use **Packages** to standardize and reuse tested insights across orgs.
- Use **SQL** for full control and flexibility in defining complex logic.
- Use **Streaming Insights** when working with **real-time triggers** from mobile/web/engagement data.

---

2. True or false: Only Webhook and Marketing Cloud Engagement are supported as data action targets.
	- [ ] True
	- [x] False

