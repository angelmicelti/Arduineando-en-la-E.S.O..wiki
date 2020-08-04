[¿Qué es el formato RTTTL?](https://en.wikipedia.org/wiki/Ring_Tone_Transfer_Language)

### Música al activar un pulsador
Mira [este enlace](http://www.arduinoblocks.com/web/project/196674).  

**Código ArduinoBlocks**
~~~
#include "ABlocks_Button.h"
#include <ABLocks_TimerFreeTone.h>

String s_my_90210;
String s_Beethoven5;

Button button_debounced_2(2,50);

String rtt_melody_2=":d=4,o=5,b=250:c6,c6,a,b,8a,b,g,p,c6,c6,a,8b,8a,8p,g.,p";
Button button_debounced_3(3,50);

String rtt_melody_9=":d=4,o=5,b=125:8a#6,8a6,8g.6,16f6,8a6,8g6,8f6,8d#6,8g6,8f6,16d#6,8d.6,f.6";

void setup()
{
  pinMode(2, INPUT);
pinMode(5, OUTPUT);
pinMode(3, INPUT);
  s_my_90210 = String("90210:d=4,o=5,b=140:8f,8a#,8c6,d.6,2d6,p,8f,8a#,8c6,8d6,8d#6,f6,f.6,2a#.,8f,8a#,8c6,8d6,8d#6,8f6,8g6,f6,8d#6,d#6,d6,2c.6,8a#,a,a#.,g6,8f6,8d#6,8d6,8d#6,8d6,8a#,f ");
  s_Beethoven5 = String("Beethoven5:d=4,o=5,b=150:4g,g,g,1d#,f,f,f,1d");

}


void loop()
{

    if (button_debounced_2.pressed()) {
      TimerFreeToneRtttl(5,(const char *)rtt_melody_2.c_str());

    }
    if (button_debounced_3.pressed()) {
      TimerFreeToneRtttl(5,(const char *)rtt_melody_9.c_str());

    }
    delay(100);

}
	
		
~~~

### Música con ¡un mando a distancia por infrarrojos!
Mira [este enlace](http://www.arduinoblocks.com/web/project/196764).