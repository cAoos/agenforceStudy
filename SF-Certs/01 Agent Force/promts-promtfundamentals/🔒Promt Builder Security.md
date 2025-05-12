## 🔒 But Is It Secure?

At **Salesforce**, security is a top priority — especially when AI works with real-time CRM data.

### ✅ How Prompt Builder Keeps Your Data Safe

1. **Einstein Trust Layer**  
   All prompts go through this secure layer before reaching the LLM. It:
   - 🔐 **Masks sensitive data** (e.g., names, contact info).
   - 🔁 Ensures **secure transmission** using encryption.
   - ❌ Enforces a **"zero retention" policy** — no data is stored outside Salesforce.

2. **Shared Trust Boundary**
   - External LLMs only receive masked + encrypted prompts.
   - No sensitive info is exposed.

3. **End-to-End Security Flow**
   - ✍️ You write the prompt.  
   - 🔄 It's processed through the Trust Layer.  
   - 🤖 LLM generates a response.  
   - 🔁 Response is returned, securely and without exposing data.