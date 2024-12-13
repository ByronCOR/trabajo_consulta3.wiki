
## Realice una consulta sobre la programación reactiva 
La programación reactiva es una paradigma enfocado en le trabajo con flujos de datos finitos o infinitos de manera asíncrona. su concepción y evolución ha ido ligada a la publicación de manifiesto reactivo
### Manifiesto Reactivo: 
es un documento que describe o establece la bases de los Sistema reactivos los cuales deben ser:
### Responsivos:
Aseguran la calidad cumpliendo con rapidez y consistencia los tiempos de respuesta establecidos es decir que que siempre responden en tiempo real a  eventoso cambios en los flujos de datos.
### Resilientes: 
Mantener o seguir respondiendo incluso al enfrentarse situaciones de errores o fallas esto puede ser logrado incluyendo operadores para manejas errores y garantizar la continuidad del sistema.
### Elasticos:
Se mantienen responsivos incluso ante aumentos en la carga de trabajo, se adapta dinamicmanete a la carga mediante el uso de flujos controlados y procesamiento basado en demanda(backpressure).
### Orientados a mensajes: 
Minimizan el acoplamiento entre componentes al establecer interacciones basadas en le intercambio de mensajes de manera asíncrona.
### Patrón Observer.
Es un mecanismo que permite observar los cambios en un objeto y notificar a los observadores , este patron es fundamental par que los eventos se realicen de forma asincrona y los observadores puedan procesarlo sus componentes son:
* **IObservable:** Interface que deben de implementar todos los objetso que quieren ser observados, en ella se definen los metodos minimos  que se deben implementar 
* **Concrete Observable :** Clase que desea ser observada,esta implementa IObservable y debe implementar sus métodos. 
* **IObserver:** Interfaces que deben implementar todos los objetos que desean observar los cambios de IObservable. 
* **ConcreteObserver:** Clase concreta que está atenta de los cambios de IObserver, esta clase hereda de IObserver y debe de implementar sus métodos.

### Ventajas
Mejora la escalabilidad: La programación reactiva aprovecha los recursos de forma eficiente y puede escalar fácilmente para manejar un gran número de solicitudes.
Alta disponibilidad: La programación reactiva se diseña para asegurar que los sistemas estén disponibles durante los períodos de alta demanda.
Mejora la eficiencia: La programación reactiva se diseña de tal manera que no se desperdicien recursos. Esto mejora la eficiencia y reduce los costos de computación.
Simplifica la programación de aplicaciones concurrentes: La programación reactiva simplifica la creación de aplicaciones concurrentes, lo que permite a los desarrolladores centrarse en la lógica de negocios en lugar de administrar los hilos.
Mejora el rendimiento: La programación reactiva se diseña para minimizar el tiempo de respuesta y mejorar el rendimiento de la aplicación. Esto permite que la aplicación responda rápidamente a las solicitudes del usuario. 

### Desventajas 
Complejidad elevada: Requiere un conocimiento más profundo, lo que dificulta la implementación y el diagnóstico de errores.
Curva de aprendizaje pronunciada: Los desarrolladores necesitan más tiempo para dominar los conceptos antes de aplicarlos efectivamente.
* Soporte limitado: Por ser relativamente nueva, tiene menos documentación y recursos disponibles en comparación con enfoques más tradicionales.


// Programación Reactiva en Scala

// **Akka Streams**
// Descripción: Parte de la plataforma Akka, diseñada para manejar flujos de datos reactivos con backpressure.
// Características:
// - Manejo eficiente de flujos concurrentes.
// - Implementa el estándar Reactive Streams.
// - Backpressure integrado.
import akka.actor.ActorSystem
import akka.stream.scaladsl.{Source, Sink}

implicit val system = ActorSystem("AkkaStreamsSystem")

Source(1 to 10)
  .map(_ * 2)           // Transforma cada elemento multiplicándolo por 2
  .filter(_ % 3 == 0)   // Filtra los elementos divisibles por 3
  .runWith(Sink.foreach(println)) // Imprime 6, 12, 18

// **Monix**
// Descripción: Una biblioteca funcional para programación reactiva, con soporte para flujos asíncronos (Observable) y tareas (Task).
// Características:
// - Flujos concurrentes con backpressure.
// - Integración con estructuras funcionales como Task.
import monix.eval.Task
import monix.execution.Scheduler.Implicits.global

val task = Task { println("Hola, Monix!") } // Define una tarea que imprime un mensaje
task.runToFuture // Ejecuta la tarea

// **Play Framework**
// Descripción: Un framework web que utiliza programación reactiva para manejar solicitudes no bloqueantes.
// Características:
// - Diseño orientado a eventos y backpressure.
// - Ideal para aplicaciones web reactivas.
import play.api.mvc._
import scala.concurrent.Future

class HomeController extends Controller {
  def index: Action[AnyContent] = Action.async {
    Future.successful(Ok("Hola, Mundo Reactivo!")) // Responde de forma asíncrona
  }
}

// **Reactive Streams**
// Descripción: Un estándar para manejar flujos de datos reactivos con backpressure.
// Características:
// - Define interfaces para Publisher, Subscriber, Processor.
// - Interoperable con frameworks como Akka Streams y Monix.

// Operadores de Programación Reactiva

// Operador `map` - Transformación
// Descripción: Aplica una función a cada elemento del flujo.
Source(1 to 10)
  .map(_ * 2) // Multiplica cada elemento por 2
  .runWith(Sink.foreach(println)) // Imprime los resultados

import monix.reactive.Observable

Observable.range(1, 10)
  .map(_ * 2) // Multiplica cada elemento por 2
  .foreachL(println) // Imprime los resultados
  .runToFuture

// Operador `filter` - Filtrado
// Descripción: Excluye elementos que no cumplan con una condición.
Source(1 to 10)
  .filter(_ % 2 == 0) // Solo permite los números pares
  .runWith(Sink.foreach(println))

Observable.range(1, 10)
  .filter(_ % 2 == 0) // Solo permite los números pares
  .foreachL(println) // Imprime los resultados
  .runToFuture

// Operador `fold` - Acumulación
// Descripción: Reduce los elementos del flujo a un único valor.
Source(1 to 10)
  .runFold(0)(_ + _) // Suma todos los números del rango
  .foreach(println)

Observable.range(1, 10)
  .foldLeftL(0)(_ + _) // Suma todos los números del rango
  .runToFuture.foreach(println)

// Operador `merge` - Combinación
// Descripción: Combina múltiples flujos en uno solo.
import akka.stream.scaladsl.Merge

val source1 = Source(1 to 5)
val source2 = Source(6 to 10)
source1.merge(source2) // Combina dos flujos
  .runWith(Sink.foreach(println))

val obs1 = Observable.range(1, 5)
val obs2 = Observable.range(6, 10)
obs1.merge(obs2) // Combina dos flujos
  .foreachL(println)
  .runToFuture

// Operador `throttle` - Control de velocidad
// Descripción: Limita la velocidad de emisión de datos.
import scala.concurrent.duration._

Source(1 to 100)
  .throttle(10, 1.second) // Permite procesar 10 elementos por segundo
  .runWith(Sink.foreach(println))


* frameworks reactivos 
* operadores


