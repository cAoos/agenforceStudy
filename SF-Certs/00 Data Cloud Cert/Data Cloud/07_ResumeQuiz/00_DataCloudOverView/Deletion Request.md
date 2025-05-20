> [!important]+ **Solicitud de Eliminación de Datos (Right to Be Forgotten)**  
> Puedes solicitar la **eliminación de datos individuales en Data Cloud** utilizando exclusivamente la **Consent API**.

---

- **¿Qué se elimina?**  
    Se borra el **registro individual especificado** del **Individual DMO** y de los **DMOs relacionados**.
> [!warning] **Advertencia**  
> Los datos deben estar **relacionados con el Individual DMO** para que sean eliminados.  
> _Los datos en DMOs no relacionados no serán eliminados._

---

- **Reprocesamiento de Solicitudes:**  
    Las solicitudes de eliminación son **reprocesadas a los 30, 60 y 90 días** para garantizar una eliminación completa.
    
- **Responsabilidad del usuario:**  
    Debes enviar la **solicitud en todos los sistemas conectados** y **todas las nubes de Salesforce**.
    
---

> [!example]+ **Ejemplo de comportamiento**
> - _Solo los DLOs relacionados con el Individual DMO o con el Contact Point Address DMO_ serán afectados.
> Ejemplos:
> - Se eliminan los registros coincidentes en **DLO 2** (relacionado con Individual DMO).
> - Se eliminan registros en **DLO 4** y **DLO 7** (relacionados con Contact Point Address DMO).
> - _Otros DLOs no se eliminan porque no están mapeados con estos DMOs._

![[DataDelection-Structure.png]]


# 🗑️ Data Deletion en Data Cloud

> [!important]+ **¿Qué es la eliminación de datos?**  
Permite borrar los **datos personales de los usuarios** cuando es necesario para cumplir con **regulaciones de privacidad** como el GDPR, PIPA, Privacy Act o PIPEDA.  
Incluye ejemplos de solicitudes comunes y acciones recomendadas para ayudarte a definir un plan de cumplimiento.

---

## 🌐 Regulaciones relevantes

- **GDPR** (_Unión Europea_)
- **PIPA** (_Japón_)
- **Privacy Act** (_Australia_)
- **PIPEDA** (_Canadá_)

Disponible en: _**Todas las ediciones**_ de Salesforce.

---

## 📋 Solicitudes comunes y acciones recomendadas

> [!tip]+ **Tabla de solicitudes comunes**

| Solicitud del cliente | Acciones a considerar | Puntos clave |
|------------------------|------------------------|--------------|
| Una consumidora solicita eliminar sus datos personales. | - Eliminar datos del **registro de contacto**.  <br> - Eliminar perfiles de **Data Cloud**. <br> - Considerar el **tiempo de eliminación** en sistemas fuente. <br> - Eliminar datos en **otras áreas de Salesforce**. <br> - Solicitar a **proveedores externos** que borren datos. | ✔ Retención de datos <br> ✔ Sincronización de sistemas <br> ✔ Alcance externo |
| Datos almacenados en Marketing Cloud Engagement + conectados con Data Cloud. | - **Primero**, enviar solicitud a **Data Cloud**. <br> - **Después de 48 horas**, a **Marketing Cloud Engagement**. | ✔ Evita la reintroducción de datos |

> [!note]- **Procesamiento de la solicitud**  
> Puede tardar **hasta 90 días**.  
> Algunos registros pueden **seguir visibles temporalmente** durante ese período.

---

## 🔒 Consent API y Reprocesamiento

> [!important]+ **Uso de la Consent API**  
Para borrar perfiles individuales en Data Cloud, debes usar la **Consent API**.  
Elimina el registro del **Individual DMO** y sus **DMOs relacionados**.

> [!warning]- **Advertencia**  
> Los datos deben estar **relacionados con el Individual DMO**.  
> _Los datos en DMOs no relacionados **no serán eliminados**._

> [!tip]- **Reprocesamiento automático**  
Las solicitudes de eliminación se **reprocesan automáticamente** a los **30, 60 y 90 días** para asegurar su eliminación total.

> [!danger]- **Importante**  
> Debes enviar las solicitudes de eliminación en **todos los sistemas conectados** y **todas las nubes de Salesforce**.

---

## 🧪 Ejemplo práctico de comportamiento

> [!example]+ **Ejemplo**  
Solo los **DLOs conectados** al Individual DMO o al Contact Point Address DMO son afectados:

- ✅ **DLO 2**: Eliminado (mapeado al Individual DMO)  
- ✅ **DLO 4 y DLO 7**: Eliminados (mapeados al Contact Point Address DMO)  
- ❌ Otros DLOs: **No se eliminan**, al no estar mapeados

---
Disciplina
Confianza
Motivación