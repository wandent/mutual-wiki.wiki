#Integración
 [[_TOC_]] 
## Diseño
![image.png](/.attachments/data-pipeline2.png)

## Herramientas

### [AzCopy](/Arquitectura/Definición/Integración/AzCopy)

#### Descripción 
Integración/Carga de archivos planos (csv, txt), JSON o otro formato, directamente al datalake store o a un area de landing
Permite cargar grandes volúmenes de datos, cargar datos directamente de Azure a Azure, y de on-premises a Azure.

#### Uso
- Para operaciones que ocurran una vez, ejecutar de una maquina local.
- Opción de usar autenticación por Azure Active Directory o usando clave compartida
- Operaciones recurrentes, localmente se puede programar usando el [Agendador de Windows](https://docs.microsoft.com/en-us/windows/win32/taskschd/task-scheduler-start-page). 

### [Event Hubs](/Arquitectura/Definición/Integración/Event-Hubs)

#### Descripción

Persistencia de eventos almacenados en Event Hub, por el uso de el productores de eventos o aplicaciones que apalancan streaming de datos, en el caso el mismo tiene la funcionalidad de almacenar los datos encolados a un storage. 

#### Uso

- Operaciones continuadas de carga de datos desde el área de land. 
- Persistencia/[captura](https://docs.microsoft.com/en-us/azure/event-hubs/event-hubs-capture-overview) en storage, usando el formato Avro

### [Data Factory](/Arquitectura/Definición/Integración/Data-Factory)

#### Descripción

Azure Data Factory es un servicio de integración de datos escalable, que soporta copiar datos desde diferentes tipos de fuentes de datos a diferentes destinos de datos. Data Factory soporta escalabilidad ya que como PaaS dinámicamente aprovisiona sus motores de integración. Además, permite no solamente copiar datos, como desarrollar procesos complejos de flujos de datos y coordinar tareas con otros productos. 

#### Uso

- Para operaciones de carga entre fuentes de datos locales y Azure
- Procesos de carga de datos
- Coordinación de Tareas en Databricks o otro proceso
