# Databricks
 [[_TOC_]] 

## Patrones de Uso

- [Azure Databricks Best Practices](https://github.com/Azure/AzureDatabricksBestPractices/blob/master/toc.md) 
- [Integración con Key Vault y conexión con Data Lake](/Arquitectura/Patrones/Databricks-%2D-Integración-con-Key-Vault)
- Usar definición de schema en el codigo por rendimiento
- Workloads automatizados utilizar service principal para conexión con Azure DataLake Store
- Workloads de experimentación/data science pueden utilizar [AAD Credential Passthrough](https://docs.azuredatabricks.net/administration-guide/cloud-configurations/azure/credential-passthrough.html#enabling-azure-ad-credential-passthrough-to-adls)
- Utilizar por defecto high concurrency clusters
- Monitorear rendimiento para ajusstar el tamaño de los clusters

## Practicas Probadas

### Delta Lake
- [Elleción de la columna correcta para partición](https://docs.delta.io/latest/best-practices.html#choose-the-right-partition-column)
- [Compactación de archivos en Delta](https://docs.delta.io/latest/best-practices.html#compact-files) 
- Mantenimiento de las tablas delta
    - [Mantenimiento de tablas y remocción de archivos inecesarios](https://docs.delta.io/latest/delta-utility.html)
- [Conversión de archivos parquet en Delta](https://docs.delta.io/latest/delta-utility.html)
- Compactación de Tablas Delta

 
```python
path = "..."
 numFiles = 16

 (spark.read
   .format("delta")
   .load(path)
   .repartition(numFiles)
   .write
   .option("dataChange", "false")
   .format("delta")
   .mode("overwrite")
   .save(path))
```

- Reparticionar tablas

```python
path = "..."
 partition = "year = '2019'"
 numFilesPerPartition = 16

 (spark.read
   .format("delta")
   .load(path)
   .where(partition)
   .repartition(numFilesPerPartition)
   .write
   .option("dataChange", "false")
   .format("delta")
   .mode("overwrite")
   .option("replaceWhere", partition)
   .save(path))
```

## Anti-patterns

No usar como practicas:

- Usar datos de producción en los folders default de DBFS
- Inferred schema
- No mantener consistencia en los formatos de archivos
