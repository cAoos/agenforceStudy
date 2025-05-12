
A **prompt template** is a **reusable, customizable prompt** that contains placeholders (like `{role}`, `{topic}`, `{product}`) that can be dynamically filled in with real data. Think of it like a recipe where the base stays the same, but the ingredients change to suit different tastes or needs.

---

### 📌 Why Use Prompt Templates?

- **Consistency at Scale**: Maintain a unified voice while customizing for different audiences.
    
- **Efficiency**: Save time by avoiding repetitive prompt writing.
    
- **Personalization**: Easily tailor content using CRM data (like Salesforce).
    

---

### 🧠 Example Prompt Template

```You are a world-renowned {role} and you have a popular blog read by millions... Instructions: - Write an article about {subtopic} - Analyze {subjectA} - Discuss challenges of {subjectB} - Add a call to action for {product} that {description}```

This template is ready to be customized with real data.

---

### 🔗 Integrating With Salesforce

Use **merge fields** (like `{CustomerName}` or `{ProductInterest}`) to insert CRM data directly into your prompts. You can also use **Flow Builder** to create smart logic that dynamically adjusts your prompts using decision trees and conditions.

---

### ⚙️ The Process, the Salesforce Way

1. **Build Prompt Template** 
2. **Insert Merge Fields or Flow Fragments** 
3. **Send to LLM with CRM Data** 
4. **Get Scalable, Personalized Output**