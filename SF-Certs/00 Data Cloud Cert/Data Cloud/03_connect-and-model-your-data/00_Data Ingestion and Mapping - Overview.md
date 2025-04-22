Before implementation, you need to consider how customer data is collected and will be used in Data Cloud

> [!important] Data Ethics
> - Use and collect individual information appropriately
> - Obey consent and the context in which it was given 
> - Provide clear exchange of value for data
> - Treat sensitive data carefully
> - Collect and use only what's necessary

>[!important] Discover sources of Data
>How to discover data sources:
>
>- **Interview business stakeholders**  
>- **Interview key technical resources**  
>- **Examine internal documentation**  
>- **Look for overlap in data**  
>	- Multiple systems with customer profiles  
>	- Purchase transaction systems  
>	- Social media interactions

## Evaluate Data Needed for Data Cloud

- Bring ==all your data into Data Cloud== at the **start** can lead to _unnecessary delays_ and _jeopardize overall success_.
- Starts small-consider only **important** ==data necessary== to accomplish _current use cases_.

![[data-needed.png]]

## Capture detail form data Discover

[[Data dictionary]]

# Data mapping Process steps

## Design phase

1. **Inventory Data**
	Create a [[Data dictionary|data dictionary]]/inventory for _each source system_ that is **ingested** into Data Cloud
2. **Inspect Field-Level Data**
	 For each _data stream object_ **inspect field-level data** and ==determine its accuracy==. _Choose_ which standard/custom _object(s)_ and _field(s)_ it _==should be mapped==_.

## Implementation phase

3. **Configure mapping**
	 If needed, extend data model with custom object(s)/attribute(s). Complete and save required mappings.
4. **Configure relationships**
	 _Review_ **default relationships** between _==mapped data model objects==_. _Update_ and define ==additional relationships as needed==.

## Best practices
Data Preparation Checklist

- Create an offline data dictionary or inventory for each source system.  
- Map source data to Data Cloud destination objects and fields (spreadsheet).  
- Determine the type of data (profile, engagement, or other).  
- Identify gaps to design an extended data model.  
- Identify primary key required for a data model object or create a fully-qualified key using a formula field upon ingestion.  
- Identify any foreign keys in the data set that will be used as the Identification Number in Identity Resolution.  
- Establish a system-wide unique identifier mapped to Individual ID for Identity Resolution.  

# Data model Required Mappings
![[data-model-required-mappings.png]]