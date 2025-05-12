**Match rules** are used to _link together data_ into a ***unified customer profile***

Tell Data Cloud which profiles to unify during the identity resolution. Each rule contains one or more criteria.

![[match-rule.png]]
### 🔍 How to Create a Match Rule
1. **Select an Object**  
   Choose from:
   - Individual  
   - Contact Points (📧 Email, 📱 App, ☎️ Phone, 🏠 Address)  
   - Device  
   - Party Identification  

1. **Select a Field**  

2. **Choose a Match Method**  
   Depending on the object and field type, you can choose from:
   - **🎯 Exact**: Matches only when the value is an exact match. No typos or format variations allowed.  
   - **🌀 Fuzzy**: Matches similar values, allowing typos or slight spelling differences. *(Only available for first name)*  
   - **🔁 Normalized**: Matches values with the same meaning, regardless of formatting. *(Available for email, phone, and address)*  

---

## ➕ Add Additional Criteria

You can combine multiple match rules using standard and custom attributes. Keep in mind:

- Assign a **descriptive name** to your rule (e.g., _Fuzzy First Name and Custom Field 2_).  
- The **more rules** you configure, the **more mapping requirements** you'll need to handle.  

---

💡 **Tip:** Design your rules thoughtfully to balance precision and flexibility in identity resolution.

![[Pasted image 20250507221228.png]]

![[Pasted image 20250507221246.png]]