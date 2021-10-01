# Práctica 5
## Integrantes:
* Jorge Martínez Hernández
* Laura Patricia Carrasco Molina
* Carlos Jesús Salguero Rosales
## Objetivo
Hacer  uso  de  puertos,  interrupciones  y  timers  para  el  desarrollo  de  aplicaciones  de  mayor  complejidaddonde los tiempos de respuesta son cruciales.
### Diagrama y simulación

![Diagrama](https://drive.google.com/file/d/1IwKdSfpCIfNHotAnFHH-w8QhFJtFbx7R/view?usp=sharing)

### Materiales
* Protoboard

![](https://cdn.shopify.com/s/files/1/1040/8806/products/photo_OS-00008_Proto_Grande_Blanca_10_512x512.png?v=1600808942)

* PIC18F4550

![](https://http2.mlstatic.com/D_NQ_NP_941313-MLM31214753494_062019-O.jpg)

* Display 7 segmentos

![](https://tresdprinttech.com/874-thickbox_default/display-1-digito-7-segmentos-catodo-comun.jpg)

* Sensor de proximidad ultras ́onico HC-SR04

![](https://cdn.shopify.com/s/files/1/1040/8806/products/photo_A_OS-03261_SensorUltrasonico_HC-SR04_01_700x700.png?v=1595390442)

### Descripción del funcionamiento
El estudiante implementar ́a un sistema basado en microcontrolador y desarrollado con el compilador XC8.El  sistema  permitir ́a  instrumentar  un  sensor  de  proximidad  midiendo  el  ancho  de  pulso  de  su  señal de salida y mostrando el resultado en un arreglo de displays de 7 segmentos

### Funcionamiento
1.  La práctica deberá funcionar de la siguiente manera 
a.  Se deberá instrumentar el sensor ultras sónico de manera que puedan convertir los datos que proporciona en datos que representen distancia.
b.  Los datos obtenidos del sensor y convertidos en distancia se deberán mostrar en el LCD
c.  La resolución requerida es del orden de 0.5 cm.
2.   Lea  cuidadosamente  las  especificaciones  técnicas  y  de  implementación  del  datasheet  del  sensor  ultra sónico.  Dicha hoja de datos puede ser descargada.
3.  Note que, de acuerdo a las especificaciones, tanto los pulsos que debe recibir el sensor como los que devuelve como resultado, deben tener tiempos mínimos o incluso tiempos específicos.  Puede hacer uso de timers o delays para poder tener control preciso de estos tiempos.
4. Debido a la resolución requerida, es probable que incluso necesite medir los tiempos que toma para entrara la interrupción, pues recuerda que hay varios llamados a funciones para llegar al ISR correspondiente del periférico que generó la interrupción.
5.   Cuando  el  sensor  proporciona  un  resultado  lo  da  en  forma  de  pulso.   Defina  una  forma  de  detectar cuando inicia y cuando termina dicho pulso.  Puede hacer uso de interrupciones.

### Preguntas
1.  ¿Cómo implementaste la detección del pulso generado por el sensor y como lo mediste? Lo implementamos por medio de una formula y lo medimos ya que el sensor generas pulsaciones y esas pulsaciones las convertimos en distancia.

## Código
```