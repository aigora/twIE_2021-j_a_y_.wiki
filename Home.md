Bienbenidos a JAY

![](https://github.com/aigora/twIE_2021-j_a_y_/blob/master/logo.png)

- **DIAGRAMA**

![](https://github.com/aigora/twIE_2021-j_a_y_/blob/master/diagrama.png)
Grupo E-100

**INTRODUCCIÓN**

Bienvenidos a JAY

El JAY es un juego arcade, que tiene lugar en un laberinto horizontal. En busca de aventuras, entrarás en una cueva por causalidad, donde se encuentran unas estrellas mágicas por los pasillos. Desde ese momento decides conseguir todas las estrellas mágicas que hay en estas cuevas. Consigue tus estrellas mágicas!!!

Para llevar a cabo este juego, tuvimos muchas dificultades en realizar las programaciones, debido a que hay un límite de conocimiento establecido en nosotros.
Al principio hemos pensado realizar un juego que es tipo serpiente donde el jugador debe utilizar los comandos para no chocar contra las paredes y aumentar la velocidad.  Pero en ese momento, pensamos que es demasiado simple comparándose con los compañeros de otros años, quienes ya han hecho juegos similares. Fue entonces cuando decidimos combinar el juego de serpiente mas el del laberinto para tener cierta creatividad. 
El juego consiste en que el jugador puede controlar al personaje para salir del laberinto mientras consigue unas estrellas. 

La comparación de nuestro resultado final y el planteamiento inicial tuvo algunas diferencias, aunque hemos intentado mantener nuestras ideas iniciales. 
  
Como podéis observar en la siguiente fotografía, nuestro resultado final. 
Nada más al abrir el juego podemos ver el menú principal, donde está formado por 3 partes: El juego, las instrucciones y Registro. 

![](https://github.com/aigora/twIE_2021-j_a_y_/blob/master/fotos/Menu%20principal.jpeg)


Según las fotografías, el primer paso que debe dar el jugador es ir la parte de las instrucciones, donde encontramos la void instrucciones que están unidas por un fichero (llado) para poder que el jugador entienda cuales son las instrucciones del juego. 

 

Cuando el jugador termine de ver las instrucciones volvera al menu principal 

![](https://github.com/aigora/twIE_2021-j_a_y_/blob/master/fotos/Menu%20principal.jpeg)

![](https://github.com/aigora/twIE_2021-j_a_y_/blob/master/fotos/Registro.jpeg)
La fotografía de la parte de registro, donde el jugador puede registrar y  añadir contraseña, de ese modo las funciones void registro() y void revision() podrá pasar los datos que el jugador ha rellenado al fichero users.txt.


Después de que el jugador haya registrado, debe ir la parte de usuario para acceder, como aparece en siguiente fotografía:


De ese modo se podrá comprobar que los datos fueron guardados en el fichero.

Después de que el jugador haya entrado correctamente con su usuario, se dirigirá directamente hacia el contenido de juego.

**Juego**

El juego está formado por 3 niveles, cada nivel corresponde con su dificultad



El jugador debe seleccionar el nivel para empezar el juego, se recomienda desde el nivel 1.

Las funciones int posicion X e Y detecta los movimientos del personaje.
Los comandos son WASD, que corresponde con los funciones de up,down,left y right.



Cuando el jugador llega a la meta, la pantalla de juego se pasará directamente al siguiente nivel por la función void menu_juego(), donde los mapas de cada nivel están unidos.  
![](https://github.com/aigora/twIE_2021-j_a_y_/blob/master/fotos/2nivel%20pero%20con%20la%20figura%20en%20el%20final.jpeg)
![](https://github.com/aigora/twIE_2021-j_a_y_/blob/master/fotos/2nivel%20pero%20con%20la%20figura%20en%20el%20final.jpeg)

Recordamos que el jugador debe coger las estrellas para conseguir puntuaciones en su ranking

- Nivel 1: 

![](https://github.com/aigora/twIE_2021-j_a_y_/blob/master/fotos/Primer%20nivel.jpeg)

- Nivel 2:

![](https://github.com/aigora/twIE_2021-j_a_y_/blob/master/fotos/2do%20nivel.jpeg)

- Nivel 3:

![](https://github.com/aigora/twIE_2021-j_a_y_/blob/master/fotos/incio%20nivel3.jpeg)

Después de que el jugador pase todos los niveles, aparecerá el resultado de las estrellas cogidas, como la siguiente imagen:

![](https://github.com/aigora/twIE_2021-j_a_y_/blob/master/fotos/ranking.jpeg)
