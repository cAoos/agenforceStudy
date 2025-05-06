# 🗂️ Introducing Batch Data Transforms

In **Data Cloud**, data is ingested through a **data stream** and stored in a **Data Lake Object (DLO)**. A **data transform** allows you to access one or more DLOs to create a new transformed dataset.

---

## 📅 When to Use a Batch Data Transform

Unlike **streaming data transforms** that run continuously and rely on a SQL statement, **batch data transforms** run on a **scheduled basis** and provide:

- A rich **visual editor**
- Ability to **combine multiple DLOs**
- Creation of **calculated fields**
- Output to **multiple DLOs**

### ✅ Use Case
Use **batch data transforms** for:
- Complex data transformations
- Scheduled data updates
- Operations like `join`, `aggregate`, `append`, `formula creation`, and `filtering`

---

## ⚙️ How Does a Batch Data Transform Work?

You use a **drag-and-drop visual editor** with **nodes** that represent each step of the transformation.

### 🔧 Node Types

| Node Type | Function |
|-----------|----------|
| **Aggregate** | Roll up data using functions like `Average`, `Sum`, `Count`, `Stddev`, etc. |
| **Append** | Combine rows from multiple datasets |
| **Filter** | Remove unwanted rows |
| **Input** | Load source data from a DLO |
| **Join** | Join data from two input nodes using a key (e.g., Customer ID) |
| **Output** | Store transformed data in a DLO |
| **Transform** | Modify data using functions (e.g., string manipulation, date formatting, dropping columns) |
| **Update** | Replace column values with matching key pairs from another source |

