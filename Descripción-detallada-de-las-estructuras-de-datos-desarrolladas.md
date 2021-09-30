# Descripción detallada de las estructuras de datos desarrolladas

En el proyecto se usaron varias estructuras de datos la cuales se van a nombrar a continuación:

- Vector

En el proyecto se uso la estructura de datos de tipo vector para almacenar objetos de tipo Brick, este vector de tipo Brick se utilizó en el constructor de la clase Wall. En el constructor de Wall se hace dos for loops para recorrer las posiciones de columnas y filas que posee la clase Wall y en esas columnas y filas añadir nuevos elementos de tipo Brick en esas posiciones de columnas y filas. Luego en el método draw de Wall se recorre el vector de Bricks para que se dibujen en pantalla. Asi fue como implementamos el vector de tipo Brick.

Scrrenshot 1 | Scrrenshot 2
:----------: | :--------:
![](https://github.com/N4SSER/Breakout/blob/Game_mechanics_2/wiki_images/Vector%20wall%201.png) | ![](https://github.com/N4SSER/Breakout/blob/Game_mechanics_2/wiki_images/Vector%20wall%202.png)

- List

En el proyecto se usó la estructura de datos de tipo list para almacenar objetos de tipo Ball, esta lista se utilizó en los métodos de tick y draw de la clase Game. En el método tick la lista se utilizo para agregar nuevas bolas a lista cuando el score es mayor a un cierto parámetro indicado, en el método draw se recorre la lista de Balls para dibujarlas en pantalla. Se utilizo la estructura de datos tipo list para generar y almacenar dinámicamente las bolas durante el transcurso del juego. Asi fue como implementamos la lista  de tipo Ball.

Scrrenshot 1 | Scrrenshot 2
:----------: | :--------:
![](https://github.com/N4SSER/Breakout/blob/Game_mechanics_2/wiki_images/List%20ball%201.png) | ![](https://github.com/N4SSER/Breakout/blob/Game_mechanics_2/wiki_images/List%20ball%202.png)

- Array 

En la clase llamada Painter se creó una variable local de tipo array llamada colors, la cual se encuentra dentro del método setColor, este array almacena los números rgb para luego ser usados por la función glColor3f. Asi fue como se implemento el array. 

![](https://github.com/N4SSER/Breakout/blob/Game_mechanics_2/wiki_images/Painter%20Array%20.png)
