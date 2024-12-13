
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
Soporte limitado: Por ser relativamente nueva, tiene menos documentación y recursos disponibles en comparación con enfoques más tradicionales.

* frameworks reactivos 
* operadores


