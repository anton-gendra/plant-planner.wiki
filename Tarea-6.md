# Estructuración en componentes y fragments

## Estados

En principio en este proyecto no se contempla que se vaya a necesitar liberar recursos, guardar datos de la pantalla para posteriormente poder recrearla más rápido o procedimientos similares. Por eso, como es común en aplicaciones Android, en las pantallas se añadirá comportamiento principalmente al método `onCreate` con el fin de realizar las inicializaciones y configuraciones pertinentes. Esta será una cualidad compartida entre los distintos componentes.
También se hará uso de `onResume` en todas las actividades para lograr configurar el tema de colores seleccionado por el usuario. En caso de que un usuario presione el volver atrás y el tema haya cambiado, la actividad deberá ser creada de nuevo.


## Login

Esta será la actividad principal del programa, con el objetivo de facilitar el inicio de sesión del usuario. Desde aquí podemos rellenar dos campos de texto, Usuario y Contraseña, y pulsar en los siguientes botones:

* Iniciar sesión: pulsando este botón se comprobarán las credenciales de inicio de sesión, se mandarán al back-end y de ser correctas se pasará a la actividad del Inventario, en caso contrario se mostrará el mensaje de error correspondiente.

* Registrarse: nos llevará a la actividad de **Register**

* Iniciar sesión con Google: nos permitiría iniciar sesión con nuestra cuenta de Google.

* Iniciar sesión con Twitter: nos permitiría iniciar sesión con nuestra cuenta de Twitter.

En caso de que la sesión ya se encuentre iniciada, esta actividad dará paso automáticamente a la de Inventario, de forma que el usuario no se percate.

## Register

Dispondrá de diversas entradas de texto para añadir los datos del usuario. Un botón de "Registrarse" se ocupará de enviar esta información al back-end, y de ser correcta creará la cuenta o en caso contraría mostrará un mensaje de error. En caso de terminar con el registro se volverá a la pantalla de Inicio de sesión.

## Main Activity

Inicialmente un proyecto vacío incluye una Actividad inicial llamada **MainActivity**. En nuestro caso fue eliminada y se definió como punto de entrada a la App **LoginActivity**. Sin embargo, vamos a recuperar esta actividad ya que necesitamos una actividad general para la aplicación a la que lleguemos una vez pasamos la fase de Login (que seguirá siendo la entrada a la App). 

![apm_main_explicado](https://user-images.githubusercontent.com/78569753/228571424-eedd3d0a-d933-497a-9a09-cbcc46e881f0.png)

Esta pantalla dispone de una barra de navegación inferior (**BottomNavigationView**) donde encontraremos las 5 funcionalidades fundamentales de nuestra App (Inventario, Calendario, Cámara, Social y Perfil) y la pantalla sobrante será para el **Fragment** correspondiente a cada una de esas actividades. 

En las siguientes secciones se detallarán las distintas actividades y fragments de la aplicación. 

### Inventory

Este fragment tendrá dos estados, vacío o con items dependiendo de las plantas que haya añadido el usuario a la aplicación. Facilitará la visualización de sus plantas al propio usuario, y si dicho usuario no tiene plantas, le dará la opción de añadirlas o navegar a otros elementos de la aplicación.

El método **onCreate** se va a ocupar de revisar si existen plantas o no en el inventario, de tal forma que esta comprobación se haga antes de reenderizar la interfaz de este Fragment. Si no existen, se cambiará el Fragmente de Inventory por otro llamado **EmptyInventory**, el cual mostrará opciones para añadir plantas al inventario. En caso de que existan plantas, continuará con su ejecución normal llegando a la función **onCreateView**, donde ya se renderizará la interdaz.

### Calendar

Este fragment consistirá en la planificación del regado de los distintos tipos de plantas que el propio usuario tendrá en su inventario. Esta pantalla, estará formada por un calendario donde el usuario podrá marcar sus días para los distintos regados de plantas. Estas marcaciones en el calendario se tratarán como eventos y se crearán en el backend una vez creados en esta pantalla.

Una vez el usuario seleccione un día en el calendario, se le aparecerá una ventana sobre el calendario que le permitirá poner la hora del día, un texto y una de sus plantas guardadas en su inventario.

### Camera

Se nos abrirá la cámara del móvil y una vez el usuario saque una foto, ésta será mandada a la API que se ocupa de detectar el tipo de la planta. Es uno de los Fragments que pertenecen a la Main Activity.

### Social
Este fragment consistirá en una vista donde el usuario podrá ver una lista de las diferentes publicaciones tanto suyas como de otros usuarios en forma de lista. Dentro de esta lista se verá para cada item, el nombre del usuario que realiza la publicación, una imagen, número de likes, número de comentarios y los diferentes comentarios.

Esta actividad, tendrá dos estados:
- El primero, será vacío, sin ninguna publicación.
- El segundo será la lista de publicaciones que ya tiene elementos para que el usuario pueda visualizar.

Esta vista tendrá dos botones en la parte superior:
- El primero será un botón que dirigirá al usuario hacia la vista de "Search friends".
- El segundo será un botón que dirigirá al usuario hacia la vista "Post".

## Search plant

Sus estados son, la barra de búsqueda sola, sin elementos encontrados, o con elementos tras insertar texto en la barra de búsqueda y pulsar enter. Según los que se hayan encontrado se mostrarán más o menos cards, pudiendo hacer scroll entre ellas.

Esta vista permitirá al usuario visualizar las plantas que sean coincidentes con la entrada de texto que se ha insertado.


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
El usuario podrá asignar una imagen, un título, añadir una localización y música específicos.

Por último, el usuario dispondrá de un botón "Publish" para llevar a cabo la publicación del nuevo post. Que además, redirijirá al usuario hacia la vista "Social".

## Search Friends
Esta vista permite al usuario realizar búsquedas sobre otros perfiles, con el fin de acceder a los datos públicos de otro usuario y seguirlos para poder recibir una actualización constante de sus publicaciones.
En principio no es necesario que se trate de un fragmento pero durante el desarrollo podría surgir la necesidad de que sí lo fuese.

## Profile
Típica vista de perfil de una aplicación. Permite visualizar los datos del usuario y cambiar algún elemento que resulte pertinente.
Se tratará de un fragmento dado que se accede a través de un menú que se ramifica en varias vistas que deben ser fragmentos. En este caso, esta pantalla es una de esas vistas.

## Settings
Pantalla de configuración. Por ahora se ha planteado la opción de cambiar de paleta de colores. No obstante, en el futuro podrá contener otros elementos que se vayan considerando adecuados.
Esta pantalla en su completo será implementada como un fragment dado que es una vista que se deriva de un menú que usa fragments para cambiar la vista a renderizar.