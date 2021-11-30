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
### Main
```
// Program to display custom characters on 16x2 LCD using PIC18F4550 Microcontroller

// Configuration bits
/* _CPUDIV_OSC1_PLL2_1L,  // Divide clock by 2
   _FOSC_HS_1H,           // Select High Speed (HS) oscillator
   _WDT_OFF_2H,           // Watchdog Timer off
   MCLRE_ON_3H            // Master Clear on
*/
#include <xc.h>
#include <pic18f4550.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

//LCD Control Pins
#define RS LATD0
#define RW LATD1
#define EN LATD2

//LCD Data pins
#define lcdport LATB

//Oscillator Frequency
#define _XTAL_FREQ 4000000  


//Defining functions
void animation();
void LCD_Char(char x);
void LCD_String(const char *);
void LCD_String_xy(char ,const char*);
void lcd_ini();
void lcdcmd(unsigned char);
void lcddata(unsigned char);
void special_char(unsigned char, unsigned char, unsigned char *);
void clear_pos(unsigned char cgram_loc, unsigned char lcd_loc);

void ADC_Init();
void ADC_Read(int channel);
void changePosDino();
void __delay_MS(int duration);

unsigned char data1[]={7,7,23,22,31,31,10,10};         // Bitmap values of "heart" shape
unsigned char data2[]={4,5,21,21,23,28,4,14};
unsigned char data3[]={0,20,20,21,29,7,4,14};

void animationRow1();
void animationRow2();
void animationRow3();
void decideRow();
void increaseScore();
void reduceScore();
void gameOver();

void tmr0ISR();

unsigned char clear[] = {0,0,0,0,0,0,0,0};
int pos = 0xDF;
int scoreInt = 0;
char scoreStr[10];

unsigned int i=0;

char data[10];    
int digital; 
int copy;
float voltage;

int row = 1;

int speedUp = 0;
int SPEED = 60;
int gameFlag = 0;
int rebootTmr=0;

char gameFlagStr[10];


void main(void)
{   
    //Set Freq to 4Mhz
    OSCCONbits.IRCF0=0;
    OSCCONbits.IRCF1=1;
    OSCCONbits.IRCF2=1;
    
    //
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
    
    // 
    
    TRISAbits.TRISA0 = 1; //RA/0AN0 is an input
    ADCON1bits.PCFG = 0xE;//RA0/AN0 is the only analog pin
    
    TRISD=0;			// Configure Port D as output port
	LATD=0;
    
    TRISB=0;			// Configure Port B as output port
	LATB=0;
    
	lcd_ini();			// LCD initialization
    
    ADC_Init();			//Initialize 10-bit ADC/
    
    lcdcmd(0x01);
    
    LCD_String_xy(0x92,"LETS PLAY! :D");
    
    __delay_ms(500);
    
    lcdcmd(0x01);
    
    PORTDbits.RD3 = 1;
    
    LCD_String_xy(0x81,"SCORE");
    
    //Place dinosaur on corresponding row according to ADC
    changePosDino();
    rebootTmr=1;
    
    
    //Play while gameOverFlag is less than 7 (iterations of timer0)
    while(gameFlag<91){
        
        
        if(rebootTmr==1){
        TMR0 = 30034;
        T0CONbits.TMR0ON= 1;
        rebootTmr=0;
        
        }
        //decide in which row to start the animation
        decideRow();
        
        
 
        
        /*sprintf(gameFlagStr, "%d", gameFlag);
        LCD_String_xy(0x8F,gameFlagStr);*/
        
        /*increaseScore();
        
        sprintf(scoreStr, "%d", scoreInt);
        LCD_String_xy(0x8B,scoreStr);*/
        
        //Increase Speed (Difficulty)
        /*    if(gameFlag%15==0)
                SPEED=SPEED-10;
        }*/
    }
   
    gameOver();
     
}
void tmr0ISR(){
    
        if(INTCONbits.TMR0IF == 1){
        gameFlag++;
        T0CONbits.TMR0ON= 0;
        INTCONbits.TMR0IF = 0;
       
        TMR0 = 30034;
        T0CONbits.TMR0ON= 1;
        
    }
        
        if(gameFlag<15)
        SPEED = 50;//

        else if(gameFlag<30)
        SPEED = 40;//

        else if(gameFlag<45)
        SPEED = 30;//

        else if(gameFlag<60)
        SPEED = 20;//

        else if(gameFlag<75)
        SPEED = 10;//

        else
        SPEED = 0;//
        
       /*sprintf(gameFlagStr, "%d", SPEED);
            LCD_String_xy(0x8E,gameFlagStr);*/
}

//decide in which row to start the animation
void decideRow(){
    
    switch(row){
        case 1:
            animationRow1();
            break;
        case 2:
            animationRow2();
            break;
        case 3:
            animationRow3();
            break;
        default:break;
    
    }
}
void animationRow1(){
    
    
        for (int i=223; i>207; i--){               
            
            tmr0ISR();
            //show cactus and then delete it
            special_char(72,i,data2);
            __delay_MS(SPEED);
            special_char(80,i,clear);

            
           //change dinosaur position according to ADC
            changePosDino();
            
            tmr0ISR();
                    
            //__delay_ms(50);
           
           //if dinosaur hasn´t moved when cactus is coming close, then GAME OVER
            if(i==209){
                if(row==1){         
                    reduceScore();
                    //break;
                }
            }
            else
            /*increase score
            scoreInt++;*/
            increaseScore();
            //__delay_ms(50);
            
            //convert score to string and print it
            sprintf(scoreStr, "%d", scoreInt);
            LCD_String_xy(0x8B,scoreStr);
            
            
            
            if(row!=1)
                break;
        }

    }


void animationRow2(){
    
   
       
        
        
        for (int i=159; i>143; i--){
            
            tmr0ISR();
            
            special_char(72,i,data2);
            __delay_MS(SPEED);
            special_char(80,i,clear);

            
            changePosDino();
            
            tmr0ISR();

            //__delay_ms(50);

            if(i==145){
            
                if(row==2){
                    reduceScore();
                    //break;
                }
            }
            else
            /*
            scoreInt++;*/
            
            //__delay_ms(50);
            increaseScore();
            sprintf(scoreStr, "%d", scoreInt);
            LCD_String_xy(0x8B,scoreStr);
            
            
            if(row!=2)
                break;
        }

    }


void animationRow3(){
    

        for (int i=207; i>191; i--){               

            tmr0ISR();
            special_char(72,i,data2);
            __delay_MS(SPEED);
            special_char(80,i,clear);
            
            changePosDino();
            tmr0ISR();
            //__delay_ms(50);
            
            if(i==194){
            
                if(row==3){
                    reduceScore();
                    //break;
                }
            }
            else
            /*
            scoreInt++;
            
            //__delay_ms(50);*/
            
            increaseScore();

            sprintf(scoreStr, "%d", scoreInt);
            LCD_String_xy(0x8B,scoreStr);
            
            if(row!=3)
                break;
  
        }
             
    }

void changePosDino(){
    
    //start ADC reading
    ADC_Read(0);
     __delay_us(10);
     
    //wait for ADC reading to end
    while(ADCON0bits.GO_nDONE==1);
    __delay_ms(50);
    
    digital = (ADRESH*256) | (ADRESL);  //read ADC
    
    
    //if ADC is less than 341, print in first row
    if(digital<341){

        special_char(64,0xD1,data1);
        special_char(80,0xC1,clear);
        special_char(80,0x91,clear);

        row = 1;
     
    }
    else {
        
        //if ADC ia more than 340 and less than 682, print in 2nd row
        if(digital>340 && digital<682 ){ 

            special_char(64,0x91,data1);
            special_char(80,0xC1,clear);
            special_char(80,0xD1,clear);
            row = 2;
        
        } 
        
        //if ADC ia more than 681, print in third row
        else{

            special_char(64,0xC1,data1);
            special_char(80,0xD1,clear);
            special_char(80,0x91,clear);
            row = 3;
        
        }
    }
}

void reduceScore(){
    
    if(gameFlag<15)
    scoreInt--;//

    else if(gameFlag<30)
    scoreInt=scoreInt-2;

    else if(gameFlag<45)
    scoreInt=scoreInt-3;

    else if(gameFlag<60)
    scoreInt=scoreInt-4;

    else if(gameFlag<75)
    scoreInt=scoreInt-5;

    else
    scoreInt=scoreInt-6;
        
    sprintf(scoreStr, "%d", scoreInt);
    
    /*//clear lcd and print score
    lcdcmd(0x01);
    LCD_String_xy(0x81,"SCORE");
    LCD_String_xy(0x8B,scoreStr);
    
    LCD_String_xy(0x94,"GAME OVER");
    
    __delay_ms(1000);*/
}

void increaseScore(){
    if(gameFlag<15)
        scoreInt++;//
        
    else if(gameFlag<30)
    scoreInt=scoreInt+2;

    else if(gameFlag<45)
    scoreInt=scoreInt+3;

    else if(gameFlag<60)
    scoreInt=scoreInt+4;

    else if(gameFlag<75)
    scoreInt=scoreInt+5;

    else
    scoreInt=scoreInt+6;
}

void gameOver(){
    sprintf(scoreStr, "%d", scoreInt);
    
    //clear lcd and print score
    lcdcmd(0x01);
    LCD_String_xy(0x81,"SCORE");
    LCD_String_xy(0x8B,scoreStr);
    
    PORTDbits.RD3 = 0;
    
    LCD_String_xy(0x94,"GAME OVER");
    
    __delay_ms(1000); 

}

//function to delay(ms) according to a given int variable
void __delay_MS(int duration){
    
    while(duration>0){
        __delay_ms(1);
        duration--;
    }
}

//initialize ADC
void ADC_Init()
{    
    TRISA = 0xff;		//Set as input port/
    ADCON1 = 0x0e;  		//Ref vtg is VDD & Configure pin as analog pin/    
    ADCON2 = 0x92;  		/*Right Justified, 4Tad and Fosc/32. */
    ADRESH=0;  			//Flush ADC output Register/
    ADRESL=0;   
}

//start ADC reading
void ADC_Read(int channel)
{
    int digital;
    ADCON0 =(ADCON0 & 0b11000011)|((channel<<2) & 0b00111100);

    //channel 0 is selected i.e.(CHS3CHS2CHS1CHS0=0000)& ADC is disabled/
    ADCON0 |= ((1<<ADON)|(1<<GO));//Enable ADC and start conversion/

}

//print a special character
void special_char(unsigned char cgram_loc, unsigned char lcd_loc, unsigned char *data)
{
	unsigned int j=0;
    lcdcmd(cgram_loc);			// Send location of CGRAM
	while(j<8)
	{
		lcddata(data[j]);		// Send bitmap values of the character
		j++;
	}
	lcdcmd(lcd_loc);			// Send LCD location where the character is to displayed
	lcddata((cgram_loc-64)/8);		// ASCII value of corresponding base address
}

//initialize LCD
void lcd_ini()
{
	lcdcmd(0x38);		// Configure the LCD in 8-bit mode, 2 line and 5x7 font
	lcdcmd(0x0C);		// Display On and Cursor Off
	lcdcmd(0x01);		// Clear display screen
	lcdcmd(0x06);		// Increment cursor
	lcdcmd(0x80);		// Set cursor position to 1st line, 1st column
}

void lcdcmd(unsigned char cmdout)
{
	lcdport=cmdout;		//Send command to lcdport=PORTB
	RS = 0;						
	RW = 0;
	EN = 1;
	__delay_ms(10);
	EN = 0;
}

void lcddata(unsigned char dataout)
{
	lcdport=dataout;	//Send data to lcdport=PORTB
	RS=1;
	RW=0;
	EN=1;
	__delay_ms(10);
	EN=0;
}

void LCD_Char(char dat)
{
	lcdport= dat;            /* Send data to LCD */  
	RS = 1;                /* Data Register is selected */
	EN=1;                  /* High-to-Low pulse on Enable pin to latch data */   
	//NOP();
	EN=0;
	//__delay_ms(1);
}

void LCD_String(const char *msg)
{
	while((*msg)!=0)
	{		
	  LCD_Char(*msg);
	  msg++;	
    	}
		
}

void LCD_String_xy(char pos ,const char *msg)
{
   lcdcmd(pos);
   
    LCD_String(msg);

}

```

### Sonido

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

#define Speaker LATC1  //Output for speaker 
#define _XTAL_FREQ 4000000  

#define BTN1   PORTCbits.RC0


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
int c = 0;

int speed2 = 0;
int speed3 = 0;
int speed4 = 0;
int speed5 = 0;
int speed6 = 0;

void main(void) {
    
//Frecuencia 4MHz
    OSCCONbits.IRCF0=0;
    OSCCONbits.IRCF1=1;
    OSCCONbits.IRCF2=1;
    
//PORTB Digital
    ADCON1bits.PCFG = 0xF;

//Define I/O
    TRISC = 0b00000001;
    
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
    
    while(BTN1 == 1){
        setTimer = 3034;
        playFunkytownSong();
    }
    
    return;
}

void silence (){
     
    if(speed2==1)
    __delay_ms(100);   //esperar
    else if (speed3==1)
        __delay_ms(50);
    else if (speed4==1)
        __delay_ms(30);
    else if (speed5==1)
        __delay_ms(10);
    else if (speed6==1)
        __delay_ms(5);
    else
        __delay_ms(150);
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
    c++;
    if (c < 23){
        while(BTN1==1);
        setTimer = 3034;    //Lower values for timer0 means longer duration
    }
    else if (c < 54){
        while(BTN1==1);
        setTimer = 20034;   //Set timer0 to reduce duration
        speed2=1;           //Activate flag for speed2
        speed3=0;
        speed4=0;
        speed5=0;
        speed6=0;
    }
    else if (c < 94){
        while(BTN1==1);
        setTimer = 40034;   //Set timer0 to reduce duration
        speed2=0;
        speed3=1;           //Activate flag for speed3
        speed4=0;
        speed5=0;
        speed6=0;
    }
    else if (c < 142){
        while(BTN1==1);
        setTimer = 50034;   //Set timer0 to reduce duration
        speed2=0;
        speed3=0;           
        speed4=1;           //Activate flag for speed4
        speed5=0;
        speed6=0;
    }
    else if (c < 181){
        while(BTN1==1);
        setTimer = 60034;   //Set timer0 to reduce duration
        speed2=0;
        speed3=0;           
        speed4=0;           
        speed5=1;           //Activate flag for speed5
        speed6=0;
    }
    else if (c < 250){
        while(BTN1==1);
        setTimer = 80034;   //Set timer0 to reduce duration
        speed2=0;
        speed3=0;           
        speed4=0;           
        speed5=0;           
        speed6=1;           //Activate flag for speed6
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
