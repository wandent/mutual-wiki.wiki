# Databricks Metrics
 [[_TOC_]] 

En Databricks para monitoreo de rendimiento para los clústeres, internamente Databricks posee una herramienta para monitoreo de los contadores de rendimiento para las maquinas dentro del clúster. 

![image.png](/.attachments/image-cc2e7f29-f5f0-4b44-ab5c-6065b5f8bb7e.png)

Ganglia es la herramienta que permite ver los contadores de performance para todo el cluster, en distintas vistas en el tiempo y mirar a la carga de trabajo por un mapa de calor en cada uno de los nodos. 

## Visión general

![image.png](/.attachments/image-0f439f3f-3134-42cc-8c88-ad6b3d36ffe7.png)

![image.png](/.attachments/image-ec8f5038-6919-47eb-819d-2d5015f06002.png)



### Filtrado por nodo
![image.png](/.attachments/image-768716f9-eb67-47c1-8394-67b129192bfe.png)

![image.png](/.attachments/image-2f420c82-745b-4838-b5d9-f2728a9cea29.png)
### Historial 

Databricks permite tomar capturas de un estado de un clúster y almacenar históricamente para consulta a su estado en un determinado punto del tiempo. 

![image.png](/.attachments/image-027de1ed-232f-4c14-8996-43939bc31bea.png)

## Links
[Ganglia Metrics - Databricks Docs](https://docs.databricks.com/clusters/clusters-manage.html#ganglia-metrics-1)
[Ganglia OpenSource Project page](http://ganglia.info/)


## Monitoreo de Spark

Spark Cluster UI - Master

![image.png](/.attachments/image-8f823a44-0ee7-40c1-8aac-611070d87938.png)

[Información de los Clusters en Spark UI](https://docs.databricks.com/clusters/clusters-manage.html#view-cluster-information-in-the-apache-spark-ui)

### Spark UI
Para monitorizar la actividad de los clusters en nivel de jobs o procesos individuales.
![image.png](/.attachments/image-6ec0c90c-6008-4c50-ac12-c8be7284d890.png)
