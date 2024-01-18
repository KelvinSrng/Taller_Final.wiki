```
import akka.actor.ActorSystem
import akka.stream.scaladsl.Source

object ProgramacionReactiva {

  def main(args: Array[String]): Unit = {

    implicit val system = ActorSystem("reactive-system")

    val source = Source(1 to 20)

    source.map(number => {
        println(s"Procesando $number")
        number
      })
      .filter(num => num % 2 == 0)
      .runForeach(num => println(s"Número par $num"))

    system.terminate()
  }

}
```