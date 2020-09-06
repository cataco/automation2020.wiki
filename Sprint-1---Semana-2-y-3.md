# Modelos de Uso

## Habitica
A continuación presentamos los principales casos de uso para un jugador de Habitica:

* Modelo de Uso de Login y Registro:

![](https://github.com/cataco/automation2020/blob/master/habitica/CasoUso-Registro.png)

* Modelo de uso de Perfil de usuario:

![](https://github.com/cataco/automation2020/blob/master/habitica/casosUso/casosPerfil.png)

* Modelo des uso de Tareas del juagdor:
1. Habitos:

![](https://github.com/cataco/automation2020/blob/master/habitica/CasoUso-Habitos.png)

2. Tareas Diarias:

![](https://github.com/cataco/automation2020/blob/master/habitica/CasoUso-daily.png)

3. Pendientes:

![](https://github.com/cataco/automation2020/blob/master/habitica/CasoUso-ToDo.png)

4. Recompensas:

![](https://github.com/cataco/automation2020/blob/master/habitica/CasoUso-Recompensas.png)

* Modelo de uso de Inventario:

![](https://github.com/cataco/automation2020/blob/master/habitica/CasoUso-Inventario.png)

* Modelo de uso de Tiendas:

![](https://github.com/cataco/automation2020/blob/master/habitica/casosUso/casosTienda.png)

* Modelo de uso de Party:

![](https://github.com/cataco/automation2020/blob/master/habitica/CasoUso-Party.png)

* Modelo de Uso de Guilds:

![](https://github.com/cataco/automation2020/blob/master/habitica/casosUso/casosGremios.png)

* Modelo de uso de Retos:

![](https://github.com/cataco/automation2020/blob/master/habitica/CasoUso-Challenges.png)


## Ghost
![](https://github.com/cataco/automation2020/blob/master/ghost/GUI%20Ghost%20-%20Page%202.png)





## Wikipedia
El usuario de wikipedia tiene dos vista importantes durante la aplicación bien sea desde el Home o directamente desde un articulo de la enciclopedia, a continuación veremos los dos modelos de uso:

*Modelo de uso desde el Home:

![](https://github.com/cataco/automation2020/blob/master/Wikipedia/modelo%20uso/Home.png)

*Modelo de Uso desde el articulo:

![](https://github.com/cataco/automation2020/blob/master/Wikipedia/modelo%20uso/articulo.png)

# Modelo de GUI

## Habitica Web
En la siguiente imagen puede ver el modelo de GUI y navegación para Habitica version web. Para verlo en mas detalle, puede hacer uso del link:
[Diagrama GUI Habitica - Web.](https://drive.google.com/file/d/1CZk08KZ4OzJQ9O9M9BX27Xoc5KA8yJVA/view?usp=sharing)
 
![](https://github.com/cataco/automation2020/blob/master/habitica/Habitica%20Web%20App%20Navigation.png)


## Habitica Movil

En este [link](https://jcardenascandes93.github.io/habiticadroidbot.github.io/) se encuentran los resultados obtenidos con __droidbot__
## Ghost
Para consultar este modelo dirijase al siguiente [ghost gui model](https://github.com/cataco/automation2020/blob/master/ghost/GUI%20Ghost%20-%20Page%201.pdf)

## Wikipedia
En este [link](https://github.com/cataco/automation2020/blob/master/Wikipedia/droidbot) se encuentran los resultados obtenidos con __droidbot__

![](https://github.com/cataco/automation2020/blob/master/Wikipedia/funcionalidad/droidbot.JPG)

# Modelo de Dominio

## Habitica

A continuación presentamos el modelo de dominio de Habitica que aplica tanto para version web como movil. Los principales elementos relacionados a las funcionalidades descritas anteriormente se pueden observan, junto con sus principales atributos y relaciones.

Como podemos ver, el **Jugador** es la entidad principal quien tiene relación con los principales componentes que hacen parte de su juego tales como **Tareas** (que pueden ser **Habitos**, **Pendientes**, Tareas **diarias** o **recompensas**), **Inventario** de los elementos obtenidos en el juego o comprados por la opción de **Compras**,  **Retos** que también pueden asociarse a un **Party** y **Guilds**.

![](https://github.com/cataco/automation2020/blob/master/habitica/Habitica-Dominio.png)

## Wikipedia
![](https://github.com/cataco/automation2020/blob/master/Wikipedia/modelo%20uso/dominio.png)

## Ghost
![](https://github.com/cataco/automation2020/blob/master/ghost/GUI%20Ghost%20-%20Page%203%20(1).png)

# Modelo de Contexto

## Habitica

![](https://github.com/cataco/automation2020/blob/master/habitica/Habitica-Contexto.png)


## Wikipedia


![](https://github.com/cataco/automation2020/blob/master/Wikipedia/modelo%20uso/contexto.png)

# Arquitectura de Aplicación de Pruebas Automatizadas

## Funcionalidades soportadas

### Funcionalidades Generales soportadas
* Generación y almacenamiento de reportes con resultados de la ejecución de las pruebas de cada aplicación.
* Uso de comandos para la ejecución de pruebas en modo headless y no headless.
* Flujos E2E que incluyen Login y Registro para cada una de las aplicaciones web y móviles presentadas en este documento.

### Habitica (Web y Móvil)
* Flujo E2E de CRUD para diferentes tipos de tareas.
* Flujo E2E de CRUD para Retos.
* Flujo E2E para buscar Reto público y unirse al mismo.
* Flujo E2E de CRUD para Guilds.
* Flujo E2E para buscar un Guild público y unirse al mismo.
* Flujo E2E de CRUD para Party.
* Flujo E2E para comprar artículos en la tienda y posteriormente consultarlos en el Inventario.
* Flujo E2E para editar el perfil del jugador.

### Wikipedia
* Flujo E2E de búsqueda
* Flujo E2E de compartir
* Flujo E2E de guardar articulo
* Flujo E2E Traducir articulo

### Ghost
* Flujo E2E para CRUD paginas
* Flujo E2E para CRUD posts
* Flujo E2E para CRUD de tags
* Flujo E2E para CRUD staff
* Flujo E2E para CRUD de navegación en el flujo de diseño
* Flujo E2E para Exportar, importar y borrar contenido en el laboratorio

## Modelo de Componentes
A continuación presentamos el diagrama de componentes propuesto para la implementación de la aplicación de pruebas. Podemos observar que tenemos un modulo para cada una de las aplicaciones bajo prueba, el cual contendrá las entidades propuestas en cada uno de los modelos de dominio presentados en este documento.

También contamos con un modulo de pruebas el cual contendrá las diferentes clases o entidades con la lógica de los flujos de prueba para cada escenario. Inicialmente proponemos implementar este modulo haciendo uso de Cypress para las pruebas de aplicaciones web. Este modulo de pruebas hará uso de cada componente de dominio de cada aplicación, al igual que del componente de generación de reportes para crearlos y almacenarlos con los resultados de las pruebas.

![](https://github.com/cataco/automation2020/blob/master/Componentes.jpg)

Los componentes presentados tienen como objetivo soportar las funcionalidades propuestas para nuestra aplicación de pruebas. Para implementar la funcionalidad de generación de reportes tras la ejecución de las pruebas se hará uso del componente Generador de Reportes. Para Implementar los flujos de prueba E2E de cada una de las aplicaciones, es necesario hacer uso del modulo de pruebas (el cual tendrá los sub módulos necesarios para soportar pruebas web y móviles), y este modulo de pruebas a su vez debe hacer uso de cada uno de los modelos de dominio de cada aplicación bajo pruebas de la siguiente manera:
* Dominio de Habitica, para soportar las pruebas E2E listadas en el punto de funcionalidades, para la versión web y movil de la app.
* Dominio de Ghost, para soportar las pruebas E2E listadas en el punto de funcionalidades soportadas para esta aplicación.
* Dominio de Wikipedia, para soportar las pruebas E2E listadas en el punto de funcionalidades soportadas para esta aplicación.

## Modelo de Despliegue

La arquitectura de despliegue cuenta con una instancia donde se ejetuca un terminal Android sobre la cual se realiza la instalación de las aplicaciones mobiles Wikipedia y Habitica. Por otra parte se tiene una intancia donde a través de contenedores se realiza la instalación de Ghost, el módulo de pruebas el cual se divide en dos componentes; aquel que ejecuta las pruebas sobre las versiones web y el otro sobre el que se ejecutaran las pruebas de las aplicaciones móviles. Finalmente se tiene un componente que se encarga de generar los reportes que se generan por cada set de pruebas de todos los escenarios de pruebas definidos anteriormente. Adicionalmente se dispone de un componente para almacenar los reportes que se generen para cada una de las pruebas. También planteamos la necesidad de contar con un servicio de emuladores android basado en la nube para poder realizar las pruebas sobre diferentes tamaños de pantalla y distintas versiones de Android.

![](https://github.com/cataco/automation2020/blob/master/Habitica%20Web%20App%20Navigation-Despliegue2.jpg)

