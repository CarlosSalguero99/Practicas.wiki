# Notas Musicales
## Integrantes:
* Jorge Martínez Hernández
* Laura Patricia Carrasco Molina
* Carlos Jesús Salguero Rosales
## Objetivo
Por medio de uso de los puertos y los interruptores se implementará un programa el cual tendrá mayor complejidad y los tiempos de respuesta serán cruciales. 

### Diagrama y simulación

[Simulación](https://youtu.be/gmbUW-twnEU)


### Materiales
* Protoboard

![](https://cdn.shopify.com/s/files/1/1040/8806/products/photo_OS-00008_Proto_Grande_Blanca_10_512x512.png?v=1600808942)

* PIC18F4550

![](https://http2.mlstatic.com/D_NQ_NP_941313-MLM31214753494_062019-O.jpg)

* Push Butom

![](https://cosasdeingenieria.com/mystore/item/243/bb/paquete-de-5-mini-push-button-switch)

* Bocina

![](https://img.clasf.mx/2019/08/16/Buzzer-Buzer-Zumbador-Activo-5v-Sonido-Constante-Arduino-Pic-20190816024231.6096860015.jpg)

### Descripción del funcionamiento
Se implementara un sistema el por medio de microcontrolador con el compilador XCS. El sistema nos permitirá instrumentar una bocina o audífonos alámbricos para poder reproducir 3 melodías por medio de este.

Material de ayuda

![](https://forjamusical.com/wp-content/uploads/frecuencias-notas-2.jpg)

### Funcionamiento
1. (Previo al funcionamiento) El programador deberá ingresar las melodías con sus respectivas notas y dichas notas deberán ser ingresadas con sus respectivas frecuencias.
1. Con ayuda de tres push buttoms el usuario seleccionará que melodía querrá reproducir.
1. Cada melodía durará como mínimo 20 minutos y regresar al principio del programa para iniciarlo nuevamente.

### Preguntas
1.  ¿Cómo se define la frecuencia base que genera el timer?

2.  ¿Cuántos timer hicieron falta para una buena reproducción de la melodía?

3.  Menciona algún otro problema presentado y la forma de solucionarlo.
Un problema que se presento fue la reproducción del audio por medio de una bocina, la cual se descarto ya que utiliza demasiada corriente y pudo dañar el microcontrolador. Otra solución podría ser utilizar un amplificador.

## Código
