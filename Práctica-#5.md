# ADC y PWM

## Integrantes:
* Carlos Jesús Salguero Rosales
* Jorge Martínez Hernández
* Laura Patricia Carrasco Molina

## Objetivo:
Aplicar los conocimientos para poder hacer uno de de ADC y PWM de Pic18F4550

### Simulación y Diagrama

### Materiales
* Protoboard

![](https://cdn.shopify.com/s/files/1/1040/8806/products/photo_OS-00008_Proto_Grande_Blanca_10_512x512.png?v=1600808942)

* PIC18F4550

![](https://http2.mlstatic.com/D_NQ_NP_941313-MLM31214753494_062019-O.jpg)

* Potenciometro

![](https://avelectronics.cc/wp-content/uploads/2018/09/POTENCIOMETRO.jpg)

* LCD 16x4

![](https://microjpm.com/_files/system_preview_detail_200006010-40eda41e70/AD28786%20uJPM.jpg)

* Led

![](https://www.steren.com.mx/media/catalog/product/cache/b69086f136192bea7a4d681a8eaf533d/L/E/LED-de-5-mm.-color-rojo.-con-parpadeo-intermitente_x1.jpg)

### Desarrollo
Esta práctica funcionará de la siguiente manera:
1. Al girara la perrilla del potenciómetro se modificará el potencial de entregará la terminal del ADC del PIC.
2. El potenciómetro se convertirá en un código de 0 a 1023. El valor que se ha tomado del potenciómetro es mostrado en el LDC
3. Dicho código se empleará para poder controlar el ciclo de trabajo de un salida del PWM a 10KHz, en la que se conectará el Led.
4. El led cambiará de intensidad de acuerdo al ciclo de trabajo de la señal del PWM.

### Preguntas y Resultados
1. ¿Cuál timer da servicio al PWM y cuál al ADC?

El ADC es con el Timer 1 y el PWM es el timer 2

2. ¿Cómo se da servicio de interrupción al PWM y al ADC?

El ADC es un sistema de señal mixta (se procesan señales analógicas y digitales concurrentemente), cuyos componentes digitales requieren la presencia de una señal de reloj. Esta señal de reloj se puede derivar de la oscilador actualmente seleccionado del microcontrolador, FOSC, o desde un
oscilador interno dedicado, FRC. los frecuencia de reloj máxima admitida por el ADC es 1,43 MHz.

La señal PWM es una señal digital periódica, señal con dos estados: alto (VDD) y bajo (VSS). La señal se caracteriza por
su período y ciclo de trabajo. Normalmente, un La señal PWM se utiliza para controlar la potencia
entregado a una carga de CC (corriente continua). Las cargas de CC solo admiten un voltaje constante.
La potencia entregada a la carga es proporcional a la tensión media del señal en un período. De esta manera, un pequeño deber
ciclo produce una pequeña potencia y una gran El ciclo de trabajo produce una gran potencia. 

3. Describa las ventajas y desventajas de atender al PWM y al ADC dentro del programa principal o una subrutina, en vez de un servicio de interrupción

Primero que nada al tenerlos como interrupción el programa solo se encargaría de hacer esa interrupción y si queremos que el programa corra simultáneamente no serviría de mucho una interrupción.

La desventaja es que nos consume más memoria y el programa puede verse lento.

### Código
```/*
 * File:   main.c
 * Author: laura
 *
 * Created on 30 de octubre de 2021, 12:59 AM
 */

#include "stdio.h"
#include "stdlib.h"
#include <stdint.h>
#include <stdbool.h>
#include <xc.h>
#include <plib/xlcd.h>

void XLCD_Initialize(void);

void main(void) {
    
    XLCD_Initialize();
    
    int ADC_Value;
    char ADC_Buffer;
  
    ADCON0 = 0b00000001;
    ADCON1bits.VCFG = 0x0;
    ADCON2 = 0b10111010;
   
    ADRESL = 0x00;
    ADRESH = 0x00;

    PIR1bits.ADIF = 0;
    PIE1bits.ADIE = 1;

    while(BusyXLCD());
    putrsXLCD("*ADC Value*");
    

    ADCON0bits.CHS = 0x01;    
    ADCON0bits.ADON = 1;        //turn on adc
    ADCON0bits.GO_nDONE = 1;
    
    while (1)
    {
        if(PIE1bits.ADIE == 1 && PIR1bits.ADIF == 1)
        {
            
            while (ADCON0bits.GO_nDONE);
         
            ADC_Value = ((ADRESH << 8) + ADRESL);

            sprintf(ADC_Buffer, "%d    ", ADC_Value);
            //
            while(BusyXLCD());
            SetDDRamAddr(0x40);
            //
            while(BusyXLCD());
            putsXLCD((unsigned char *) ADC_Buffer);
            
            PIR1bits.ADIF = 0;          //clear interrupt flag
            
            
           // ADCON0bits.CHS = 0x01;    
            
           // ADCON0bits.ADON = 1;
         
            ADCON0bits.GO_nDONE = 1;
           
            ADRESL = 0x00;
            ADRESH = 0x00;
        }
        
    }
    
    return;
}


 void XLCD_Initialize(void)
{
    //power supply applied (applies only to picdem2)
    //when implemented in protoboard, these two lines are
    //unnecessary
    TRISDbits.TRISD7 = 0;
    LATDbits.LATD7 = 1;

    // configure external LCD
    OpenXLCD(FOUR_BIT & LINES_5X7);
    //display, cursor and blinking on
    while(BusyXLCD());
    WriteCmdXLCD(DON & CURSOR_ON & BLINK_ON);
    //characters from left to right without shifting
    while(BusyXLCD());
    WriteCmdXLCD(SHIFT_DISP_LEFT);
    //cursor points to address 0x00
    while(BusyXLCD());
    SetDDRamAddr(0x0);
}   

 



/**
 End of File
*/
