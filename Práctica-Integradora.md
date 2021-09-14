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
```;*******Header Files***********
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

SPEED			EQU	0x00
MINS_LOOP		EQU	0x01
DECS_LOOP		EQU	0x02
DECS			EQU	0X03
DELAY			EQU	0x04
R2			EQU	0x05
R1			EQU	0x06
MINS_VAL		EQU     0x07
; 

CONSTANT		MASKA = b'00001111'
CONSTANT		MASKB = b'11110000'
;*****Main code**********
			ORG     0x000             	;reset vector
  			GOTO    MAIN              	;go to the main routine

INITIALIZE:		
    
			;Bits para push buttons
			BSF	TRISC, 0     ;PAUSAR
			BSF	TRISC, 1     ;INICIAR
			BSF	TRISC, 2     ;PRECHARGE
			
			
			;Puerto para display MINUTOS
			BCF	TRISD, 0
			BCF	TRISD, 1
			BCF	TRISD, 2
			BCF	TRISD, 3
			BCF	TRISD, 4
			BCF	TRISD, 5
			BCF	TRISD, 6
			BCF	TRISD, 7
			
			;Puerto para display SEGUNDOS1
			BCF	TRISB, 0
			BCF	TRISB, 1
			BCF	TRISB, 2
			BCF	TRISB, 3
			BCF	TRISB, 4
			BCF	TRISB, 5
			BCF	TRISB, 6
			BCF	TRISB, 7
			
			;Puerto para display SEGUNDOS2
			BCF	TRISA, 0
			BCF	TRISA, 1
			BCF	TRISA, 2
			BCF	TRISA, 3
			BCF	TRISA, 4
			BCF	TRISA, 5
			BCF	TRISA, 6
			BCF	TRISA, 7
			

			
			MOVLW	0x0F
			MOVWF	ADCON1
			
			
		
			RETURN				

MAIN:
			CALL 	INITIALIZE

LOOP:			CALL	START

		
START:
			BTFSC	PORTC, 0   ;WAIT FOR START
			CALL	TIMER
			CALL	PAUSE
			GOTO	LOOP

BUTTONS:		BTFSC	PORTC,1
			GOTO	STOP
			RETURN
			
STOP:			
			BTFSC	PORTC,0
			RETURN
			GOTO	STOP
CHOOSE_SPEED:		
			ADDWF	PCL,1
			RETLW	0X01
			RETLW	0X01	    ;0.1 segs
			;BTFSC	PORTB,3
			RETLW	0X05	    ;0.5 segs
			;BTFSC	PORTB,4
			RETLW	0X0A	    ;1 segs
			;BTFSC	PORTB,5
			RETLW	0X32	    ;5 segs
			;BTFSC	PORTB,6
			RETLW	0x64	    ;10 segs
			
    
PAUSE:			
			CALL	BUTTONS
			MOVF	SPEED,0
			CALL	CHOOSE_SPEED	;Elegir número de repeticiones
			
			MOVWF	DELAY
RETARDO3:
			MOVLW	0x50  ;80
			MOVWF	R2
RETARDO2:			
			MOVLW	0xFA  ;250
			MOVWF	R1
RETARDO:		
			NOP
			NOP
			DECFSZ	R1
			GOTO RETARDO
			
			DECFSZ	R2
			GOTO RETARDO2
			
			DECFSZ  DELAY
			GOTO RETARDO3
			
			RETURN
			
TIMER:
			MOVLW	0x03	    ;REPETIR 3 VECES
			MOVWF	MINS_LOOP

MINUTES:		MOVLW	0x06	    ;REPETIR 6 VECES
			MOVWF	DECS_LOOP   
			
SECS:			
			
			MOVLW	0x06	    ;Set speed at 1 sec
			MOVWF	SPEED
			
			MOVLW	0x3F	    ;0
			MOVWF	PORTB
			
			CALL	PAUSE
			
			MOVLW	0x06	    ;1
			MOVWF	PORTB
			
			CALL	PAUSE
			
			MOVLW	0x5B	    ;2
			MOVWF	PORTB
			
			CALL	PAUSE
			
			MOVLW	0x4F	    ;3
			MOVWF	PORTB
			
			CALL	PAUSE
			
			MOVLW	0x66	    ;4
			MOVWF	PORTB
			
			CALL	PAUSE
			
			MOVLW	0x6D	    ;5
			MOVWF	PORTB
			
			CALL	PAUSE
			
			MOVLW	0x7D	    ;6
			MOVWF	PORTB
			
			CALL	PAUSE
			
			MOVLW	0x07	    ;7
			MOVWF	PORTB
			
			CALL	PAUSE
			
			MOVLW	0x7F	    ;8
			MOVWF	PORTB
			
			CALL	PAUSE
			
			MOVLW	0x67	    ;9
			MOVWF	PORTB
			
			CALL	PAUSE
			
			MOVLW	0x3F	    ;0
			MOVWF	PORTB
			
			MOVLW	0x02	    ;sumar a DECS
			ADDWF	DECS,0
			MOVWF	DECS
			
			
			CALL	CHANGE_DECS ;CHANGE DEC NUMBER
			
			MOVWF	PORTD	    ;CARGAR DECS EN 2DO DISPLAY
			
			DECFSZ	DECS_LOOP   
			GOTO	SECS	    ;IMPRIMIR DE 0 A 59
			
			MOVLW	0x0	    ;RESETEAR DECS
			MOVWF	DECS
			
			MOVLW	0x02
			ADDWF	MINS_VAL,0    ;SUMAR A MINS
			MOVWF	MINS_VAL
			
			CALL	CHANGE_MINS ;CHANGE MINS
			
			MOVWF	PORTA	    ;CARGAR MINS EN DISPLAY
			
			DECFSZ	MINS_LOOP
			GOTO	MINUTES
			
			MOVLW	0x0
			MOVWF	MINS_VAL    ;RESETEAR MINS
			
			
			
			GOTO	TIMER	    

CHANGE_DECS:		
		    ADDWF   PCL,1
		    RETURN
		    RETLW   0x06    ;1
		    RETLW   0x5B    ;2
		    RETLW   0x4F    ;3
		    RETLW   0x66    ;4
		    RETLW   0x6D    ;5
		    RETLW   0x3F    ;6
		    
CHANGE_MINS:		
		    ADDWF   PCL,1
		    RETURN
		    RETLW   0x06    ;1
		    RETLW   0x5B    ;2
		    RETLW   0x4F  
		    
UNO:		    
		    

DOS:

    
TRES:
			
			
			
				
			

			
			END                       	;end of the main program