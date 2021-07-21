Siempre he querido implementar un coche controlado con Arduino, con las diferentes posibilidades que éste plantea.  

En este caso, he construido (sí, es sencillo, pero es que es el primero) un **coche controlado por bluetooth** con cuatro direcciones de movimiento.  

## **ÍNDICE DE CONTENIDO**  


* [El chasis 2WD](#el-chasis-2WD)  

* [El driver L9110](#el-driver-L9110)  

* [La placa Keyestudio UNO KS0172](#la-placa-Keyestudio-UNO-KS0172)  

* [Programación con Arduinoblocks](#programaci%C3%B3n-con-Arduinoblocks)  

    - [Código principal](#codigo-principal)  
    - [Rutinas de los motores](#rutinas-de-los-motores)
    - [Funciones de movimiento](#funciones-de-movimiento)  

* [Conexión bluetooth](#conexi%C3%B3n-bluetooth)  

* [Aplicación Bluetooth Electronics](#aplicaci%C3%B3n-Bluetooth-Electronics)  


***



## _**El chasis 2WD**_ 

Para este primer proyecto elegí un chasis de los más sencillos: **dos motores con reductora** como elementos motrices situados en la parte trasera del chasis, y una **rueda loca situada** en la parte delantera.    

![Chasis 2WD](https://github.com/angelmicelti/Arduineando-en-la-E.S.O./blob/master/wiki/CocheBT/Chasis2WD.png "Chasis 2WD")  

En el siguiente esquema indico el nombre de los motores:  

![Planta del coche](https://github.com/angelmicelti/Arduineando-en-la-E.S.O./blob/master/wiki/CocheBT/CochePlanta.png "Motores del coche")  


La orientación del coche la consigo mediante las combinación de las ruedas motrices, según lo que se indica en esta tabla:
| MOTOR 1 | MOTOR 2 | MOVIMIENTO DEL COCHE|
  | :-: | :-: | :-: |
| Adelante | Adelante | Movimiento **adelante**|
| Adelante | Atrás | Giro a **izquierda**|
| Atrás | Adelante | Giro a **derecha**|
| Atrás | Atrás | Movimiento **atrás**|
---   


## _**El driver L9110**_  
Es bien sabido que un motor de corriente continua, dado su consumo de corriente, no puede conectarse directamente a la placa de Arduino. Necesita lo que conocemos como **driver**.
Existen diferentes tipos de driver para motores D.C., dependiendo del consumo de corriente del motor.  

El **circuito integrado (chip) L293D** nos permite controlar dos motores D.C., aunque necesita de una placa protoboard y de realizar un cableado que siempre nos puede fallar (al menos, eso dicta la experiencia).  

![Driver L293D](https://github.com/angelmicelti/Arduineando-en-la-E.S.O./blob/master/wiki/CocheBT/L293D.jpg "Chip L293D")  

Recientemente he adquirido en AliExpress un PCB en el que el driver viene ya montado y solo tenemos que cablear directamente a Arduino. Aquí os dejo una imagen del mismo, así como un [este enlace](https://es.aliexpress.com/item/32656141873.html?spm=a2g0s.9042311.0.0.274263c0rgSaAy) por si queréis haceros con él.

![Driver L293D en circuito PCB](https://github.com/angelmicelti/Arduineando-en-la-E.S.O./blob/master/wiki/CocheBT/L293DPCB.jpg "Driver L293D en circuito PCB")  


El **shield L293N** nos permite controlar también dos motores de D.C., pero puede resultar excesivo para mi sencillo proyecto, que no va a consumir demasiada corriente.  

![Driver L293N](https://github.com/angelmicelti/Arduineando-en-la-E.S.O./blob/master/wiki/CocheBT/L298N.jpg "Driver L298N")  

Trasteando por el equipamiento que tenía por casa, encontré otro driver, el **L9110**, que permite controlar dos motores D.C. que no consuman más de 1 A cada uno. ¡Pues este iba a ser el que iba a usar! Aquí te dejo una imagen para que lo reconozcas.  

![Driver L9110](https://github.com/angelmicelti/Arduineando-en-la-E.S.O./blob/master/wiki/CocheBT/L9110.jpg "Driver L9110")  

El pinout de esta placa lo puedes apreciar en esta otra imagen:
![Pinout del driver L9110](https://github.com/angelmicelti/Arduineando-en-la-E.S.O./blob/master/wiki/CocheBT/L9110Pinout.jpg "Pinout del driver L9110")  

Los motores los conectaré a los terminales de color verde. Por otra parte, en los pines de la izquierda conectaré los cables que irán a Arduino, según la siguiente distribución:  

MOTOR | TERMINAL | COLOR DEL CABLE | PIN ARDUINO
:-: | :-: | :-: | :-: 
1 | B-1 | Azul | D12
1 | B-2 | Amarillo | D11
2 | A-1 | Naranja | D10
2 | A-2 | Marrón | D9  

Aquí dejo una imagen en detalle de la conexión de estos cables:  


![Conexión cables a driver L9110](https://github.com/angelmicelti/Arduineando-en-la-E.S.O./blob/master/wiki/CocheBT/L9110Cables.jpg "Conexión de los cables al driver L9110")  

---   


## _**La placa Keyestudio UNO KS0172**_  

La placa [Keyestudio UNO KS0172](https://wiki.keyestudio.com/Ks0172_keyestudio_UNO_with_Pin_Header_Interface)  se comporta exactamente igual que un Arduino UNO, pero tiene tres pines por cada entrada/salida: uno de alimentación, otro de masa, y otro de señal.  

Esto nos permite una conexión mucho más cómoda para determinados sensores y actuadores que vienen integrados en PCB con estos tres terminales. Esto puede verse en la siguiente imagen:   

![Placa Keyestudio KS0172](https://github.com/angelmicelti/Arduineando-en-la-E.S.O./blob/master/wiki/CocheBT/KS0172.jpg "Placa Keyestudio KS0172")  

Podemos ver una imagen de detalle en la que se muestran las conexiones de los cables de los motores (procedentes del driver L9110) a esta placa:  

![Conexión cables a Arduino](https://github.com/angelmicelti/Arduineando-en-la-E.S.O./blob/master/wiki/CocheBT/L9110UNO.jpg "Conexión de los cables del driver L9110 a la placa UNO")  

La alimentación del driver la he tomado de los terminales de alimentación del pin D13.

Finalmente, otra imagen en la que se muestra la conexión de los cables procedentes del módulo bluetooth. He aprovechado para conectar la alimentación del módulo en los pines de alimentación del pin D1:  

![Conexión de los cables procedentes del módulo HC-06](https://github.com/angelmicelti/Arduineando-en-la-E.S.O./blob/master/wiki/CocheBT/BTCablesUNO.jpg "Conexión de los cables procedentes del módulo HC-06 a la placa")  


---   


## _**Programación con Arduinoblocks**_   


Podría hacer el programa en el IDE de Arduino pero, existiendo esta herramienta maravillosa que es [Arduinoblocks](http://www.arduinoblocks.com),  ¿para qué nos vamos a quebrar la cabeza? ¡Gracias, Juanjo!  

Pues bien, el código que he creado se puede dividir en tres partes:  

### _CODIGO PRINCIPAL_  
El código principal, como todo programa de Arduino, consta del **bloque de inicialización** (que se ejecuta al comienzo del programa) y del **bucle** (que se repite indefinidamente). En el bloque de inicialización declaro el módulo bluetooth, a una velocidad de 9600 baudios.  


En el bucle nos preguntamos continuamente por los datos recibidos a través del puerto serie. Se pueden recibir hasta 5 caracteres diferentes: U, R, D, L y S. Al recibir uno de estos caracteres, se llama a una función, según lo recogido en la siguiente tabla:  

CARÁCTER RECIBIDO | FUNCIÓN A LA QUE SE LLAMA
:-: | :-:
U | ADELANTE
R | DERECHA
D | ATRÁS
L | IZQUIERDA
S | STOP  

Estas funciones las detallo [aquí](#funciones-de-movimiento).


![Programa (1)](https://github.com/angelmicelti/Arduineando-en-la-E.S.O./blob/master/wiki/CocheBT/Programa1Principal.png "Inicialización y bucle")  


### _RUTINAS DE LOS MOTORES_  

Para programar estas rutinas de los motores, que no son sino funciones, he tenido en cuenta que:
- Los pines de control del motor 1 procedentes del driver L9110 están conectados a los terminales 12 y 11 de Arduino.  
- Los pines de control del motor 2 procedentes del driver L9110 están conectados a los terminales 10 y 9 de Arduino.  

Aquí pongo una tabla con todas las combinaciones que nos van a salir:  

PIN 12 | PIN 11 | MOVIMIENTO DEL MOTOR 1 | FUNCIÓN| PIN 10 | PIN 9 | MOVIMIENTO DEL MOTOR 2 | FUNCIÓN | ESTADO DEL COCHE
:-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
ON  | OFF | ATRÁS | M1Atras | OFF | ON | ATRÁS | M2Atras| ATRÁS
OFF | OFF | PARADO | M1Parado | OFF | OFF | PARADO | M2Parado | PARADO
ON  | ON | PARADO | M1Parado | ON | ON | PARADO | M2Parado | PARADO
OFF  | ON | ADELANTE | M1Adelante | ON | OFF | ADELANTE | M2Adelante | ADELANTE
ON  | OFF | ATRÁS | M1Atras | ON | OFF | ADELANTE | M2Adelante | DERECHA
OFF  | ON | ADELANTE | M1Adelante | OFF | ON | ATRÁS | M2Atras | IZQUIERDA  

Con esto, los bloques de programación de estas rutinas quedan así:  

![Programa (3)](https://github.com/angelmicelti/Arduineando-en-la-E.S.O./blob/master/wiki/CocheBT/Programa3RutinasMotores.png "Rutinas para el movimiento de los motores")  



### _FUNCIONES DE MOVIMIENTO_  

Para simplificar el código, me ha parecido interesante crear funciones con nombres iguales a la dirección en la que quiero el movimiento. Esto hace el movimiento y la programación más intuitivos.  

Recojo la idea en esta tabla:  

FUNCIÓN | RUTINAS | RESULTADO
:-: | :-: | :-:
ADELANTE | M1Adelante + M2Adelante | El coche se mueve hacia adelante
DERECHA| M1Atras + M2Adelante | El coche rota hacia la derecha
ATRAS | M1Atras + M2Atras | El coche se mueve hacia atrás
IZQUIERDA | M1Adelante + M2Atras | El coche rota hacia la izquierda
STOP | M1Parado + M2Parado | El coche se para  

Y aquí la imagen de cómo quedan estos bloques en Arduinoblocks:  

![Programa (2)](https://github.com/angelmicelti/Arduineando-en-la-E.S.O./blob/master/wiki/CocheBT/Programa2FuncionesMovimiento.png "Funciones para el movimiento del coche")  


---   


## _**Conexión bluetooth**_   

La conexión bluetooth la voy a realizar mediante un transceptor del tipo HC-06 como el que ves en la siguiente imagen:  

[![Transceptor bluetooth HC-06](https://github.com/angelmicelti/Arduineando-en-la-E.S.O./blob/master/wiki/CocheBT/hc06.jpg "Transceptor bluetooth HC-06")](http://wiki.sunfounder.cc/index.php?title=Bluetooth_Transceiver_Module_HC-06)  

El HC-06 tiene dos pines de alimentación (Vcc y GND) y dos pines de datos (Rx y Tx). Los conecto con cables de diferente color para distinguirlos fácilmente. Veamos la siguiente imagen:  

![Conexión de cables en el módulo HC-06](https://github.com/angelmicelti/Arduineando-en-la-E.S.O./blob/master/wiki/CocheBT/ConexionHC06.jpg "Conexión de cables en el módulo HC-06")  

Posteriormente, el otro extremo de cada cable lo llevo a la placa Keyestudio UNO, teniendo en cuenta que el Tx del bluetooth debe conectarse con el Rx de la placa y el Rx del bluetooth debe conectarse al Tx de la placa.  Los cables de alimentación los pongo en los pines de alimentación de D1, como indica la imagen:  

![Conexión de cables a la placa Arduino UNO](https://github.com/angelmicelti/Arduineando-en-la-E.S.O./blob/master/wiki/CocheBT/ConexionUNO.jpg "Conexión de cables a la placa Arduino UNO")  

**OJO**: es fundamental que cuando cargue el programa a la placa desconecte los pines D0 y D1, para dejar libre el puerto serie. Una vez cargado el programa, los vuelvo a conectar.

---   

## _**Aplicación Bluetooth Electronics**_  


Aunque sería muy molón tener una aplicación específica para el control del coche (lo dejo para más adelante, con [AppInventor](http://http://ai2.appinventor.mit.edu/), de momento me voy a apañar con la aplicación [Bluetooth Electronics](https://www.keuwl.com/apps/bluetoothelectronics/), disponible en el [**Play Store de Android**](https://play.google.com/store/apps/details?id=com.keuwl.arduinobluetooth).  

[![Aplicación Bluetooth Electronics para Android](https://github.com/angelmicelti/Arduineando-en-la-E.S.O./blob/master/wiki/CocheBT/BluetoothElectronics.jpg "Aplicación Bluetooth Electronics para Android")](https://www.keuwl.com/apps/bluetoothelectronics/)  


Esta aplicación nos permite crear paneles para interaccionar con Arduino vía bluetooth de una forma muy sencilla.  

Para controlar el coche he creado el siguiente panel:  

![Panel de control para el coche 2WD](https://github.com/angelmicelti/Arduineando-en-la-E.S.O./blob/master/wiki/CocheBT/PanelControl.jpg "Panel de control para el coche 2WD")  

Los botones con flechas sirven para mover el vehículo en la dirección indicada por la flecha. El botón que contiene un aspa sirve para detener el movimiento.  

[Aquí](https://raw.githubusercontent.com/angelmicelti/Arduineando-en-la-E.S.O./master/wiki/CocheBT/ControlBluetoothCoche.kwl) se puede descargar este panel de control.  


La interacción con el programa de Arduino es muy sencilla: cada botón envía, por el puerto serie, un carácter al ser pulsado, según la tabla siguiente:  


| BOTÓN | IMAGEN | CARÁCTER ENVIADO | FUNCIÓN |
| :-: | :-: | :-: | :-: |
| Flecha arriba | ![Flecha UP](https://github.com/angelmicelti/Arduineando-en-la-E.S.O./blob/master/wiki/CocheBT/U.jpg "Flecha arriba") | U | Movimiento hacia adelante |
| Flecha derecha | ![Flecha RIGHT](https://github.com/angelmicelti/Arduineando-en-la-E.S.O./blob/master/wiki/CocheBT/R.jpg "Flecha derecha") | R | Giro hacia la derecha |
| Flecha abajo | ![Flecha DOWN](https://github.com/angelmicelti/Arduineando-en-la-E.S.O./blob/master/wiki/CocheBT/D.jpg "Flecha abajo") |D | Movimiento hacia atrás |
| Flecha izquierda | ![Flecha LEFT](https://github.com/angelmicelti/Arduineando-en-la-E.S.O./blob/master/wiki/CocheBT/L.jpg "Flecha izquierda") | L | Giro hacia la izquierda |
| Aspa | ![STOP](https://github.com/angelmicelti/Arduineando-en-la-E.S.O./blob/master/wiki/CocheBT/S.jpg "Parada") | S | Parada |
---   

El programa principal decide, en función del carácter recibido, sobre la acción a tomar.
