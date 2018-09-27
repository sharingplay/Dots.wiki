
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


# **II. Planificacion y administracion del proyecto:**

## Historias de usuario:

### Jugador
Yo como jugador quiero poder unir 2 puntos de la matriz por turno para tratar de crear figuras.
Yo como jugador quiero ganar puntos de acuerdo a la cantidad y la figura geométrica que complete en mi turno.
Yo como jugador quiero que al completar una figura, no se puedan utilizar los segmentos de esta para formar otra.
Yo como jugador quiero poder jugar en linea con otra persona.

## Tareas
### Yo como jugador quiero poder unir 2 puntos de la matriz por turno para tratar de crear figuras:
    Unir puntos
    Validar figuras
    Crear malla del juego

### Yo como jugador quiero ganar puntos de acuerdo a la cantidad y la figura geométrica que complete en mi turno:
    Obtener puntaje
### Yo como jugador quiero que al completar una figura, no se puedan utilizar los segmentos de esta para formar otra:
    Bloquear segmento
    Asignar figura a jugador

### Yo como jugador quiero poder jugar en linea con otra persona:
    Jugar en linea
    Crear server
    Crear cliente
    Comunicar cliente y server



## Asignación de Tareas por miembro de grupo
### Mario: 
           Hacer una malla de puntos donde el cliente pueda jugar y dibujar.
           Hacer que el cliente pueda unir dos puntos distintos para poder formar una línea.
          Hacer funciones que validen si las líneas hechas por el usuario forman una figura válida.
### Wajib: 
	Obtener el puntaje del jugador que completa el dibujo de acuerdo a la cantidad de segmentos de este.
        Bloquear un segmento para que ya no se pueda utilizar si el otro jugador ya la utilizó.
        Asignar la figura creada a una lista de figuras existentes para poder validar las demás.
### Gretchell: 
	Crear el servidor en el cual va a estar la lógica del juego.
	Crear el cliente, el cual recibe los movimientos del jugador y dibuja la malla de puntos.
	Crear los sockets para la comunicación entre el cliente y el servidor para poder jugar en linea.


## **Lista de features e historias de usuario:**

## Unir Puntos:
### Tiempo: 
       8 horas
### Usuario:
    Jugador
### Importancia:
    Alta
### Frecuencia:
    Elevada
### Descripción: 
    Yo como jugador quiero poder unir 2 puntos de la matriz por turno para tratar de crear figuras


## Puntaje
### Tiempo: 
    5 horas
### Usuario:
    Jugador
### Importancia:
    Alta
### Frecuencia:
    Elevada
### Descripción:  
    Yo como jugador quiero obtener puntos de acuerdo a la figura geométrica que forme.

## En línea
### Tiempo: 
    8 horas
### Usuario:
    Jugador
### Importancia:
    Media
### Frecuencia:
    Elevada
### Descripción:  
    Yo como jugador quiero poder jugar en linea con otra persona para que el juego sea entretenido.

## Validar
### Tiempo: 
    6 horas
### Usuario:
    Jugador
### Importancia:
    Alta
### Frecuencia:
   Elevada
### Descripción: 
    Yo como jugador quiero que al crear una figura, nadie pueda crear más figuras dentro de la mía.

## Cola
### Tiempo: 
    4 horas
### Usuario:
    Jugador
### Importancia:
    Media
### Frecuencia:
    Elevada
### Descripción:  
    Yo como jugador quiero que se me ingrese a una cola de espera para iniciar el juego con alguien en línea

## Finalización
### Tiempo: 
    4 horas
### Usuario:
    Jugador
### Importancia:
    Media
### Frecuencia:
    Elevada
### Descripción:  
    Yo como jugador quiero que se detecté si gané o perdí una partida cuando ya no hay más posibles combinaciones.
# Minimal System Span:
Los mínimos requerimientos para que funcione el juego, es una interfaz multijugador, que se conecten a un servidor donde se encuentre toda la lógica y los jugadores puedan unir puntos y realizar al menos cuadrados de figura geométrica.

El juego debe ser capaz llevar el orden de juego de los jugadores y otorgar el puntaje respectivo a cada figura completada. 


# Plan de iteraciones que agrupen cada bloque de historias de usuario de forma que se vea un desarrollo incremental:
![](https://cdn1.savepice.ru/uploads/2018/9/20/91572083e1c58fed20ec6e6f10a2557c-full.png)


# Diagrama de clases Inicial:


![](https://cdn1.savepice.ru/uploads/2018/9/20/8f73195598fa8ece29c1cb2491cbec2b-full.png)

# Descripción detallada de los algoritmos:
## Punto:
La clase punto tiene como atributos, enteros para hacer referencia a las coordenadas x,y de cada punto. Ademas cada punto tiene una lista simple para guardar la "lista de vecinos", es decir los puntos con los que se comunica.
Entre los métodos utilizados tiene nuevoVecino() que sirve para agregar puntos a la lista de vecinos de otro punto, equals() que se utiliza para verificar si dos puntos son iguales al tener las mismas coordenadas.
## Calculos:
La clase Calculos tiene el método distancia() que sirve para encontrar la distancia entre 2 puntos al ingresarle las coordenadas x,y de cada punto.
También cuenta con el método pitagoras() que sirve para encontrar la distancia máxima permitida para un movimiento que seria formar una diagonal.
## Figuras:
La clase Figuras tiene como función crear polígonos por medio de puntos, estos puntos los recibe constantemente cuando son actualizados en la lista de puntos y los agrega a la lista de puntos que los contiene a todos.




# Bibliografía
ProgrammingKnowledge,director.JavaFx Tutorial For Beginners 4 - How to Use Lambda Expressions to Handle Events. YouTube, YouTube, 21 Oct. 2015, www.youtube.com/watch?v=57zkzBE0g48.

ProjectRin, director. JavaFX Tutorial part8 How to Use Image. YouTube, YouTube, 2 June 2016, www.youtube.com/watch?v=F8bY18QAj6U

ProgrammingKnowledge. “JavaFx Tutorial For Beginners 6 - Events with JavaFX Scene Builder.” YouTube, YouTube, 26 Oct. 2015, www.youtube.com/watch?v=cgv63JD7pfc.

Oracle. (2018, June 23). JPanel (Java Platform SE 7 ). Retrieved from https://docs.oracle.com/javase/7/docs/api/javax/swing/JPanel.html

[thenewboston]. (2009, Octubre 30). Java Programming Tutorial - 84 - Drawing Graphics [Video file]. Recuperado de: https://www.youtube.com/watch?v=2l5-5PMUc5Y&t=11s

Oracle. (2018, June 23). Package javax.swing. Retrieved from https://docs.oracle.com/javase/7/docs/api/javax/swing/package-summary.html

Oracle. (2018, June 23). Area (Java Platform SE 7 ). Retrieved from https://docs.oracle.com/javase/7/docs/api/java/awt/geom/Area.html

Oracle. (2018, June 23). Polygon (Java Platform SE 7 ). Retrieved from https://docs.oracle.com/javase/7/docs/api/java/awt/Polygon.html

[PlayStation Authority]. (2015, Noviembre 8). Use Ellipse, Polygon, and Polyline in JavaFX 2.5 Graphics [Video file]. Recuperado de: 
https://www.youtube.com/watch?v=PGX3s6lMsRA

[Ram Alapure]. (2015, Noviembre 9). JavaFX 8 Tutorial 2 - Drawing Line and Quadcurve[Video file]. Recuperado de: 
https://www.youtube.com/watch?v=sI1PwpacYK0

Java2s.com. (2018). Creates a polygon. [online] Recuperado de: http://www.java2s.com/Code/Java/JavaFX/Createsapolygon.htm
 [Accesado 19 Sep. 2018].
Tutorialspoint. (n.d.). JavaFX 2D Shapes. Retrieved from https://www.tutorialspoint.com/javafx/javafx_2d_shapes.htm

K. (2015, September 8). Re: Java Swing revalidate() vs repaint() [Web log comment]. Retrieved from https://stackoverflow.com/questions/1097366/java-swing-revalidate-vs-repaint
