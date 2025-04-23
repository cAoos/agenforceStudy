- Data Stream
	- New
	- ![[all-connectors-to-ingest-data.png]] All connectors to ingest data
	- Salesforce CRM
		- When you use the _started data [[bundles]]_ to ingest data in Data Cloud, it _==automatically maps the data==_ **to** the _data model_ for you
	
> When you import data from [[bundles]] they import all the objects and maps those for you.
	
>[!danger]
You can not remove the objects import from the [[bundles|bundle]], late buy not in this moment. It is like a all or nothing deal.

![[data-stream-data-bundles.png]]

![[formulas-data-streams-transformation.png]]

# Mapping DLO
![[mapping-data-space.png]]

Is a mapping from **Data lake object** to a **Data Model Object**

> One **[[Data lake]]** object can be mapped to a multiple **[[Data model object]]** 

![[mapping-DLO-DMO-preparation.png]]

## Definitions
On the right side ([[Data model object]]) 

### Contact points - DMOs
Represent contact details from individuals across the various channels.
- Contact points channels
- Contact points email
- Contact points phone
- etc
- 
### Individual -DMOs
Represent people in the database and their profile and demographic attributes.

# Add more objects to the DMOs

![[add-object-to-data-model-object.png]]

>[!important]
>All [[data model object]] must have a mapped primary key


