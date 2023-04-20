# Tarea 8

En el caso de nuestra aplicación solo se ha detectado una tarea que se debe realizarse en segundo plano, teniendo una duración más larga de lo habitual en comparación a las demás tareas. Se trata de la identificación de plantas mediante la cámara del móvil, ya que una vez que el usuario saqué la fotografía con su teléfono la imagen tendrá que ser mandada y procesada por una API externa.

En nuestro caso, la API externa será **PlantNET** EXPLICAR COSAS.

Para la **corrutina** se ha utilizado _runBloking_ para que el código sea bloqueante, y por tanto se espere a obtener el resultado para mostrarlo por pantalla. Además, evitamos el uso de _GlobalScope_ ya que este no es recomendable, pudiendo provocar diversos problemas. Con el método utilizado se crea una instancia de _CoroutineScope_, que afecta al código cubierto pot _runBlocking_, siendo esto lo deseable.

Durante esta tarea, también se ha actualizado la wiki de la tarea 6 para adecuarse a las nuevas necesidades.

