# Seteo y manejo de la camara CMUcamGUI

El codigo implementado para la deteccion inicial de color se explica en este apartado. 

Se partio del principio de que la camara posee un comando llamado "GM"(Get Mean), que al ser enviado a la camara, esta retorna el primer color que se le presente y devuelve una trama con los valores promedio del color del objeto, una trama del tipo S para ser precisos,conformada de la siguiente forma:

`
S Rmean Gmean Bmean Rdeviation Gdeviation Bdeviation\r
`

Esto anterior surge por la necesidad de hacerle tracking al objeto de un determinado color, lo cual se realiza con el comando "TC"(Track Color), el cual recibe los paramentros de color del objeto al que se va a hacer tracking y devuelve una trama del tipo M que contiene los valores de posicion requeridos con respecto al eje de la camara. La trama M esta conformada de la siguiente forma: 

`
M mx my x1 y1 x2 y2 pixels confidence\r
`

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