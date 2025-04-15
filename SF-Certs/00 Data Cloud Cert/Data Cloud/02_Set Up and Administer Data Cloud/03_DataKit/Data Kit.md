# 🚀 Create and Publish a Data Kit – Salesforce Data Cloud

This guide outlines the step-by-step process for creating a **Data Kit** and publishing it using **Package Manager**. Ensure you have the necessary admin permissions and are working in a **development org**, not a Trailhead Playground.

---

## 🛠️ Create a Data Kit

Follow these steps in **Data Cloud Setup**:

1. **Navigate to Setup**
   - Go to **Data Cloud Setup** in your **development org**.
   - Under **Tools**, select **Data Kits**.
2. **Start a New Data Kit**
   - Click **New**.
   - Provide a **name** (no spaces) and optionally, a **description**.
3. **Add Data Streams**
   - Click **Add** in the **Data Streams** section.
   - Select the **connector type**:
     - B2C Commerce  
     - Salesforce CRM  
     - Amazon S3  
   - Choose the desired **data streams**, then click **Next**.
4. **Define Data Model (optional)**
   - Add or modify the **Data Model**.
   - Click **Save**.
5. **Publish the Data Kit**
   - Add any additional components as needed.
   - Click **Publish**.

---

## 📦 Publish a Data Kit via Package Manager

Once the Data Kit is ready, package it using the **Package Manager**:

1. **Open Package Manager**
   - Click **New** to start creating a package.

2. **Set Package Type**
   - For a **Managed Package**:  
     - Click **Edit** in **Namespace Settings**.  
     - Register a **namespace**.
   - For an **Unmanaged Package**:  
     - Click **New** under **Packages**.

3. **Name the Package**
   - Enter the **Package Name**.
   - Click **Save**.

4. **Add Components**
   - Under **Components**, click **Add**.
   - Search for **Component Type**: `Data Package Kit Definition`.
   - Locate and **Add your created Data Kit** to the package.

5. **Upload the Package**
   - Click **Upload**.
   - Provide:
     - **Version Name**
     - **Version Number**
   - Optional fields:
     - Password protection
     - Description
   - Click **Upload** to complete.

---

## ✅ After Upload

- You’ll receive:
  - A confirmation message.
  - The **Installation URL** for use in other orgs.
  - An **email confirmation** once uploaded.
- Installation is typically done by another user or admin.

---

## 📌 Notes

> ⚠️ **Data Cloud is not supported in Trailhead Playgrounds.**  
> ✔️ Work only in a **development org** for creating and testing Data Kits.

---

Let me know if you'd like the **installation steps** in the next section!

# 📦 Installing & Using a Data Kit – Salesforce Data Cloud

> ⚠️ **Nota**: No intentes seguir estos pasos en un Trailhead Playground. Data Cloud no está disponible allí. Usa una **org de desarrollo o destino habilitada para Data Cloud**.

---

## 🔧 Install a Package

1. En la org de destino, abre una **nueva pestaña/ventana** e ingresa la **URL de instalación** proporcionada.
2. Selecciona **Install for Admins Only** y haz clic en **Install**.
3. Haz clic en **Done** cuando finalice la instalación.

---

## 🌊 Create Data Streams from Installed Data Kits

> Asegúrate de tener los permisos:  
> `Data Cloud Admin` o `Data Cloud for Marketing Data Aware Specialist`.

### 🔹 Desde Salesforce CRM

1. Ve a la pestaña **Data Streams**.
2. Haz clic en **New**.
3. Selecciona **Salesforce CRM** y luego **Next**.
4. Escoge la **Salesforce Org**, luego selecciona tu Data Kit en **Custom Data Bundles**.
5. Haz clic en **Next**.
6. Selecciona el **Data Space**, revisa los campos y haz clic en **Next**.
7. Revisa los detalles y haz clic en **Deploy**.

### 🔹 Desde Amazon S3

1. En **Data Streams**, haz clic en **New**.
2. Selecciona **Installed Data Kits & Packages** (bajo *Other Sources*) y haz clic en **Next**.
3. Escoge el **paquete** y el **Data Stream**, luego clic en **Next**.
4. Revisa la info, añade campos fórmula si es necesario.
5. Ingresa:
   - Nombre del Data Stream
   - Detalles de S3 (auth, frecuencia, etc.)
6. Haz clic en **Deploy**.

---

## 📊 Create a Calculated Insight from a Data Kit

1. Ve a la pestaña **Calculated Insights**.
2. Haz clic en **New**.
3. Selecciona **Create from a Package** y haz clic en **Next**.
4. Elige el paquete y haz clic en **Deploy**.

---

## 🔄 Update an Existing Data Kit

> Solo disponible para Data Kits de Salesforce Sales o Service.

1. En la **org de origen**, ve a **Data Cloud Setup**.
2. Selecciona el Data Kit afectado y haz clic en **Update**.
3. Selecciona los **data streams** a actualizar y haz clic en **Next**.
4. Revisa y haz clic en **Save**.
5. Ve a **Package Manager**, encuentra el paquete.
6. Haz clic en **Upload**.
7. Asigna un **nuevo nombre de versión** y **número**, y luego haz clic en **Upload**.
8. Haz clic en **OK**.

El paquete actualizado ya está listo para ser instalado en otras orgs.

---

## 🧠 Tips & Best Practices

### 📌 Estados del Paquete
- **Ready to Publish**: Listo para publicar, requiere intervención de admin.
- **Not Ready to Publish**: Le faltan objetos o campos obligatorios.
- **Published**: Listo para instalar en otras orgs.

### ✅ Buenas prácticas
- No puedes instalar un paquete estándar en la **misma org** donde lo creaste.
- Usa **managed packages** si necesitas actualizaciones frecuentes.
- **CRM y Commerce Data Kits** son reutilizables en múltiples orgs.
- **S3 Data Kits** solo se empaquetan una vez para una única org.
- Las **Calculated Insights** requieren un **modelo de datos mapeado** para ser desplegadas.
- Al añadir nuevas relaciones al modelo de datos, inclúyelas en el nuevo paquete.
- Solo **orgs de Developer Edition** pueden crear **managed packages** (requiere namespace registrado).

---

¿Deseas que te organice todo este contenido en un archivo `.md` descargable o lo integre con algún flujo de documentación que estés usando (Confluence, Notion, etc.)?
