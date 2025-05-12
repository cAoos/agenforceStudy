The **individual object** is the most important:  
It holds all personal data about the customer (🛒 purchases, 💬 social posts, 📧 contact info, etc.).

## 🔗 Essential Requirement

> **Every data stream with customer info must include a field mapped to the `Individual ID`.**
This is **required** for identity resolution to work.


## 🎯 Why It Matters
- 🧩 Merges data from multiple sources
- 🧍‍♂️ Builds a unified customer profile
- 🔎 Avoids duplicates and fragmented views

The `Individual` object is the **core entity** in the data model—it represents a **unique customer** and acts as the anchor for identity resolution.

---

## 🏷️ **Attributes & API Names**

|Attribute|API Name|
|---|---|
|Individual ID|`ssot__Id__c`|
|First Name|`ssot__FirstName__c`|
|Last Name|`ssot__LastName__c`|

> 🗝️ **Primary Key**: `Individual ID`

---

## 🔗 **Map To Relationships**

Each related object uses `Individual.ID` to associate with the customer:

```
- Individual.ID → ContactPointAddress.Party   
- Individual.ID → ContactPointApp.Party
- Individual.ID → ContactPointEmail.Party
- Individual.ID → ContactPointPhone.Party
- Individual.ID → PartyIdentificationId.Party
```

✅ This mapping enables identity resolution and links all relevant data points to the **same customer profile**.