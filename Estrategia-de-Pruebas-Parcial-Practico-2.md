Presentado por Grupo 6.

# 1. Contexto
**1. Tiempo y Presupuesto**

Se cuenta con un tiempo total de 1 Sprints de 1 semana para cubrir pruebas automatizadas de acuerdo con los requerimientos:
* Suite de pruebas para aplicación móvil Mileage.

El equipo encargado de el proceso de pruebas esta confirmado por 5 ingenieros con una dedicación semanal de 8 horas cada uno.

Dividimos los flujos a automatizar entre los integrantes del equipo y de igual forma cada integrante ejecutará la suite de pruebas mínimo para 20 mutantes (cada uno).

**2. Cobertura**

* Se espera lograr una cobertura de flujos principales de la aplicación móvil que permitan encontrar defectos en nuevas versiones de la aplicación. Tenemos una versión estable como referencia para detectar regresiones en las nuevas versiones.

**3. Contexto de uso**

* **Mileage**: es una aplicación móvil que permite llevar registro de tanqueadas de gasolina para un vehículo y posteriormente obtener estadísticas asociadas al consumo de combustible y gastos relacionados.

# 2. Objetivos
* Diseñar e implementer una suite de pruebas para Mileage de tal manera que pueda detectar los defectos inyectados en cada nueva versión de la aplicación.
* Generar un reporte con el detalle de la versión con issues y los test automáticos asociados.

# 3. Funcionalidades a Probar
1. Ingreso de nuevas tanqueadas
2. Editar tanqueadas creadas
3. Validar historial de tanqueadas y su orden
4. Navegar por historial de tanquedas con "Previous", "Next"
5. Todas las estadísticas calculadas
6. Ingresar un vehículo
7. Editar un vehículo

# 4. Niveles
Dado el alcance del curso y el tiempo para implementar las pruebas para cada aplicación el nivel en el que nos enfocaremos será el más alto de la pirámide de automatización, es decir pruebas de sistema tipo E2E sobre la UI de cada aplicación bajo pruebas. Además de E2E aplicaremos otros tipos de pruebas sobre la UI para validar el comportamiento de las nuevas versiones de la aplicación.

# 5. Técnicas y estrategia para encontrar los defectos
Iniciaremos con una exploración manual para familiarizarnos con la aplicación e identificar el detalle de los flujos a probar.

## Pruebas Automáticas
* Flujos E2E de los principales features para cada aplicación. Nos apoyaremos en herramientas de generación de datos para considerar diferentes escenarios positivos y negativos. Los flujos serán implementados con Python y Appium. 
* VRT para comparar versiones.

En este [repositorio](https://github.com/cataco/parcial_mileage) se encuentra el código fuente de las pruebas.

# 6. Infraestructura
Haremos ejecuciones de dos formas (según la preferencia de cada integrantes:
* Usando un ambiente local con un Emulador Android API 25.
* Usando la aplicación desarrollada en el curso, desplegada en un contenedor Docker con el mismo emulador.

# 7. Reporte de Bugs
Vamos a reportar cada falla encontrada con las pruebas automáticas, vamos a identificar la versión del APK, el test que falla y el tipo de error generado con la ejecución.

Usaremos la herramienta [Issues](https://github.com/cataco/parcial_mileage/issues) de GitHub del mismo repositorio de las pruebas automáticas para reportarlos.

De igual forma se hace implementación de pruebas VRT para identificar posbiles inconsistencias sobre las principales interfaces de la aplicación. A continuación se muestran algunos resultados de dichas pruebas

#### App base vs Mutante 1234

![base-vs-mut1234](https://github.com/cataco/automation2020/blob/master/vrt-parcial2/origVSmut1234.png)

#### App base vs Mutante 501

![base-vs-mut501](https://github.com/cataco/automation2020/blob/master/vrt-parcial2/origVSmut501.png)

#### App base vs Mutante 41

![base-vs-mut41](https://github.com/cataco/automation2020/blob/master/vrt-parcial2/origVSmut41.png)

#### App base vs Mutante 4117

![base-vs-mut4117](https://github.com/cataco/automation2020/blob/master/vrt-parcial2/origVSmut4117.png)

#### App base vs Mutante 2002

![base-vs-mut2002](https://github.com/cataco/automation2020/blob/master/vrt-parcial2/origVSmut2002.png)


Las imágenes anteriores corresponden al resultado de algunas de las pruebas realizadas, como se puede ver no se evidencian diferencias importantes entre las diferentes versiones probadas, este resultado se mantuvo a lo largo de más de 200 mutantes probados, por lo que se puede concluir que los mutantes no generaron alteraciones sobre la UI de la aplicación
