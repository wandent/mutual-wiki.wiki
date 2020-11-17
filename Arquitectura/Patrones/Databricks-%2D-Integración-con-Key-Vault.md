# Integración de Databricks con Azure Data Lake Store utilizando Key vault, Secrets y Service principal
 [[_TOC_]] 
## Crear Service principal

- Active directory -> App register -> crear (como web y no necesita incluir una URL)

- Crear secreto dentro del App register creado y salvar el número porque sólo aparece una vez
`https://docs.microsoft.com/en-us/azure/active-directory/develop/howto-create-service-principal-portal`

- Crear utilizando código `https://medium.com/@ArsenVlad/how-to-create-and-test-azure-service-principal-using-azure-cli-647787cdb526`

- Con el secreto, crear un Secreto en Azure Key vault
`https://github.com/Azure/azure-quickstart-templates/tree/master/101-key-vault-create`

## Con el Azure key vault creado, crear un Secret Scope en databricks

Por el portal Databricks `https://www.mssqltips.com/sqlservertip/6094/manage-secrets-in-azure-databricks-using-azure-key-vault/`

- En la url `https://<Databricks_url>#secrets/createScope` crear el scope con el Resource ID y DNS del key vault.
- crear el secreto en key vault con el  mismo nombre  creado en databricks
- Para acceder al scope creado en el notebook

```python
dbutils.secrets.get(scope = "NOMBRE DEL ESCOOPO", key = "NOMBRE DEL KEY VAULT")
#azurekeyvault_secret_scope --> Azure Key Vault based scope which we created in Databricks
#BlobStorageAccessKey --> Secret name which we created in Azure Key Vault
```

```python
configs = {"fs.azure.account.auth.type": "OAuth",
           "fs.azure.account.oauth.provider.type": "org.apache.hadoop.fs.azurebfs.oauth2.ClientCredsTokenProvider",
           "fs.azure.account.oauth2.client.id": "59a61b40-555a-4cdb-b238-cef947b3b45d", #Eso viene del Service principal
           "fs.azure.account.oauth2.client.secret": dbutils.secrets.get(scope = "azurekeyvault_secret_scope", key = "DatalakeAccessKey"),
           # eso viene del scope secret creado
           "fs.azure.account.oauth2.client.endpoint": "https://login.microsoftonline.com/72f988bf-86f1-41af-91ab-2d7cd011db47/oauth2/token"}
           # el numero es el tenant ID

dbutils.fs.mount(
  source = "abfss://mvp@datalakecliente.dfs.core.windows.net",
  mount_point = "/mnt/mvp",
  extra_configs = configs)
```

---

## Azure Key vault

### Databricks - código ejemplo

Los parámetros que aparecen con hardcoded, deberán usar databricks secrets a integrarse con Azure Key Vault

[Key Vault Integration Tutorial](https://docs.microsoft.com/azure/azure-databricks/store-secrets-azure-key-vault)

Como ejemplo:

```python
dbutils.fs.mount(
source = "wasbs://<your-container-name>@<your-storage-account-name>.blob.core.windows.net",
mount_point = "/mnt/<mount-name>",
extra_configs = {"<conf-key>":dbutils.secrets.get(scope = "<scope-name>", key = "<key-name>")})
```

## Conexion Cluster con fuente de datos

### ADLS Gen2 with Active Directory authentication

#### Mount ADLS Gen2 filesystem

Service principal secret key stored in plain text on script. Not recommended

```python
dbutils.fs.unmount("/mnt/airlines")
configs = {
          "fs.azure.account.auth.type": "OAuth",
           "fs.azure.account.oauth.provider.type": "org.apache.hadoop.fs.azurebfs.oauth2.ClientCredsTokenProvider",
           "fs.azure.account.oauth2.client.id": "<<serviceprincipalid>>",
           "fs.azure.account.oauth2.client.secret": dbutils.secrets.get(scope = "<scope-name>", key = "<key-name>"),
           "fs.azure.account.oauth2.client.endpoint": "https://login.microsoftonline.com/<<tenantid>>/oauth2/token"
          }


dbutils.fs.mount(
  source = "abfss://airlines@<<account>>.dfs.core.windows.net",
  mount_point = "/mnt/airlines",  extra_configs = configs)

dbutils.fs.ls("/mnt/airlines/Production/ontime/2005")
```

## ADLS Gen2 conectado con clave compartida (harcoded)

```python

spark.conf.set("fs.azure.account.auth.type.<<account>>.dfs.core.windows.net", "CustomAccessToken")
spark.conf.set( "fs.azure.account.key.<<account>>.dfs.core.windows.net", dbutils.secrets.get(scope = "<scope-name>", key = "<key-name>"))
dbutils.fs.mount( source = "abfss://<<containers>>@<<account>>.dfs.core.windows.net/",  mount_point = "<</mnt/folder>>")
```

## ADLS gen2 conectdo con la API de blob

```python
dbutils.fs.mount(
  source = "wasbs://<<container>>@<<account>>.blob.core.windows.net",
  mount_point = "/mnt/airlines",
  extra_configs = {"fs.azure.account.key.<<account>>.blob.core.windows.net":dbutils.secrets.get(scope = "<scope-name>", key = "<key-name>")})
```

### Referencias

[https://docs.microsoft.com/en-us/azure/azure-databricks/store-secrets-azure-key-vault](https://docs.microsoft.com/azure/azure-databricks/store-secrets-azure-key-vault)

- [Create Scope for cliente workspace](https://eastus2.azuredatabricks.net/?o=827823385562462#secrets/createScope)
