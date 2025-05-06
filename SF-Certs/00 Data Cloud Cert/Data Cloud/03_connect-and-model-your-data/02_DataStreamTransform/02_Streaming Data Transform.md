# 📡 Streaming Data Transforms in Salesforce Data Cloud

## ✅ What is a *Streaming Data Transform*?

- A **Streaming Data Transform** in **Salesforce Data Cloud** allows real-time transformation of incoming data.
- It reads records from a **source Data Lake Object (DLO)**.
- Executes a **SQL query** to transform the data.
- Maps the result to a **Data Model Object (DMO)**.

---

## 🛠 How to Create a Streaming Data Transform

1. Go to the **Data Transforms** tab.
2. Click **New**.
3. Select **Streaming Data Transform**.
4. Complete the setup:
   - Name the transform.
   - Choose the target DLO.
   - Write the SQL query.
   - Map to the appropriate DMO.

---

## 📞 Example: Normalize Multiple Phone Numbers

### 🔎 Problem
The `Contact_core` DLO includes `MobilePhone`, `HomePhone`, and `WorkPhone` fields, but the `Contact Point Phone` DMO only supports **one phone contact per customer**.

### 💡 Solution
Use a SQL transform with `UNION` to create separate rows for each phone number type:

```sql
SELECT CONCAT(CustomerId, "_Mobile") AS PhoneId,
       CustomerId,
       MobilePhone AS PhoneNumber,
       "Mobile" AS PhoneType
FROM Contact_core
WHERE ISNOTNULL(MobilePhone) AND MobilePhone <> ""

UNION

SELECT CONCAT(CustomerId, "_Home") AS PhoneId,
       CustomerId,
       HomePhone AS PhoneNumber,
       "Home" AS PhoneType
FROM Contact_core
WHERE ISNOTNULL(HomePhone) AND HomePhone <> ""

UNION

SELECT CONCAT(CustomerId, "_Work") AS PhoneId,
       CustomerId,
       WorkPhone AS PhoneNumber,
       "Work" AS PhoneType
FROM Contact_core
WHERE ISNOTNULL(WorkPhone) AND WorkPhone <> ""
```

### 🧾 Expected Result

|PHONEID|CUSTOMERID|PHONENUMBER|PHONETYPE|
|---|---|---|---|
|C1_Mobile|C1|408-512-2234|Mobile|
|C1_Work|C1|650-342-4612|Work|
|C2_Home|C2|310-453-3421|Home|
|C2_Work|C2|915-870-9900|Work|

---

## 📊 Monitor Transform Status

1. Go to the **Data Transforms** tab and click on the transform name.
    
2. Click **Refresh History** to check:
    
    - Number of processed records
    - Number of failed records
    - Number of removed records


---

## 🎯 Why Use Streaming Data Transforms?

- Enables **real-time data updates**.
    
- Enhances **customer 360° views** by normalizing and enriching records.
    
- Integrates with downstream tools like:
    
    - **Identity Resolution**
    - **Segmentation**
    - **Calculated Insights**