Welcome to the Proyecto-TESTINGBOARD wiki!

META

En este proyecto podemos diferenciar dos objetivos principales.

Uno de los objetivos principales es satisfacer al cliente que en nuestro caso seria la empresa LAYME.

Por otra parte el segundo objetivo será crear en la plataforma Github que podéis ver aquí el documento de nuestro proyecto y ponerlo a disposición de cualquier persona. Así, como a nosotros nos han ayudado proyectos de otras personas, nos gustaría que nuestro proyecto fuera de ayuda para otras personas.

PROCEDIMIENTO MONTAJE

Para comenzar con el procedimiento de montaje hicimos una serie de pruebas de varios teclados matriciales y tras obtener un resultado positivo decidimos implementarle el Arduino. En nuestro caso usamos el Arduino Mega. Una vez que todo estuviese todo unido empezamos con el diseño de nuestra PCB que llevaria el Arduino, resistencias y rastro de pines.

![https://github.com/FranG13/Proyecto-TESTINGBOARD/blob/main/Fotos/Captura%20de%20pantalla%202022-02-15%20093621.png?raw=true](https://github.com/FranG13/Proyecto-TESTINGBOARD/blob/main/Fotos/Captura%20de%20pantalla%202022-02-15%20093621.png?raw=true)

Después, metimos en el programa Circuitcam y imprimimos la placa en el impresor LPKF. En total imprimimos dos placas una para nosotros y otra para el cliente.

Hay que tener en cuenta que estas placas están impresas por las dos caras y  las hemos soldado por las dos caras.

![https://github.com/FranG13/Proyecto-TESTINGBOARD/blob/main/Fotos/PCB%20Proyecto.png?raw=true](https://github.com/FranG13/Proyecto-TESTINGBOARD/blob/main/Fotos/PCB%20Proyecto.png?raw=true)

FUNCIONAMIENTO

El funcionamiento de nuestro proyecto lo dividiremos en varias partes:

En primer lugar, procederemos a comprobar los Leds de cada teclado matricial. Mediante el Arduino Mega y unos cables macho-hembra conectaremos los pines de cada tira de Teclado Matricial a Arduino. Para poder comprobar los Leds hemos utilizado la siguiente programación en Arduino:
[https://github.com/FranG13/Proyecto-TESTINGBOARD/blob/main/Arduino/Comprobaci%C3%B3n%20Leds.ino](https://github.com/FranG13/Proyecto-TESTINGBOARD/blob/main/Arduino/Comprobaci%C3%B3n%20Leds.ino)

En segundo lugar, procederemos a comprobar los diferentes pulsadores de cada teclado Matricial. Haremos el mismo procedimiento que el paso anterior pero esta vez con los pulsadores. Hemos utilizado el siguiente programa para poder comprobarlos:
[https://github.com/FranG13/Proyecto-TESTINGBOARD/blob/main/Arduino/Primer%20Programa%20Pulsadores.ino](https://github.com/FranG13/Proyecto-TESTINGBOARD/blob/main/Arduino/Primer%20Programa%20Pulsadores.ino)

En tercer lugar, hay que recalcar que a parte del programa Arduino hemos utilizado Processing. Lo que queremos conseguir con Processing es que cada vez que se haya pulsado una tecla en cualquier teclado Matricial aparezca en una pantalla. Esta tecla puede aparecer en la forma de rectangulo y haremos lo mismo cuando se enciendan los Leds del teclado, una vez se enciendan que nos aparezca un circulo en la pantalla. Y una vez haga estas dos comprobaciones nos aparezca en pantalla un OK.

MATERIALES

Hemos usado varios materiales para poder realizar el proyecto:

https://docs.google.com/spreadsheets/d/1bzvRAUErO1g9ETnqPWF4pQeHh1hCSyPV_rlebFx4THE/edit?usp=sharing

Processing

¿Qué es Processing?

Processing es un dialecto de Java que fue diseñado para el desarrollo del arte gráfico, para las animaciones y aplicaciones gráficas de todo tipo. Desarrollado por artistas y para artistas. Es un software basado en Java y por lo tanto, multiplataforma.

Hemos utilizado Processing para poder visualizar cuando es pulsada una tecla en el Teclado Matricial o se enciende un Led. Para esto utilizamos el siguiente programa:

[https://github.com/FranG13/Proyecto-TESTINGBOARD/blob/main/Processing/botones.pde](https://github.com/FranG13/Proyecto-TESTINGBOARD/blob/main/Processing/botones.pde)


PRESUPUESTO

![https://github.com/FranG13/Proyecto-TESTINGBOARD/blob/main/Fotos/Presupuesto%20Proyecto.png?raw=true](https://github.com/FranG13/Proyecto-TESTINGBOARD/blob/main/Fotos/Presupuesto%20Proyecto.png?raw=true)

CONCLUSIONES

Las conclusiones que hemos obtenido del reto han sido que hemos aprendido mucho sobre este reto y aunque nos haya en ocasiones sacarlo adelante nos hemos esforzado mucho y lo hemos llevado adelante.

