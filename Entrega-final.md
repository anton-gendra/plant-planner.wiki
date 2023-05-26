# Entrega final

Este apartado de la Wiki viene a presentar los últimos aspectos de la App, que son los **elementos multimedia**, la **sensórica**, el **Producto Mínimo Viable** y el **Modelo de negocio**. Además, se van a añadir aspectos adicionales sobre como ha quedado la aplicación al final de las prácticas, con sus **funcionalidades implementadas**, las **entradas de la wiki actualizadas** para esta última entrega y diversos **aspectos extra**.

De elementos multimedia no trabajamos con nada más que con imágenes, y de sensórica tampoco hacemos nada. 

## Lean Canvas

Para el modelo de negocio, a continuación incluimos un Lean Canvas que muestra el potencial de la aplicación.

![lean_canvas](https://github.com/anton-gendra/plant-planner/assets/78569753/b54bc139-36fb-4297-b217-176e0c4ffe28)

## Funcionalidades implementadas

Debido al gran número de funcionalidades que fueron originalmente planteadas, no se han podido realizar todas, pero si las más importantes de la App y de forma robusta. Es decir, lo que está implementado funciona muy bien y está bien probado. A continuación, se listarán las distintas funcionalidades y su estado actual:

* Login: implementado con el BackEnd de la aplicación
* Register: implementado con el BackEnd de la aplicación
* Inventory: implementado completamente, con gestión completa sobre nuestras plantas.
* Calendar: ejemplo vacío, no se ha llegado a implementar al no ser crítico y por falta de tiempo debido al alcance de la asignatura.
* Camara: implementado, se conecta con la API de PlantNet para reconocer la especie de la planta. 
* Social: implementado, permite subir Post y ver estos mismos. Además, se puede añadir la ubicación a estos a la hora de subirlos.
* Perfil: implementado, permite consultar tus datos de usuario.
* Settings: implementado, permite salir de la aplicación y seleccionar un tema entre distintas opciones para la aplicación.
* SearchPlant: implementado, permite buscar la especie de la planta en una lista devuelta por la API de PlantNet, para que sean consistentes con las especies devueltas por camera y su detección de plantas. Se ha implementado también una API (Serpapi) para obtener una miniatura de cada planta, pero por motivos de restricciones de las APIs de búsqueda de fotos a partir de texto que son de pago, por el momento no se muestran al usuario en su totalidad al no tener presupuesto para ello. Aquí se puede ver como realiza las llamadas y obtiene imágenes relacionadas con cada planta:

![](https://github.com/anton-gendra/plant-planner/blob/main/Capturas/SearchImages_API.png)

También se exploro la posibilidad de añadir una pequeña descripción de las especies de plantas, pero las APIs encontradas solo contaban con planes de pago o información muy limitada o poco concisa para añadir una descripción fácil y entendible para el usuario.

* SearchFriends: por falta de tiempo no se ha podido implementar. No es necesario ya que se puede ver el funcionamiento de la parte social con los Posts propios. Para una versión final y comercial de la App se tendría que profundizar en esta parte de Red Social de la App, ya que con el tiempo que permite una asignatura cuatrimestral y el resto de funcionalidades propuestas para Plant Planner no ha sido posible.

## Actualizaciones de entradas anteriores de la Wiki

Algunas entradas de la Wiki referidas a entregas pasadas se han tenido que modificar en base al estado final de la aplicación. A continuación, se listarán estás entradas, y se explicará en qué han cambiado.

* Tarea 4: En este caso no ha cambiado nada en la entrada de la Wiki, lo que si ha cambiado es nuestra aplicación, con colores nuevos, interfaces nuevas y las que encontramos en esta tarea totalmente reformadas. Entendemos que esta entrada de la Wiki debe permanecer igual, para ver la evolución de la App. Lo mismo ocurre con los Mock Ups.

* Tarea 6: Ha sufrido la actualización más grande de cara a esta entrega final, y explica el funcionamiento de todas las actividades, fragments y sus relaciones en la versión final de la aplicación.

* Tarea 7: Se ha añadido un apartado para la ToolBar de la aplicación.

* Tarea 9: Esta tarea ha sido actualizada con las funcionalidades, flujo y permisos utilizados.

## Aspectos extra 

### BackEnd

Se ha implementado un backend propio necesario para los datos de la aplicación que necesitan ser compartidos entre distintos usuarios.
Esto se ha hecho mediante distintas tecnologías, para empezar, PostgreSQL es la tecnología encargada de la gestión de la base de datos mientras se usa el framework fastAPI con el lenguaje Python para implementar el comportamiento del servidor.
La base de datos y el servidor en sí están alojados en diferentes contenedores Docker con el fin de aislarlos mejor y permitir mayor flexibilidad y seguridad. Los detalles de cómo arrancar el servidor se especificarán en el Readme.

Un aspecto importante del servidor es que la autenticación se ha implementado con un workaround simple, con el fin de hacer mucho más sencilla esa parte y desarrollarla rápido para poder implementar el mayor número de funcionalidades a tiempo posibles. Los tokens generados se guardan en RAM y al reiniciar el servidor se pierden estos datos. Además, por simplicidad, se prescindió de hacer estos tokens expirables.

### Internacionalización

Kotlin permite guardar todos los textos de la aplicación en ficheros xml. Por tanto, en Plant Planner se ha hecho así con todos los textos de la misma. Además, esto permite realizar de forma muy sencilla la internacionalización de la aplicacióm, creando distintos ficheros xml para cada idioma. Nuestra aplicación está disponible íntegramente en inglés y español.

### Temas

En settings la idea era realizar un simple selector de tema claro/oscuro. No obstante, acabamos con varios temas que parecían interesantes y no se querían descartar, por lo tanto se decidió posibilitar que el usuario eligiese cualquiera de ellos. Para realizar esto, se tuvo que llevar un cabo un workaround. Esto implicaba que era necesario configurar al principio de cada actividad el tema concreto que se usaría. Se llevó a cabo mediante el almacenamiento en cada momento de qué actividad había llevado a cabo esta tarea y cual no. Concretamente, al cambiar el tema, se guardaría que ninguna actividad lo tendría cargado y, al navegar a alguna actividad que no tuviera ese tema, se configuraría y se marcaría como cargado.