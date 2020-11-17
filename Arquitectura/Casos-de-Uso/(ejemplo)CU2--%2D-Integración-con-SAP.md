# Caso de Uso Ejemplo
Historial de Versiones

-----------------------------
| ID | Fecha       | Responsable        | Versión | Comentario                                              |
|----|:-----------:|-------------------:|--------:|--------------------------------------------------------:|
| 1  | xx/xx/xxxx| Persona | 1.0     | Versión Inicial                                         |
| 2  | xx/xxx/xxxx| xxx        | 1.1     | Se agrega información asociada a tablas y vistas SAP BW |
| 3 | xx/xx/xxxx| xxx | 1.2 | Se agrega información recopilada con xxx y xxx

## Caso de negocio
Se requiere ingestar desde SAP hasta la capa trusted del data lake todas las ordenes mantenimiento y el total de su información descriptiva o como mínimo los siguientes atributos descriptivos:
- Tipo de orden (planificada / correctiva)
- Fecha y Hora 
- Estado (plan de mantenimiento / aviso / orden / abierta / aprobada / liberada / cerrada)
- activo asociado 
- Catálogo de falla y su descripción

## Reglas de negocio
- [x] La ingesta desde SAP hacia la zona de **landing** debe realizarse en esta primera instancia para el total de la información (carga full) en cada actualización de la información 
- [ ] La ingesta desde SAP hacia la zona de **landing** debe crearse de forma tal que permita ejecutarse una vez al día de manera programada (batch) o bajo demanda (adhoc) cuando sea requerido
- [ ] Como regla general toda ingesta desde SAP hacia la zona de **landing** no debe tener ningún tipo de transformación o limpieza mínima del dato
- [ ] En paso de información desde la zona de **landing** hacia **trusted** la fecha y hora debe normalizarse a formato UTC
- [ ] Generar un diccionario de relación Activo - Tags para (nota: esto podría ir fuera del caso de uso) 
- [ ] La frecuencia de carga será diaria de forma batch pero el proceso debe soportar la ejecución bajo demanda posibilitando que un mismo día se ejecute N veces (considerar para esto guardar en landing con fecha y hora, y ultima version en refined y trusted)

### 1. Tablas o Vistas de SAP BW

#### 1.1 Notificaciones de Mantenimiento - Cabecera de Aviso 

Corresponde a objeto encargado de contener la información de avisos de mantenimiento, cuya fuente de datos corresponde a la información estándar de los **avisos de mantenimiento** que proporciona SAP ERP.
Cabe mencionar que un aviso pasa por un proceso de aprobación que podría generar o no la creación de una orden de mantenimiento.
El diccionario de datos de dicho objeto se describe en la siguiente [sección:](https://xxx)

#### 1.2 Ordenes de Mantenimiento - Operaciones 

Corresponde a objeto encargado de contener la información de operaciones (actividades) por órdenes de mantenimiento, cuya fuente de datos corresponde a información estándar para las **órdenes de mantenimiento abiertas por operación** que proporciona SAP ERP.
El diccionario de datos de dicho objeto se describe en la siguiente sección.

#### 1.3 Ordenes de Mantenimiento 

Corresponde a objeto encargado de contener **información estándar de ordenes de mantenimiento** provenientes de SAP ERP.
El diccionario de datos de dicho objeto se describe en la siguiente [sección:](https://xxx)

#### 1.4 Esquema de estados de órdenes de mantenimiento

La siguiente imagen representa el esquema que maneja SAP para el estado de una orden de mantenimiento:
![schema origen](/.attachments/placeholder.png)

#### 1.5 Catálogo de divisiones de cliente

La siguiente imagen muestra las divisiones de cliente que se registran en SAP ERP:
![divisiones](/.attachments/placeholder.png)
