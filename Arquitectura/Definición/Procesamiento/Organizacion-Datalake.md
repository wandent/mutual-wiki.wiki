
# Organización en Data Lake
 [[_TOC_]] 
## Descripción
El Azure Datalake Store es una plataforma como servicio de almacenamiento de datos a escala. Efectivamente, ADLS (Azure Datalake Store) Gen2 es una cuenta de almacenamiento con una caracteristica habilitada (hierarchical namespaces). Además permite el uso de controladores (drivers) específicos para apalancar mejor rendimiento y gestión de seguridad. 

[Azure Data Lake Store Gen2](https://docs.microsoft.com/en-us/azure/databricks/data/data-sources/azure/azure-datalake-gen2)

## Acceso

- Service Principal (s) para los Databricks clusters
- El Service princial debe de estar en los roles de Storage Blob Data Contributor y Storage Blob Data Reader
- Como regla general, pocos usuarios deberán de tener acceso directamente al data lake store. 
  -Específicamente en Databricks, un clúster puede estar habilitado con authentication passthrough, con la cual puede través de código en databricks  podrá "impersonar" los permisos del dicho usuário. 

### [Zonas](/Arquitectura/Definición/Procesamiento/Zonas)

![image.png](/.attachments/image-b21927b3-cf54-4955-9296-f724598e0779.png)

### Escructura Sugerida en Landing, Trusted y Refined: 

{zona}/{dominio}/{subdominio}/{entidad}/temp/

{zona}/{dominio}/{subdominio}/{entidad}/data/{partición}

{zona}/{dominio}/{subdominio}/{entidad}/bad/

{zona}/{dominio}/{subdominio}/{entidad}/util/

Los domínios definidos para las zonas del datalake son los siguentes:

![image.png](/.attachments/image-6e6bbfd5-3b16-4c6e-87da-a42c1cb5a272.png)
Uso:


Para cada entidad, que será la ubiciación de las tablas delta, será estructurada con las siguentes subcarpetas:

- Carpeta *temp*, para agregar nuevos datos permitiendo creación de un dataframe solamente con nuevos datos. Debería de ser limpiada al final de cada uno de los procesos de carga.

- Carpeta *data*, para grabar los datos procesados, el formato por defecto deberá de ser *parquet usando compresión snappy*.
    - [Artículo- What is parquet?](https://databricks.com/glossary/what-is-parquet)
    - [Apache Parquet](http://parquet.apache.org/documentation/latest/)
    - [Parquet Columnar Performance](https://databricks.com/session_eu19/the-parquet-format-and-performance-optimization-opportunities)
- *bad* para dataos rechazados
- *util* para metadatos, archivos de schema o otros usos de configuración

## Acceso

-Para los clusters parte de los pools configurafos, el cluster databricks debera de ser configurado con un service principal.

- SP (Service Principal) para Databricks clusters
- Debe de pertenecer al grupo “Storage Blob Data Contributor” y "Storage Blob Data Reader"  en los storages (land, datalake o otro storage que necesite que se conecte a Databricks)  que deberá de conectar, mas específicamente al Azure Data Lake store
- Inicialmente, pocos usuarios deberán de tener acceso directamente a la estructura en el Azure Data Lake Store, esto para reducir la posibilidad de intervenir en la estructura de carpetas o archivos que puedan afectar los pipelines de transformación de datos ya creados.
-El control de acceso podra ser granularizado través de los bancos de datos y las tablas en databricks

	- [Table Access Control - Object Permissions](https://docs.microsoft.com/en-us/azure/databricks/administration-guide/access-control/table-acls/object-permissions)

## Herramientas

Gestión
- Azure Portal
- Azure CLI (for automation)

Exploración
- Storage Explorer

Ingesta
- Azure Data Factory
- AzCopy
- Otra herramienta (Terceros, Logic Apps, Azure Function)

## Temperatura de Datos

La definición de temperatura de datos es importante a modo un ajuste sobre el nivel de servicio para storage aplicado a los datos, de acuerdo con la expectativa de rendimiento. Además, podemos tener un mejor control de costos, utilizando una capa de almacenamiento más barata, o mismo poniendo los datos en una estructura de "archiving" con la cual los datos no estarán disponibles automáticamente, pero bajo demanda cuando necesarios.

Aquí, detallamos algunos parametros que podrán ser utilizados por cliente para armar sus políticas de gestión de ciclo de vida de sus datos. 

**"Recency"**

- Basicamente configurar un parámetro temporal, datos con mas de 5 años sin actualización serán movidos a una capa cold.

**Estadístico**

- Para la creación de una determinada medida estadística necesitamos de por lo menos 10 años de datos.

**Compliance**

- Mi organización es obligada a tener determinado dato disponible en linea por 10 años, los demás podrán estar en un storage lento (archive storage) o seren borrados en definitiva. 

**Cultura de Big Data**

- Mis areas de negocio necesitan de altos volumenes de datos, sin embargo los usuarios no sabem manejar tecnologías de Big Data.En este escenario, podemos tener los datos crudos en un storage cold, y los datos sumarizados en un banco de datos a modo estaren mas cercanos de los consumidores. 

**Frecuencia de uso**

- Datos con 10 años o más, son utilizados solamente una vez cada par de años. Entonces podemos poner una regla para mover estos datos a un storage cold.

**Naturaleza**
- Mis datos a nivel transacional tienen un volumen tan alto que para almacenar y procesarlos es necesario storage en escala y poder de computo en escala desde el primer día.  En este caso, podemos tener los archivos en su area land o trusted en una capa cold desde el primer día, y los datos refinados/sumarizados en una capa hot (rapida) o movidos para una base de datos relacional. 


![Temperatura de Datos](/.attachments/data-temperature.jpg)

[Data Lake Storage Scenarios](https://docs.microsoft.com/en-us/azure/storage/blobs/data-lake-storage-data-scenarios)

Uso

- Datos Hot
    - Datos refined en schemas en Azure SQL
    - Modelos (reusables) creados como datasets en Workspaces/Reports en Power BI Premium
        - Definición por caso de uso
        - Reusables en uno o más reportes

- Datos Cold
    - En Azure Data Lake Store (access tier a definir las reglas cuando en hot, cold o archive)
    - Procesamiento por Databricks
    - Resultados a definir el output por caso de uso
        - Delta Tables (en refined)
        - blob de resultados sumarizados
        - tabla en Azure SQL con resultados sumarizados

[Capas de Acceso en Data Lake Store](https://docs.microsoft.com/en-us/azure/storage/blobs/storage-blob-storage-tiers?tabs=azure-portal)

Es posible automatizar el proceso de cambio de Access Tiers en el storage según reglas que cliente definirá. 
Efectivamente, Azure Dake Store ahora posee una funcionalidad para gestionar el ciclo de vida de datos, movendolos para una capa cold, archive o borrandolos según reglas establecidas.

![image.png](/.attachments/image-a41aa94c-14ce-4cc0-aa80-7db285a5906d.png)

![image.png](/.attachments/image-be6d2dce-c53f-46b6-b212-a5b1838a4c3d.png)
![image.png](/.attachments/image-eb21cd46-e471-405b-a235-bcdf03ddf233.png)
![image.png](/.attachments/image-7374157d-29ee-4edd-97ed-0eb392dd0333.png)

En este sentido, las siguentes políticas si definieron en el proyecto como punto de partida sobre el tema de ciclo de vida para los datos:

![image.png](/.attachments/image-b65cf57c-3115-4923-a9af-f3eaeb608059.png)