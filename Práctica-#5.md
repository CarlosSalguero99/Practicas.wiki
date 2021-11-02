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
* LCD 16x4
* Led

### Desarrollo

### 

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
