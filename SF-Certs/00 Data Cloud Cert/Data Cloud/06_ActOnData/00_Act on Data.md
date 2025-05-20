**Segmentation** and **activation** use **different** **filters** for _different purposes_. 

>[!danger] Segment
>Apply filters to a segment to narrow your audience (Aplique **filtros** a un ***segment*** para **limitar su audiencia**). Esto permite comprender y analizar los clientes en función de sus intereses, comportamientos e historial de compra.

Segment ayuda a transmitir el mensaje correcto, en el momento correcto, a la audiencia correcta.
![[segment-focus.png]]


>[!danger] Activation
>**Activation** es el proceso de **implementar** estos _segments_ definidos con la habilidad de incorporar más capas de filtrado y mejorando los mensajes a los **activation channels(Marketing, B2C commerce)** 

![[relation-segment-activation.png]]

| **Categoría**       | **Activation**                                                                                                                          | **Data Actions**                                                                                                                                     |
| ------------------- | --------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Typical Users**   | Marketer                                                                                                                                | Data aware specialist, architects and data engineers                                                                                                 |
| **Usage**           | _Activation is the process that publishes a **segment** to **activation platforms**_                                                    | Data Action is the process that sends alerts/events to targets such as Salesforce core or webhook based on Streaming Insights, CDC & Engagement Data |
| **Timing**          | Scheduled Activation of large segments with millions of profiles                                                                        | Key focus on Event-Driven automations and data integration                                                                                           |
| **Primary Focus**   | _Activating a segment with relevant profile attributes and metrics_                                                                     | _Near-real time events_ and insights at channel, product, account, service, sell, fulfillment, engagements, payments, individual etc.                |
| **Payload Context** | Activation sends Data Cloud IDs to activation targets, decorates the audience with contact points, appends attributes and insights etc. | Data Actions trigger based on real time insights and not on historical data or expand sustainably with additional context.                           |
| **Target**          | Activation Targets include: SFMC, SFCC, GCS, S3, SFTP, Data Cloud DMO, External Platforms                                               | Data Action Targets include Salesforce core, MuleSoft, webhook, SFMC                                                                                 |

## Activation targets

- Activation targets tab > New 
- Select the File storage: (Data Cloud Loyalty, Data Cloud, S3 ...) > Next
- Give a Name
- Define the bucket and Folder for your Amazon S3 Bucket
	- S3 Bucket 
	- S3 Access Key
	- Parent Folder
	- S3 Secret Key
	- Data Space
	- File Format

## Viewing Activation Results in Data Cloud (Audience Activation DMO)
- A _Audience Activation DMO_ es creado para cada **Activation Target** cuando se crea o edita una **Activation**
- Ver y analizar la **Activated audience** por el tiempo
- Se puede acceder usando **Data Explorer** or **Query API**


![[activation-DMO-process.png]]


# Segment Activations - High Level Process
- Create **Activation Targets**
- Create an **Activation** on a **Segment**
- Select **Activation Membership
- Select Contact Points > Set Source Priority Order
- Add additional Attributes
- Publish the segment
![[segmentation-activation-high-level.png]]![[segment-overview.png]]![[activation-on-segment.png]]
- Primero se tiene que crear el **Activation target** para luego seleccionarlo aca
- Activation Membership > Unified Individual

![[add-email.png]]
- Aca se determina que Email se usa en la **Activation**
![[activation-config.png]]
- Para añadir atributos se le da en **Add atributes
	- Drag and drop

>[!danger] Segment Publish Types
>- Standard Publish
>- Rapid Publish
>Publish Schedule
>- Don´t refresh
>- 12 horas
>- 24 horas

Para ver si una activación está hay dos formas
- Activation Tab
- Segment tab

