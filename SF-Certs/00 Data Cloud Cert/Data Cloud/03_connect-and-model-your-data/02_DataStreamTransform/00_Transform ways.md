- [[01_Batch transform]]
- [[02_Streaming Data Transform|Stream transform]]
# 🔄 Comparativa: Batch vs Streaming Data Transforms

| Característica                          | 🗂️ **Batch Data Transform**                             | 📡 **Streaming Data Transform**                           |
|----------------------------------------|---------------------------------------------------------|-----------------------------------------------------------|
| **Modo de ejecución**                  | Programado (por cronograma)                             | En tiempo real (continuo)                                |
| **Editor**                             | Editor visual con drag-and-drop                         | Basado en SQL                                             |
| **Fuente de datos**                    | Uno o más Data Lake Objects (DLOs)                       | Un solo DLO como fuente                                   |
| **Destino de datos**                   | Uno o más DLOs                                           | Un Data Model Object (DMO)                                |
| **Operaciones soportadas**            | `Join`, `Append`, `Aggregate`, `Transform`, `Filter`    | SQL (`SELECT`, `UNION`, `WHERE`, etc.)                   |
| **Complejidad de transformación**     | Alta (ideal para transformación compleja)               | Moderada (centrada en lógica SQL directa)                |
| **Interfaz de usuario**               | Gráfica, sin necesidad de código                         | Requiere escritura de SQL                                |
| **Ejemplo de uso**                    | Combinar múltiples fuentes, calcular campos derivados   | Normalizar múltiples teléfonos por cliente               |
| **Frecuencia de actualización**       | Según cronograma (ej: diario, semanal)                  | Inmediata al recibir nuevos datos                         |
| **Monitorización**                    | A través del historial de ejecución                     | Historial de ejecuciones y métricas en tiempo real        |
| **Casos ideales**                     | Actualizaciones programadas, lógica compleja            | Actualizaciones en tiempo real, enriquecimiento continuo  |
| **Salida mapeada a DMO**              | ❌ No (solo DLO)                                         | ✅ Sí (obligatorio mapear a DMO)                          |

