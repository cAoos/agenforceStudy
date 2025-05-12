

> 🎯 **Objetivo:** Ayudar al equipo de ventas a generar correos de invitación a eventos de forma rápida y personalizada.

---

### 🛠️ Acceso
🔑 Requiere:
- Einstein for Sales / Platform / Service

---

### 🚀 Proceso de Creación

1. **Ir a Prompt Builder** → Página "Explore":
   - 📚 Ejemplos y guías
   - 🧱 Listado de plantillas existentes
   - ➕ Botón: `New Prompt Template`

2. **Configurar Plantilla**
   - **Tipo:** Sales Email  
   - **Nombre:** Invite Customer to Local Product Event  
   - **API Name:** Invite_Customer_to_Local_Product_Event  
   - **Descripción:** Email para invitar a clientes  
   - **Recipient:** `Contact`  
   - **Related Object:** `Account`  

---

### ⚓ Grounding la Plantilla

> Usa datos CRM para hacer el prompt reutilizable.

✍️ **Prompt Base:**
```text
You are a {!$Input:Sender.Title} named {!$Input:Sender.Name} from {!$Input:Sender.CompanyName}.  
Your prospect is {!$Input:Recipient.Name}, a {!$Input:Recipient.Title} based in {!$Input:Recipient.MailingCity}.

Invite them to a local event in ≤70 words.  
Explain benefits and offer to chat in person or online.  
```

### 🧩 Recursos Disponibles

- `Sender` (Name, Title, Company)
    
- `Recipient` (Name, Title, City)
    
- `Current Organization`
    
- `Apex` 🧠

### 🧠 Lógica Dinámica con Apex

🔄 Linda crea una clase Apex `ContactEventsPrompt` que:
- Busca eventos cercanos al contacto
- Retorna nombre, lugar, fecha, etc.

🧱 Agrega en el prompt:

```
Add the following event information to the email: {!$Apex:ContactEventsPrompt.Prompt}

```


>[!important]
> 1. **True or false:** Grounding is a technique used to provide context and specificity to prompt responses.  
> - [x] True  
> - [ ] False  
> 1. **Which of the following is a resource that you can use to merge data into a prompt template?**  
> - [x] Record  
> - [ ] Grounding  
> - [ ] Recipient  
> - [ ] ChatGPT-4 Prompt  


