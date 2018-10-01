
###  Instituto Tecnológico de Costa Rica

###  Ingeniería en Computadores

###  Algoritmos y Estructuras de Datos 1

###  Grupo 1



###  Proyecto 1

###  Profesor: Luis Diego Noguera Mena

###  Estudiantes: Gretchell Ochoa Quintero 2016081584
###  		Mario Alexis Araya Chacón 2018319178
###		Wajib Zaglul Chinchilla 2018099304







# **I.Breve descripción del problema**
Este proyecto pretende la creación del juego multijugador “Dots” donde dos jugadores pueden jugar a la vez por medio de un servidor tomando turnos. El objetivo del juego es formar figuras geométricas en una cuadrícula dada tomando turnos dibujando líneas que conecten los puntos presentes en la cuadrícula. Los puntos se obtienen de acuerdo a la cantidad y el tipo de figura geométrica, de acuerdo a la cantidad de segmentos que la compongan, que se formen en un turno por algún jugador. Al crear las figuras su color se cambia según el jugador que obtuvo los puntos. 
Además, el servidor es el encargado de la lógica del programa, por lo que los jugadores van a estar enviando información al servidor y actualizando constantemente para ver los cambios en el juego.


## Minimal System Span:
Los mínimos requerimientos para que funcione el juego, es una interfaz multijugador, que se conecten a un servidor donde se encuentre toda la lógica y los jugadores puedan unir puntos y realizar al menos cuadrados de figura geométrica.

El juego debe ser capaz llevar el orden de juego de los jugadores y otorgar el puntaje respectivo a cada figura completada. 

# II. Diagrama de clases 

## Inicial:
![](https://cdn1.savepice.ru/uploads/2018/9/20/8f73195598fa8ece29c1cb2491cbec2b-full.png)

## Final:
![](https://cdn1.savepice.ru/uploads/2018/9/28/89dc11579d345ecce2eac4f74610d85c-full.png)



# III. Descripción detallada de los algoritmos:

## Punto:
La clase punto tiene como atributos, enteros para hacer referencia a las coordenadas x,y de cada punto. Ademas cada punto tiene una lista simple para guardar la "lista de vecinos", es decir los puntos con los que se comunica.
Entre los métodos utilizados tiene nuevoVecino() que sirve para agregar puntos a la lista de vecinos de otro punto, equals() que se utiliza para verificar si dos puntos son iguales al tener las mismas coordenadas.

## Calculos:
La clase Calculos tiene el método distancia() que sirve para encontrar la distancia entre 2 puntos al ingresarle las coordenadas x,y de cada punto.
También cuenta con el método pitagoras() que sirve para encontrar la distancia máxima permitida para un movimiento que seria formar una diagonal.

## Figuras:
La clase Figuras tiene como función crear polígonos por medio de puntos, estos puntos los recibe constantemente cuando son actualizados en la lista de puntos y los agrega a la lista de puntos que los contiene a todos.
Ademas, la clase figura crea áreas a partir de los polígonos creados y el que se va a crear, para asi verificar si colisionan.

## Logica:
En la clase Logica se ejecuta la lógica del juego por lo que tiene atributos para almacenar listas de puntos, figuras creadas, llevar la cuenta del jugador que esta jugando en ese momento.
Se construyen los labels y se definen sus tamaños, posiciones e imágenes ademas, se colocan los labels de cada punto en el cuadro donde se van a mostrar en orden. Ademas cuenta con constantes para la colocación de los puntos separados por un espacio dado. El constructor de la lógica inicializa y asigna las coordenadas a cada punto de la malla. Esta clase también cuenta con el método click que sirve para verificar que el jugador haga click en dos puntos diferentes y validos. Ademas cada vez que un jugador realizo un movimiento valido realiza el cambio de jugador para que el proximo movimiento corresponda al otro jugador. El metodo inicializacionComponentes sirve para fijar las dimensiones de la ventana en la que se juega y el metodo updateCanvas se encarga de borrar todos los componentes en pantalla y volverlos a pintar para que la ventana mantenga los componentes actualizados.
También la lógica cuenta con métodos para la detección de figuras, que evalúa punto por punto si la nueva figura creada colisiona con la figura grande, en el caso de no colisionar lo agrega a la lista que contiene los puntos de la figura grande.

## Dibujar:
La clase dibujar tiene los métodos para pintar los componentes, es decir las lineas y figuras que forme el jugador, dependiendo de que jugador las complete el color de la figura va a cambiar. Si es el jugador 1 se pinta azul, si es el jugador 2 se pinta rojo. Ademas en esta clase se dibujan las lineas con su ajuste para que coincidan en el medio de los puntos.

# IV. Descripción detallada de estructuras de datos:

## Nodo:
La clase nodo cuenta con un constructor que permite crear nodos con el valor que se le ingrese, ademas cada nodo tiene un puntero para hacer referencia a otro o a null.

## Lista simple:
La clase ListaSimple tiene un atributo de tipo nodo que marca el inicio de la lista, ademas tiene un atributo de tipo entero para medir el tamaño de la lista. Esta clase cuenta con los métodos para agregar y eliminar nodos de la lista, ademas tiene métodos para obtener el valor que contienen los nodos.

# V. Diagrama de Componentes
![](https://cdn1.savepice.ru/uploads/2018/10/1/9969ae24149253b30d097adef9e6c9de-full.jpg)



# VI. Bibliografía
ProgrammingKnowledge,director.JavaFx Tutorial For Beginners 4 - How to Use Lambda Expressions to Handle Events. YouTube, YouTube, 21 Oct. 2015, www.youtube.com/watch?v=57zkzBE0g48.

ProjectRin, director. JavaFX Tutorial part8 How to Use Image. YouTube, YouTube, 2 June 2016, www.youtube.com/watch?v=F8bY18QAj6U

ProgrammingKnowledge. “JavaFx Tutorial For Beginners 6 - Events with JavaFX Scene Builder.” YouTube, YouTube, 26 Oct. 2015, www.youtube.com/watch?v=cgv63JD7pfc.

Oracle. (2018, June 23). JPanel (Java Platform SE 7 ). Recuperado de https://docs.oracle.com/javase/7/docs/api/javax/swing/JPanel.html

Oracle.(2018, June 23). Component (Java Platform SE 7 ). Recuperado de  https://docs.oracle.com/javase/7/docs/api/java/awt/Component.html

[thenewboston]. (2009, Octubre 30). Java Programming Tutorial - 84 - Drawing Graphics [Video file]. Recuperado de: https://www.youtube.com/watch?v=2l5-5PMUc5Y&t=11s

Oracle. (2018, June 23). Package javax.swing. Recuperado de  https://docs.oracle.com/javase/7/docs/api/javax/swing/package-summary.html

Oracle. (2018, June 23). Area (Java Platform SE 7 ). Recuperado de  https://docs.oracle.com/javase/7/docs/api/java/awt/geom/Area.html

Oracle. (2018, June 23). Polygon (Java Platform SE 7 ). Recuperado de  https://docs.oracle.com/javase/7/docs/api/java/awt/Polygon.html

[PlayStation Authority]. (2015, Noviembre 8). Use Ellipse, Polygon, and Polyline in JavaFX 2.5 Graphics [Video file]. Recuperado de: 
https://www.youtube.com/watch?v=PGX3s6lMsRA

[Ram Alapure]. (2015, Noviembre 9). JavaFX 8 Tutorial 2 - Drawing Line and Quadcurve[Video file]. Recuperado de: 
https://www.youtube.com/watch?v=sI1PwpacYK0

Java2s.com. (2018). Creates a polygon. [online] Recuperado de: http://www.java2s.com/Code/Java/JavaFX/Createsapolygon.htm
 [Accesado 19 Sep. 2018].
Tutorialspoint. (n.d.). JavaFX 2D Shapes. Retrieved from https://www.tutorialspoint.com/javafx/javafx_2d_shapes.htm

K. (2015, September 8). Re: Java Swing revalidate() vs repaint() [Web log comment]. Retrieved from https://stackoverflow.com/questions/1097366/java-swing-revalidate-vs-repaint

G,Polet. How does paintComponent work? Retrieved from https://stackoverflow.com/questions/15544549/how-does-paintcomponent-work
