# Contexto
**1. Tiempo y Presupuesto**

Se cuenta con un tiempo total de 5 Sprints (cada uno de 3 semanas) para proponer la estrategia, reconocer las aplicaciones e iniciar con la implementación y ejecución de las pruebas para cada una de ellas.

El equipo encargado de el proceso de pruebas esta confirmado por 5 ingenieros con una dedicación semanal de 8 horas por persona.

**2. Cobertura**

Se espera lograr una cobertura de pruebas basandonos en las funcionalidades de cada una de las aplicaciones de la siguiente forma:
* Habitica Web: 30%
* Habitica Movil: 30%
* Ghost: 30%
* Wikipedia: 30%    

**3. Enfoque**

Dado el tiempo disponible para lograr el objetivo, nos enfocaremos principalmente en pruebas funcionales de cada una de las aplicaciones cubriendo flujos de tipo "Happy Path" como prioridad, sin enfocarnos en este primer alcance en escenarios negativos o de validación de errores.

**4. Contexto de uso**

* Habitica: esta se usará en un ambiente de producción donde se puede hacer uso de versiones resientes de la misma.
* Ghost: será usada en un ambiente local de tal forma que se pueda acceder a funcionalidades de gratuita, ya que sus principales flujos son pagos en un ambiente productivo.
* Wikipedia: esta se usará en un ambiente de producción donde se puede hacer uso de versiones resientes de la misma.

# Objetivos
* Probar las principales funcionalidades de cada una de las aplicaciones elegidas, de tal forma que se pueda garantizar el correcto funcionamiento de las mismas (al menos para los escenarios cubiertos).
* Mantener una buena practica de ejecutar regresiones de pruebas de forma periódica de tal forma que se asegure que no se introducen defectos en las versiones que se despliegan de cada aplicación.
* Hacer eficiente el proceso de ejecución de pruebas y mantener un histórico de resultados de ejecuciones para identificar las versiones mas estables.

# Funcionalidades a Probar
Para conocer las principales a probar por favor ver el listado para cada una de las aplicaciones en el siguiente link:
[Arquitectura Aplicación](https://github.com/cataco/automation2020/wiki/Sprint-1---Semana-2) en la sección "Funcionalidades soportadas".

# Niveles
Dado el alcance del curso y el tiempo para implementar las pruebas para cada aplicación el nivel en el que nos enfocaremos será el más alto de la pirámide de automatización, es decir pruebas E2E sobre la UI de cada aplicación bajo pruebas. No está en el alcance de este curso mantener o ejecutar pruebas de unidad, componentes, integración, ni API.

# Técnicas
Vamos a implementar pruebas automáticas de dichos flujos de E2E, para lo cual debemos soportar pruebas para aplicaciones web y moviles. Por lo tanto estamos planteando una arquitectura de una aplicación capaz de soportar la implementación, ejecución y reportes. Para conocer la arquitectura propuesta para soportar dichas pruebas, por favor ver [Arquitectura de Aplicación de Pruebas Automatizadas](https://github.com/cataco/automation2020/wiki/Sprint-1---Semana-2).

Por ahora, se ha decidido que para las pruebas web se hará uso de Cypress y javascript y esta en análisis el framework para pruebas moviles.
 
La ejecución de dichas pruebas puede ser programada de manera periódica o puede ser lanzada de forma manual.