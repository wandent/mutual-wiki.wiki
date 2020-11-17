# Consumo de datos en Datasets en Power BI
 [[_TOC_]] 
![Definciones de Consumo de datos ](../../../.attachments/refined-consume-data.png)

## Definiciones
Basicamente la propuesta es un report en Power BI ubicado en un workspace asignado com el recurso de computación dedicada (Premium) podrá comunicar con un cluster databricks y importar los datos que necesite desde el área trusted o refined.

Los datos podrán venir desde tablas o vistas, en databricks están configuradas como tablas delta, y vistas podrán ser armadas para hacer un filtrado de datos a modo de garantizar que la escala sea compatible con la intención de consumo en Power BI. 

## Referencias

- Power BI Premium https://powerbi.microsoft.com/en-us/power-bi-premium/

- Trabajando con Workspaces https://docs.microsoft.com/en-us/power-bi/service-new-workspaces

- Data Lineage https://docs.microsoft.com/en-us/power-bi/collaborate-share/service-data-lineage

- Conectar reportes Power BI a Databricks
 https://docs.microsoft.com/en-us/azure/databricks/integrations/bi/power-bi