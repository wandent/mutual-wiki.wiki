# Definición Estándar de Python

[[_TOC_]]

# Descripción
A continuación, se listan las recomendaciones y mejores prácticas en estilo, documentación, reglas y ejemplos como guía de referencia para la codificación en Python tradicional y algunos puntos referentes al desarrollo con notebooks como Databricks y Jupyther. Este estándar se recomienda ser usado como guía; la guía deberá ser actualizada para agrupar los cambios en el lenguaje y adaptar al marco de trabajo establecido por cliente. Se recomienda incorporar los cambios metodológicos y descripción de las herramientas de desarrollo en guías a parte y centrar esta guía en estilos y normas propias de Python y algunas recomendaciones del uso de notebooks para este lenguaje. Ante casos de inconsistencia y contradicción, se recomienda guiarse bajo el concepto de experiencia en desarrollo, consultar con los desarrolladores más experimentados y retroalimentar el estándar. Estas prácticas se basan en los estándares oficiales liberados: PEP 8: Style Guide for Python Code, PEP 257: Docstring Conventions. Adicional, la experiencia en desarrollo de los autores del estándar.

# Generalidades
## Descripción
Esta sección incluye las recomendaciones globales a nivel de código que se recomienda aplicar, se dividirá en diferentes componentes, en términos generales, son las reglas más recomendables de seguir tal cual están escritas.
## Idioma
Las funciones y librerías disponibles en Databricks y Apache Spark están en idioma inglés. Se tiene por estándar aceptado globalmente que el código y la documentación del código en los archivos fuentes se haga en inglés, lo anterior con la finalidad de favorecer la evolución en el código y habilitar a un público mayor para editar el código. Escribir el nombre de las funciones, código de ejecución, variables, documentación y demás componentes del código fuente en inglés.
## Indentación
Python depende de la indentación para lograr la separación de los bloques de ejecución, siguiendo el estándar PEP 8, se recomienda usar cuatro (4) espacios en blanco para definir un nivel de indentación. Para anidar el siguiente nivel, agregar otros cuatro espacios en blanco. Por defecto, varios editores de código realizan esta tarea de forma automática. Ejemplo:

![image.png](/.attachments/image-0887119f-2f7a-40fc-ae02-ca943e440524.png)
![image.png](/.attachments/image-48dc2733-7e09-4d49-b6ae-ca9d7f773eb1.png)

## Longitud de línea
Se recomienda no pasar de 72 caracteres por línea con la finalidad de garantizar que en la mayoría de las ventanas y editores se pueda visualizar dos lienzos de código.

![image.png](/.attachments/image-d4b2e0f7-b0fb-46bc-875b-1dac51ca1292.png)

## Expresión de código multilínea
Dado que hay casos donde se podría requerir una mayor longitud, se recomienda el uso de los backslashes (\) para separar las múltiples líneas de código, también es posible con paréntesis (‘(’,’)’) pero se recomienda no usar estos últimos en contextos con muchos paréntesis. Para el uso de la multilínea se debe indentar en un nivel. También se recomienda emplear los operadores en la siguiente línea, como operador se entiende de operaciones aritméticas (+, -, *, /) y operaciones de ejecución como punto (.).

![image.png](/.attachments/image-8a296d3a-3733-450a-9d19-29345795cea4.png)

## Codificación de archivo
Los códigos fuentes que no sean notebooks deben especificar la codificación UTF-8 para garantizar la menor cantidad de incidentes asociados a codificación del texto.  Esto se hace usando como primera línea o segunda (si se define en la primera la ruta del ejecutable).

![image.png](/.attachments/image-e47f221d-6fad-4836-a3fd-a3d17745a552.png)

## Punto de entrada de ejecución para el código
- **Ejecución que no es desde notebook**: Cada archivo fuente que sea el punto de ejecución deberá contener un punto de entrada `__main__` donde estará la lógica macro del programa.

![image.png](/.attachments/image-ce6ebe0b-ccec-474a-b996-1f1731ab5455.png)

- **Ejecución desde Notebook**: Se recomienda que clases, constantes y métodos se definan al principio del notebook. Luego, una línea de comando con marcador (markdown) # Start Point o con un comentario usando triple comilla `"""Start Point"""`.

![image.png](/.attachments/image-7ec3f4b8-fe4f-499d-a642-40411fc8fedb.png)
![image.png](/.attachments/image-d2516454-29d6-453e-bd1f-e1c1e8495ff3.png)

## Uso de comillas para cadenas de texto
Se recomienda usar comillas dobles en la mayoría de los casos para delimitar la cadena de texto, usar comillas sencillas si se tiene texto con comillas dobles.

![image.png](/.attachments/image-89dca626-3a96-4bd5-956d-1a5c88ab9f35.png)

## Manejo de imports para librerías
Al implementar clases y funciones de una biblioteca (librería) se recomienda usar la semántica from <library>.<submodule> import <Class> as <Alias> Si se supera más de cinco (5) elementos de la misma biblioteca (librería), cambiar por import <library>. 

![image.png](/.attachments/image-096fa54d-9139-4031-814f-a8e51417ab64.png)

## Uso de With con archivos y conexiones
Se recomienda usar el bloque “with” para operaciones que involucren abrir escritura o lectura, ya sea a archivos o a bases de datos, siempre que sea posible.

![image.png](/.attachments/image-7e335b55-1071-429e-88d1-8a02bb224110.png)

# Comentarios
## Descripción
Los comentarios en código son obligatorios para explicar la lógica de negocio, debe ser en inglés y se tienen los siguientes tipos definidos de documentación.

## Documentación “in-line” o comentarios cortos
Se recomienda documentar líneas de lógica compleja y cuyo nombre no permita inferir la acción que se está ejecutando. La línea de documentación se agregará en la parte superior de la línea de código usando numeral (#), es decir: una línea antes. Debe cumplirse con la norma de cantidad de caracteres en línea y ser preciso con el comentario. Todo comentario in-line lleva la misma indentación de la línea de código que se está documentando.

![image.png](/.attachments/image-78fe8fdb-880f-4a7c-9315-8a9255141b50.png)

## Documentación de métodos (Caso general)
Se recomienda documentar cada método, sea de clase, instancia o global con la siguiente información: 
- Documentar en bloque usando tres comillas de apertura y tres de cierre.
- Mantener la indentación del primer nivel contenido del método.
- El Primer párrafo contiene una descripción del método.
- Dejar sin contenido la segunda línea.
- Indicar los parámetros, incluso los internos e indicar qué son.
- Indicar las posibles salidas del método y mencionar casos de posible excepción.
- Dar un ejemplo de uso del método.
- Dejar una línea en blanco luego del ejemplo de uso.
- Indicar el autor del método, versión, fecha creación. Actualizado por, actualizado por, cambios hechos.

![image.png](/.attachments/image-a13d6981-0427-47e8-a1c8-084afd903cd3.png)

## Documentación de métodos (excepción)
Cuando se presente métodos cortos, de no más de 5 líneas, se recomienda documentar en una sola línea señalando el resultado, se recomienda siempre indicar el autor. Usar triple comillas in-line:

![image.png](/.attachments/image-a6b349b3-2239-408b-a183-1c447d06f58b.png)

## Documentación de clases
Las clases también deben tener documentaciones completas:
- Utilizar triple comillas para documentar en bloque.
- Usar la indentación del nivel siguiente a la declaración de la clase.
- La primera línea indicar el uso de la clase.
- Dejar la segunda línea en blanco.
- Indicar el contenido de la clase: constantes, variables, métodos de clase, métodos de instancia.
- Dejar un espacio en blanco luego de la información de contenido.
- Agregar información del autor, versión, fecha creación, actualizado por, actualizado en y cambios.
- El código se separa en secciones: Constants, variables, static methods, class methods, methods, en el mismo orden señalado. Usar estos títulos para documentar cada sección una línea antes de iniciar el código respectivo y usar triple comilla in-line.

![image.png](/.attachments/image-ffb25b1a-1bc4-4cbc-90ba-d3e05222481e.png)

# Variables y constantes
En términos generales, se espera que las variables sean lo suficientemente descriptivas con sus nombres para reducir el esfuerzo en la documentación, se plantean las siguientes recomendaciones:
- Las constantes van en mayúscula, si el nombre está compuesto por varias palabras separar con guion bajo (_).

![image.png](/.attachments/image-918fe71f-ca3e-49ab-b412-675b848bcbcc.png)

- No usar nombres como “i” o “j” para describir variables ya que no se relacionan con la lógica de negocio.
- Las variables normales deben ir en minúscula, si está compuesta por varias variables usar como separador el guion bajo (_).
- Se recomienda no superar el uso de 4 palabras compuestas para nombrar una variable.
- Cuando se trate de nombres compuestos por dos o más palabras usar guion bajo (_).

![image.png](/.attachments/image-68b9f176-d37e-4af9-b0b9-226cc87aa6f8.png)

- En clases, ubicar primero las constantes y debajo las variables.
- Evitar caracteres especiales y la letra ñ.
- Se recomienda encapsular los atributos de las clases y sólo exponer el acceso a los mismos usando métodos, esto se hace anteponiendo dos guiones bajos al nombre de la variable. Considerar también el uso del decorador @property. Un ejemplo [aquí](https://pythones.net/propiedades-en-python-oop).

![image.png](/.attachments/image-da974e9a-a4c0-4591-be82-b21d632880e7.png)

# Métodos
Seguir las siguientes recomendaciones de estilo:
- No usar mayúsculas en los nombres de los métodos.
- Iniciar el nombre con un verbo que referencie lo que hace el método, ejemplo: calculate, read, write, stop, is_valid.

![image.png](/.attachments/image-c8b200dc-1008-499f-9533-a4f6de18bfaf.png)

- Se recomienda usar como prefijo el tipo de dato de los parámetros que recibe el método. Excepción: argumentos internos como los métodos de clase y objeto donde se recomienda que el parámetro interno para clases se represente como cls y para objetos usar la palabra reservada self. Los prefijos son: int, flo (float), com (complex), str (string), lis (list), tup (tuple), set (set), dic, (dictionary), obj (object, objeto de clase).

![image.png](/.attachments/image-2be8fa55-1acd-4296-831f-6b5873fd332c.png)
![image.png](/.attachments/image-7b51efb5-153a-43ed-b61c-1b9297b1201c.png)

- Se recomienda el uso del decorador @staticmethod para los métodos estático que sean utilitarios, de esta forma se le asocia la pertenencia a una clase.

![image.png](/.attachments/image-73d8a6d1-bc2b-4ef7-b820-5cbf0d2bfe9f.png)

- Se recomienda no superar las veinticinco (25) líneas de código (sin incluir comentarios) por método contando desde la firma y evitar superar cuatro (4) niveles de indentación, si se están superando estos valores se recomienda desglosar en más métodos.

![image.png](/.attachments/image-4a784a11-7197-4482-8190-f3abbbcce4f4.png)
- Todo método debe tener un retorno explícito, incluso si el retorno es solo None o texto de información.

# Clases
Considerar las siguientes reglas para las clases:
- Los nombres de las Clases empiezan con Mayúscula.
- Los nombres compuestos no llevan guiones, cada palabra inicia con mayúscula.
- Se recomienda poner de prefijo U para las clases utilitarias, D para las clases de dominio.

![image.png](/.attachments/image-a2564e9b-cb22-4d84-8afd-09eba46cc9f6.png)

- El orden de los componentes de las clases es: firma de clase, constantes, variables, métodos estáticos, métodos de clase, métodos de objeto.

- La clase, variables y los métodos deben cumplir con la documentación requerida.

- En los notebooks y en los archivos fuente de Python, se recomienda siempre contar con al menos una clase de utilitarios para el manejo de las constantes y encapsulación.

Considerar el ejemplo de la clase USiniestro, la cual es una clase de utilitarios:

![image.png](/.attachments/image-7342913e-9623-410f-bfe9-4d054979e26b.png)

# Logs
En el caso de los archivos fuentes, se recomienda el uso del módulo Logging https://docs.python.org/3/library/logging.html. Se recomienda:
- Configurar dos (2) handlers: Stream handler para pantalla y File Handler para persistir. https://docs.python.org/3/library/logging.handlers.html#module-logging.handlers.
- El formato sugerido para el log es: '%(asctime)-15s %(component)s %(level)s %(message)s' donde “component” es la clase o método de donde se está usando el log. 
- Ejemplos en https://docs.python.org/3/howto/logging.html.

Resultado esperado:

2005-03-19 15:38:55,977 - simpleExample - DEBUG - debug message

2005-03-19 15:38:55,979 - simpleExample - INFO - info message

El rendimiento y la captura de información de los notebooks deberá hacerse por medio de Application Insights, no se ofrece reglas o estándar al respecto, pero puede encontrarse un ejemplo en: https://docs.microsoft.com/en-us/archive/msdn-magazine/2018/june/azure-databricks-monitoring-azure-databricks-jobs-with-application-insights.

# Notebooks
## Descripción:
En esta sección se describirán las recomendaciones para el trabajo con notebooks y sugerencia de estructura recomendada para los espacios de trabajos de Databricks.
## Estructura de carpetas recomendada
Se recomienda contar con una carpeta a nivel del Área de Trabajo donde se almacenen los notebooks comunes lo que permitirá restringir accesos en caso de que se requiera y se habilitará la edición al equipo colaborador.

![image.png](/.attachments/image-2a2ec20c-6b52-4670-8d68-8899125a2f16.png)

Dentro de Common, la cual es la carpeta compartida, se recomienda separar los notebooks y las librerías. Los notebooks tendrán las acciones en común como garantizar que los puntos de montaje estén listos y las librerías son las funcionalidades que se agregarán al espacio de trabajo. Tenga en cuenta que las librerías cargadas a la carpeta tienen alcance de área de trabajo, también hay de alcance de notebook. Para más información consultar en: https://docs.databricks.com/libraries.html#uploading-libraries.
**Nota**: Databricks recomienda como paso previo desinstalar del clúster la librería que vaya a ser borrada del workspace.

![image.png](/.attachments/image-2bf43fb6-3fdd-46f4-8210-134e91b5cc2d.png)

## Nombramiento
- Se recomienda que los notebooks sean nombrados en minúscula, usar guión bajo para separar los nombres compuestos.

![image.png](/.attachments/image-4a42d8ad-025a-4542-b2fc-1c3a62025316.png)

- Los nombres de las librerías en minúscula, usar guion bajo para separar los nombres compuestos.

![image.png](/.attachments/image-ff4af5b1-b234-4d0b-8f43-a86b9c0dc39b.png)

- El nombre de las carpetas debe iniciar en mayúscula.

## Estructura interna de los notebooks
- Librerías: Seguir las recomendaciones descritas en la sección de importación de librerías, este será el punto inicial de las librerías.

![image.png](/.attachments/image-e74c1ca5-8869-40c7-83f3-925556d79427.png)

- Utilidades: Después de las librerías, debería seguir los llamados a los notebooks de utilidades que contienen las funciones ya implementadas a utilizar.

![image.png](/.attachments/image-8357e995-2731-43f5-b46c-619f543740fb.png)

- Conexiones: Va después de las utilidades, es la ejecución necesaria para conectar con las diferentes fuentes y destinos, esto debe incluir las conexiones con las bases de datos u otros sistemas. Es probable que ciertas conexiones estén en un notebook (preferido) y otras estén en código del notebook. Siempre considerar si es posible promover los métodos de conexión a un nuevo sistema a un notebook común de conexión.

![image.png](/.attachments/image-a0f11f19-35c8-44ca-9316-d83dde34a239.png)

- Variables y constantes: Aplican las reglas de nombramiento, también se recomienda incluir en este espacio la generación de los parámetros de widget y su obtención, pero no la asignación o inicialización de las variables de control que vienen de esos parámetros.

![image.png](/.attachments/image-88664485-ebfa-4d3d-889e-40df43dd05f6.png)

- Lectura de parámetros: Después de las variables, se leen los parámetros de archivos de configuración y demás. Se recomienda poner la mayor cantidad de parámetros en un archivo JSON y poner las claves de configuración siempre en mayúscula. Recuerda poner las credenciales y datos sensibles en Key Vault y no en los archivos de configuración. Una estrategia para reducir el esfuerzo inicial de desarrollo es primero tener las diferentes variables como constantes y luego cuando las funcionalidades estén desarrolladas pasarlas a los valores que vayan en los archivos de configuración.

![image.png](/.attachments/image-ceff66f7-6972-4faf-884f-01ecfdb0fce9.png)

- Preparación de esquemas para lectura:  Se recomienda siempre proveer un esquema para leer datos desde una fuente (no aplica para tablas ya existentes) ya que aumenta la velocidad de lectura de Databricks, como buena práctica se recomienda usar métodos para leer los esquemas desde archivos de configuración y preparar el objecto de esquema. Este paso se hace luego de leer los parámetros.

![image.png](/.attachments/image-9fa246ea-c32d-4101-986b-fe048952e0ba.png)

- Métodos específicos al notebook: Cuando se desarrolle una función o transformación que depende altamente de la estructura de los datos actuales o sean la implementación puntual de un caso de uso, estos métodos se ponen en este espacio, que va luego de la definición de esquemas.

![image.png](/.attachments/image-c49d6427-f969-44ed-9c88-7cc79f1ee00a.png)

- Punto de inicio: En este punto inicia las transformaciones y exploración de los datos, se orquesta la ejecución de los métodos implementados más arriba o que vienen de las utilidades, se recomienda aplicar los puntos de documentación comentados más arriba y reflejar la lógica del negocio.

![image.png](/.attachments/image-1a9b4c7a-2972-42e5-ae8e-6f233fd77392.png)

# Referencias
- Databricks. (16 de enero de 2020). Libraries. Obtenido de Documentation Databricks: https://docs.databricks.com/libraries.html#uploading-libraries.
- Python.org. (07 de enero de 2020). PEP 257 -- Docstring Conventions. Obtenido de Python.org: https://www.python.org/dev/peps/pep-0257.
- Python.org. (07 de enero de 2020). PEP 8 -- Style Guide for Python Code. Obtenido de Python.org: https://www.python.org/dev/peps/pep-0008.

