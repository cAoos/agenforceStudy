The **Individual DMO** plays a central role in building a **unified profile** for a person—like **Rachel Rodriguez**—within the **Customer 360 Data Model** in Data Cloud.

### 🔗 Why It Matters

When information comes from multiple sources (CRM, email, address records, etc.), it needs to be:

- **Resolved** to avoid duplicates or fragmentation.
- **Mapped** correctly to the **Individual DMO**.
- **Linked** via a **central identifier**: the `individual ID`.

---

## 🆔 Individual ID: The Anchor Field

The **`individual ID`** is the **primary key** of the **Individual DMO** and serves as a **linking point** for other related data.

|Role|Description|
|---|---|
|**Primary Identifier**|Uniquely identifies one individual in the system.|
|**Linking Key**|Connects other DMOs such as contact points and accounts.|
|**Supports Unification**|Helps match fragmented data into a single, unified customer profile.|

---

### 🧭 Sample Relationships to Individual DMO

|Related DMO|Field|Relationship Type|Notes|
|---|---|---|---|
|**Account Contact**|`individual`|Many-to-One|Multiple accounts may relate to the same individual.|
|**Contact Point Address**|`individualId`|Many-to-One|A person can have multiple addresses.|
|**Contact Point Email**|`individualId`|Many-to-One|Multiple emails can belong to one individual.|
|**Contact Point Phone**|`individualId`|Many-to-One|One person can use several phone numbers.|
|**Unified Link Individual**|`individualId`|One-to-One|Created after identity resolution.|

> 💡 **Cardinality Insight:**
> 
> - **Many-to-One** means _many records_ (e.g., phone numbers) can relate to _one individual_.
> - **One-to-One** (e.g., with unified link) ensures **unique linkage** post-resolution.
>     

---

### 🔄 Identity Resolution Process

Once identity resolution occurs:

- A **Unified Link Individual DMO** is created.
- It contains a **One-to-One** mapping to the original `individualId`.
- This ensures **no duplication** and supports a **clean, consistent customer profile**.

---

### 🧠 Summary

The **Individual DMO** is the **hub** of personal identity in the Party subject area. Its key function is to:

- **Aggregate** fragmented data sources,
- **Standardize** them using a unique `individualId`,
- **Relate** to other DMOs like email, phone, address, and accounts.
	- It helps link **DMOs** to other **DMOs**.

This enables a **unified and actionable** customer view in Data Cloud


## 🆚 Party vs. Individual en Customer 360

En el modelo de datos de Customer 360, tanto **Party** como **Individual** son **Data Model Objects (DMOs)** del **área temática "Party"**, pero cumplen funciones distintas y tienen identificadores diferentes.

---

### 🧾 ¿Qué es _Party_?

- **Party** representa **una entidad genérica** que puede ser:
    
    - Una **persona** (cliente, empleado, etc.),
        
    - Una **organización** (empresa, institución),
        
    - O cualquier otra forma de entidad reconocible.
        

#### 📌 Ejemplo:

> Rachel Rodriguez como entidad general, sin importar si se trata de una cuenta personal, de empresa o ambas.

---

### 🧍 ¿Qué es _Individual_?

- **Individual** es un subtipo de Party que representa a una **persona física única**.
    
- Se usa para **construir perfiles unificados** en la nube de datos.
    
- Cada Individual está relacionado con información específica como:
    
    - Correos electrónicos
        
    - Direcciones
        
    - Números de teléfono
        
    - Cuentas asociadas
        

#### 📌 Ejemplo:

> Rachel Rodriguez, con sus múltiples direcciones, emails y números, consolidados en un solo perfil de cliente.

---

## 🆔 Identificadores: Party ID vs. Individual ID

|Característica|`partyId` (Party)|`individualId` (Individual)|
|---|---|---|
|**Tipo de entidad**|Persona u organización|Solo persona física|
|**Uso principal**|Identificación general|Perfil único de una persona|
|**Relaciones**|Se usa como referencia en otros DMOs|Centraliza datos de contacto y cuentas|
|**Unificación**|No aplica directamente|Sí, mediante el proceso de **Identity Resolution**|
|**Cardinalidad típica**|Uno a muchos (varias instancias)|Uno a uno con Unified Link Individual|

---

## 🧠 Resumen conceptual

- **Party** es el concepto **más general**: cualquier entidad.
    
- **Individual** es una **especialización de Party**: persona única con datos consolidados.
    
- **`partyId`** es el identificador **genérico**.
    
- **`individualId`** es el identificador **central** para la resolución y unificación de datos de una persona..