# 1. Contexto
**1. Tiempo y Presupuesto**

Se cuenta con un tiempo total de 1 Sprints de 3 semanas para iniciar con la implementación y ejecución de las pruebas con nuestra herramienta de ejecución.

El equipo encargado de el proceso de pruebas esta confirmado por 5 ingenieros con una dedicación semanal de 8 horas por persona.

La distribución del trabajo es la siguiente:
* Elkin Mantilla y Sergio Muñoz: encargados en el front end de la aplicación.
* Carlos Daza y Juan Camilo Cardenas: encargados del Backend de la aplicación.
* Catalina Córdoba: encargada de implementar las pruebas automáticas.

**2. Enfoque**

Dado el tiempo disponible para lograr el objetivo, nos enfocaremos en los flujos principales para usuarios de las aplicaciones wev Habitica y Wikipedia. En la sección de Funcionalidades de este documento se puede ver en detalle los flujos a implementar y ejecutar.

También se hará uso de herramientas de generación automática de datos para extender los scripts de pruebas ya implementados. Adicionalmente agregamos las opción de Visual Regression Testing para aplicaciones web como Habitica y Ghost.

**3. Contexto de uso**

* Aplicación Web usada por nosotros: la aplicación implementada por el equipo durante el sprint 3, puede ser usada para ejecutar diferentes pruebas basadas en GUI para aplicaciones web y moviles, incluyendo E2E, BDD, random testing y visual regression testing.
* Habitica: web y movil - esta se usará en un ambiente de producción donde se puede hacer uso de versiones resientes de la misma.
* Wikipedia: movil - esta se usará en un ambiente de producción donde se puede hacer uso de versiones resientes de la misma.
* Ghost: web - será usada en un ambiente local de tal forma que se pueda acceder a funcionalidades de gratuita, ya que sus principales flujos son pagos en un ambiente productivo.

# 2. Objetivos
* Mejorar la la herramienta para que la ejecución de las pruebas E2E en aplicaciones web sea mas amigable con el usuario final y sean almacenadas con toda la información correspondiente.
* Mantener la capacidad de ejecutar pruebas random para soportar aplicaciones web.
* Implementar una nueva funcionalidad para soportar la ejecución de pruebas basadas en VRT.
* Hacer tests automatizados mas dinámicos con el uso de herramientas de generación automática de datos.
* Hacer eficiente el proceso de ejecución de pruebas y mantener un histórico de resultados de ejecuciones para identificar las versiones mas estables.

# 3. Funcionalidades a Probar
Para conocer las principales a probar por favor ver el listado para cada una de las aplicaciones en el siguiente link:
* **Habitica Movil:**
1. Login 
2. CRUD de Habito 
3. CRUD de Tarea Diaria
4. Flujo principal de Retos Publicos

* **Wikipedia Movil:**
1. Login y opción de editar
2. Búsqueda (incluyendo cambio de idioma, navegación y nuevas búsquedas)

* **VRT:**

Esta funcionalidad de nuestra herramienta permite que se ejecuten pruebas y se tomen screenshots para ser comparados posteriormente con resembleJS.

# 4. Niveles
Dado el alcance del curso y el tiempo para implementar las pruebas para cada aplicación el nivel en el que nos enfocaremos será el más alto de la pirámide de automatización, es decir pruebas de integración tipo E2E sobre la UI de cada aplicación bajo pruebas. No está en el alcance de este curso mantener o ejecutar pruebas de unidad, componentes, integración, ni API.

# 5. Técnicas
Vamos a implementar pruebas automáticas de dichos flujos de E2E, para lo cual debemos soportar pruebas para aplicaciones web y móviles. Por lo tanto estamos planteando una arquitectura de una aplicación capaz de soportar la implementación, ejecución y reportes. 

Otras técnicas que usaremos a nivel de UI para aplicaciones web es random testing para web y móviles. También Mockaroo para generar datos para las pruebas móviles y Faker.js para generar datos automáticamente para las pruebas web.

Durante este sprint incluimos la tecnica de VRT usando resembleJS.
 
# 6. Arquitectura de Aplicación de Ejecución de Pruebas

## Funcionalidades Soportadas para Sprint 3
* Ejecutar pruebas E2E para aplicaciones móviles haciendo uso de Appium, recibiendo el script con la implementación de las pruebas. 
* Almacenar resultados de cada ejecución y permitir consultar el historial de ejecuciones y reportes.
* Ejecutar pruebas random para aplicaciones móviles.
* Ejecutar scripts de VRT y mostrar resultados a usuario final.

## Modelo de Componentes

A continuación se presenta el diagrama de componentes de nuestra aplicación web que tiene como objetivo soportar las funcionalidades anteriormente planteadas. Pensamos exponer servicios REST implementados con Python y Django para soportar las diferentes opciones prestadas por la aplicación. Los componentes con esta implementación son:
* Servicio de ejecución de pruebas: expone los servicios necesarios para iniciar una ejecución para una aplicación. 
* Servicio de Almacenamiento de reportes: expone un servicio para almacenar el resultado y reporte de cada ejecución. 
Por otro lado, contamos con 3 componentes principales para llevar a cabo la ejecución de los scripts recibidos. 
* Ejecutor Puppeteer: este es un componente que será desplegado como un worker y que a su vez contiene un componente llamado Puppeteer Project, el cual contiene la lógica y configuración necesaria para poder hacer la ejecución del script.
* Ejecutor Cypress: este es un componente que será desplegado como un worker y que a su vez contiene un componente llamado Cypress Project, el cual contiene la lógica y configuración necesaria para poder hacer la ejecución del script.
* Ejecutor Appium: este es un componente que será desplegado como un worker y que a su vez contiene un componente llamado Appium Project, el cual contiene la lógica y configuración necesaria para poder hacer la ejecución del script. Este componente hace uso de otro componente llamado Emulador de dispositivos, el cual aún está por definir con más detalle.
Vemos que cada uno de estos ejecutores también tiene un componente llamado Runner, el cual se encarga de escuchar una cola en donde se ponen los mensajes con los datos para la ejecución de un script de pruebas, también se encarga de publicar un mensaje en la cola cada vez que se termina la ejecución.

![](https://github.com/cataco/automation2020/blob/master/Habitica%20Web%20App%20Navigation-Componentes.png)

## Modelo de Despliegue
A continuación se presenta el diagrama de despliegue de la aplicación, el cual está basado en servicios cloud, y en componentes de docker alojados en distintas máquinas para lograr una mejor optimización de recursos.

En la primera instancia se tiene la aplicación Django la cual se encarga de exponer los servicios al usuario para realizar las pruebas. En esa misma instancia también está la base de datos sql en donde se guardarán los registros de cada una de las pruebas realizadas por los usuarios. 

Luego se encuentran los servicios cloud donde se tiene nfs para almacenar los archivos de  ejecución de pruebas, un servicio de colas para gestionar las peticiones del back y una granja de dispositivos para realizar pruebas móviles.

En la última instancia se tienen los ejecutores, que son componentes de docker encargados de leer los mensajes de la cola y ejecutar las pruebas que correspondan.

![](https://github.com/cataco/automation2020/blob/master/ghost/Habitica%20Web%20App%20Navigation-Despliegue%20(1).png)
