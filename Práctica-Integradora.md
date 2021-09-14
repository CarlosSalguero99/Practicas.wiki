# Práctica Integradora 1
## Integrantes:
* Jorge Martínez Hernández
* Laura Patricia Carrasco Molina
* Carlos Jesús Salguero Rosales
## Objetivo
Evaluar los conocimientos adquiridos en las 2 prácticas previas
### Diagrama y simulación



### Materiales
* Protoboard

![](https://cdn.shopify.com/s/files/1/1040/8806/products/photo_OS-00008_Proto_Grande_Blanca_10_512x512.png?v=1600808942)

* PIC18F4550

![](https://http2.mlstatic.com/D_NQ_NP_941313-MLM31214753494_062019-O.jpg)

* Display 7 segmentos

![](https://tresdprinttech.com/874-thickbox_default/display-1-digito-7-segmentos-catodo-comun.jpg)


* 3 push buttom

![](https://cosasdeingenieria.com/mystore/item/243/bb/paquete-de-5-mini-push-button-switch)

### Descripción del funcionamiento
Con los conocimientos previamente adquiridos en las prácticas #1 y #2, desarrollaremos un temporizados de hasta tres minutos(para eso nos servirán los tres display de 7 segmentos, 1 para los minutos y los otros dos para los segundos). Dicho sistema tendrá tres botones los cuales nos servirán para activar cada una de las funciones. La primera es para iniciar el temporizador, la segunda para reiniciar la cuenta de este mismo y el tercer botón nos servirá para precargar un valor de inicio en el conteo.

### Funcionamiento
El conteo iniciara en 3 minutos y hasta que no se presione el botón de iniciar o establecer no iniciara a contar. En caso de presionar el de iniciar el conteo, inicia y rectificara si se presiona algún botón(estos botones pueden ser el de pausa o volver a iniciar) y así hasta que acabe el conteo. En el caso de presionar el botón establecer va a ir cambiando en cuenta regresiva hasta que le presionemos el botón iniciar. Una ves iniciado se puede pausar o volver a empezar el conteo.

### Preguntas
1. ¿Cómo garantizas que los retardos son de aproximadamente 1 segundo?
Lo comprobamos con un temporizador normal para ir comparando los resultados, así mismo realizamos las simulaciones correspondientes.

1. Presenta el diagrama de flujo del programa desarrollado

[Diagrama de flujo](https://drive.google.com/file/d/1EnHOBnSToD3jp9r7Nb9gdD3YRkiY9fYA/view?usp=sharing)

## Código
`