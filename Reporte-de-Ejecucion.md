# Reporte de Ejecucion


## Ejecucion 1

Ejecucion no exitosa. Mas adelante se explica como se soluciono.

[Traza de la consola](https://github.com/jarias915/miso4208Taller8/blob/master/Repositorio/TrazaEjecucion1.txt)

Al no poder ejecutar bien esta ejecucion se monitoreo la instancia en AWS pero no se encontro ningun reporte anormal en la instancia.

![traza](https://github.com/jarias915/miso4208Taller8/blob/master/Repositorio/TrazaEjecucion1AWSConsole.jpg)


## Ejecucion 2

Ejecucion no exitosa. Mas adelante se explica como se soluciono.

[Traza de la consola](https://github.com/jarias915/miso4208Taller8/blob/master/Repositorio/TrazaEjecucion2.txt)

Al no poder ejecutar bien esta ejecucion se monitoreo la instancia en AWS pero no se encontro ningun reporte anormal en la instancia.

![traza](https://github.com/jarias915/miso4208Taller8/blob/master/Repositorio/TrazaEjecucion2AWSConsole.jpg)


## Notas Ejecuciones 1 y 2

Las ejecuciones 1 y 2 no fueron exitosas, se obtuvieron excepciones de envio del correo y tambien de que el Jetty Server no pudo inicializarse correctamente, fue necesario tomar las siguientes acciones.

1-- En el archivo simianarmy.properties fue necesario usar la siguiente linea ya que no se estaban enviando los correos de notificacion correctamente:

Region override for Amazon Simple Email Service Client

simianarmy.aws.email.region=us-west-2

2-- IIS - Team Foundation Server. TFS estaba en el puerto 8080 por lo que toca hacer stop al servidor de IIS o cambiar el binding del TFS a otro puerto diferente ya que el servidor Jetty usa este puerto y genera excepcion de que no puede arrancar el jetty server:

failed SelectChannelConnector@0.0.0.0:8080: java.net.BindException: Address already in use: bind

failed Server@236f3885: java.net.BindException: Address already in use: bind

:jettyRun FAILED

Despues de hechas estas correcciones ya se pudieron ejecutar los Monkeys.


## Ejecucion 3

[Traza de la consola](https://github.com/jarias915/miso4208Taller8/blob/master/Repositorio/TrazaEjecucion3.txt)

Monitoreo de la instancia en AWS:

![traza](https://github.com/jarias915/miso4208Taller8/blob/master/Repositorio/TrazaEjecucion2-3AWSInstance.jpg)

Resultados de la consola API REST:

![traza](https://github.com/jarias915/miso4208Taller8/blob/master/Repositorio/TrazaEjecucion3AWSConsoleAPIRest.jpg)

Correo de notificacion del Conformity Monkey:

![traza](https://github.com/jarias915/miso4208Taller8/blob/master/Repositorio/TrazaEjecucion3AWSEmailConformityMonkey.jpg)

Correo de notificacion del Janitor Monkey:

![traza](https://github.com/jarias915/miso4208Taller8/blob/master/Repositorio/TrazaEjecucion3AWSEmailJanitorMonkey.jpg)


## Ejecucion 4

[Traza de la consola](https://github.com/jarias915/miso4208Taller8/blob/master/Repositorio/TrazaEjecucion4.txt)

Resultados de la consola API REST:

![traza](https://github.com/jarias915/miso4208Taller8/blob/master/Repositorio/TrazaEjecucion4AWSConsoleAPIRest.jpg)

Correo de notificacion del Conformity Monkey:

![traza](https://github.com/jarias915/miso4208Taller8/blob/master/Repositorio/TrazaEjecucion4AWSEmailConformityMonkey.jpg)

Correo de notificacion del Janitor Monkey:

![traza](https://github.com/jarias915/miso4208Taller8/blob/master/Repositorio/TrazaEjecucion4AWSEmailJanitorMonkey.jpg)


## Ejecucion 5

[Traza de la consola](https://github.com/jarias915/miso4208Taller8/blob/master/Repositorio/TrazaEjecucion5.txt)

Resultados de la consola API REST:

![traza](https://github.com/jarias915/miso4208Taller8/blob/master/Repositorio/TrazaEjecucion5AWSConsoleAPIRest.jpg)

Correo de notificacion del Conformity Monkey:

![traza](https://github.com/jarias915/miso4208Taller8/blob/master/Repositorio/TrazaEjecucion5AWSEmailConformityMonkey.jpg)

Correo de notificacion del Janitor Monkey:

![traza](https://github.com/jarias915/miso4208Taller8/blob/master/Repositorio/TrazaEjecucion5AWSEmailJanitorMonkey.jpg)

Monitoreo de la instancia en AWS:

![traza](https://github.com/jarias915/miso4208Taller8/blob/master/Repositorio/TrazaEjecucion5AWSInstance.jpg)


## Ejecucion 6

[Traza de la consola](https://github.com/jarias915/miso4208Taller8/blob/master/Repositorio/TrazaEjecucion6.txt)

Resultados de la consola API REST:

![traza](https://github.com/jarias915/miso4208Taller8/blob/master/Repositorio/TrazaEjecucion6AWSConsoleAPIRest.jpg)

Correo de notificacion del Conformity Monkey:

![traza](https://github.com/jarias915/miso4208Taller8/blob/master/Repositorio/TrazaEjecucion6AWSEmailConformityMonkey.jpg)

Correo de notificacion del Janitor Monkey:

![traza](https://github.com/jarias915/miso4208Taller8/blob/master/Repositorio/TrazaEjecucion6AWSEmailJanitorMonkey.jpg)

Monitoreo de la instancia en AWS:

![traza](https://github.com/jarias915/miso4208Taller8/blob/master/Repositorio/TrazaEjecucion6AWSInstanceDescription.jpg)

Monitoreo de la instancia en AWS:

![traza](https://github.com/jarias915/miso4208Taller8/blob/master/Repositorio/TrazaEjecucion6AWSInstanceMonitoring.jpg)

Monitoreo de la instancia en AWS:

![traza](https://github.com/jarias915/miso4208Taller8/blob/master/Repositorio/TrazaEjecucion6AWSInstanceStatusChecks.jpg)

Monitoreo de la instancia en AWS:

![traza](https://github.com/jarias915/miso4208Taller8/blob/master/Repositorio/TrazaEjecucion6AWSInstanceTags.jpg)


## Ejecucion 7

Esta ejecucion se dejo correr por casi 14 horas.

[Traza de la consola](https://github.com/jarias915/miso4208Taller8/blob/master/Repositorio/TrazaEjecucion7.txt)

Resultados de la consola API REST:

![traza](https://github.com/jarias915/miso4208Taller8/blob/master/Repositorio/TrazaEjecucion7AWSConsoleAPIRest(1).jpg)

![traza](https://github.com/jarias915/miso4208Taller8/blob/master/Repositorio/TrazaEjecucion7AWSConsoleAPIRest(2).jpg)

![traza](https://github.com/jarias915/miso4208Taller8/blob/master/Repositorio/TrazaEjecucion7AWSConsoleAPIRest(3).jpg)

![traza](https://github.com/jarias915/miso4208Taller8/blob/master/Repositorio/TrazaEjecucion7AWSConsoleAPIRest(4).jpg)

Correo de notificacion del Conformity Monkey, en total se recibieron 14 correos de este Monkey, no se adjuntan todos los correos ya que al revisarlos todos el contenido era el mismo que se presenta a continuacion:

![traza](https://github.com/jarias915/miso4208Taller8/blob/master/Repositorio/TrazaEjecucion7AWSEmailConformityMonkey01.jpg)

Correo de notificacion del Janitor Monkey, en total se recibieron 13 correos de este Monkey, no se adjuntan todos los correos ya que al revisarlos todos el contenido era el mismo que se presenta a continuacion:

![traza](https://github.com/jarias915/miso4208Taller8/blob/master/Repositorio/TrazaEjecucion7AWSEmailJanitorMonkey01.jpg)

Monitoreo de la instancia en AWS:

![traza](https://github.com/jarias915/miso4208Taller8/blob/master/Repositorio/TrazaEjecucion7AWSInstance.jpg)


## Ejecucion 8

Esta ejecucion se dejo correr por casi 16 horas.

Para esta ejecucion se cambiaron las propiedades del archivo chaos properties para probar todas las estrategias de ataque del Chaos Monkey:

- Strategies - JC before it was only the first one set to true and the rest to false

simianarmy.chaos.shutdowninstance.enabled = true

simianarmy.chaos.blockallnetworktraffic.enabled = true

simianarmy.chaos.burncpu.enabled = true

simianarmy.chaos.killprocesses.enabled = true

simianarmy.chaos.nullroute.enabled = true

simianarmy.chaos.failec2.enabled = true

simianarmy.chaos.faildns.enabled = true

simianarmy.chaos.faildynamodb.enabled = true

simianarmy.chaos.fails3.enabled = true

simianarmy.chaos.networkcorruption.enabled = true

simianarmy.chaos.networklatency.enabled = true

simianarmy.chaos.networkloss.enabled = true

[Traza de la consola](https://github.com/jarias915/miso4208Taller8/blob/master/Repositorio/TrazaEjecucion8.txt)

Correo de notificacion del Conformity Monkey, en total se recibieron 16 correos de este Monkey, no se adjuntan todos los correos ya que al revisarlos todos el contenido era el mismo que se presenta a continuacion:

![traza](https://github.com/jarias915/miso4208Taller8/blob/master/Repositorio/TrazaEjecucion8AWSEmailConformityMonkey.jpg)

Correo de notificacion del Janitor Monkey, en total se recibieron 16 correos de este Monkey, no se adjuntan todos los correos ya que al revisarlos todos el contenido era el mismo que se presenta a continuacion:

![traza](https://github.com/jarias915/miso4208Taller8/blob/master/Repositorio/TrazaEjecucion8AWSEmailJanitorMonkey.jpg)

