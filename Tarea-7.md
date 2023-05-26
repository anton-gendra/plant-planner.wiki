# Toolbar

En esta tarea se nos pide añadir una Toolbar para las actividades en las que se necesite. En nuestro caso, todas las actividades tendrán una igual con el nombre de la ventana (Iniciar Sesión, etc.). Sin embargo, MainActivity, desde las que se utiliza los Fragments como Inventario o Calendario, contiene a mayores el típico ícono de ajustes, como vemos en la imagen de abajo.

<p align="center">
  <img src="https://github.com/anton-gendra/plant-planner/assets/78569753/c650f47b-d3fc-4cc7-b427-79e37f90d5dc" alt="Main Activity con Toolbar">
</p>


# Mock up para tablet

Los Mock Ups se han realizado con la herramienta online **Marvel**. Esta nos permite diseñar las pantallas de forma sencilla y definir el flujo que hay entre ellas, pudiendo avanzar interactivamente entre pantallas.

Para acceder al proyecto y poder ver todas las pantallas y su flujo se debe acceder a este [enlace](https://marvelapp.com/prototype/86i9f7d).

## Uso del prototipo

Una vez abrimos el enlace anterior a Marvel veremos la siguiente pantalla. El uso es sencillo, si pulsamos en la interfaz se nos marcará en azul las zonas donde podemos hacer clic para avanzar en el flujo del programa, como la sección señalada por la flecha verde. Por otro lado, podremos movernos libremente entre las distintas pantallas pulsado en los lateras, en el botón que señala la flecha roja.

![uso_marvel](https://user-images.githubusercontent.com/78569753/222498309-56ac4edc-f69e-45bc-8f14-2fd43453e941.png)

## Vídeo demostrativo

A continuación se muestra un vídeo que permite ver todo el flujo del programa a modo de demostración, recorriendo todas las ventanas disponibles.
- En el siguiente enlace se podrá acceder al video de demostración.
- También es posible acceder a través del README.md del proyecto.


**VÍDEO**

https://marvelapp.com/prototype/6ab9ehg

```diff
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
```

<p><span style="color: red;font-weight:bold">La siguiente sección se realizó en su momento para completar la tarea semanal pero la versión final relativa a activities y fragments se encuentra en la Tarea 6.</span></p>

## Cambios realizados en actividades para pasar a fragments

Para realizar estos cambios se han procedido a eliminar las siguientes actividades. A partir de las cuales, se han creado sus correspondientes fragments:
- Calendar
- Camera
- Empty Inventory
- Profile
- Search Friends
- Social

Las actividades tales como: "Post", "MapPicker" o "Settings", no se ha visto necesarios crear sus correspondientes fragments. Y se ha optado por seguir usando sus actividades. Esto no quiere decir que según futuras decisiones de implementación o de diseño, no se vayan a convertir a fragments por mayor compatibilidad o nuevas características y funcionalidades



## Fragments

### Login:
![login](https://user-images.githubusercontent.com/76788065/231889838-9a9611ce-5850-40fc-9212-b0a0e7a11e43.png)

### Register:
![register](https://user-images.githubusercontent.com/76788065/231890154-53b0f7de-3e97-47b5-b9d5-48b28f4c7f99.png)

### Empty Inventory:
![empyInventory](https://user-images.githubusercontent.com/76788065/231889912-de7226e1-4c5e-4e46-b3f2-38ff9ff5de4f.png)

### Inventory:
![inventory](https://user-images.githubusercontent.com/76788065/231894759-2fd4bf80-954b-458b-ae1c-a58e807691b9.png)

### Plant Attributes:
![plantAttributes](https://user-images.githubusercontent.com/76788065/231894766-52ee38d5-354f-440b-b548-9af14485a0c2.png)

### Search Plants:
![searchPlant](https://user-images.githubusercontent.com/76788065/231889924-522f86b1-95f9-4aaa-80d1-06f3f3e9a0ea.png)

### Calendar:
![calendar](https://user-images.githubusercontent.com/76788065/231889940-44f277bd-2702-400b-b8a5-8ae810e7287b.png)

### Social:
![social](https://user-images.githubusercontent.com/76788065/231889949-0fddf3b9-dc11-486c-b6ab-d2c5b809d9f5.png)

### Search Friends:
![searchFriends](https://user-images.githubusercontent.com/76788065/231889957-241f8c96-3f94-4f5c-ad57-cb92b2924e4d.png)

### Add Post:
![post](https://user-images.githubusercontent.com/76788065/231889984-17b8a357-f4e5-44aa-ab37-7f39ebe25ba9.png)

### Add Location Post:
![location](https://user-images.githubusercontent.com/76788065/231889999-db29d4f2-8b8c-4b66-8f5b-9fb93f325b95.png)

### Add Music Post:
![music](https://user-images.githubusercontent.com/76788065/231890023-1c6abd46-9ce8-446f-8789-cebf1b838288.png)

### Profile:
![profile](https://user-images.githubusercontent.com/76788065/231890036-e9724744-0146-4508-8c2e-7d155e1c6f03.png)




