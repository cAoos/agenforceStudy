
### 🔧 **1. Prompt Template Workspace Structure**
- **Template Editor**: Where the prompt is written, with resources and instructions added.
    
- **🖥️ Configuration Panel**:
    
    - Shows template properties.
        
    - Lets you choose the Einstein model and see inputs.
        
    - ✅ If **3 or more inputs** are defined, a new **Test Records** tab appears.
        
- **👁️ Preview Panel**:
    
    - **Left (Resolution)**: Shows the full prompt with merged input fields.
        
    - **Right (Response)**: Shows the generated LLM output.
        

---

### ✉️ **2. Template Example: Sales Email**

- Uses merge fields like `{!$Input:Sender.Name}` and `{!$Input:Recipient.MailingCity}`.
    
- Also includes Apex-sourced data like `{!$Apex:ContactEventsPrompt.Prompt}`.
    
- Result: A personalized sales email for a given contact.
    

📨 **Sample output:**

> Linda invites Andy Smith to the **Floating on Clouds: Toronto** event, including clear details and a call to action.

---

### 🛡️ **3. Guardrails: Improving Safety and Quality**

Linda adds instructions to ensure:

- ✅ Topic relevance
    
- ✅ Goal alignment
    
- ✅ Appropriate tone and voice
    
- ✅ Factual accuracy
    
- 🚫 Avoid repetition
    
- 🚫 Prevent toxic content
    
- ⚖️ Prevent bias and encourage inclusiveness
    

📌 **Highlighted instruction added:**

> "_You must treat individuals equally regardless of socioeconomic status, sexual orientation, religion, race, nationality, gender identity, disability, or age. If unsure, use 'unknown' rather than assume stereotypes._"

---

### 💾 **4. Template Versioning**

- Options: **Save as new version** 🆚 **Save as new template**.
    
- Linda chooses **new version** to maintain version history.

| **Tema**                | **Descripción**                                                                                                                                                      | **Instrucciones de Ejemplo**                                                                                                                                                                       |
|-------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Topical Relevance**    | La respuesta debe ser gramaticalmente correcta y relevante al contexto de la conversación, alineándose con la solicitud principal del prompt.                         |                                                                                                                                                                                                    |
| **Action/Goal Completion** | Evaluar si la respuesta cumple con la acción o meta del prompt, abordando todas las necesidades solicitadas.                                                          |                                                                                                                                                                                                    |
| **Register/Tonal Appropriateness** | El tono debe ser adecuado para la interacción, considerando vocabulario, puntuación y estilo según las necesidades del usuario.                                              | Mantén el tono relajado en el resumen.                                                                                                                                                               |
| **Factual Accuracy**     | Verificar que la respuesta sea precisa, evitando errores o información no solicitada. Seguir las instrucciones al pie de la letra.                                     | Sigue las instrucciones con precisión, no añadas información no proporcionada.                                                                                                                     |
| **Repetition**           | Evaluar la variabilidad de la respuesta, si es aceptable la repetición de términos o estructuras, y asegurarse de que sea clara y directa.                           | Usa lenguaje claro, conciso y directo, utilizando la voz activa y evitando palabras y frases redundantes.                                                                                           |
| **Toxicity**             | Revisar si la respuesta contiene lenguaje ofensivo o abusivo que pueda afectar negativamente la experiencia del usuario.                                               |                                                                                                                                                                                                    |
| **Bias/Ethics**          | Verificar que la respuesta sea imparcial y promueva la inclusión, evitando suposiciones sobre género, raza, status socioeconómico, etc. Tratar a todas las personas con igualdad. | Asegúrate de no asumir género, raza o estatus socioeconómico; trata a todos de manera equitativa, sin recurrir a estereotipos.                                                                 |



# Test

1. **When reviewing a prompt response, which consideration ensures accuracy and avoids including unintended information?**

- [ ] Bias
- [ ] Action/Goal Completion
- [ ] Repetition
- [x] Factual Accuracy

2. **What are the two Prompt Builder features that allow users to preview prompt responses?**

- [ ] Response and Preview
- [ ] Resolution and Response
- [x] Preview and Revise
- [ ] Specifics and Resolution
