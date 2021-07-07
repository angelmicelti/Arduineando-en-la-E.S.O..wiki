Siempre he querido implementar un coche controlado con Arduino, con las diferentes posibilidades que éste plantea.  

En este caso, he construido (sí, es sencillo, pero es que es el primero) un coche controlado por bluetooth con cuatro direcciones de movimiento.  

Vamos a ir por partes...


**El chasis 2WD** 

Para este primer proyecto elegí un chasis de los más sencillos: dos motores con reductora como elementos motrices y una rueda loca en el lado opuesto.
La direccionalidad del coche la conseguimos mediante las combinación de las ruedas motrices, según está tabla:
| Motor 1 | Motor 2 | Movimiento del coche |
  | -- | -- | -- |
|Adelante|Adelante| Movimiento **adelante**|
|Adelante|Atrás| Giro a **izquierda**|
|Atrás|Adelante| Giro a **derecha**|
|Atrás|Atrás| Movimiento **atrás**|
---   


**El driver L9110**
---   


**La placa Keyestudio UNO** 
---   


**Programación con Arduinoblocks** 
---   


**Conexión bluetooth**  
---   

**Aplicación Bluetooth Electronics**  


Aunque sería muy molón tener una aplicación específica para el control del coche, de momento me voy a apañar con la aplicación [**Bluetooth Electronics**]().  

Esta aplicación nos permite crear paneles para interaccionar con Arduino vía bluetooth.

---   


