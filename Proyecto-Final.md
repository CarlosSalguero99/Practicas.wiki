# VideoJuego usando LCD 16x4
## Integrantes:
* Laura Patricia Carrasco Molina
* Carlos Jesús Salguero Rosales
* Jorge Martínez Hernández

## Objetivo
Evaluar los conocimientos aprendidos a lo largo del curso implementando la práctica 5 y la práctica integradra 2

### Diagrama y simulación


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
Se colocarán los mismo tres push buttoms en la práctica 4 y las mismas melodías, lo implementado es que a partir de seleccionar la canción seleccionaremos la velocidad en que se reproducirá la melodía (normal, media o rápida).

### Preguntas
1.  ¿Cómo se definen los elementos que determinan las 3 diferentes velocidades de reproducción de melodía?
A partir de cambiar la velocidad del timer

2.  Presenta el diagrama de flujo del programa desarrollado

[Diagrama de flujo](https://drive.google.com/file/d/1W0iMIJinZ8n9as2z6DVY7ST6xE_KiWTk/view?usp=sharing)

## Código
```
/*
 * File:   main.
 * Author: laura
 *
 * Created on 6 de octubre de 2021, 06:55 PM
 */



#include <xc.h>
#include <pic18f4550.h>
#include <stdio.h>


//#use delay(clock=4000000)

#define DO  1
#define DOs 2
#define RE  3
#define REs 4
#define MI  5
#define FA  6
#define FAs 7
#define SOL 8
#define SOLs 9
#define LA  10
#define LAs 11
#define SI  12



#define Speaker LATB3  //Output for speaker 
#define Test LATB4  //Output for speaker 
#define _XTAL_FREQ 4000000  

#define BTN1   PORTBbits.RB0
#define BTN2   PORTBbits.RB1
#define BTN3   PORTBbits.RB2  






void silence ();
void playMarioSong();
void playTaylorSong();
void playFunkytownSong();
void playDO4();
void playDOS4();
void playRE4();
void playRES4();
void playMI4();
void playFA4();
void playFAS4();
void playSOL4();
void playSOLS4();
void playLA4();
void playLAS4();
void playSI4();

void playDO5();
void playDOS5();
void playRE5();
void playRES5();
void playMI5();
void playFA5();
void playFAS5();
void playSOL5();
void playSOLS5();
void playLA5();
void playLAS5();
void playSI5();

int setTimer = 3034;


int speed2 = 0;
int speed3 = 0;

void main(void) {
    
    
//Frecuencia 4MHz
OSCCONbits.IRCF0=0;
OSCCONbits.IRCF1=1;
OSCCONbits.IRCF2=1;
    
//PORTB Digital
    ADCON1bits.PCFG = 0xF;

//Define I/O
    TRISB = 0b00000111;
    
    INTCONbits.GIE = 0;

    //Set conditions for timer0
    T0CONbits.T0CS = 0;
    T0CONbits.PSA = 0;
    T0CONbits.T0PS = 0b001;
    T0CONbits.T08BIT = 0;
    
    TMR0L = 3034;
    TMR0H = (3034)>>8;
    
    T0CONbits.TMR0ON= 0; //TIMER0 OFF
    
    INTCONbits.TMR0IF = 0; //Interrupt flag cleared
    INTCONbits.TMR0IE = 0;
    INTCONbits.PEIE = 1;
    INTCONbits.GIE = 1;
    
    
    while(1){
    if (BTN1 == 1){
        while(BTN1==1);
        setTimer = 3034;
        playMarioSong();
    }
    else if  (BTN2 == 1){
        while(BTN2==1);
        setTimer = 3034;
        playTaylorSong();
    }
    else if (BTN3 == 1){
        while(BTN3==1);
        setTimer = 3034;
        playFunkytownSong();
    }
    
    }
    
    return;
}

void silence (){
     
    if(speed2==1)
    __delay_ms(100);   //esperar
    else if (speed3==1)
        __delay_ms(50);
    else
        __delay_ms(100);
}

void playMarioSong(){
    
    
    /*
^Mi ^Mi ^Mi ^Do 
^Mi ^Sol 

Sol ^Do Sol Mi
La  Si  Sib La
Sol ^Mi ^Sol ^La
^Fa ^Sol ^Mi ^Do 

^Re Si ^Do Sol 
Mi La  Si  Sib  
La Sol ^Mi ^Sol 
^La ^Fa ^Sol ^Mi 
^Do ^Re Si
      */
    playMI5();
    playMI5();
    playMI5();
    playDO5();
    
    playMI5();
    playSOL5();
    silence();
    silence();
    
    playSOL4();
    playDO5();
    playSOL4();
    playMI4();
    
    playLA4();
    playSI4();
    playLAS4();
    playLA4();
    
    playSOL4();
    playMI4();
    playSOL4();
    playLA4();
    
    playFA5();
    playSOL5();
    playMI5();
    playDO5();
    
    playRE5();
    playSI4();
    playDO5();
    playSOL4();
    
    playDO5();
    playSOL4();
    playMI4();
    


}

void playTaylorSong(){
    
    
    
    playSI5();
    playMI5();
    silence();
    playSOL5();
    playFAS5();
    playMI5();
     silence();
    playSI5();
    playLA5();
    silence();
    playFAS5();
    silence();
    silence();
    
    playMI5();
    silence();
    playSOL5();
    playFAS5();
    playRES5();
    silence();
    playMI5();
    playSI4();
    silence();
    silence();
    
    playSI5();
    playMI5();
    silence();
    playSOL5();
    playFAS5();
    playMI5();
     silence();
    playSI5();
    playRE5();
    silence();
    playDOS5();
    playDO5();
    silence();
    silence();
    
    playSOLS4();
    playDO5();
    silence();
    playSI4();
    playLAS4();
     silence();
    playFAS4();
     silence();
    playSOL4();
    playMI4();
    silence();
    silence();
    
    playSOL4();
    playSI4();
    silence();
    
    playSOL4();
    playSI4();
    silence();
    
    playSOL4();
    playDO5();
    silence();
    
    playSI4();
    playLAS4();
    silence();
    silence();
    
}
void playFunkytownSong(){
    
    //
    playDO5();
    playDO5();
    playLAS4();
    playDO5();
    
    silence();
    playSOL4();
    silence();
    playSOL4();
    
    playDO5();
    playFA5();
    playMI5(); 
    playDO5();
    
    silence();
    silence();
    silence();
    silence();
    
    //
    playDO5();
    playDO5();
    playLAS4();
    playDO5();
    
    silence();
    playSOL4();
    silence();
    playSOL4();
    
    playDO5();
    playFA5();
    playMI5(); 
    playDO5();
    
    silence();
    silence();
    silence();
    silence();
    
    //
    
    playDO4();
    playDO4();
    playDO4();
    playDO4();
    
    playMI4();
    silence();
    playMI4();
    playMI4();
    
    playSOL4();
    playSOL4();
    
    playMI5();
    silence();
    playRE5();
    playDO5();
    
    silence();
    silence();
    
    //
    playDO5();
    playDO5();
    playLAS4();
    playDO5();
    
    silence();
    playSOL4();
    silence();
    playSOL4();
    
    playDO5();
    playFA5();
    playMI5(); 
    playDO5();
    
    silence();
    silence();
    
}

void checkButtons(){
   
    if (BTN1 == 1){
        while(BTN1==1);
        setTimer = 3034;    //Lower values for timer0 means longer duration
    }
    else if (BTN2 == 1){
        while(BTN2==1);
        setTimer = 30034;   //Set timer0 to reduce duration
        speed2=1;           //Activate flag for speed2
        speed3=0;
    }
    else if (BTN3 == 1){
        while(BTN3==1);
        setTimer = 50034;   //Set timer0 to reduce duration
        speed3=1;           //Activate flag for speed3
        speed2=0;
    }
}


void playDO5(){
    
    checkButtons();
    TMR0 = setTimer;
    
    T0CONbits.TMR0ON= 1; //TIMER0 OFF
    
    while( INTCONbits.TMR0IF == 0){
    Speaker = 1;
    __delay_us(478);
 
    Speaker = 0;
    __delay_us(478);
    }

    T0CONbits.TMR0ON= 0;
    INTCONbits.TMR0IF = 0;
    __delay_ms(100);
}

void playDOS5(){
    
    checkButtons();
    TMR0 = setTimer;
    
    T0CONbits.TMR0ON= 1; //TIMER0 OFF
    
    while( INTCONbits.TMR0IF == 0){
    Speaker = 1;
    __delay_us(451);
 
    Speaker = 0;
    __delay_us(451);
    }

    T0CONbits.TMR0ON= 0;
    INTCONbits.TMR0IF = 0;
    __delay_ms(100);
}

void playRE5(){
    
    checkButtons();
    TMR0 = setTimer; 
    
    T0CONbits.TMR0ON= 1; //TIMER0 OFF
    
    while( INTCONbits.TMR0IF == 0){
    Speaker = 1;
    __delay_us(426);
 
    Speaker = 0;
    __delay_us(426);
    }

    T0CONbits.TMR0ON= 0;
    INTCONbits.TMR0IF = 0;
    __delay_ms(100);
}

void playRES5(){
    
    checkButtons();
    TMR0 = setTimer;  
    
    T0CONbits.TMR0ON= 1; //TIMER0 OFF
    
    while( INTCONbits.TMR0IF == 0){
    Speaker = 1;
    __delay_us(402);
 
    Speaker = 0;
    __delay_us(402);
    }

    T0CONbits.TMR0ON= 0;
    INTCONbits.TMR0IF = 0;
    __delay_ms(100);
}

void playMI5(){

    checkButtons();
    TMR0 = setTimer;
    
    T0CONbits.TMR0ON= 1; //TIMER0 OFF
    
    while( INTCONbits.TMR0IF == 0){
    Speaker = 1;
    __delay_us(379);
 
    
    Speaker = 0;
    __delay_us(379);

    }
 
    
    T0CONbits.TMR0ON= 0;
    INTCONbits.TMR0IF = 0;
      __delay_ms(100);

}

void playFA5(){
    
    checkButtons();
    TMR0 = setTimer; 
    
    T0CONbits.TMR0ON= 1; //TIMER0 OFF
    
    while( INTCONbits.TMR0IF == 0){
    Speaker = 1;
    __delay_us(358);
 
    Speaker = 0;
    __delay_us(358);
    }

    T0CONbits.TMR0ON= 0;
    INTCONbits.TMR0IF = 0;
    __delay_ms(100);
}

void playFAS5(){
    
    checkButtons();
    TMR0 = setTimer;   
    
    T0CONbits.TMR0ON= 1; //TIMER0 OFF
    
    while( INTCONbits.TMR0IF == 0){
    Speaker = 1;
    __delay_us(338);
 
    Speaker = 0;
    __delay_us(338);
    }

    T0CONbits.TMR0ON= 0;
    INTCONbits.TMR0IF = 0;
    __delay_ms(100);
}
void playSOL5(){
    
    checkButtons();
    TMR0 = setTimer;
    
    T0CONbits.TMR0ON= 1; //TIMER0 OFF
    
    while( INTCONbits.TMR0IF == 0){
    Speaker = 1;
    __delay_us(319);
    Speaker = 0;
    __delay_us(319);

    }
    T0CONbits.TMR0ON= 0;
    INTCONbits.TMR0IF = 0;
      __delay_ms(100);

}

void playSOLS5(){

    checkButtons();
    TMR0 = setTimer;
    
    T0CONbits.TMR0ON= 1; //TIMER0 OFF
    
    while( INTCONbits.TMR0IF == 0){
    Speaker = 1;
    __delay_us(301);
    Speaker = 0;
    __delay_us(301);

    }
    T0CONbits.TMR0ON= 0;
    INTCONbits.TMR0IF = 0;
      __delay_ms(100);

}

void playLA5(){

    checkButtons();
    TMR0 = setTimer;
    
    T0CONbits.TMR0ON= 1; //TIMER0 OFF
    
    while( INTCONbits.TMR0IF == 0){
    Speaker = 1;
    __delay_us(285);
    Speaker = 0;
    __delay_us(285);

    }
    T0CONbits.TMR0ON= 0;
    INTCONbits.TMR0IF = 0;
      __delay_ms(100);

}

void playLAS5(){

    checkButtons();
    TMR0 = setTimer; 
    
    T0CONbits.TMR0ON= 1; //TIMER0 OFF
    
    while( INTCONbits.TMR0IF == 0){
    Speaker = 1;
    __delay_us(268);
    Speaker = 0;
    __delay_us(268);

    }
    T0CONbits.TMR0ON= 0;
    INTCONbits.TMR0IF = 0;
      __delay_ms(100);

}
void playSI5(){

    checkButtons();
    TMR0 = setTimer;
    
    T0CONbits.TMR0ON= 1; //TIMER0 OFF
    
    while( INTCONbits.TMR0IF == 0){
    Speaker = 1;
    __delay_us(253);
    Speaker = 0;
    __delay_us(253);

    }
    T0CONbits.TMR0ON= 0;
    INTCONbits.TMR0IF = 0;
      __delay_ms(100);

}

void playDO4(){
    
    checkButtons();
    TMR0 = setTimer;  
    
    T0CONbits.TMR0ON= 1; //TIMER0 OFF
    
    while( INTCONbits.TMR0IF == 0){
    Speaker = 1;
    __delay_us(955);
 
    Speaker = 0;
    __delay_us(955);
    }

    T0CONbits.TMR0ON= 0;
    INTCONbits.TMR0IF = 0;
    __delay_ms(100);
}

void playDOS4(){
    
    checkButtons();
    TMR0 = setTimer;
    
    T0CONbits.TMR0ON= 1; //TIMER0 OFF
    
    while( INTCONbits.TMR0IF == 0){
    Speaker = 1;
    __delay_us(902);
 
    Speaker = 0;
    __delay_us(902);
    }

    T0CONbits.TMR0ON= 0;
    INTCONbits.TMR0IF = 0;
    __delay_ms(100);
}

void playRE4(){
    
    checkButtons();
    TMR0 = setTimer;   
    
    T0CONbits.TMR0ON= 1; //TIMER0 OFF
    
    while( INTCONbits.TMR0IF == 0){
    Speaker = 1;
    __delay_us(851);
 
    Speaker = 0;
    __delay_us(851);
    }

    T0CONbits.TMR0ON= 0;
    INTCONbits.TMR0IF = 0;
    __delay_ms(100);
}

void playRES4(){
    
    checkButtons();
    TMR0 = setTimer;   
    
    T0CONbits.TMR0ON= 1; //TIMER0 OFF
    
    while( INTCONbits.TMR0IF == 0){
    Speaker = 1;
    __delay_us(804);
 
    Speaker = 0;
    __delay_us(804);
    }

    T0CONbits.TMR0ON= 0;
    INTCONbits.TMR0IF = 0;
    __delay_ms(100);
}

void playMI4(){

    checkButtons();
    TMR0 = setTimer;
    
    T0CONbits.TMR0ON= 1; //TIMER0 OFF
    
    while( INTCONbits.TMR0IF == 0){
    Speaker = 1;
    __delay_us(759);
 
    
    Speaker = 0;
    __delay_us(759);

    }

    
    T0CONbits.TMR0ON= 0;
    INTCONbits.TMR0IF = 0;
      __delay_ms(100);

}

void playFA4(){
    
    checkButtons();
    TMR0 = setTimer;
    
    T0CONbits.TMR0ON= 1; //TIMER0 OFF
    
    while( INTCONbits.TMR0IF == 0){
    Speaker = 1;
    __delay_us(716);
 
    Speaker = 0;
    __delay_us(716);
    }

    T0CONbits.TMR0ON= 0;
    INTCONbits.TMR0IF = 0;
    __delay_ms(100);
}

void playFAS4(){
    
    checkButtons();
    TMR0 = setTimer;   
    
    T0CONbits.TMR0ON= 1; //TIMER0 OFF
    
    while( INTCONbits.TMR0IF == 0){
    Speaker = 1;
    __delay_us(676);
 
    Speaker = 0;
    __delay_us(676);
    }

    T0CONbits.TMR0ON= 0;
    INTCONbits.TMR0IF = 0;
    __delay_ms(100);
}
void playSOL4(){
 
    checkButtons();
    TMR0 = setTimer;
    
    T0CONbits.TMR0ON= 1; //TIMER0 OFF
    
    while( INTCONbits.TMR0IF == 0){
    Speaker = 1;
    __delay_us(638);
    Speaker = 0;
    __delay_us(638);

    }
    T0CONbits.TMR0ON= 0;
    INTCONbits.TMR0IF = 0;
      __delay_ms(100);

}

void playSOLS4(){
    
    checkButtons();
    TMR0 = setTimer;
    
    T0CONbits.TMR0ON= 1; //TIMER0 OFF
    
    while( INTCONbits.TMR0IF == 0){
    Speaker = 1;
    __delay_us(602);
    Speaker = 0;
    __delay_us(602);

    }
    T0CONbits.TMR0ON= 0;
    INTCONbits.TMR0IF = 0;
      __delay_ms(100);

}

void playLA4(){

    checkButtons();
    TMR0 = setTimer;
    
    T0CONbits.TMR0ON= 1; //TIMER0 OFF
    
    while( INTCONbits.TMR0IF == 0){
    Speaker = 1;
    __delay_us(568);
    Speaker = 0;
    __delay_us(568);

    }
    T0CONbits.TMR0ON= 0;
    INTCONbits.TMR0IF = 0;
      __delay_ms(100);

}

void playLAS4(){

    checkButtons();
    TMR0 = setTimer;
    
    T0CONbits.TMR0ON= 1; //TIMER0 OFF
    
    while( INTCONbits.TMR0IF == 0){
    Speaker = 1;
    __delay_us(536);
    Speaker = 0;
    __delay_us(536);

    }
    T0CONbits.TMR0ON= 0;
    INTCONbits.TMR0IF = 0;
      __delay_ms(100);

}
void playSI4(){

    checkButtons();
    TMR0 = setTimer;
    
    T0CONbits.TMR0ON= 1; //TIMER0 OFF
    
    while( INTCONbits.TMR0IF == 0){
    Speaker = 1;
    __delay_us(506);
    Speaker = 0;
    __delay_us(506);

    }
    T0CONbits.TMR0ON= 0;
    INTCONbits.TMR0IF = 0;
      __delay_ms(100);

}