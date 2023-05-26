# Tarea 10

## Tarea 9

La tarea 9, que se entrega junto a esta, tiene su propia entrada en la Wiki.

Se ha añadido al backend propio un endpoint para poder hacer login y obtener un token para identificar al usuario que acceda al backend en cada momento. Además, también se ha añadido el usó de Google Maps para la parte Social de la App, con idea de añadir ubicación a las publicaciones.

## Almacenamiento

Nuestra App requiere almacenar cierta información de diverso tipo. A continuación se listarán estos elementos y el modo de almacenamiento elegido, además de su debida justifiación.

* **Inventario**: Shared Preferences y ficheros en almacenamiento interno. En el inventario deberemos guardar las plantas del usuario, con todos sus datos asociados (imagen, riegos, etc.). Para la imagen lo mejor será guardarla como un fichero de imagen en el almacenamiento del dispositivo. Por otro lado, la clase _Plant_, que contiene todos sus atributos y el nombre del fichero de imagen correspondiente, se transforma en un **JSON** utilizando la librería **GSON**, y este se guarda como un String utilizando **Shared Preferences**. Se ha hecho de esta manera ya que mediante GSON y Shared Preferences no podemos almacenar la imagen de forma persistente (se podría codificar en un String, pero no es lo deseable). Por último, aclarar que por falta de tiempo no se ha podido implementar una interfaz final en el fragment de **Inventario**, y por tanto al añadir una planta se verá el String del propio objeto (si pulsamos en él podremos editar sus datos en una ventana similar a la de añadir planta). Esto será finalizado en la siguiente entrega, pero todo lo relacionado con almacenamiento está correctamente implementado. Además, para añadir una planta se tendrá que realizar desde el apartado de cámara y abriendo la cámara del móvil, siendo un proceso sencillo e intuitivo (no hace falta fotografiar una planta para probar, puede ser cualquier objeto).

* **Temas de la App**: Shared Preferences. La App nos permite cambiar entre distintos temas, que podemos encontrar en la pantalla de _Settings_. Se ha elegio el tipo de almacenamiento Shared Preferences debido a que resulta que debido a que son datos básicos y que ocupan poco, resulta práctico un almacenamiento de pocos requerimientos y de menos complejidad. Por lo tanto, Shared Preferences resulta una opción óptima para el objetivo. La idea es llevar siempre la cuenta de qué tema está siendo usado y si está aplicado en todas las actividades de la aplicación.

## Proyecto

Adicionalmente, para esta semana se ha propuesto que organicemos nuestros proyectos de cara a la entrega, ya cercana. En Plant Planner ya se había creado previamente un **Proyecto de GitHub**, como se ve en la imagen siguiente. En este, podemos crear diversas tareas, asignarlas entre nosotros y clasificarlas en **Todo** (por hacer), **In Progress** (actualmente en desarrollo) y **Done** (ya terminada). Además, dentro de cada tarea podemos añadir descripción y subtareas, de tal forma que queda más claro el trabajo a realizar y los pasos clave.

![pryecto_plant_planner](https://user-images.githubusercontent.com/78569753/235607461-414cb2a9-0173-430f-839c-22088d2cdf56.png)

## Permisos
Se han añadido los permisos de READ_EXTERNAL_STORAGE e INTERNET para guardar imagenes y hacer uso de las APIs a través de INTERNET