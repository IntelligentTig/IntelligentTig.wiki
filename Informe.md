# INTELLIGENT TIG
### Proyecto creado por Manuel Pesantez y Ander Irizabal.

## 1 INTRODUCCIÓN 

En este proyecto consiste crear una herramienta de aprendizaje de TIG. La TIG es un proceso de soldadura de arco eléctrico, el objetivo principal es que los alumnos cuando se están iniciando en la soldadura aprendan a trabajar con ella y además no desechen tanto material en vano y  no exponer a alumnos sin experiencia a riesgos.
  
## 2 REQUERIMIENTOS
Su función principal será de aprender a trabajar con ella sin soldar. Esta compuesta de dos sensores uno sera el que nos proporcionara la información de los grados donde nos los mostrará en un display y mediante un WRGB, el otro seria el de  distancia el cual nos indicara la distancia adecuada para soldar que nos lo mostrará mediante leds.

## 3 ESPECIFICACIONES 
### Esquema  

![](https://raw.githubusercontent.com/IntelligentTig/IntelligentTig/master/imagenes/esquema.jpg)


### Arduino Nano
La placa Arduino Nano es una placa de prueba pequeña y completa basada en ATmega328.Solo carece de jack de alimentación DC y funciona con un cable Mini-B USB en lugar de uno estándar.
En nuestro proyecto es el que controla nuestra herramienta. El cual está situado dentro de una caja para protegerlo y ocultarlo.

![](https://raw.githubusercontent.com/IntelligentTig/IntelligentTig/master/imagenes/arduino.jpg)

**Caracteristicas:**

![](https://raw.githubusercontent.com/IntelligentTig/IntelligentTig/master/imagenes/nano.jpg)

### Giroscopio
EL MPU6050 es una unidad de medición inercial o IMU de 6 grados de libertad pues combina un acelerómetro de 3 ejes y un giroscopio de 3 ejes. Nosotros lo utilizaremos para saber en qué grados se mueve nuestra herramienta al instante en una pantalla que añadiremos.
![](https://raw.githubusercontent.com/IntelligentTig/IntelligentTig/master/imagenes/giroescopio.jpg)

CONEXIONES ENTRE ARDUINO Y MPU6050

![](https://github.com/IntelligentTig/IntelligentTig/blob/master/imagenes/conexion%20giroscopio.jpg)


### Sensor de distancia
VL53LOX:  es un dispositivo que permite medir la distancia con una alta precisión.Nosotros mediante arduino programaremos unos rangos, de los cuales nos dirán si están a una distancia correcta o no.

![](https://raw.githubusercontent.com/IntelligentTig/IntelligentTig/master/imagenes/distancia.jpg)

### Pantalla Oled
Pantalla LCD OLED de 0.96 pulgadas que será la encargada de displayar los datos de nuestro giroscopio al instante para que
podamos visualizarlo.

![](https://github.com/IntelligentTig/IntelligentTig/blob/master/imagenes/OLED.jpg)



### WRGB
El led RGB (Red, Green, Blue) es un led que combina estos tres colores para formar más de 16 millones de tonos de luz. De esta forma, dependiendo de la tonalidad pasada como parámetro, podemos emitir un colo de luz u otro.

Los colores del Led RGB vienen representados con números comprendidos entre el valor 0 y el valor 255. De esta forma, para componer el color rojo pondríamos el valor máximo del rojo y el valor mínimo de los otros colores, es decir, el rojo equivale a "R=255; G=0; B=0".

Nosotros lo utilizaremos para saber en qué grados esta nuestra herramienta, es decir, como una especie de memoria, ya que según en el ángulo que esté la tig varia el color del RGB, para ello nos guiaremos con la rueda de newton.

![](https://github.com/IntelligentTig/IntelligentTig/blob/master/imagenes/RGB.jpg)
 ![](https://github.com/IntelligentTig/IntelligentTig/blob/master/imagenes/rueda%20newton.jpg)

CONEXIONES ARDUINO Y WRGB

![](https://github.com/IntelligentTig/IntelligentTig/blob/master/imagenes/DATARGB.jpg) 

### Chasis
El chasis seria una replica exacta de la herramienta original para simular que estamos cogiendo la misma herramienta. Nuestra réplica es de PLA hecha en la impresora 3D.

![](https://github.com/IntelligentTig/IntelligentTig/blob/master/imagenes/chasis.jpg)



 

 



## Puesto a punto y ajustes
## Listado de Materiales
## Presupuesto
## Conclusiones
## Referencias
Las librerías con los programas de ejemplo los he obtenido de los siguientes enlaces:

https://www.luisllamas.es/conectar-arduino-a-una-pantalla-oled-de-0-96/

https://github.com/ElektronikaDonBosco/Inclinometro

**3D**
La pagina donde hemos buscado partes, para completar el chasis.

https://www.thingiverse.com/

     



