## 🔹 1. **Componentes del Filtro**

|Componente|Descripción|
|---|---|
|**Aggregation**|Tipo de cálculo sobre los datos: `Count`, `Sum`, `Average`, `Max`, `Min`|
|**Operator**|Compara el valor de un atributo con una condición|
|**Value**|El valor que se utiliza como referencia en la condición del filtro|
|**Logic**|Define la relación entre múltiples condiciones: `AND` (todas), `OR` (cualquiera)|
|**Container**|Agrupación de atributos y filtros sobre un objeto (e.g., Email Engagement)|

---

## 🔹 2. **Aggregation Types**

|Tipo|Descripción|Ejemplo|
|---|---|---|
|**Count**|Filtra por cantidad de veces que se cumple un criterio|Al menos 5 compras|
|**Sum**|Suma total de un atributo numérico|Valor de compras acumuladas > $1500|
|**Average**|Promedio de un atributo|Satisfacción media ≥ 3.5|
|**Max**|Valor máximo de un atributo|Monto máximo de compra < $1000|
|**Min**|Valor mínimo de un atributo|Monto mínimo de compra > $5|

> 🔸 _Nota:_ Solo `Count` se puede usar con cualquier tipo de dato. Los demás solo con datos numéricos.

---

## 🔹 3. **Operators por tipo de dato**

### 📅 Fecha (Date)

|Operadores comunes|Ejemplo|
|---|---|
|Is Anniversary Of, Is On|Cumpleaños hoy|
|Is Between|Fecha entre 1 y 31 de agosto|
|Last Number Of Days, Next Number Of Days|Últimos 30 días|

### 🔢 Numérico (Numeric)

|Operadores comunes|Ejemplo|
|---|---|
|Is Greater Than, Is Less Than|Monto > $1000|
|Is Between|Entre $500 y $1500|
|No Value, Is Not Equal To|Sin valor o diferente|

### 🔤 Texto (Text)

|Operadores comunes|Ejemplo|
|---|---|
|Is Equal To, Contains|Estado = Indiana, Contiene “Promo”|
|Is In|Estado en: NY, SF, LA|

### ✔️ Booleano (Boolean)

|Operadores comunes|Ejemplo|
|---|---|
|Is True, Is False|Compró en la app = verdadero|
|Has Value, Has No Value|Tiene email registrado o no|

---

## 🔹 4. **Lógica: AND vs OR**

|Lógica|Significado|Ejemplo|
|---|---|---|
|AND|Todas las condiciones deben cumplirse|“Compró” **y** “Gastó más de $1000”|
|OR|Al menos una debe cumplirse|Vive en “NY” **o** en “San Francisco”|

---

## 🔹 5. **Container Path**

Cuando un atributo puede venir de múltiples fuentes, debes **elegir la ruta correcta** (container path) según el propósito del segmento.

|Caso de uso|Fuente de datos sugerida|
|---|---|
|Quejas de productos|Service Cloud (Casos)|
|Compras realizadas|Retail Purchase Data Stream|

> ⚠️ _Importante:_ Las uniones entre objetos son sensibles a mayúsculas y minúsculas (`c12d3` ≠ `C12D3`).

---

## 🔹 6. **Buenas prácticas**

| Práctica                         | Beneficio                                   |
| -------------------------------- | ------------------------------------------- |
| Usar `Unified Individual DMO`    | Mejores resultados y rendimiento            |
| Evitar rutas largas o cíclicas   | Reducción de tiempo de procesamiento        |
| Limitar la cantidad de datos     | Mejora la performance                       |
| Unir containers similares        | Menos procesos de evaluación                |
| Usar `nested operators/segments` | Mejora eficiencia del motor de segmentación |
| Aplicar `calculated insights`    | Menos carga de cómputo                      |

## Quiz

1. **Which aggregation should you use if you are looking for a total lifetime purchase value over a certain amount?**
- [ ] Average  
- [ ] Min  
- [ ] Max  
- [x] Sum  

2. **Which Segment On target object should you select if your data comes from various sources?**
- [ ] Individual DMO  
- [ ] Cyclic path  
- [x] Unified Individual DMO  
- [ ] Container path  
