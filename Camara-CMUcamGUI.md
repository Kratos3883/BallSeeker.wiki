# Seteo y manejo de la camara CMUcamGUI

El codigo implementado para la detección inicial de color se explica en este apartado. 

A la cámara se le pueden enviar una serie de instrucciones e interactuar con ella. 

Al enviarle el comando Get Mean (GM), la cámara retorna una trama compuesta por seis valores

`
S Rmean Gmean Bmean Rdeviation Gdeviation Bdeviation\r
`


***Rmean***, ***Bmean*** y ***Gmean*** son los valores promedio de las componentes del color en formato RGB y ***Rdesviation***, ***Bdesviation*** y ***Gdesviation*** son la desviación estandar de las componentes del color en formato RGB.

Otro comando importante es *Track color* (TC), TC seguido del color que se desea trackear le indica a la cámara que al ubicar ese color en su panorama devuelva al usuario la posición del centro del objeto. 


`TC R+ R- G+ G- B+ B-`

`M mx my x1 y1 x2 y2 pixels confidence\r`


***R+, B+, G+ y R-, G-, B-*** son los valores máximo y mínimo de rojo, verde y azul que puede tener el color que se busca. 

La combinacion de ambos procesos (GM y TC) genera entonces el proceso para poder hacer seguimiento simple y eficiente de un objeto con un determinado color.

Se creo una funcion llamada "Reconfiguracion_Facial", encargada de realizar el proceso de seteo y envio de comandos a la camara. Funciona de la siguiente manera:

```c
void Reconfiguracion_Facial()
```

Se borra la informacion en la camara con el comando CR ó '\r'
```c
	  AS1_SendChar('\r')
```
Luego se le hace el llamado con el comando "GM". ("margarita" se utiliza como variable auxiliar para entrar en distintos ciclos)
```c
          AS1_SendChar('G');
          AS1_SendChar('M');
	  AS1_SendChar('\r');
          margarita = 1;
```
Finalmente se envian constantemente los parametros con los cuales hacer tracking dinamicamente. Se hace de la siguiente forma: 
```c	
TC SRmin SRmax SGmin SGmax SBmin SBmax\r
```
A continuacion se muestra el codigo:
```c	 
	  while(margarita == 1)	
	  {
	    if (estado_cam== 1){    //recibe dos puntos, espera una orden
	    	CodError = AS1_SendChar('T');
	    	CodError = AS1_SendChar('C');
	    	CodError = AS1_SendChar(' ');
	    	
			CodError = AS1_SendChar(((SRmin/100) % 10) + 0x30);
			CodError = AS1_SendChar(((SRmin/10) % 10) + 0x30);
			CodError = AS1_SendChar(((SRmin) % 10) + 0x30);
			
			CodError = AS1_SendChar(' ');
			
			CodError = AS1_SendChar(((SRmax/100) % 10) + 0x30);
			CodError = AS1_SendChar(((SRmax/10) % 10) + 0x30);
			CodError = AS1_SendChar(((SRmax) % 10) + 0x30);
			
			CodError = AS1_SendChar(' ');
			
			CodError = AS1_SendChar(((SGmin/100) % 10) + 0x30);
			CodError = AS1_SendChar(((SGmin/10) % 10) + 0x30);
			CodError = AS1_SendChar(((SGmin) % 10) + 0x30);
			
			CodError = AS1_SendChar(' ');
			
			CodError = AS1_SendChar(((SGmax/100) % 10) + 0x30);
			CodError = AS1_SendChar(((SGmax/10) % 10) + 0x30);
			CodError = AS1_SendChar(((SGmax) % 10) + 0x30);
			
			CodError = AS1_SendChar(' ');
			
			CodError = AS1_SendChar(((SBmin/100) % 10) + 0x30);
			CodError = AS1_SendChar(((SBmin/10) % 10) + 0x30);
			CodError = AS1_SendChar(((SBmin) % 10) + 0x30);
			
			CodError = AS1_SendChar(' ');
			
			CodError = AS1_SendChar(((SBmax/100) % 10) + 0x30);
			CodError = AS1_SendChar(((SBmax/10) % 10) + 0x30);
			CodError = AS1_SendChar(((SBmax) % 10) + 0x30);
			
			CodError = AS1_SendChar('\r');

		      
		    margarita = 0;
		    estado_cam = 0;
	    
```
```