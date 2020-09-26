Como resultado del trabajo del Sprint 2, tenemos los siguientes componentes:

# Estrategia de Pruebas
La estrategia de pruebas planteada para el [sprint 2](https://github.com/cataco/automation2020/wiki/Estrategia-de-Pruebas-Sprint-2)

# Aplicaciones Probadas
[Descripción de las aplicaciones](https://github.com/cataco/automation2020/wiki/Sprint-1---Semana-1)

# Diseño y funcionalidades
Diseño y funcionalidades (Numeral 4 de la estrategia de pruebas)
   
# Implementación de la herramienta
Para conocer la implementación de la herramienta bajo el modelo planteado, puede hacer uso de los siguientes links importantes con codigo fuente:
* README con instrucciones de ejecución de la aplicación: https://github.com/cataco/automation2020/blob/master/README
* Código fuente de servicio expuesto para ejecutar pruebas: https://github.com/cataco/automation2020/tree/master/backend
* Código fuente de worker de Cypress: https://github.com/cataco/automation2020/tree/master/cypress
* Scripts de pruebas de Habitica Web: https://github.com/cataco/habiticaCypress/tree/master/cypress/integration
* Script de pruebas de Ghost: https://github.com/cataco/automation2020/tree/master/cypress/cypress/integration/ghost

# Demos
Demos (videos subidos a padlet)


# Defectos encontrados
## Habitica
En Habitica encontramos 3 defectos en los flujos cubiertos:
![](https://github.com/cataco/automation2020/blob/master/habiticabugs.png)

## Ghost
Durante el proceso de automatización de pruebas de Ghost, encontramos un inconveniente con Cypress y Ghost al momento de crear elementos en la aplicación ya que al ingresar el titulo, se quedaba recargando la página (desde la ejecución con cypress). Intentamos varias estrategias para evitar ese problema pero no fué posible darle solución, por esta razón tuvimos restricciones en la implementación de flujos E2E para esta aplicación web.