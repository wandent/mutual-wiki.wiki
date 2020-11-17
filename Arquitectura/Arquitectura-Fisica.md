# Arquitectura Física

### Definicion 

### Desarollo

![image.png](/.attachments/placeholder.png)

### QA/Test
![image.png](/.attachments/placeholder.png)

> TODO: Agregar arquitectura en QA

### Producción
![image.png](/.attachments/placeholder.png)

> TODO: Agregar arquitectura en Producción

## Estaciones de trabajo

Estación de trabajo segura para desarrollo remoto y mantenimiento de la solución.
Los usuarios deberán de
- Tener una cuenta en la VPN para cerrar una conexión remota
- Acceder a el endpoint de las estaciones de trabajo, usando Remote Desktop. Por defecto, usando el puerto 3389. 

La estación de trabajo tiene por objetivo permitir suporte y desarrollo remoto con acceso a los componentes que se comunican con una VNET de cliente, permitiendo al desarrollador trabajar y probar la solución cumpliendo los patrones de seguridad. 

### Hardware

Los componentes necesarios para tal acción son un par de Azure Virtual Machines:
- SKU: D4_v3
- Processor: x64 Min 2.11 GHz with 4 cores
- RAM: Minimo 16GB
- Internet: Public internet for developer tool / dot.net framework / powershell / nuget / pip / conda downloads 
- Privilegios: machine administrator

### Software

#### Requerimientos de software:

- Operating System: Windows 10 pro
- Visual Studio Code - latest version (https://code.visualstudio.com)
- Anaconda Distribution - Python 3.7
- Notepad++
- Azure Storage Explorer
- Microsoft SQL Server Management Studio - latest
- Microsoft Edge (chromium)
- Azure CLI components for Windows
- Windows Powershell
- Microsoft SQL Server ODBC Driver - latest
- PowerBI Desktop
- Git Bash
- Otros clients (e.g. SAP HANA)