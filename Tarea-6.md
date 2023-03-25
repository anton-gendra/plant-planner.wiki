# Estructuración en componentes y fragments

## Login

### Login

### Register

## Inventory
Sus estados son vacío o con items dependiendo de las plantas que haya añadido el usuario a la aplicación. Facilita la visualización de sus plantas al usuario y si el usuario no tiene plantas le da la opción de añadirlas o navegar a otros elementos de la aplicación.

Contará con el fragment en la parte inferior de la pantalla que fija el menú general de la aplicación. Será invocada a través del fragment, tras el usuario loguearse o si el usuario pulsa el botón de añadir una planta tras buscarla.

### Search plant
Sus estados son la barra de búsqueda sola sin elementos encontrados o con elementos tras insertar texto en la barra de búsqueda y pulsar enter según los que se hayan encontrado se mostrarán más o menos cards pudiendo hacer scroll entre ellas. Permite al usuario visualizar las plantas que sean coincidentes con la entrada de texto que ha insertado.

Contará con un fragment en la parte inferior de la pantalla que fija el menú general de la aplicación. Será invocada a través del inventario vacío o el botón de búsqueda en el inventario. 


### Plant Atributtes
Puede ser invocada a través de la pantalla de buscar una planta o a través de inventory cuando se quiera modificar una planta en particular. Facilita la modificación de los atributos de la planta y cuenta con el fragment en la parte inferior de la pantalla que fija el menú general de la aplicación.

### Map Picker

Es invocado por la pantalla de plant attributes y hace uso de la API de Google Maps para fijar la localización de la planta. Su objetivo es fijar la localización de la planta. 
La barra de búsqueda se encargará de buscar la localización que se le especifique y el botón de la brújula de fijar la localización del usuario.

## Calendar

## Camera

## Social

## Profile

## Settings