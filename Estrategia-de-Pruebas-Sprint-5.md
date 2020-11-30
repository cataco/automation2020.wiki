# 1. Contexto
**1. Tiempo y Presupuesto**

Se cuenta con un tiempo total de 1 Sprint de 3 semanas para iniciar con la implementación y ejecución de las pruebas con nuestra herramienta de ejecución.

El equipo encargado de el proceso de pruebas esta confirmado por 5 ingenieros con una dedicación semanal de 8 horas por persona. Vamos a distribuir las pruebas de cada aplicación entre los integrantes.

Vamos a trabajar las semanas del sprint de la siguiente forma:

**Semana 1**: Habitica Web y Móvil. 2 Personas se dedican a Habitica Web y 3 personas a Habitica Móvil.

**Semana 2**: Wikipedia Móvil. Dos personas se encargaran de pasar los bugs de Excel a GitHub (2 horas) y los otros 3 integrantes trabajarán las 8 horas de la semana en la ejecución de pruebas automáticas y manuales:
* Documentación de bugs en GitHub: Sergio y Catalina
* Ejecución de Flujos E2E y Monkey: Carlos
* Ejecución de VRT: Camilo
* Pruebas de Accesibilidad: Camilo
* Flujos manuales: Todos los integrantes, distribuido de la siguiente manera:
1. Pruebas funcionales: Elkin, Catalina
2. Internacionalización: Carlos
3. Cross-device: Sergio
4. Contexto y borrar cache: Camilo

**Semana 3**: Ghost. Los integrantes trabajarán las 8 horas de la semana en la ejecución de pruebas automáticas y manuales:
* Ejecución de Random: Carlos
* Ejecución de VRT: Camilo
* Pruebas de Accesibilidad: Camilo
* Flujos manuales: Todos los integrantes, distribuido de la siguiente manera:
1. Pruebas funcionales: Elkin, Sergio, Catalina
2. Internacionalización: Carlos
3. Contexto y borrar cache: Camilo
4. cross-browser: Sergio
5. responsive performance: Elkin

**2. Enfoque**

Para este sprint vamos a enfocarnos en encontrar entre 30 - 40 bugs para cada una de las aplicaciones web y móviles.

**3. Contexto de uso**

* Habitica: web y Móvil - esta se usará en un ambiente de producción donde se puede hacer uso de versiones resientes de la misma.
* Wikipedia: Móvil - esta se usará en un ambiente de producción donde se puede hacer uso de versiones resientes de la misma.
* Ghost: web - será usada en un ambiente local de tal forma que se pueda acceder a funcionalidades de gratuita, ya que sus principales flujos son pagos en un ambiente productivo.

# 2. Objetivos

* Encontrar la mayor cantidad de defectos posibles en Habitica Web y Móvil.
* Encontrar la mayor cantidad de defectos posibles para Wikipedia.
* Encontrar la mayor cantidad de defectos posible para Ghost.

# 3. Funcionalidades a Probar
Para conocer las principales a probar por favor ver el listado para cada una de las aplicaciones en el siguiente link:
* **Habitica Móvil y Web:**
1. Flujos positivos y negativos de Login y registro
2. Todos los flujos asociados con todos los tipos de tareas.
3. Flujos positivos y negativos de retos y Party.
4. Flujos positivos y negativos de Shop.

* **Ghost Web:**
Es importante resaltar que para esta app, la mayoría del esfuerzo es con pruebas manuales ya que presentamos inconvenientes en la automatización de flujos E2E, ya que al usar cypress para actualizar valores del post, se cambiaba la url y se hacia un re-direccionamiento, este es un comportamiento de la aplicación que no se puede controlar con el framework.
1. Crear y eliminar paginas
2. Crear y eliminar posts
3. Crear etiquetas
4. Invitar Stuff
5. Exportar proyecto desde el laboratorio

* **Wikipedia Movil:**
1. Busqueda de artículos
2. Guardar artículos
3. Ajustar tamaño de las letras
4. Cambio de tema de la aplicación


# 4. Niveles
Dado el alcance del curso y el tiempo para implementar las pruebas para cada aplicación el nivel en el que nos enfocaremos será el más alto de la pirámide de automatización, es decir pruebas de integración tipo E2E sobre la UI de cada aplicación bajo pruebas. No está en el alcance de este curso mantener o ejecutar pruebas de unidad, componentes, integración, ni API.

# 5. Técnicas y estrategia para encontrar los defectos

## Pruebas Manuales para aplicaciones web y móviles
* Pruebas exploratorias sobre cada aplicación.
* Flujos E2E no cubiertos por las pruebas automáticas, incluyendo escenarios negativos y positivos.
* Pruebas de Contexto (Solo para móviles).
* Pruebas de internacionalización.
* Cross-device para validar sincronización de Habitca web y móvil.
* Para las móviles pruebas de rotación de pantalla y de instalación.

## Pruebas Automáticas para aplicaciones web y móviles
* Flujos E2E de los principales features para cada aplicación. Nos apoyaremos en herramientas de generación de datos para considerar diferentes escenarios positivos y negativos.
* Pruebas de Accesibilidad.
* Random testing para aplicaciones web.
* Monkey para móviles.
* VRT.
* Lighthouse para aplicaciones web.

# 6. Reporte de Bugs
Iniciamos con un [documento compartido](https://docs.google.com/spreadsheets/d/10Iu2ZBWTbFrWBRDgWl4ohcaa06SNwMQy_eFdFXOPZ50/edit?usp=sharing) para documentar los bugs encontrados para cada aplicación. Pero vamos a pasarnos a reportar bug en GitHub-issues. Para identificar los bugs vamos a usar los siguientes tags:
* habitica-web
* habitica-movil
* wikipedia
* ghost
* test-automatico: para identificar que se detectó con test automáticos.
* manual: para identificar que se detectó con test manuales.

 
