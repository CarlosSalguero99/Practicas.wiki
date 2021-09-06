# Práctica #2
## Contador con velocidad variable

### Integrantes:
* Carlos Jesús Salguero Rosales
* Jorge Martínez Hernández
* Laura Patricia Carrasco Molina

## Descripción
Se implementará un sistema basado en el microcontrolador PIC18F4550, el cual realizará un incremento de un contador cada cierto tiempo. Dicho tiempo podrá ser modificado por el usuario mediante el uso de 2 push-buttons lo cuales cada uno aumentará o disminuirá la velocidad del contador. El contador será mostrado en un display de 7 segmentos el cual contara de 9 a 0 y la velocidad seleccionada será representada por 5 leds

### Objetivo
Familiarizarse con el uso y programación de "delays" para generar retrasos en la ejecución de algún sistema.

### Material
* Protoboard

![](https://electronicamade.com/wp-content/uploads/2020/04/Protoboard.jpg)
* PIC18F4550

![](https://uelectronics.com/wp-content/uploads/2019/08/AR1096-PIC18F4550-5.jpg)
* 2 push buttom

![](https://cdn.shopify.com/s/files/1/1040/8806/products/OS-00275_PushButton_Grande_01_700x700.png?v=1619020600)
* Display de 7 segmentos

![](https://cdn.shopify.com/s/files/1/0131/0792/0996/files/display_pinout.png?v=1558662721)
* Resistencia de 1KΩ

![](https://nomada-e.com/store/897-large_default/resistencias-varios-valores-.jpg)
* 5 leds

![](https://uelectronics.com/wp-content/uploads/2017/08/Leds-5-mm-difuso-V1.jpg)

### Desarrollo

1. El sistema contara con 5 velocidades. Las cuales son 10-5-1-0.5-0.1 segundos.
1. Para realizar esto utilizaremos la función NOP (No Operation) y las instrucciones DECFSZ e INCFSZ. Cada instrucción utiliza 4 ciclos de reloj por lo que si utilizamos un cristal de 4MHz cada instrucción NOP tardara 1 microsegundo.
1. El conteo de cada conteo es de 9 a 0 y será mostrado en el display de 7 segmentos.
1. Se utilizarán los 5 pines para indicar mediante leds las 5 posibles velocidades.
1. Se utilizarán los 2 push-buttoms para aumentar o disminuir la velocidad de cada ciclo.

## Funciones Implementadas
### Nop
Es una instrucción que se utiliza en lenguaje ensamblador que no hace nada.

### DECFSZ
Se decrementa en una unidad lo que se encuentra en el contenido "f" y se almacena el resultado en W si d es 0 y si d es 1 se almacena en el registro "f"

### INCFSZ
Se incrementa en una unidad lo que se encuentra en el contenido "f" y se almacena el resultado en W si d es 0 y si d es 1 se almacena en el registro "f"

### Preguntas y resultados1.  
¿Generaste los retrasos de forma individual?¿Qué harías si tuvieras que hacer 100 diferentes retrasos?
Así es, se genero los retrasos de manera individual aunque creemos que podría haber una manera de que se hiciera una especie de if en lenguaje ensamblador que confinado con la instrucción NOP podría ahórranos más código.

Menciona algún otro problema presentado y la forma de solucionarlo
Un problema que se presento fue en el momento de hacer los cambios de velocidades, ya que estaba programado para que esperara a que terminara la secuencia y no se podía interrumpir antes de que acabe.
Otro problema presentado fue el de encender el led a la misma velocidad registrada.

## Código
```
