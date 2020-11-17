# Caso de Uso Ejemplo

Historial de Versiones
-----------------------------
| ID | Fecha       | Responsable        | Versión | Comentario                                              |
|----|:-----------:|-------------------:|--------:|--------------------------------------------------------:|
| 1  |xx/xxx/xxxxx | persona | 1.0     | Versión Inicial                                         |
| 2 | xx/xxx/xxxx| persona | 1.1 | Se agrega información recopilada 

# Diccionario de Datos 

 [[_TOC_]]

## SAP BW

La lista de objetos de SAP BW mencionados a continuación, corresponden al levantamiento realizado en base al caso de uso definido de integración con SAP.
Sin embargo, se recomienda realizar solicitud formal para la disponibilización de los datos requeridos, a través de un o más objetos en SAP


### Generalidades

Los objetos Data Store (ODS) en SAP BW contiene principalmente 2 tablas,  la que terminan en _“40”_ corresponden a las que reciben los nuevos datos cargados, y la _“00”_ las que finalmente se activan para reportería, es decir aquellas que contienen los datos nuevos más los cargados previamente, se recomienda utilizar las terminadas en _"00"_.

Dentro de las vistas analizadas existen columnas bajo el siguiente formato: _/BIC/"Table"_ y _/BI0/"Table"_. Estas columnas no serán consideradas dentro del proceso, ya que corresponden a objetos creados internamente por SAP y a objetos genéricos o no estándar, respectivamente.

### 1.1 Notificaciones de Mantenimiento - Cabecera de Aviso [ZI_OD306] 

Corresponde a objeto encargado de contener la información de avisos de mantenimiento, cuya fuente de datos corresponde a la información estándar de los **avisos de mantenimiento** que proporciona SAP ERP.

Cabe mencionar que un aviso pasa por un proceso de aprobación que podría generar o no la creación de una orden de mantenimiento.

#### Diccionario de datos

|Campo|Tipo de dato |Descripción| Comentarios
|--|--|--|--|
| CALMONTH | string | Mes Calendario |
| FUNCT_LOC | string | Ubicación Técnica | Cuya jerarquía describe activo asociado
| NOTIFICATN | string | Número de aviso |
| NOT_TYPE | string | Tipo de ingreso de la solicitud de mantenimiento | Puede contener dos tipos de valores, M1: Ingreso manual de la solicitud de ingreso; M4: Ingreso automático por sistema externo de la solicitud de mantenimiento
| PLANPLANT | string | Centro de planificación del mantenimiento |
| PLANT | string | Centro (División)
| PMLANGRP | string | Grupo de planificación del mantenimiento | usuario o grupos de usuarios encargados de la ejecución del mantenimiento
| PM_ORDER | string | Orden de mantenimiento
| WORKCENTER | string | Puesto de trabajo | Especialidad de quien(es) realizará(n) la mantención

### 1.2 Ordenes de Mantenimiento - Operaciones [ZI_ID129]

Corresponde a objeto encargado de contener la información de operaciones (actividades) por órdenes de mantenimiento, cuya fuente de datos corresponde a información estándar para las **órdenes de mantenimiento abiertas por operación** que proporciona SAP ERP.

#### Diccionario de datos

|Campo|Tipo de dato|Descripción| Comentarios
|--|--|--|--|
| CREATEDON | string | Fecha de creación del registro
| DURATION | decimal (38,18) | Duración del mantenimiento a partir del aviso | Valor ingresado manualmente por operador. Generalmente este campo viene con valor 0, ya que no es ingresado
| DUR_UNIT | string | Unidad de medida de la duración del mantenimiento
| PM_ORDER | | Orden mantenimiento
| RECORDMODE

### 1.3 Ordenes de Mantenimiento [ZI_OD010]

Corresponde a objeto encargado de contener **información estándar de ordenes de mantenimiento** provenientes de SAP ERP.

#### Diccionario de datos

|Campo|Tipo de dato|Descripción| Comentarios
|--|--|--|--|--|--|
| PM_ORDER | | Orden de mantenimiento
| COORD_TYPE | | Clase de orden | NP o PL (correctivo o planificado)
| PLANT | | Centro (División) 
| WORKCENTER | |  Puesto de trabajo | Especialidad de quien(es) realizará(n) la mantención
| PMPLANGRP | string | Grupo de planificación del mantenimiento | usuario o grupos de usuarios encargados de la ejecución del mantenimiento
| PLANPLANT | string |  Centro de planificación del mantenimiento |
| PMACTTYPE | | Clase de actividad PM
| STORNO
| FUNCT_LOC | string | Ubicación Técnica | Cuya jerarquía describe activo asociado
| CO_AREA | | Sociedad CO
| CALDAY  | | Día Calendario
| NOTIFICATN | | Número de aviso
