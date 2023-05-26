# Estructuración en componentes y fragments

## Estados

En principio en este proyecto no se contempla que se vaya a necesitar liberar recursos, guardar datos de la pantalla para posteriormente poder recrearla más rápido o procedimientos similares. Por eso, como es común en aplicaciones Android, en las pantallas se añadirá comportamiento principalmente al método `onCreate` con el fin de realizar las inicializaciones y configuraciones pertinentes. Esta será una cualidad compartida entre los distintos componentes.

También se hará uso de `onResume` en todas las actividades para lograr configurar el tema de colores seleccionado por el usuario. En caso de que un usuario presione el volver atrás y el tema haya cambiado, la actividad deberá ser creada de nuevo. 

Por otro lado, en algunos fragments se utilizará el método `onCreate` y `onCreateView`. Por ejemplo, en Inventory se revisará en `onCreate` que haya plantas guardadas, y sino es así se cambiará el Fragment por el de EmptyInventory antes de llamar a `onCreateView` y renderizar la interfaz.


## Login

Esta será la actividad principal del programa, con el objetivo de facilitar el inicio de sesión del usuario. Desde aquí podemos rellenar dos campos de texto, Usuario y Contraseña, y pulsar en los siguientes botones:

* Iniciar sesión: pulsando este botón se comprobarán las credenciales de inicio de sesión, se mandarán al back-end y de ser correctas se pasará a la actividad del Inventario, en caso contrario se mostrará el mensaje de error correspondiente.
En nuevas versiones, al loggearse el usuario se guardarán sus credenciales y el token recibido del servidor en sharedPreferences, con el fin de evitar al usuario la tarea repetitiva de loggearse cada vez que entre en la aplicación. En nuevas veces que se lance la aplicación, se mirará si tenemos guardadas estas credenciales, y, en caso afirmativo, se hará la llamada al login del backend automáticamente y se procederá a navegar a la siguiente pantalla. En caso de querer entrar con otro usuario, o querer volver a loggearse manualmente por cualquier motivo, se deberá acceder a la configuración y pulsar el botón para cerrar sesión.

* Registrarse: nos llevará a la actividad de **Register**

En caso de que la sesión ya se encuentre iniciada, esta actividad dará paso automáticamente a la de Inventario, de forma que el usuario no se percate.

## Register

Dispondrá de diversas entradas de texto para añadir los datos del usuario. Un botón de "Registrarse" se ocupará de enviar esta información al back-end, y de ser correcta creará la cuenta o en caso contraría mostrará un mensaje de error. En caso de terminar con el registro se volverá a la pantalla de Inicio de sesión.

## Main Activity

Inicialmente un proyecto vacío incluye una Actividad inicial llamada **MainActivity**. En nuestro caso fue eliminada y se definió como punto de entrada a la App **LoginActivity**. Sin embargo, vamos a recuperar esta actividad ya que necesitamos una actividad general para la aplicación a la que lleguemos una vez pasamos la fase de Login (que seguirá siendo la entrada a la App). 

![apm_main_explicado](https://user-images.githubusercontent.com/78569753/228571424-eedd3d0a-d933-497a-9a09-cbcc46e881f0.png)

Esta pantalla dispone de una barra de navegación inferior (**BottomNavigationView**) donde encontraremos las 5 funcionalidades fundamentales de nuestra App (Inventario, Calendario, Cámara, Social y Perfil) y la pantalla sobrante será para el **Fragment** correspondiente a cada una de esas actividades. 

En las siguientes cinco subsecciones se detallarán los distintos fragments de de Main Activity. 

### Inventory

Este fragment tendrá dos estados, vacío o con items dependiendo de las plantas que haya añadido el usuario a la aplicación. Facilitará la visualización de sus plantas al propio usuario, y si dicho usuario no tiene plantas, le dará la opción de añadirlas o navegar a otros elementos de la aplicación.

El método **onCreate** se va a ocupar de revisar si existen plantas o no en el inventario, de tal forma que esta comprobación se haga antes de reenderizar la interfaz de este Fragment. Si no existen, se cambiará el Fragmente de Inventory por otro llamado **EmptyInventory**, el cual mostrará opciones para añadir plantas al inventario. En caso de que existan plantas, continuará con su ejecución normal llegando a la función **onCreateView**, donde ya se renderizará la interdaz.

### Calendar

Este fragment consistirá en la planificación del regado de los distintos tipos de plantas que el propio usuario tendrá en su inventario. Esta pantalla, estará formada por un calendario donde el usuario podrá marcar sus días para los distintos regados de plantas u otras tareas. Juste debajo aparecerá más información sobre el día seleccionado y sus tareas, o en caso de no haber nada un mensaje mostrando que el usuario tiene el día libre.

### Camera

Se nos abrirá la cámara del móvil y una vez el usuario saque una foto, esta será mandada a la API que se ocupa de detectar el tipo de la planta. Este proceso iniciará la actividad Plant Atributtes

### Social
Este fragment consistirá en una vista donde el usuario podrá ver una lista de las diferentes publicaciones tanto suyas como de otros usuarios en forma de lista. Dentro de esta lista se verá para cada item, el nombre del usuario que realiza la publicación, la imagen asociada a cada post ( en el caso de que tenga una ) y la localización asignada también a cada uno de los posts creados.

Esta actividad, tendrá dos estados:
- El primero, será vacío, sin ninguna publicación.
- El segundo será la lista de publicaciones que ya tiene elementos para que el usuario pueda visualizar.

Esta vista tendrá un botón en la parte superior derecha de la pantalla:
- Este botón será el que dirigirá al usuario hacia la vista "Post".

### Profile
Típica vista de perfil de una aplicación. Permite visualizar los datos del usuario y cambiar algún elemento que resulte pertinente.
Se tratará de un fragmento dado que se accede a través de un menú que se ramifica en varias vistas que deben ser fragmentos. En este caso, esta pantalla es una de esas vistas.

## Search plant

Sus estados son, la barra de búsqueda sola, sin elementos encontrados, o con elementos tras insertar texto en la barra de búsqueda y pulsar enter. Según los que se hayan encontrado se mostrarán más o menos cards, pudiendo hacer scroll entre ellas.

Esta vista permitirá al usuario visualizar las plantas que sean coincidentes con la entrada de texto que se ha insertado. Mostrará las plantas que tengan una coincidencia con el texto insertado, sea el inicial del nombre de la planta a buscar o unos caracteres que formen parte del nombre de la planta. Esto permitirá ya que las plantas están formadas muchas veces por nombres compuestos que, por ejemplo, la Saxifraga Conifera y la Macaranja Conifera sean encontradas, sino al introducir conifera no las encontraría si solamente sabemos la segunda parte de su nombre. Esto permite una búsqueda más completa en el universo concreto de las plantas. Cuando se haga click en una de las cards de las plantas encontradas se redirigirá al usuario a la actividad de PlantAttributes con el tipo/especie de la planta inicializada para que añada la planta a su inventario.

La activity SearchPlant generará una llamada GET a la API https://my-api.plantnet.org/v2/species para obtener un listado con todos los nombres posibles de plantas con las que cuenta la API y en consecuente nuestra aplicación. Mientras se hace la llamada se mantendrá una progressBar que indicará al usuario que se esta cargando el listado de plantas disponible para realizar la búsqueda. En el momento en el que se reciban los resultados de la petición se disipará la progressBar y se mostrará el fragment que contiene la actividad y que contendrá los cards views con las plantas encontradas, pero en un principio al no introducir ninguna planta se mostrará vacío. Cuando el usuario introduzca texto en la barra de búsqueda se actualizarán las plantas resultados a través de la función updateResults que tiene el fragment, esta función hará una llamada a la función filter del adaptador. Este adaptador ha sido creado e inicializado en el momento en el que se crea el fragment.

La función filter es una función de Android que en nuestro caso adaptamos para que a través del texto introducido por el usuario compare si ese texto tiene coincidencias con los nombres de plantas obtenidos al iniciarse la actividad padre con la llamada al API de plantnet. Esta función va gestionando una lista que en un principio es vacía y devuelve la lista filtrada con las coincidencias. Una vez obtenida la lista filtrada se publicaran los resultados al usuario a través de la creación de search_items gestionada por el SearchViewHolder. Estos SearchItems tienen su propia clase data class conformada por el nombre de la planta y la url a la imagen de la planta, esta URL se formará en la función filter concatenando el nombre de la planta a la URL de la API de terceros correspondiente a la búsqueda de imágenes de Google: https://serpapi.com/search.json?q="+nombrePlanta

## Plant Atributtes

Esta actividad se puede invocar desde el Fragment de **Inventory**, bien sea a la hora de añadir una planta nueva o para modificar una ya existente. Según el modo en el que se abra, podrá recibir ciertos cambios de interfaz.

Añadir planta |  Modificar planta
:-------------------------:|:-------------------------:
![image](https://github.com/anton-gendra/plant-planner/assets/78569753/63b26ad7-7ce5-4ec9-a933-da0f197740cd) | ![image](https://github.com/anton-gendra/plant-planner/assets/78569753/6a0a5650-f6a1-4344-8da8-855608c6f3a1)

## Map Picker

Es invocado por la pantalla de plant attributes y hace uso de la API de Google Maps para fijar la localización de la planta. Su objetivo es fijar la localización de la planta. 
La barra de búsqueda se encargará de buscar la localización que se le especifique, y el botón de la brújula se encarará de fijar la localización del usuario.


## Post
Esta actividad, será donde se llevará acabo la creación de un nuevo post para luego visualizarlo en la vista anterior, "Social". 
El usuario podrá asignar una imagen, un título, y añadir una localización.

Por último, el usuario dispondrá de un botón "Publish" para llevar a cabo la publicación del nuevo post. Que además, redirijirá al usuario hacia pantalla de inicio.


## Settings
Pantalla de configuración. Por ahora se ha planteado la opción de cambiar de paleta de colores. Servirá también para permitir al usuario desloggearse y que la aplicación no entre con sus credenciales guardadas automáticamente.
Esta pantalla en su completo será implementada como un fragment dado que es una vista que se deriva de un menú que usa fragments para cambiar la vista a renderizar.

## EULA

La EulaActivity se inicializará la primera vez que el usuario descargue e inicie la aplicación. Una vez que el usuario acepte el EULA una vez no se le volverá a mostrar a no ser que desinstale y vuelva a instalar la app. Es un funcionamiento similar a la aceptación del uso de cookies en páginas web, pero en este caso el usuario deberá aceptar el EULA de forma obligada, si no, no se le permitirá el uso de la aplicación. 

Esta actividad hará uso de SharedPreferences para guardar si el usuario ha aceptado o no el EULA. Su funcionamiento es básico y será mostrar el contrato y dos botones de Aceptar o Rechazar. Si se pulsa rechazar se le mostrara al usuario un texto de que debe de aceptar el EULA para continuar y si se pulsa Aceptar dirigirá al usuario a la pantalla de Login. El EULA se obtendrá de un archivo HTML contenido en la carpeta raw del proyecto.

Esta actividad esta ligada a LoginActivity ya que se iniciará al iniciar la LoginActivity con la función checkEula().