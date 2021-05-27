Consulta Threads & Actor Model

Link de la explicación en video: https://drive.google.com/file/d/1jxXk9djDAALjY1I6Dp5YlLmTxgcThEVT/view?usp=sharing

# Programación Concurrente

Uno de los aspectos elementales en los que nos enfocaremos en este proyecto, son algunos de los modelos de concurrencia que podemos encontrar, tales como lo son el modelo basado en hilos y el modelo basado en actores, mientras que, para la parte práctica y de análisis de código utilizaremos el lenguaje de programación Java, para así poder representar de mejor forma la sintaxis de los modelos anteriormente dichos.

## Modelo basado en Hilos

En Java para poder trabajar con hilos tenemos dos opciones igual de validas:

- Crear una clase que herede de la clase Thread

- Crear una clase que implemente la interfaz Runnable

La diferencia entre implementar el uno o el otro, no solamente radica en la forma de invocar al hilo, sino que también en lo que pasa internamente, en el caso de heredar de la clase Thread para todos los hilos que creemos se creará un objeto único y el hilo se asociará a él, mientras que, si implementamos Runnable, cada hilo que creemos compartirá el mismo objeto. Debido a esto en el caso de usar Thread usaremos más memoria pues se creará un objeto por cada hilo que generemos, otra diferencia clave que le da la ventaja a Runnable es que debido a que Java no soporta la herencia múltiple, en el caso de heredar de Thread, la clase que estemos usando ya no podrá heredar de alguna otra clase, cosa que si nos permitiese si implementáramos Runnable debido a que esta es una interfaz. (GeeksforGeeks, 2017)

### Forma de trabajar con Thread
Primero creamos una clase que herede la clase Thread junto de los atributos que se vaya a usar,  en el caso de necesitar un constructor,  se lo crea. Además es necesario sobrescribir el método "run" que contendrá todo la lógica que realizara el hilo.

public class EjemploThread extends Thread{ 
	private int idProceso; 
	
	public ExjemploThread(int id){ 
		this.idProceso = id; 
	}

	@Override
	public void run(){
		System.out.println("Hola, hilo número " + this.idProcess);
	}
}

Para poder invocar al hilo desde la clase principal se lo hace de la siguiente manera, primero instanciamos un objeto de la clase en la que se encuentre el hilo, luego de esto para iniciar el proceso solamente llamamos al metodo "start".
 
 publicstaticvoidmain(String[] args){
	 ExampleThread hilo = new ExampleThread(1);
	 ExampleThread hilo2 = new ExampleThread(2);
	 hilo.start();
	 hilo2.start();
 }
 

### Forma de trabajar con Runnable
En este caso creamos una clase que implemente Runnable, declaramos los atributos que vayamos a necesitar, declaramos un constructor en el caso de que lo necesitemos y creamos un método que sobrescribirá al método "run". 

public class EjemploRunnable implements Runnable{ 
	privateint id Proceso; 
	
	public EjemploRunnable(int id){ 
		this.idProceso = id; 
	}
	
	@Override  
	public void run(){ 
		System.out.println("Hola, hilo número " + this.idProceso); 
	}
}

Para poder invocar al hilo desde la clase principal primero declaramos una instancia de la clase en la que se encuentra el hilo, luego declaramos una instancia de un Thread al que le pasaremos como parametro la instancia de la clase que creamos anteriormente, finalmente para ejecutar el hilo hacemos uso del método "start".
 
 public static void main(String[] args){
	 ExampleThread objeto = new EjemploRunnable(1);
	 ExampleThread objeto2 = new EjemploRunnable(2);
	 Thead hilo = new Thread(objeto);
	 Thead hilo2 = new Thread(objeto2);
	 hilo.start();
	 hilo2.start();
 }
 
 # Modelo basado en actores
El modelo basado en actores tiene el mismo fin que el basado en hilos, diseñar sistemas basados en concurrencia.
Este sistema se basa en pequeños grupos de actores, que se envían mensajes entre si, y se comportan de una manera establecida ante la recepción de cada uno, los actores pueden crear otros actores y supervisar su funcionamiento, esto sirve para delegar tareas. (Sena, 2018)

Un actor tiene un **estado y un comportamiento**

## Propiedades de los actores:

 - Los actores se comunican entre mensajes
 
 - Un actor en relación al mensaje que recibe se comporta (Sena, 2018):
	 1. Cambiando su estado o comportamiento  
	 2. Creando un número infinito de actores hijos
	 3. Enviando mensajes a otros actores


Por lo general un sistema de actores está conformado por 3 elementos:

 - **Mensajes**: asincrónicos y contienen cualquier tipo de información 
 - **Buzón**: lugar en el que se almacenan los mensajes para el Actor, con la información para procesar (Onsurbe, 2021)
 - **Actor**: proceso, que se encarga de realizar una acción según el mensaje que recibe (Onsurbe, 2021)

Un actor realiza estás actividades generalmente (Onsurbe, 2021):

-   Almacena información
-   Procesa información
-   Recibe mensajes de otros actores
-   Envía mensajes a otros actores
-   Crea nuevos actores

## Ventajas del uso de actores:

 - Permiten abordar la tolerancia a fallos usando el patrón reactivo para el manejo de fallos.
 - El procesamiento se desarrolla dentro del actor
  - Es considerado una buena solución para los microservicios, programación reactiva, event sourcing, domain driven design y especialmente gracias a Spark y el Big Data.
 - Estado del actor está aislado, es decir nunca será expuesto a mundo exterior. Este 		dato nos puede resultar interesante cuando estamos trabajando con aplicaciones ampliamente concurrentes, ya que no permitimos que los actores no puedan ver ni modificar el estado de otro actor (Onsurbe, 2021)


## Referencias:

Onsurbe, J. (2021, 9 marzo). ¿Qué son los sistemas de actores? Una breve aproximación. BBVA Next Technologies. https://www.bbvanexttechnologies.com/blogs/que-son-los-sistemas-de-actores-una-breve-aproximacion/

Sena, M. (2018, 18 junio). Modelo de Actores con Akka - TechWo. Medium. https://medium.com/techwomenc/modelo-de-actores-con-akka-225c28a4dff4

GeeksforGeeks. (04 de 10 de 2017). Obtenido de Implement Runnable vs Extend Thread in Java: https://www.geeksforgeeks.org/implement-runnable-vs-extend-thread-in-java/
