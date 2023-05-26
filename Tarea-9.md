# Tarea 9

## Configuración

- En primer lugar, para poder acceder a la api de google maps, necesitaremos una api key. 
  - Para esto iremos a console.cloud.google.com y crearemos un proyecto nuevo
  - A continuación, buscaremos la api de google maps: Maps SDK for Android y la habilitaremos.
  - Por últimos iremos a la sección de credenciales, y procederemos  crear una nueva api key.
- Para terminar, añadiremos nuestra api key en nuestro proyecto
  - En nuestra carpeta: main -> values, crearemos un archivo nuevo: google_maps_api.xml, donde guardaremos nuestra api key.
  - Además, le añadiremos un par de propiedades para que no se modifique y no se pueda traducir. En definitiva, que nuestra api key sea inmutable.
![value](https://github.com/anton-gendra/plant-planner/assets/76788065/e838052b-08fa-4b51-9595-bb793f60de4f)

- A continuación, añadiremos la librería de google maps a nuestro proyecto:
  - Iremos a nuestro build-gradle y añadiremos un nueva dependencia:
![gradle_libreria](https://github.com/anton-gendra/plant-planner/assets/76788065/95a8b237-8d15-4fda-acf2-cd54f23c51bd)


- Por último, para tener configurado todo el google maps en nuestro proyecto:
  - Iremos a nuestro AndroidManifest.xml, y añadiremos un metadata.
  - Para llamar a la api del proyecto usando nuestra api key de geolocalización de android.

![manifest](https://github.com/anton-gendra/plant-planner/assets/76788065/6729e0c7-b247-4c08-abe4-e6dd6d17a5a1)



## Funcionalidades de geolocalización

A continuación, se expondrán las diferentes funcionalidades que tendrá nuestra geolocalización.

- Localización de nuestro dispositivo.
   - Esta funcionalidad se llevará a cabo cada vez que se pulse en el botón de "Localizar ubicación real", dentro del mapa de geolocalización.

- Localización de cada planta.
  - Se llevará en la creación de cada uno de los "Post" de nuestra ventana "Social". En la ventana de creación de "Post", el usuario podrá asignar un título, una foto y una localización determinada para cada uno de los posts.
     - Añadir "marker" para nuevas plantas.
        - Esta funcionalidad, se podrá realizar cada vez que vayamos a añadir una ubicación nueva a cada una de las plantas o realizar un "Post" nuevo en el apartado "Social".

## Acceso a los datos
- El usuario tendrá acceso a su localización actual, al acceder a la función de geolocalización para asignar una localización a cada uno de posts de cada planta. Una vez el usuario añada una "marker" a la ubicación del "Post" para asignar una localización a la planta. Este mismo usuario podrá ver las coordenadas de ese mismo lugar antes proceder a publicar el post.

- Una vez que los posts estén publicados, cualquier usuado logeado podrá ver los post que hayan sido creados por cualquier usuario que se haya registrado y logeado en la aplicación.
   - Cada uno de estos post estarán guardados en nuestra base de datos.
   - Al obtener los post de la base de datos se hará un procesado para obtener los datos de cada post de forma amigable y legible para los usuarios finales.
   - En concreto, para la localización asignada a cada uno de los post, se hará un procesado para obtener la dirección del lugar designado por la localización elegida por el usuario al realizar la creación del post

## Permisos

- En este apartado se comentarán los diferentes permisos que tendrá que aceptar el usuario para poder usar la geolocalización en nuestra aplicación.

- En primer lugar para que el usuario pueda acceder a su ubicación, primero deberemos solicitar los permisos correspondientes. Para ellos agregaremos los permisos de ubicación de Android pertinentes.
  - Android ofrece dos permisos de ubicación: ACCESS_COARSE_LOCATION y ACCESS_FINE_LOCATION.
   - COARSE_LOCATION: Permitir que la API nos muestre la ubicación aproximada del dispositivo. Nos proporcionará una estimación de la ubicación del dispotivio.
   - FINE_LOCATION: Permitir que la API determina la ubicación de forma más precisa.
  - En nuestro caso necesitaremos la ubicación más precisa posible, por lo que agregaremos los dos permisos a nuestro manifest.
![manifest2](https://github.com/anton-gendra/plant-planner/assets/76788065/bf541450-1f71-484b-a126-9126cbba42c0)

### Solicitar los permisos de tiempo de ejecución
A continuación, gestionaremos los permisos en tiempo de ejecución.
- En primer lugar, crearemos un método para saber si el permiso esta aceptado: 
![permiso1](https://github.com/anton-gendra/plant-planner/assets/76788065/6601342f-9f44-42d3-91c1-fdc60ab363cd)

- El siguiente paso será crear una función para comprobar que ese permiso este activado
  - En el caso de que esté activado, activaremos la ubicación en tiempo real en el mapa.
  - En el caso de que no esté activado, pediremos al usuario que lo acepte.
![location2](https://github.com/anton-gendra/plant-planner/assets/76788065/af9fb0cc-77f7-40cb-9468-6e2ae2085db2)

 - En el caso de que los permisos no estén aceptados, se llamará a la siguiente función:
   - En la que comprobaremos:
    - Si ya se pidieron los permisos pero el usuario los ha rechazado, y sacaremos un mensaje para que los active el usuario mismo.
    - Sino, se los pediremos al usuario para que los acepte.
![permiso3](https://github.com/anton-gendra/plant-planner/assets/76788065/32c61dfd-3d55-4489-802b-fb0515e61d3f)



 



## Notas
- Por defecto, hemos creado un marker en el mapa de geolocalización llamado "Marker in UDC", para que cada vez que el usuario acceda a la función de geolocalización se le lleva a la ubicación del campus de Elviña de la UDC.

- Además, está habilitada la ubicación en tiempo real, para que así le sea más fácil al usuario gestionar su localización y partir de ese punto para seleccionar una nueva localización para su post.

## Capturas



