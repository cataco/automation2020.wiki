En esta bitácora se encuentra el registro de las tareas realizadas en cada sprint.


# Semana 1 (10 Agosto - 16 Agosto)
Se arma el grupo de trabajo y se realiza una presentación de los miembros del equipo.


# Semana 2 (17 Agosto - 23 Agosto)

Se realiza una reunión grupal donde se decide que cada miembro el grupo hará pruebas exploratorias sobre distintas aplicaciones. Al finalizar la semana se decide usar las siguientes:

1. Habitica (web)
2. Ghost (web)
3. Habitica (movil)
4. Wikipedia (movil)

# Semana 3 (24 Agosto - 30 Agosto)
Se realiza una reunión para definir una primer propuesta de la arquitectura de la solución propuesta. Así como documentar y explorar mediante herramientas de exploración las aplicaciones escogidas. Realizar una primera presentación (video) de los avances realizados.

# Semana 4 (31 Agosto - 6 Septiembre)
Se realiza una reunión del equipo para definir como framework de pruebas e2e en aplicaciones web Cypres y se actualiza modelos de despliegues y componentes antes de la sustentación con el profesor. Se realiza una primera version de estrategia de pruebas

# Semana 5 (7 Septiembre - 13 Septiembre)
Tomamos el feedback recibido durante la semana anterior para hacer ajustes a la arquitectura propuesta para la aplicación de ejecución de pruebas y empezamos a trabajar en la implementación de la misma. Por medio de reuniones virtuales logramos proponer ideas para cumplir con los requerimientos de dicha aplicación y distribuir el trabajo, para lograr implementar el servicio web que se expone para hacer uso de nuestra app, implementar el worker para Cypress e implementar las pruebas automáticas con Cypress para Ghost y Habitica. 

## Links importantes
* La estrategia planteada para el sprint 2: https://github.com/cataco/automation2020/wiki/Estrategia-de-Pruebas-Sprint-2
* README con instrucciones de ejecución de la aplicación: https://github.com/cataco/automation2020/blob/master/README
* Código fuente de servicio expuesto para ejecutar pruebas: https://github.com/cataco/automation2020/tree/master/backend
* Código fuente de worker de Cypress: https://github.com/cataco/automation2020/tree/master/cypress
* Scripts de pruebas de Habitica Web: https://github.com/cataco/habiticaCypress/tree/master/cypress/integration
* Script de pruebas de Ghost: https://github.com/cataco/automation2020/tree/master/cypress/cypress/integration/ghost

# Semana 6 (14 Septiembre - 21 Septiembre)
Nos reunimos para analizar el alcanza del entregable de esta semana. Decidimos hace implementación de una interfaz gráfica que facilite la lectura de los reportes con los resultados de las ejecuciones con cypress. También analizamos la forma de implementar la lógica en el worker de Cypress para soportar la ejecución de Random Testing.

Adicionalmente, llevamos a cabo una reunion con el profesor y monitor para obtener feedback del avance de la aplicación y planeamos implementar los cambios necesarios para ajustarnos al feedback.

## Links importantes
* La estrategia planteada para el sprint 2: https://github.com/cataco/automation2020/wiki/Estrategia-de-Pruebas-Sprint-2
* README con instrucciones de ejecución de la aplicación: https://github.com/cataco/automation2020/blob/master/README
* Código fuente de servicio expuesto para ejecutar pruebas: https://github.com/cataco/automation2020/tree/master/backend
* Código fuente de worker de Cypress: https://github.com/cataco/automation2020/tree/master/cypress
* Scripts de pruebas de Habitica Web: https://github.com/cataco/habiticaCypress/tree/master/cypress/integration
* Script de pruebas de Ghost: https://github.com/cataco/automation2020/tree/master/cypress/cypress/integration/ghost

# Semana 7 (22 Septiembre - 25 Septiembre)
En la semana anterior, H=hicimos una reunion virtual con el monitor y profesor quienes nos dieron feedback y nuevas ideas para aplicar cambios en nuestra aplicación de pruebas. Posteriormente, llevamos a cabo dos reuniones virtuales, la primera para organizar la forma de trabajo con el entregable de la semana aplicando el feedback recibido y la segunda para unir y revisar los avances de cada integrante.

El principal enfoque del trabajo de la semana fué mejorar el modelo de registro de ejecuciones, mejorar la UI para llevar a cabo ejecuciones y ver resultados e implementar pruebas E2E aplicando BDD con cypress y cucumber para Habitica y Ghost.

Como resultado del trabajo de la semana, tenemos los siguientes componentes:
1. La estrategia de pruebas planteada para el [sprint 2](https://github.com/cataco/automation2020/wiki/Estrategia-de-Pruebas-Sprint-2)
2. [Descripción de las aplicaciones](https://github.com/cataco/automation2020/wiki/Sprint-1---Semana-1)
3. Diseño y funcionalidades de la herramienta (Numeral 4 de la estrategia de pruebas)
   Para conocer la implementación de la herramienta bajo el modelo planteado, puede hacer uso de los siguientes links importantes con codigo 
   fuente:
* README con instrucciones de ejecución de la aplicación: https://github.com/cataco/automation2020/blob/master/README
* Código fuente de servicio expuesto para ejecutar pruebas: https://github.com/cataco/automation2020/tree/master/backend
* Código fuente de worker de Cypress: https://github.com/cataco/automation2020/tree/master/cypress
* Scripts de pruebas de Habitica Web: https://github.com/cataco/habiticaCypress/tree/master/cypress/integration
* Script de pruebas de Ghost: https://github.com/cataco/automation2020/tree/master/cypress/cypress/integration/ghost
4. Demos (videos subidos a padlet)
5. Defectos encontrados:
En Habitica encontramos 3 defectos en los flujos cubiertos:
![](https://github.com/cataco/automation2020/blob/master/habiticabugs.png)