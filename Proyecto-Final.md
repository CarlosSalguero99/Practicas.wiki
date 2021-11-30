# VideoJuego usando LCD 16x4
## Integrantes:
* Laura Patricia Carrasco Molina
* Carlos Jesús Salguero Rosales
* Jorge Martínez Hernández

## Objetivo
Evaluar los conocimientos aprendidos a lo largo del curso implementando la práctica 5 y la práctica integradra 2

### Diagrama y simulación

[Diagrama](https://drive.google.com/file/d/1JaB0Y39BKYjvZPsd5LEauAb8Bu5IxsPW/view?usp=sharing)

[Simulación](https://youtu.be/WWu8SrxKopg)

### Materiales
* Protoboard

![](https://cdn.shopify.com/s/files/1/1040/8806/products/photo_OS-00008_Proto_Grande_Blanca_10_512x512.png?v=1600808942)

* 2 PIC18F4550

![](https://http2.mlstatic.com/D_NQ_NP_941313-MLM31214753494_062019-O.jpg)

* Bocina

![](https://img.clasf.mx/2019/08/16/Buzzer-Buzer-Zumbador-Activo-5v-Sonido-Constante-Arduino-Pic-20190816024231.6096860015.jpg)

* Potenciómetro

![](https://cdn.shopify.com/s/files/1/1040/8806/products/photo_OS-10710_Potenciometro10K_01_700x700.png?v=1598042025)

* LCD 16*4

![](https://www.buydisplay.com/media/catalog/product/cache/ad25f046a0640d3bd7ee991b8d90744c/d/i/dispaly_16x4_lcd_module_character_hd44780_datasheet_pdf_black_on_yg_1.jpg)

### Descripción
Se diseñará un juego en el cual por medio de un potenciómetro se podrá controlar la posición de un objeto en el LDC. El usuario deberá moverse entre las líneas e interactuar con el escenario propuesto.

### Condiciones
* l juego se mantendrá en función por 1 minuto y 30 segundos.
* Por cada segundo que transcurra del juego, el usuario gana 1 punto. En caso de caer en un obstáculo se le resta 1 punto, por cada 15 segundos de juego, el movimiento del escenario incrementa su velocidad. 
* De igual forma, el factor multiplicativo de velocidad se usa para definir los puntos al jugador. Por ejemplo, para el tiempo de juego entre 15 y 29 segundos, los puntos al jugador por cada segundo son +2 y al caer en un obstáculo son -2; del tiempo entre los 30 y 44 segundos, los puntos por cada segundo de juego son +3 y al caer en un obstáculo son -3 y as ́ı sucesivamente.
* Los puntos que va acumulando el jugador se muestran en la pantalla LCD y se mostrar ́a en la extrema derecha inferior, el puntaje m ́as alto obtenido.
* El potenciómetro para la manipulación del objeto en el juego, debe de ser capaz de girar los 270°
* Al momento de comenzar el juego se reproduce una melodía. De igual manera que la velocidad del escenario, el factor multiplicativo de la tabla 1 se emplea para la velocidad de reproducción de la melodía.


### Funcionamiento del juego
El juego simula al famoso juego de chrome del dinosaurio.
* Deberás esquivar a los cactus para poder seguir con el juego.
* Por cada cactus que impactes, se te restaran puntos como se menciona en la parte de condiciones.
* El juego incrementara su velocidad cada 15 segundos y al incrementar la velocidad incrementará el número de puntos obtenidos. 
* Mientras más dures en el juego, mayor puntaje tendrás. 

## Código
```
