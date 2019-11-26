# [Contenido](#Contenido)
* [Introducción](#Introducción)
* [Componentes necesarios para el montaje](#Componentes-necesarios-para-el-montaje)
  - [Sensor infrarrojo TCRT5000](#Sensor-infrarrojo-TCRT5000)
  - [Pantalla LCD](#Pantalla-LCD)
  - [Arduino UNO](#Arduino-UNO)
* [Simulación en TinkerCAD](#Simulación-en-TinkerCAD)
* [Programación](#Programación)
  - [Arduinoblocks](#Arduinoblocks)
  - [Código Arduino](#Código-Arduino)
* [Análisis de los resultados](#Análisis-de-los-resultados)
* [Vídeo del montaje](#Vídeo-del-montaje)
* [Futuras mejoras (TO-DO)](#Futuras-mejoras-TO-DO)
---

# [Introducción](#Contenido)

Habéis presentado un proyecto en la Semana de la Ciencia y la Tecnología consistente en el estudio del movimiento en un plano inclinado, indicando que las características del movimiento de la bola no dependía de su masa, sino de la aceleración de la gravedad y de la inclinación del plano.
La ecuación del movimiento para una caída libre nos dice:  

<p align="center">

<img src="https://github.com/angelmicelti/Arduineando-en-la-E.S.O./blob/master/wiki/plano2018/f1.png" title="Expresión (1)">
<div align="center">Expresión (1)</div>

</p>  


 
Teniendo en cuenta que tanto el espacio recorrido inicialmente, como la velocidad inicial los vamos a tomar como cero, la ecuación nos quedaría:  


<p align="center">

<img src="https://github.com/angelmicelti/Arduineando-en-la-E.S.O./blob/master/wiki/plano2018/f2.png" title="(Expresión 2)">
<div align="center">Expresión (2)</div>

</p>  


 
Teniendo en cuenta las características geométricas del plano inclinado, puede decirse que, en función de su ángulo de inclinación, α, la aceleración valdrá:  


<p align="center">

<img src="https://github.com/angelmicelti/Arduineando-en-la-E.S.O./blob/master/wiki/plano2018/f3.png" title="(Expresión 3)">
<div align="center">Expresión (3)</div>

</p>  

Sustituyendo esto en la ecuación anterior, tendremos:  

<p align="center">

<img src="https://github.com/angelmicelti/Arduineando-en-la-E.S.O./blob/master/wiki/plano2018/f4.png" title="(Expresión 4)">
<div align="center">Expresión (4)</div>

</p>  
 
Y, si ahora despejamos el valor de “g”, tendremos:  

<p align="center">

<img src="https://github.com/angelmicelti/Arduineando-en-la-E.S.O./blob/master/wiki/plano2018/f5.png" title="(Expresión 5)">
<div align="center">Expresión (5)</div>

</p>  



Esta última expresión nos está diciendo que si conocemos el _espacio recorrido_ por la bola al caer, el _tiempo_ que ha tardado en hacerlo y el _ángulo de inclinación_ del plano, podremos estimar el valor de la aceleración de la gravedad, g.
Pues bien, para conocer el tiempo de caída es para lo que vamos a diseñar nuestro montaje.  


# [Componentes necesarios para el montaje](#Contenido)  

## [Sensor de Infrarrojos TCRT5000](#Contenido)


Montaremos dos: uno en el inicio del recorrido, para disparar el contador de tiempo, y otro al final, para detenerlo.
 
Podemos consultar su datasheet en [este enlace](https://www.vishay.com/docs/83760/tcrt5000.pdf). Podemos verlo en estado de reposo (1) o activo (2)

| ESTADO DE REPOSO |   ESTADO ACTIVO    |
| :---: |  :---:  |
| ![Sensor OFF](https://github.com/angelmicelti/Arduineando-en-la-E.S.O./blob/master/wiki/plano2018/tcrt5000OFF.png) | ![Sensor ON](https://github.com/angelmicelti/Arduineando-en-la-E.S.O./blob/master/wiki/plano2018/tcrt5000ON.png) | 
| (1) |  (2)  |
 		 

## [Pantalla LCD](#Contenido)  

Es el componente que utilizaremos para mostrar la información  
![Sensor OFF](https://github.com/angelmicelti/Arduineando-en-la-E.S.O./blob/master/wiki/plano2018/LCD.png) 

## Arduino Uno
La tarjeta controladora para la que escribiremos nuestro programas.


*CONEXIONADO DE LOS PINES DE ARDUINO*  


| PIN   |   OPERADOR    |
| :---: |  :---:  |
| 2    | D0 Sensor Infrarrojo Superior | 
| 3    | D0 Sensor Infrarrojo Inferior | 
| 4    | Botón pull-down               | 
| 6    | LCD PIN4 (RS, Register Select)| 
| 7    | LCD PIN6 (Enable)| 
| 8    | LCD PIN14 = D7| 
| 9    | LCD PIN13 = D6| 
| 10   | LCD PIN12 = D5| 
| 11   | LCD PIN11 = D4| 
| 13   | LED indicador de estado de la medición de tiempo ON = midiendo| 

*PINOUT DEL LCD 1602C*

| PIN LCD |   FUNCIÓN  | CONEXIÓN |
| :---: |  :---:  | :---:  |
| 1    | GND alimentación | GND |
| 2    | Vcc alimentación | +5V |
| 3    | Regulación contraste  | Potenciómetro |
| 4    | Register Select, RS   | PIN 6 |
| 5    |  Read/Write  | GND  |
| 6    | ENABLE   | PIN 7 |
| 7    | D0   |  |
| 8   |  D1   |  |
| 9   | D2   |  |
| 10   | D3  |  |
| 11   | D4  | PIN 11 |
| 12   | D5  | PIN 10 |
| 13   | D6  | PIN 9 |
| 14   | D7  | PIN 8 |
| 15   | Vcc LED backlight  | +5 V (con R = 220𝛺)  |
| 16   | GND LED backlight  | GND |

 

## [Simulación en TinkerCAD](#Contenido)  

En [este otro enlace](https://www.tinkercad.com/things/2kSddm7fYfg) podemos ver una simulación en TinkerCAD del montaje, en la que hemos sustituido los TCRT5000 por dos pulsadores del tipo pushbutton, dado que en TinkerCAD no encontramos a los sensores infrarrojos (se podría haber hecho un montaje similar con una barrera fotoeléctrica, por ejemplo).

![Montaje](https://github.com/angelmicelti/Arduineando-en-la-E.S.O./blob/master/wiki/plano2018/montaje.png "Montaje en TinkerCAD")

## [Programación](#Contenido)
### [Programación en Arduinoblocks](#Contenido)

Hemos desarrollado este programa en Arduinoblocks:  
![Programa en Arduinoblocks](https://github.com/angelmicelti/Arduineando-en-la-E.S.O./blob/master/wiki/plano2018/Cron%C3%B3metroAB.png)

que está disponible en [este enlace](http://www.arduinoblocks.com/web/project/28862)  

### [Código Arduino](#Contenido)
 
~~~cpp

#include <LiquidCrystal.h>

double tiempo1;
double tiempo2;
double tiempo3;
double Marcha;
double tiempo4;
double TiempoCaida;

LiquidCrystal lcd(6,7,11,10,9,8);

void setup()
{
  lcd.begin(16, 2);

pinMode(2, INPUT);
pinMode(13, OUTPUT);
pinMode(3, INPUT);
  tiempo1 = 0;
  tiempo2 = 0;
  tiempo3 = 0;
  tiempo4 = 0;
  TiempoCaida = 0;
  Marcha = 0;

}


void loop()
{

    if ((!digitalRead(2))) {
      lcd.clear();
      Marcha = 1;
      digitalWrite(13, HIGH);
      tiempo2 = millis();
      while (!((Marcha == 0))) {
        tiempo4 = millis();
        lcd.setCursor(0, 0);
        lcd.print(String("Contando: "));
        lcd.setCursor(10, 0);
        lcd.print(((((tiempo4 - tiempo2)) / 1000)));
        lcd.setCursor(15, 0);
        lcd.print(String("s"));
        if ((!digitalRead(3))) {
          Marcha = 0;

        }
      }
      tiempo3 = millis();
      TiempoCaida = (tiempo3 - tiempo2);
      lcd.setCursor(0, 0);
      lcd.print(String("Tiempo de caida: "));
      lcd.setCursor(1, 1);
      lcd.print(((TiempoCaida / 1000)));
      lcd.setCursor(7, 1);
      lcd.print(String("segundos"));
      digitalWrite(13, LOW);

    }
    digitalWrite(13, LOW);

}
	
		
~~~

## [Análisis de los resultados](#Contenido)

Hemos hecho varias simulaciones en el taller, cambiando el ángulo del plano, y hemos recogido los resultados obtenidos en el cálculo de “g” en una hoja de cálculo de Google, que puedes ver en [este enlace](https://docs.google.com/spreadsheets/d/1a_K5dn2oWi4HlMN_HgPRX2sAh0X7Iiao06RbShcX1Ik/edit?usp=sharing).


Observamos que el resultado obtenido empeora para ángulos grandes.
## [Vídeo del montaje y el funcionamiento](#Contenido)

[![Haz clic para ir al vídeo](http://img.youtube.com/vi/6DmfAH4QTb8/0.jpg)](https://youtu.be/6DmfAH4QTb8 "Pulsa para ver el vídeo")


## [Futuras mejoras (TO-DO)](#Contenido)
Buscar una explicación a lo que se ha citado en el apartado anterior.
