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
``` * File:   main.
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

#define SONG1   PORTBbits.RB0
#define SONG2   PORTBbits.RB1
#define SONG3   PORTBbits.RB2  




int periodFour[12] = {955, 902, 851, 804, 759, 716, 676, 638, 602, 568, 536, 506}; // T/2 in microsecs
int periodFive[12] = {478, 451, 426, 402, 379, 358, 338, 319, 301, 285, 268, 253}; // T/2 in microsecs octave higher

void playNote(int noteID, int count, int octave);
void silence ();
void playMarioSong();
void playTaylorSong();
void playFunkytownSong();
void delay_us(int delay);
void delay_ms(int delay);
void selectNoteFour(int noteID);
void selectNoteFive(int noteID);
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
    if (SONG1 == 1)
        playMarioSong();
    else if  (SONG2 == 1)
        playTaylorSong();
    else if (SONG3 == 1)
        playFunkytownSong();
    
   // __delay_ms(100);
    }
    
    return;
}

void playNote(int noteID, int count, int octave){ //receives note, duration and octave
    
  
    int periodUS;
    
   
    
    if (octave == 4)
    periodUS = periodFour[noteID];
    
    else if (octave == 5)
        periodUS = periodFive[noteID];
 
    int time = count * 500; //cada tiempo vale 500 ms (medio segundo)
    
    int loop = (time *1000)/(periodUS*2); //number of times the note is going to be repeated
    
   
   // int i = loop;
    
    /*do{
    //Test = 1; 
    Speaker = 1;
    delay_us(periodUS);
    
    Speaker = 0;
    delay_us(periodUS);
   
    i--;
    
    }while(i>0);
     */
    /*
    TMR0L = 3034;
    TMR0H = (3034)>>8;
    */
    
    switch(octave){
        
        case 4 : selectNoteFour(noteID);break;
        case 5 : selectNoteFive(noteID);break;
        default: break;
    
    }
    
    
    __delay_ms(100);
    
}

void silence (){
    
   // int wait = count * 500; //número de silencios x duración de un tiempo

    __delay_ms(200);   //esperar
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
    
/*
playNote(MI,1, 5);
playNote(MI,1, 5);
playNote(MI,1, 5);
playNote(DO,1, 5);

playNote(MI,1, 5);
playNote(SOL,1, 5);
silence(2);

 * 
playNote(SOL,1, 4);
playNote(DO,1, 5);
playNote(SOL,1, 4);
playNote(MI,1, 4);

 * 
playNote(LA,1, 4);
playNote(SI,1, 4);
playNote(LAs,1, 4);
playNote(LA,1, 4);

playNote(SOL,1, 4);
playNote(MI,1, 4);
playNote(SOL,1, 4);
playNote(LA,1, 5);

playNote(FA,1, 5);
playNote(SOL,1, 5);
playNote(MI,1, 5);
playNote(DO,1, 5);

playNote(RE,1, 5);
playNote(SI,1, 4);
playNote(DO,1, 5);
playNote(SOL,1, 4);

playNote(DO,1, 5);
playNote(SOL,1, 4);
playNote(MI,1, 4);

 * 
 * 
playNote(LA,1, 4);
playNote(SI,1, 4);
playNote(LAs,1, 4);
playNote(LA,1, 4);

playNote(SOL,1, 4);
playNote(MI,1, 4);
playNote(SOL,1, 4);
playNote(LA,1, 5);

playNote(FA,1, 5);
playNote(SOL,1, 5);
playNote(MI,1, 5);
playNote(DO,1, 5);

playNote(RE,1, 5);
playNote(SI,1, 4);
playNote(DO,1, 5);
playNote(SOL,1, 4);
*/   

}

void playTaylorSong(){
    playLAS5();
    playLAS5();
    playLAS5();
    playLAS5();
    playSOL5();
    playLAS5();
    silence();
    
    playLAS5();
    playLAS5();
    playRE5();
    playRE5();
    playDO5();
    playDO5();
    
    playDO5();
    playDO5();
    playDO5();
    playDO5();
    playDO5();
    playSI5();
    playSI5();
    
    playSI5();
    playSI5();
    playSI5();
    playSI5();
    playSI5();
    playSOL5();
    playSOL5();
    playLAS5();
    
    
    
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


void playDO5(){
    TMR0L = 3034;
    TMR0H = (3034)>>8;  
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
    TMR0L = 3034;
    TMR0H = (3034)>>8;  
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
    TMR0L = 3034;
    TMR0H = (3034)>>8;  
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
    TMR0L = 3034;
    TMR0H = (3034)>>8;  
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

//TMR0 = 0x85ED;
    TMR0L = 3034;
    TMR0H = (3034)>>8;
    Test = 1;
    T0CONbits.TMR0ON= 1; //TIMER0 OFF
    
    while( INTCONbits.TMR0IF == 0){
    Speaker = 1;
    __delay_us(379);
 
    
    Speaker = 0;
    __delay_us(379);

    }
    Test = 0;
    
    T0CONbits.TMR0ON= 0;
    INTCONbits.TMR0IF = 0;
      __delay_ms(100);

}

void playFA5(){
    TMR0L = 3034;
    TMR0H = (3034)>>8;  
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
    TMR0L = 3034;
    TMR0H = (3034)>>8;  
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

    TMR0L = 3034;
    TMR0H = (3034)>>8;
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

    TMR0L = 3034;
    TMR0H = (3034)>>8;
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

    TMR0L = 3034;
    TMR0H = (3034)>>8;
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

    TMR0L = 3034;
    TMR0H = (3034)>>8;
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

    TMR0L = 3034;
    TMR0H = (3034)>>8;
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
    TMR0L = 3034;
    TMR0H = (3034)>>8;  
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
    TMR0L = 3034;
    TMR0H = (3034)>>8;  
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
    TMR0L = 3034;
    TMR0H = (3034)>>8;  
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
    TMR0L = 3034;
    TMR0H = (3034)>>8;  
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

//TMR0 = 0x85ED;
    TMR0L = 3034;
    TMR0H = (3034)>>8;
    Test = 1;
    T0CONbits.TMR0ON= 1; //TIMER0 OFF
    
    while( INTCONbits.TMR0IF == 0){
    Speaker = 1;
    __delay_us(759);
 
    
    Speaker = 0;
    __delay_us(759);

    }
    Test = 0;
    
    T0CONbits.TMR0ON= 0;
    INTCONbits.TMR0IF = 0;
      __delay_ms(100);

}

void playFA4(){
    TMR0L = 3034;
    TMR0H = (3034)>>8;  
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
    TMR0L = 3034;
    TMR0H = (3034)>>8;  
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

    TMR0L = 3034;
    TMR0H = (3034)>>8;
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

    TMR0L = 3034;
    TMR0H = (3034)>>8;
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

    TMR0L = 3034;
    TMR0H = (3034)>>8;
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

    TMR0L = 3034;
    TMR0H = (3034)>>8;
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

    TMR0L = 3034;
    TMR0H = (3034)>>8;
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
void delay_us(int delay) {
   
    while(delay--) {
        __delay_us(1);
    }
}
void delay_ms(int delay) {
    while(delay--) {
        __delay_ms(1);
    }
}

void Mel_1(){
    
}

void Mel_1(){
    
}