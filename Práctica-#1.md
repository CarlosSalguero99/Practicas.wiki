# Practica #1
## Integrantes:
* Carlos Jesús Salguero Rosales
* Jorge Martínez Hernández
* Laura Patricia Carrasco Molina

## Objetivo:
Implementaremos un  sistema  basado  en  microcontrolador,  el  cual  permitirá  decodificar  un ́número de 8 bits que ser ́a mostrado de manera gráfica en un display de 7 segmentos.

### Materiales
* Protoboard

![](https://cdn.shopify.com/s/files/1/1040/8806/products/photo_OS-00008_Proto_Grande_Blanca_10_512x512.png?v=1600808942)

* PIC18F4550

![](https://http2.mlstatic.com/D_NQ_NP_941313-MLM31214753494_062019-O.jpg)

* 4 Push buttom
![](data:image/jpeg;base64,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)

* Display de 7 segmentos
* Resistencia de 1KΩ

### Desarrollo
1. Elige un puerto del PIC como puerto de entrada y otro puerto como salida (se recomienda usar los puertos B y D)
1. Conecta un push buttom a cuatro de los pines del puerto de entrada y los demás los conecta a 5V
3.  Conecta el puerto de salida elegido a los pines de los displays de 7 segmentos.  Ayúdate del diagrama eléctrico  de  cada  componente,  para  identificar  la  correspondencia  entre  pines  y  segmentos  del  display. Adicionalmente conecta el pin común del display a VCC, en caso de ser de ánodo común.
4.  Al escribir el programa asegúrate de que los puertos de E/S estén configurados como puertos digitales
5.  El programa deber ́a permitir la entrada de dos números de 4 bits en hexadecimal (0-F) mediante los push buttoms.
6.   Se  deber ́a  realizar  la  suma  de  los  números  y  mostrar  el  resultado  en  el  display  de  7  segmentos  en hexadecimal.
7.   Deber ́as  ajustar  el  valor  máximo  que  se  pueda  mostrar.   Te  dar ́as  cuenta  que  la  suma  de  estos  dos números en algún momento excede el valor de “F”, por lo que deber ́as mostrar un símbolo elegido por ti, que indique que el valor resultante esta fuera del rango.
### Preguntas
¿Se presentó algún problema al usar sólo 4 pines del puerto para leer cada uno de los números?  De ser así ¿Cómo lo solucionaste?
Así es, al principio se ingresaban los números en el puerto B pero no se mostraban en el display de 7 segmentos

Menciona algún otro problema presentado y la forma de solucionarlo.

```;Example of how to handle the password of PBL1
;the programmed sequence is RD1, RD0, RD3 and RD2
;*******Header Files***********
list	    p=18f4550        ; list directive to define processor
#include    "p18f4550.inc"

;******Configuration Bits***********
; PIC18F4550 Configuration Bit Settings

; ASM source line config statements

;#include "p18F4550.inc"

; CONFIG1L
  CONFIG  PLLDIV = 5            ; PLL Prescaler Selection bits (Divide by 5 (20 MHz oscillator input))
  CONFIG  CPUDIV = OSC3_PLL4    ; System Clock Postscaler Selection bits ([Primary Oscillator Src: /3][96 MHz PLL Src: /4])
  CONFIG  USBDIV = 2            ; USB Clock Selection bit (used in Full-Speed USB mode only; UCFG:FSEN = 1) (USB clock source comes from the 96 MHz PLL divided by 2)

; CONFIG1H
  CONFIG  FOSC = HSPLL_HS       ; Oscillator Selection bits (HS oscillator, PLL enabled (HSPLL))
  CONFIG  FCMEN = OFF           ; Fail-Safe Clock Monitor Enable bit (Fail-Safe Clock Monitor disabled)
  CONFIG  IESO = OFF            ; Internal/External Oscillator Switchover bit (Oscillator Switchover mode disabled)

; CONFIG2L
  CONFIG  PWRT = ON             ; Power-up Timer Enable bit (PWRT enabled)
  CONFIG  BOR = OFF             ; Brown-out Reset Enable bits (Brown-out Reset disabled in hardware and software)
  CONFIG  BORV = 3              ; Brown-out Reset Voltage bits (Minimum setting 2.05V)
  CONFIG  VREGEN = OFF          ; USB Voltage Regulator Enable bit (USB voltage regulator disabled)

; CONFIG2H
  CONFIG  WDT = OFF             ; Watchdog Timer Enable bit (WDT disabled (control is placed on the SWDTEN bit))
  CONFIG  WDTPS = 32768         ; Watchdog Timer Postscale Select bits (1:32768)

; CONFIG3H
  CONFIG  CCP2MX = OFF          ; CCP2 MUX bit (CCP2 input/output is multiplexed with RB3)
  CONFIG  PBADEN = ON          ; PORTB A/D Enable bit (PORTB<4:0> pins are configured as digital I/O on Reset)
  CONFIG  LPT1OSC = OFF         ; Low-Power Timer 1 Oscillator Enable bit (Timer1 configured for higher power operation)
  CONFIG  MCLRE = ON            ; MCLR Pin Enable bit (MCLR pin enabled; RE3 input pin disabled)

; CONFIG4L
  CONFIG  STVREN = OFF          ; Stack Full/Underflow Reset Enable bit (Stack full/underflow will not cause Reset)
  CONFIG  LVP = OFF             ; Single-Supply ICSP Enable bit (Single-Supply ICSP disabled)
  CONFIG  ICPRT = OFF           ; Dedicated In-Circuit Debug/Programming Port (ICPORT) Enable bit (ICPORT disabled)
  CONFIG  XINST = OFF           ; Extended Instruction Set Enable bit (Instruction set extension and Indexed Addressing mode disabled (Legacy mode))

; CONFIG5L
  CONFIG  CP0 = OFF             ; Code Protection bit (Block 0 (000800-001FFFh) is not code-protected)
  CONFIG  CP1 = OFF             ; Code Protection bit (Block 1 (002000-003FFFh) is not code-protected)
  CONFIG  CP2 = OFF             ; Code Protection bit (Block 2 (004000-005FFFh) is not code-protected)
  CONFIG  CP3 = OFF             ; Code Protection bit (Block 3 (006000-007FFFh) is not code-protected)

; CONFIG5H
  CONFIG  CPB = OFF             ; Boot Block Code Protection bit (Boot block (000000-0007FFh) is not code-protected)
  CONFIG  CPD = OFF             ; Data EEPROM Code Protection bit (Data EEPROM is not code-protected)

; CONFIG6L
  CONFIG  WRT0 = OFF            ; Write Protection bit (Block 0 (000800-001FFFh) is not write-protected)
  CONFIG  WRT1 = OFF            ; Write Protection bit (Block 1 (002000-003FFFh) is not write-protected)
  CONFIG  WRT2 = OFF            ; Write Protection bit (Block 2 (004000-005FFFh) is not write-protected)
  CONFIG  WRT3 = OFF            ; Write Protection bit (Block 3 (006000-007FFFh) is not write-protected)

; CONFIG6H
  CONFIG  WRTC = OFF            ; Configuration Register Write Protection bit (Configuration registers (300000-3000FFh) are not write-protected)
  CONFIG  WRTB = OFF            ; Boot Block Write Protection bit (Boot block (000000-0007FFh) is not write-protected)
  CONFIG  WRTD = OFF            ; Data EEPROM Write Protection bit (Data EEPROM is not write-protected)

; CONFIG7L
  CONFIG  EBTR0 = OFF           ; Table Read Protection bit (Block 0 (000800-001FFFh) is not protected from table reads executed in other blocks)
  CONFIG  EBTR1 = OFF           ; Table Read Protection bit (Block 1 (002000-003FFFh) is not protected from table reads executed in other blocks)
  CONFIG  EBTR2 = OFF           ; Table Read Protection bit (Block 2 (004000-005FFFh) is not protected from table reads executed in other blocks)
  CONFIG  EBTR3 = OFF           ; Table Read Protection bit (Block 3 (006000-007FFFh) is not protected from table reads executed in other blocks)

; CONFIG7H
  CONFIG  EBTRB = OFF           ; Boot Block Table Read Protection bit (Boot block (000000-0007FFh) is not protected from table reads executed in other blocks)


;*****Variables Definition************
;these four GPRs will hold four readings of the port with the four buttons
BUTTON_1		EQU	0x00
BUTTON_2		EQU	0x01
RESULT			EQU	0x02
TEMP			EQU	0X03	
; 

CONSTANT		MASKA = b'00001111'
CONSTANT		MASKB = b'11110000'
;*****Main code**********
			ORG     0x000             	;reset vector
  			GOTO    MAIN              	;go to the main routine

INITIALIZE:
			;as an example PORTD has the four buttons attached
			;BOTONES
			BSF	TRISB, 0
			BSF	TRISB, 1
			BSF	TRISB, 2
			BSF	TRISB, 3
			BSF	TRISB, 4
			BSF	TRISB, 5
			BSF	TRISB, 6
			BSF	TRISB, 7
			
			BCF	TRISD, 0
			BCF	TRISD, 1
			BCF	TRISD, 2
			BCF	TRISD, 3
			BCF	TRISD, 4
			BCF	TRISD, 5
			BCF	TRISD, 6
			BCF	TRISD, 7
			
			MOVLW	0x0F
			MOVWF	ADCON1
			
			BSF     PORTB, 0
			
			RETURN				

MAIN:
			CALL 	INITIALIZE

		
SUM:

			RRNCF	PORTB, 0   ;ROTAR EL PORTB
			MOVWF	TEMP, 0	   ;COPIAR A TEMP
			ANDLW	MASKA	   ;MASCARA PARA PRIMER NUMERO
			MOVWF	BUTTON_1   ;ALMACENAR EN BUTTON_1
			MOVF	TEMP,0	   ;MOVER TEMP A WREG
			ANDLW	MASKB	   ;MASK PARA 2ND NUMBER
			MOVWF	BUTTON_2   ;MOVER A BUTTON_2
			ADDWF	BUTTON_1,0 ;SUMAR BUTTON_1 A BUTTON_2
			MOVF	RESULT	   ;GUARDAR EN RESULT
			
			 
			CALL	TABLE	   ;LLAMAR A TABLE
			BTFSC	C,0	   ; SI HAY CARRY
			MOVLW   0x01
			MOVWF	PORTD	   ;MOVER WREG A PORTD
TABLE:
			ADDWF	PCL, 1
			RETLW	0x3F	    ;0
			RETLW	0x06	    ;1
			RETLW	0x5B	    ;2
			RETLW	0x4F	    ;3
			RETLW	0x66	    ;4
			RETLW	0x6D	    ;5
			RETLW	0x7D	    ;6
			RETLW	0x07	    ;7
			RETLW	0x7F	    ;8
			RETLW	0x67	    ;9
			RETLW	0x77	    ;10
			RETLW	0x1F	    ;11
			RETLW	0x4E	    ;12
			RETLW	0x3D	    ;13
			RETLW	0x4F	    ;14
			RETLW	0x47	    ;15			

			
			
			END                       	;end of the main program



