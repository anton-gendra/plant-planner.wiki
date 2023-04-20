# Tarea 8

## Corrutinas

En el caso de nuestra aplicación solo se ha detectado una tarea que se debe realizarse en segundo plano, teniendo una duración más larga de lo habitual en comparación a las demás tareas. Se trata de la identificación de plantas mediante la cámara del móvil, ya que una vez que el usuario saqué la fotografía con su teléfono la imagen tendrá que ser mandada y procesada por una API externa.

En nuestro caso, la API externa será **PlantNET**. Esta es una API que a través de una petición POST y una o varias imágenes enviadas en el body del método como array de archivos, devuelve una respuesta de tipo json con un score(puntuación) de similitud conforme a las imágenes de su base de datos, recibiendo así nuestra aplicación la identificación de la planta conforme a la imagen enviada.

Para la **corrutina** se ha utilizado _runBloking_ para que el código sea bloqueante, y por tanto se espere a obtener el resultado para mostrarlo por pantalla. Además, evitamos el uso de _GlobalScope_ ya que este no es recomendable, pudiendo provocar diversos problemas. Con el método utilizado se crea una instancia de _CoroutineScope_, que afecta al código cubierto por _runBlocking_, siendo esto lo deseable.

![ejemplo_image](https://user-images.githubusercontent.com/78569753/233498496-03f28928-a15e-4baf-9c0f-01a82ffcbdba.png)

En la imagen podemos ver la App (se tiene que mejorar la interfaz del Fragment para la cámara) con un botón para sacar la foto y otro para enviarla al servidor y ver que tipo de planta es. En la segunda flecha roja vemos el resultado por la consola, esto en un futuro se añadirá a la interfaz y permitiremos guardar la planta en el inventario, con su foto y su tipo.

## Tarea 6

Durante esta tarea, también se ha actualizado la wiki de la tarea 6 para adecuarse a las nuevas necesidades.

