# Tarea 11: Usabilidad y UX

## Usabilidad 

En la actualidad, se estima que casi el 50% de la población utiliza el teléfono con una sola mano, la derecha. El resto suelen utilizar ambas manos, bien a la vez en pantalla o bien una para sostener y otra para utilizar la pantalla. En la siguiente imagen vemos estas posibilidades, marcando e verde las zonas de la pantalla a las que se accede con mayor facilidad en cada caso.

![image](https://github.com/anton-gendra/plant-planner/assets/78569753/b1142db5-e2c0-494a-9688-c4e9baf70dc3)

A continuación se muestra la pantalla de nuestra aplicación una vez pasamos el proceso de Iniciar sesión. En primer lugar tenemos una barra de navegación en la parte inferior, con el mismo estilo que las que utilizan _Youtube_ o _Instagram_. Si nos fijamos en la imagen anterior, esta zona está marcada en verde, hasta que llegamos a la zona inferior derecha, la cual no es tan cómoda para ese 49% de usuarios. Esto se ha tenido en cuenta, en primer lugar colocando todo lo relacionado con al gestión de plantas a la izquierda (Inventario, Calendario y Cámara), siendo cómodo para todos los usuarios. A continuación, tenemos Social un poco más a la derecha, sin estar en el borde del todo, siendo aún accesible de forma sencilla. Por último, Perfil está en la esquina inferior derecha, siendo esta una zona poco accesible, pero es lo deseable ya que un usuario no va a revisar su perfil con mucha frecuencia.

<p align="center">
  <img src="https://github.com/anton-gendra/plant-planner/assets/78569753/55adb7b2-5e20-4508-8c9b-b47d448983ad/">
</p>

Centrándonos en la pantalla mostrada, el texto y botones de la misma se han colocado de forma centrada, de tal forma que están en una zona accesible para todos los usuarios sin importar su forma de utilizar el teléfono. Esta idea se ha seguido en el resto de pantallas, centrando siempre que sea posible las funcionalidades principales.

Adicionalmente, se van a mencionar detalles visibles en esta pantalla que ayudar en la UX de la aplicación:
* En la barra inferior se utilizan objetos reales para definir que hacer los botones de navegación, sin dejar de incluir un texto que los identifique. Además, al ser una barra similar a las utilizadas en las apps más populares se espera que el usuario ya esté familiarizado con ella.
* Los textos son simples y explicativos, con un tamaño correcto.
* En la pantalla de Inventario, al estar vacío, mostramos solo lo que se necesita: formas de añadir plantas al mismo.

Por último, se ha detectado un problema de usabilidad en la App. Cuando se utiliza la opción de cámara para detectar una planta, esta manda la imagen a la API de PlantNet, siendo un proceso que lleva tiempo (4-5 segundos, pudiendo ser más según la conexión). Hasta ahora la pantalla se quedaba tal y como estaba, de tal forma que si tarda el usuario podría pensar que no ha pulsado bien o que la aplicación se ha quedado colgada. Para solucionar esto, se ha añadido una barra de progreso circular para dar _feedback_ al usuario, como vemos en la imagen siguiente.

<p align="center">
  <img src="https://github.com/anton-gendra/plant-planner/assets/78569753/1913ec38-43b0-45b3-8e48-956fc0ea821c">
</p>

## Material Design

A continuación, redactaremos un texto indicando como se aplicará Material Design a nuestra aplicación.
Este tipo de diseño se enfoca en los aspectos visuales, creado por Google para entender la interacción entre una persona y un dispositivo.

### Paleta de colores

En primer lugar, elaboraremos unas paletas de colores para nuestros temas de aplicación, creados previamente sin seguir ninguna normativa oficial.
- Para eso procedimos a navegar sobre la web oficial de material.io y ver como sería la estrategia de este diseño. Hemos seguido el sistema de colores de Material Design, para crear dos nuevos temas y aplicar color a nuestra interfaz de usuario de manera significativa.
- Material.io nos proporciona un sistema, para seleccionar un color primario y otro secundario para representar nuestra aplicación.

Siguiendo este sistema hemos creados dos temas diferentes:
  - El primer tema sería el siguiente:
     - Color primario: #4CAF50
     - Color secundario: #8BC34A

![primerTema](https://github.com/anton-gendra/plant-planner/assets/76788065/ec42371e-06a2-4722-92d5-7674675e6105)

  - El segundo tema sería el siguiente:
     - Color primario: #00BCD4
     - Color secundario: #009688

![segundoTema](https://github.com/anton-gendra/plant-planner/assets/76788065/b6026d99-861e-48c3-8bd1-436e7429838d)

Este herramienta que nos proporciona material, nos permite crear diferentes temas de color diseñados para ser armoniosos, garantizar texto accesible y distinguir elementos y superficies de la interfaz de usuario entre sí.

### Principios

Jerárquico:
  - El color indica qué elementos son interactivos, cómo se relacionan con otros elementos y su nivel de prominencia. Los elementos importantes deben destacarse más.

Legible:
  - El texto y los elementos importantes, como los íconos, deben cumplir con los estándares de legibilidad cuando aparecen en fondos de colores.

Expresivo:
  - Mostrar los colores de la marca en momentos memorables que refuercen el estilo de nuestra aplicación.

### Botones

Los botones de nuestra aplicación cumples los principios de Material Design para los mismos, siendo algunos:

* No tener muchos botones agrupados sin márgenes.
* El texto tiene márgenes correctos con los bordes del botón.
* El texto se muestra en una sola línea.
* No hay botones con más de un icono, y este está alineado con el texto de haberlo.

En las pantallas mostradas en el apartado de Usabilidad podemos verificar que esto se cumple, además de en el resto de la aplicación.

### Floating Action Button

Un Floating Action Button (FAB) es un componente visual de la interfaz de usuario en Material Design, que se utiliza para realizar una acción principal en una pantalla determinada. Este botón flota en la parte inferior derecha o izquierda de la pantalla y está diseñado para llamar la atención del usuario, gracias a su tamaño y ubicación. En cuanto a la pantalla de inventario, el FAB se utilizará para agregar nuevos elementos al mismo, y podemos ver su diseño en la siguiente imagen.

<p align="center">
  <img src="https://github.com/anton-gendra/plant-planner/assets/78569753/6551c9b8-61f0-4baa-9230-09f88037667c">
</p>

Agregar un FAB en la pantalla de inventario no solo mejora la usabilidad, sino que también ofrece una experiencia más coherente para el usuario. Al utilizar este componente visual de Material Design, se asegura que el usuario pueda acceder fácilmente a la función de agregar nuevos elementos, sin tener que buscarla en la interfaz. Esto ayuda a hacer que la pantalla sea más intuitiva y fácil de usar, ya que el usuario puede centrarse en agregar nuevos elementos sin distracciones.

### Resto de componentes

En lo referente a los diferentes componentes que lleva y podrá llevar nuestra aplicación, se han seguido diferentes reglas de usabilidad, explicado en el apartado anterior.

En siguientes iteraciones, se procederá a analizar las propiedades de material design para dar más valor a la interfaz de nuestra aplicación, así como añadir o mejorar diferentes elementos, como pueden ser:
 - Iconos
 - Animaciones 
    - Como las animaciones de transicciones entre ventanas
 - Tipografía
 - Componentes de navegación
 - Componentes de selección
 - Tipos y campos de texto

