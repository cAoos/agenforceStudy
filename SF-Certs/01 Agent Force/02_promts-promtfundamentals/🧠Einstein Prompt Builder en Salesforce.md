

## 📌 Tipos de Prompt Templates

### 1. **Field Generation Prompt Template**

- **Propósito:** Genera un contenido específico para un campo en un registro.
    
- **Relación directa:** Campo ↔️ Prompt ↔️ LLM.
    
- **Uso común:** Generar resúmenes, respuestas o textos en campos como `Text`, `Text Area`, `Long Text Area`, `Rich Text Area`.
    
- **Ejemplo:** Generar resumen de comentarios de caso en `Case_AI_Summary__c`.
    

### 2. **Sales Email Prompt Template**

- **Propósito:** Generar correos electrónicos personalizados para ventas.
    
- **Enfoque:** Incluye estructura orientada a emails como saludo, cuerpo y cierre.
    

### 3. **Flex Prompt Template**

- **Propósito:** Casos personalizados no cubiertos por Field o Email.
    
- **Ventaja:** Inputs flexibles definidos por el usuario (hasta 5).
    
- **Ejemplo:** Combinar datos de Account, Asset y Contact para una descripción de producto.
    

---

## ⚙️ Lightning App Builder (LAB) y el Einstein Button

- **Einstein Button:** Botón en la UI que dispara la ejecución del prompt y genera el contenido para un campo.
    
- **Componentes compatibles:**
    
    - `Field Section`
        
    - `Record Detail` (requiere **Dynamic Forms**).
        
- **Requisitos del campo:** Debe ser **editable** y de tipo texto compatible.
    

---

## 🔄 Flow Builder: Automatización para Prompt Templates

### 🧩 Tipo de Flow

#### **Template-Triggered Prompt Flow**

- **Diseñado específicamente** para ejecutar lógicas desde prompt templates.
    
- **No se ejecuta automáticamente** en otros contextos (solo al invocar el prompt).
    
- **Se configura desde Prompt Builder** como un recurso dinámico (`{!$Flow:...}`).
    

### 🔑 Elementos Comunes en el Flow

|Elemento|Función|
|---|---|
|**Get Records**|Extrae registros relacionados (ej. comentarios del caso).|
|**Decision**|Evalúa si se encontraron registros o no.|
|**Loop**|Itera sobre una colección de registros.|
|**Add Prompt Instructions**|Inserta datos procesados al prompt que se enviará al LLM.|

---

## 🧩 Merge Fields en Templates

- Permiten **insertar dinámicamente** información desde registros o flujos dentro del prompt.
    
- Ejemplos:
    
    plaintext
    
    CopyEdit
    
    `{!$Record.Name} {!$Flow:Get_Case_Summary.Prompt} {!$Input:Account_Info.Name}`
    

---

## 📋 Campos compatibles con Field Generation

- `Text`
    
- `Text Area`
    
- `Long Text Area`
    
- `Rich Text Area`
    
- ❌ No se permite en campos `read-only`.


1. **What is required to create a field generation prompt template using Prompt Builder?**  
- [ ] Template Name  
- [ ] Recipient Object  
- [ ] Object  
- [ ] A and B  
- [x] A and C  

2. **What type of flow do you use with a field generation prompt template?**  
- [x] Generated Field Flow  
- [ ] Template-Triggered Prompt Flow  
- [ ] Field Prompt Template Flow  
- [ ] Flow Prompt Template Capability  
