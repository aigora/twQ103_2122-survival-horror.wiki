Welcome to the twQ103_2122-survival-horror wiki!
GUÍA:
Según comienza el juego, aparece en pantalla el título del juego y el menú de entrada, en el que podrás iniciar sesión, registrarte, leer las instrucciones o por último salir del programa. 

![INICIO DEL JUEGO](https://github.com/aigora/twQ103_2122-survival-horror/blob/master/men%C3%BA%20%2B%20t%C3%ADtulos.png)

En la opción de iniciar sesión, el jugador introducirá sus datos de jugador usuarios y contraseña, los cuales están guardados en un fichero y si ambos correctamente el jugador será detectado y comenzará a tomar decisiones a cerca de la historia.

![INICIAR SESIÓN](https://github.com/aigora/twQ103_2122-survival-horror/blob/master/INICIAR%20SESI%C3%93N.png)

La segunda opción del menú es para nuevos jugadores, donde los nuevos jugadores deberán introducir un usuario que no este repetido por un antiguo jugador y su contraseña para inicio de sesión y después de este proceso.

![REGISTRO DE NUEVOS JUGADORES](https://github.com/aigora/twQ103_2122-survival-horror/blob/master/registrarse.png)

En caso de haber escogido registrarse o iniciar sesión y después de hacerlo, comenzará el juego.

![JUEGO](https://github.com/aigora/twQ103_2122-survival-horror/blob/master/COMIENZO%20JUEGO.png)

La última opción del menú es la de instrucciones, la cual te deriva a otro submenú creado con una función instrucciones, en el que se encuentra las instrucciones de tipo de preguntas y tipos de puntos del juego más una opción para poder salir de ese submenú.


![INSTRUCCIONES](https://github.com/aigora/twQ103_2122-survival-horror/blob/master/INSTRUCCIONES.png)

Observación: el juego se debe jugar en pantalla completa y con volumen.


FUNCIONES:

En la realización del programa se ha hecho uso de diversas librerías como son: 

stdio.h para el uso de las funciones scanf() fflush() como entrada y printf() para salida.

string.h para funciones como strcmp y strcpy.

locale.h para agregar el idioma español en las funciones de salida.

El menú de inicio está estructurado con un switch-case a partir del cual se debe escoger entre las opciones posibles. Dichas opciones quedan guardadas en una variable llamada char opción que deberá ser introducida por el usuario.
El menú queda englobado en un do-while para evitar el mal funcionamiento si el jugador no selecciona una de las opciones disponibles.


![MENU](https://github.com/aigora/twQ103_2122-survival-horror/blob/master/menuc.png)

Entre las opciones del menú nos encontramos el inicio de sesión en el cual se llamará al fichero usuarios (usuarios.txt). Este fichero debe ser creado por dicho usuario antes de iniciar el programa por primera vez ya que de no ser así el programa no pasa a la siguiente fase. Los datos del fichero son cargados en una estructura llamada “Tjugador” compuesta por el nombre del jugador y la contraseña. De haber fichero, el programa pide al usuario sus datos guardados para posteriormente compararlos con los guardados en la estructura anteriormente mencionada. En caso de no coincidir los datos de entrada se pedirán de vuelta mediante un bucle do-while.

La segunda opción es el registro de usuario; en ella a través de la función cargarfichero se vuelve a llamar al fichero usuarios.txt. El programa pedirá al jugador sus datos de registro y los compara con los de los usuarios ya registrados en la estructura “Tjugador”. Sí el nombre de usuario ya está registrado se pedirá que cambie de nombre; sino se añaden los datos al vector estructura para posteriormente ser añadidos al fichero.

La tercera opción llama a la función instrucciones (void). En dicha función quedan registradas y se muestran por pantalla a través de un printf(). Además, nos encontramos con otro menú donde se podrá especificar más en las instrucciones o volver al menú principal.

![INSTRUCCIONES](https://github.com/aigora/twQ103_2122-survival-horror/blob/master/insc.png)


Por último, la última opción finaliza el programa.
Una vez registrado el usuario se ejecuta el programa del juego mediante un condicional if.

A continuación, se pide el número de jugadores y su nombre que son introducidos por teclado por el usuario.

![JUGADORES](https://github.com/aigora/twQ103_2122-survival-horror/blob/master/jugc.png)

Por último, la última opción finaliza el programa.
Una vez registrado el usuario se ejecuta el programa del juego mediante un condicional if.
A continuación, se pide el número de jugadores y su nombre que son introducidos por teclado por el usuario.

La primera de las fases del juego invoca una función llamada trivial de tipo void en la que se ejecutan las distintas preguntas a medida que se responden las anteriores. Esto se lleva a cabo con condicionales de tipo if y mediante un contador que irá subiendo con cada pregunta contestada. Una vez finalizada la función, está devolverá un valor de tipo int que será guardado en el puntero de la función para ser utilizado en las consiguientes fases.

![TRIVIAL](https://github.com/aigora/twQ103_2122-survival-horror/blob/master/trivc.png)
