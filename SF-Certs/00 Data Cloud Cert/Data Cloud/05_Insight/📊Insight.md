Un **Insight** en Salesforce **Data Cloud** es una **observación significativa** derivada del análisis de grandes volúmenes de datos, que ayuda a tomar decisiones más informadas y personalizar las experiencias del cliente.

---

## 🧠 **Definición Clave**
🔍 Un **Insight** es:
- 📌 Una **conclusión o patrón detectado** a partir de múltiples fuentes de datos.
- 🧬 Un **dato enriquecido** que revela comportamientos, tendencias o necesidades de los usuarios.
- 🚀 Usado para **automatizar acciones**, **personalizar campañas** o alimentar dashboards.
    

---

### 🧩 **¿Cómo se crean los Insights?**

1. 🔄 _Recopilación de datos_ de distintas fuentes (CRM, web, apps, redes, etc).
2. 🧱 _Unificación de perfiles_ con la **CDP** (Customer Data Platform).
3. 🧠 _Aplicación de reglas o IA_ para detectar ==patrones relevantes==.
4. ⚡ _Activación de datos_ para tomar acción en Marketing Cloud, Tableau, etc.

---

### 📌 **Ejemplos de Insights**

### 🎯 **Personalización de cliente**

> 👩‍💼 Milena es una _cliente de alto valor_ con ==alta propensión a cancelar== si no recibe ofertas personalizadas.

### 🛍️ **Tendencia de compra**

> 🛒 El 45% de los usuarios que abandonan el carrito lo hacen _después de ver productos sin descuento_.

### 📈 **Análisis de comportamiento**

> 📊 Este cliente ha aumentado un **30% en compras** durante los últimos _3 meses_.

---

### ⚙️ **¿Para qué sirven los Insights?**

✅ Crear campañas personalizadas  
✅ Predecir abandono de clientes  
✅ Reforzar decisiones de negocio  
✅ Enviar recomendaciones en tiempo real


## Types of Insights
There are **two main types** of insights in Salesforce Data Cloud:

### 1. Calculated Insights
- Based on **stored data**.
- Support **complex batch processing**.
- Used for **segments**, **personalization**, and **data cleansing**.

### 2. Streaming Insights
- Based on **real-time data streams**.
- Capture **live engagement data** (not streaming profile data).
- Used for **orchestration** and **data-driven actions** in near real time.

---

### Comparison Table

| Feature             | Calculated Insights                                                 | Streaming Insights                                         |
| ------------------- | ------------------------------------------------------------------- | ---------------------------------------------------------- |
| **Data Processing** | Batch (high-volume)                                                 | Real-time from streams (Web/Mobile SDKs)                   |
| **Data Types**      | Any stored data                                                     | Only engagement data                                       |
| **Usage**           | Segmentation, personalization using metrics, [[Dimension]], filters | Time series aggregation, orchestrations, real-time actions |
| **Sharing**         | Can be packaged and shared across Data Cloud instances              | Mapped to SDK objects or Marketing Cloud Engagement        |

---

## Use Cases

### 🧮 **Use Calculated Insights**
- Enable advanced segmentation beyond built-in operators.
- Example:
  - Filter: Birthdate `is before` December 1.
  - Complex use: Average order spend ≥ $50 (requires a calculated insight).
- Additional examples:
  - 5+ email views per quarter
  - Cart value > $500
  - Customer rank > 3
  - Total sales > $1000
  - More than 1 open ticket in the past year
- Can also be used for **data formatting/cleaning**, such as rounding values.

---

### 🔄 **Use Streaming Insights**
Focuses on **point-in-time events** and enables **automated responses**. Useful for:

| Industry        | Challenge                                    | Solution                                                                          |
| --------------- | -------------------------------------------- | --------------------------------------------------------------------------------- |
| **Retail**      | Customer enters store after 3+ months        | Use geofence data to trigger a push notification and start a reengagement journey |
| **Hospitality** | Sales reps need top points balances          | Stream updates to a dashboard showing top 50 customers by points                  |
| **Healthcare**  | Support agents need context on user activity | Track visits to knowledge articles and create cases for highly engaged customers  |

---

## 🎯 Define Clear Goals for Your Insights
Before building insights:
- Align with your team.
- Define clear **use cases** and **expected outputs**.
- Identify where the required **data is stored**.

---

# 🧠 Principales Diferencias entre _Calculated Insights_ y _Streaming Insights_

|Característica|**Calculated Insights**|**Streaming Insights**|
|---|---|---|
|**Tipo de datos**|Datos almacenados (historical data)|Datos en tiempo real (real-time engagement)|
|**Origen de datos**|Cualquier fuente de datos disponible en Data Cloud|Solo datos de engagement (Web, Mobile SDK, Marketing Cloud Engagement)|
|**Procesamiento**|Por lotes (batch) de alto volumen|Evento a evento, en tiempo real|
|**Casos de uso**|Segmentación avanzada, personalización, limpieza de datos|Automatización, acciones inmediatas, activación en tiempo real|
|**Capacidad de compartir**|Se pueden empaquetar y reutilizar en otras instancias de Data Cloud|Se pueden mapear a objetos de engagement, pero no se empaquetan|
|**Complejidad SQL**|Permite cálculos complejos (AVG, SUM, COUNT, etc.)|Consultas más enfocadas a detección de eventos|

---

## 🎯 ¿Cómo clasificar un problema en Calculated o Streaming Insight?

Aquí una guía sencilla:

|Criterio|Si aplica...|Tipo de Insight|
|---|---|---|
|¿El dato ya está almacenado en el sistema?|✅ Sí|**Calculated Insight**|
|¿Necesitas datos históricos o acumulados?|✅ Sí|**Calculated Insight**|
|¿Requieres calcular promedios, sumas, conteos complejos?|✅ Sí|**Calculated Insight**|
|¿Debes reaccionar ante un evento que ocurre ahora mismo?|✅ Sí|**Streaming Insight**|
|¿El dato proviene de interacciones en vivo (como geolocalización o navegación web)?|✅ Sí|**Streaming Insight**|
|¿Debes ejecutar una acción automáticamente (notificación, journey, etc.) tras un evento?|✅ Sí|**Streaming Insight**|

> 💡 **Regla general**:
> 
> - Si es una **métrica histórica o acumulativa** → _Calculated Insight_
>     
> - Si es un **evento en tiempo real que activa una acción** → _Streaming Insight_
>     

---

## 🔄 ¿En qué parte del proceso completo de Data Cloud están ubicados?

Los insights (tanto _Calculated_ como _Streaming_) forman parte del proceso de **activación y optimización de datos**, y su ubicación general dentro del ciclo de vida de datos en Data Cloud es:

css

CopyEdit

`[Conexión de Datos] → [Modelado y Unificación] → [Insights] → [Segmentación] → [Activación]`

### Quiz
1. **Which use case has to be created with calculated insights instead of in segmentation?**

- [ ] Total spend over $50  
- [ ] Birthday is before December 1  
- [ ] Average order of over $100  
- [ ] A and B  
- [x] A and C  
---

2. **Which type of insights are based on real-time data?**

- [x] Streaming insights  
- [ ] Calculated insights  
- [ ] Metric insights  
- [ ] Waterfall insights  

----

3. If a statement includes `GROUP BY customer_id__c`, what does it do?

- [x] Organize the data based on customer ID.  
- [ ] Search for matches based on customer ID.  
- [ ] Include outside data based on customer ID.  
- [ ] Find customers interested in joining a group.

---

4. What does `WINDOW.START` do in a streaming insight?

- [ ] Identifies the window of time to query the data.  
- [ ] Identifies a type of window.  
- [x] Identifies the start time of the time frame in the streaming insight results.  
- [ ] Identifies how long the query should run.

---

4. Which node option allows you to create calculations that can be used in segmentation?

- [ ] Filters  
- [ ] Transform  
- [ ] Case  
- [x] Arithmetic expression  

---

6.  True or false: Insights are only used in marketing campaigns.

- [ ] True  
- [x] False  
