# Práctica 5
## Integrantes:
* Jorge Martínez Hernández
* Laura Patricia Carrasco Molina
* Carlos Jesús Salguero Rosales
## Objetivo
Hacer  uso  de  puertos,  interrupciones  y  timers  para  el  desarrollo  de  aplicaciones  de  mayor  complejidaddonde los tiempos de respuesta son cruciales.
### Diagrama y simulación

![Diagrama](https://drive.google.com/file/d/19xHXhxkkhi3TQ69VvU-kpazwqlUcKe7B/view?usp=sharing)

[Simulación](https://youtu.be/mpUndrMt_W8)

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
```/*
 * File:   main.c
 * Author: laura
 *
 * Created on 23 de septiembre de 2021, 11:54 AM
 */
//CONFIG1L
  #pragma config  PLLDIV = 5            // PLL Prescaler Selection bits (Divide by 5 (20 MHz oscillator input))
  #pragma config CPUDIV = OSC3_PLL4    //System Clock Postscaler Selection bits ([Primary Oscillator Src: /3][96 MHz PLL Src: /4])
  #pragma config  USBDIV = 2            // USB Clock Selection bit (used in Full-Speed USB mode only; UCFG:FSEN = 1) (USB clock source comes from the 96 MHz PLL divided by 2)

//CONFIG1H
  #pragma config  FOSC = INTOSC_EC       // Oscillator Selection bits (HS oscillator, PLL enabled (HSPLL))
  #pragma config  FCMEN = OFF           // Fail-Safe Clock Monitor Enable bit (Fail-Safe Clock Monitor disabled)
  #pragma config IESO = OFF            // Internal/External Oscillator Switchover bit (Oscillator Switchover mode disabled)

// CONFIG2L
  #pragma config  PWRT = ON             // Power-up Timer Enable bit (PWRT enabled)
  #pragma config  BOR = OFF             //Brown-out Reset Enable bits (Brown-out Reset disabled in hardware and software)
  #pragma config  BORV = 3              //Brown-out Reset Voltage bits (Minimum setting 2.05V)
  #pragma config  VREGEN = OFF          //USB Voltage Regulator Enable bit (USB voltage regulator disabled)

//CONFIG2H
  #pragma config WDT = OFF             //Watchdog Timer Enable bit (WDT disabled (control is placed on the SWDTEN bit))
  #pragma config  WDTPS = 32768         // Watchdog Timer Postscale Select bits (1:32768)

// CONFIG3H
  #pragma config  CCP2MX = OFF          // CCP2 MUX bit (CCP2 input/output is multiplexed with RB3)
  #pragma config PBADEN = ON          //PORTB A/D Enable bit (PORTB<4:0> pins are configured as digital I/O on Reset)
  #pragma config LPT1OSC = OFF         // Low-Power Timer 1 Oscillator Enable bit (Timer1 configured for higher power operation)
  #pragma config MCLRE = ON            //MCLR Pin Enable bit (MCLR pin enabled; RE3 input pin disabled)

//CONFIG4L
  #pragma config  STVREN = OFF          // Stack Full/Underflow Reset Enable bit (Stack full/underflow will not cause Reset)
  #pragma config  LVP = OFF             //Single-Supply ICSP Enable bit (Single-Supply ICSP disabled)
  #pragma config ICPRT = OFF           //Dedicated In-Circuit Debug/Programming Port (ICPORT) Enable bit (ICPORT disabled)
  #pragma config XINST = OFF           //Extended Instruction Set Enable bit (Instruction set extension and Indexed Addressing mode disabled (Legacy mode))

// CONFIG5L
  #pragma config  CP0 = OFF             // Code Protection bit (Block 0 (000800-001FFFh) is not code-protected)
  #pragma config  CP1 = OFF             //Code Protection bit (Block 1 (002000-003FFFh) is not code-protected)
  #pragma config  CP2 = OFF             //Code Protection bit (Block 2 (004000-005FFFh) is not code-protected)
  #pragma config  CP3 = OFF             //Code Protection bit (Block 3 (006000-007FFFh) is not code-protected)

// CONFIG5H
  #pragma config  CPB = OFF             //Boot Block Code Protection bit (Boot block (000000-0007FFh) is not code-protected)
  #pragma config  CPD = OFF             //Data EEPROM Code Protection bit (Data EEPROM is not code-protected)

//CONFIG6L
  #pragma config  WRT0 = OFF            //Write Protection bit (Block 0 (000800-001FFFh) is not write-protected)
  #pragma config  WRT1 = OFF           //Write Protection bit (Block 1 (002000-003FFFh) is not write-protected)
  #pragma config  WRT2 = OFF            // Write Protection bit (Block 2 (004000-005FFFh) is not write-protected)
  #pragma config  WRT3 = OFF            //Write Protection bit (Block 3 (006000-007FFFh) is not write-protected)

//CONFIG6H
  #pragma config  WRTC = OFF            //Configuration Register Write Protection bit (Configuration registers (300000-3000FFh) are not write-protected)
  #pragma config  WRTB = OFF            //Boot Block Write Protection bit (Boot block (000000-0007FFh) is not write-protected)
  #pragma config WRTD = OFF            //Data EEPROM Write Protection bit (Data EEPROM is not write-protected)

// CONFIG7L
  #pragma config  EBTR0 = OFF           //Table Read Protection bit (Block 0 (000800-001FFFh) is not protected from table reads executed in other blocks)
  #pragma config  EBTR1 = OFF           //Table Read Protection bit (Block 1 (002000-003FFFh) is not protected from table reads executed in other blocks)
  #pragma config  EBTR2 = OFF           //Table Read Protection bit (Block 2 (004000-005FFFh) is not protected from table reads executed in other blocks)
  #pragma config  EBTR3 = OFF           //Table Read Protection bit (Block 3 (006000-007FFFh) is not protected from table reads executed in other blocks)

// CONFIG7H
  #pragma config  EBTRB = OFF           //Boot Block Table Read Protection bit (Boot block (000000-0007FFh) is not protected from table reads executed in other blocks)


#include <xc.h>
#include <pic18f4550.h>
#include <stdio.h>


void printDisplays(float dist);
void Trig();

char number[4];

#define _XTAL_FREQ 1000000      /* define macros to use internal __delay_us function */
#define Pulse LATC0             //Trig del sensor

void main()
{
    float dist;
    int time;
    
    INTCONbits.GIE = 0;
    
    
    //float Total_distance[10];
    
    //OSCCON=0x72;            /* use internal oscillator with * MHz frequency */
    
    
    TRISA = 0;                  //Display Metros
    
    TRISB = 0b00000000;         //Display CM ->Decenas
    
    TRISD = 0b00000000;         //Display CM->Unidades
  
    TRISC = 0b00000010;           //Puesto de entradas
    
    //INTCON2bits.RBPU=0;     /*enable PORTB Pull-ups */
    //LCD_Init();
    Pulse = 0;
    T0CON = 0b00000001;          
                          
    TMR0IF = 0;             
    TMR0=0;                

while(1)
{    
    
    Trig();   //generar pulso en trig
    
    while(PORTCbits.RC1==0);       //no hay respuesta del echo
    
    //inicar el timer0
    TMR0=0;                           
    TMR0ON=1;                           
    
    while(PORTCbits.RC1==1 && !TMR0IF); //hasta que deje de recibir respuesta
    time = TMR0;                        //copiar valor del timer0 en time
    
    //detener timer0
    TMR0ON=0;                           
    
    dist = ((float)time/58.30);           
  // sprintf(Total_distance,"%.03f",Distance);
    
    printDisplays(dist);
    __delay_ms(10);                                                                                                                                    
}   
}
void Trig()
{
    Pulse = 1;                  //habilitar el trigger por 10us
    __delay_us(10);
    Pulse = 0;
}
void printDisplays(float dist){
    
    sprintf(number, "%.03f", dist); //convert float to string
    
    switch (number[0]){
        case '0':PORTA= 0x3F;break;
        case '1':PORTA= 0x06;break;
        case '2':PORTA= 0x5B;break;
        case '3':PORTA= 0x4F;break;
        case '4':PORTA= 0x66;break;
        case '5':PORTA= 0x6D;break;
        case '6':PORTA= 0x7D;break;
        case '7':PORTA= 0x07;break;
        case '8':PORTA= 0x7F;break;
        case '9':PORTA= 0x67;break;
        default:
        break;
    }
        
    switch (number[2]){
        case '0':PORTB= 0x3F;break;
        case '1':PORTB= 0x06;break;
        case '2':PORTB= 0x5B;break;
        case '3':PORTB= 0x4F;break;
        case '4':PORTB= 0x66;break;
        case '5':PORTB= 0x6D;break;
        case '6':PORTB= 0x7D;break;
        case '7':PORTB= 0x07;break;
        case '8':PORTB= 0x7F;break;
        case '9':PORTB= 0x67;break;
        default:
        break;
    }  
    switch (number[3]){
        case '0':PORTD= 0x3F;break;
        case '1':PORTD= 0x06;break;
        case '2':PORTD= 0x5B;break;
        case '3':PORTD= 0x4F;break;
        case '4':PORTD= 0x66;break;
        case '5':PORTD= 0x6D;break;
        case '6':PORTD= 0x7D;break;
        case '7':PORTD= 0x07;break;
        case '8':PORTD= 0x7F;break;
        case '9':PORTD= 0x67;break;
        default:
        break;
        
        
        
        
    }
    
}