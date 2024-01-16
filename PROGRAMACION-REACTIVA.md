## PROGRAMACION REACTIVA

La programación reactiva es un paradigma declarativo que le permite responder a los cambios de datos automáticamente, mejorando la eficiencia, la resiliencia y la mantenibilidad de las aplicaciones1. Algunos de los conceptos clave de la programación reactiva son manifiesto creativo, patrón de observador, compensaciones, marco reactivo y operadores12.


### Manifiesto creativo

El manifiesto creativo de la programación reactiva es un conjunto de principios que describen las características y beneficios de este paradigma de programación. Los principios del manifiesto son los siguientes:

Reactividad: Los sistemas reactivos responden a los cambios en los datos de forma rápida y eficiente.
Efectos secundarios limitados: Los sistemas reactivos tienen efectos secundarios limitados, lo que facilita su comprensión y mantenimiento.
Ejecución perezosa: Los sistemas reactivos ejecutan las operaciones solo cuando es necesario, lo que ahorra recursos.
Escalabilidad: Los sistemas reactivos son escalables, lo que les permite manejar grandes cantidades de datos.

### Patrón observer

El patrón observer es un patrón de diseño que permite que un objeto notifique a otros objetos cuando cambia su estado. El patrón observer se utiliza en la programación reactiva para implementar la comunicación entre los componentes de un sistema.

En el patrón observer, un objeto llamado observable tiene un conjunto de objetos llamados observers. Los observers se registran en el observable para recibir notificaciones cuando el observable cambia su estado. Cuando el observable cambia su estado, notifica a todos los observers registrados.

### Ventajas / desventajas

La programación reactiva tiene una serie de ventajas, entre las que se incluyen:

* Respuesta: Los sistemas reactivos responden a los cambios en los datos de forma rápida y eficiente. Esto es importante en aplicaciones que requieren una respuesta inmediata, como aplicaciones de streaming de video o juegos.
* Eficiencia: Los sistemas reactivos tienen efectos secundarios limitados, lo que facilita su comprensión y mantenimiento. Esto también ayuda a mejorar la eficiencia del sistema, ya que se reducen las operaciones innecesarias.
* Ejecución perezosa: Los sistemas reactivos ejecutan las operaciones solo cuando es necesario, lo que ahorra recursos. Esto puede ser importante en aplicaciones que deben ejecutarse en dispositivos con recursos limitados, como dispositivos móviles.
* Escalabilidad: Los sistemas reactivos son escalables, lo que les permite manejar grandes cantidades de datos. Esto es importante en aplicaciones que deben manejar grandes volúmenes de datos, como aplicaciones de análisis de datos o aplicaciones de IoT.
Sin embargo, la programación reactiva también tiene algunas desventajas, entre las que se incluyen:

* Complejidad: La programación reactiva puede ser más compleja que la programación tradicional. Esto se debe a que los desarrolladores deben comprender los conceptos de programación reactiva, como el patrón observer y la ejecución perezosa.
* Consumo de memoria: Los sistemas reactivos pueden consumir más memoria que los sistemas tradicionales. Esto se debe a que los sistemas reactivos deben almacenar los datos que están siendo observados.

### Frameworks reactivos

Hay una serie de frameworks reactivos disponibles para diferentes lenguajes de programación. Algunos de los frameworks reactivos más populares son los siguientes:

RxJava: Un framework reactivo para Java.
Rx.NET: Un framework reactivo para .NET.
RxJS: Un framework reactivo para JavaScript.
Akka: Un framework reactivo para Scala y Java.
Estos frameworks proporcionan una serie de funciones y API que facilitan la implementación de la programación reactiva.

### Operadores

Los operadores son funciones que se utilizan para procesar datos en sistemas reactivos. Los operadores se utilizan para realizar tareas como la filtrado, la transformación y la agrupación de datos.

Algunos de los operadores más comunes son los siguientes:

+ filter: Filtra los datos según una condición.
+ map: Transforma los datos de un tipo a otro.
+ reduce: Reduce los datos a un valor único.
+ concat: Concatena los datos de dos o más secuencias.

Los operadores se pueden utilizar para crear cadenas de procesamiento de datos que permiten implementar la lógica de negocio de forma eficiente y escalable.