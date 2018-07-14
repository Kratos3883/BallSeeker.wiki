# Seteo y manejo de la camara CMUcamGUI

El codigo implementado para la deteccion inicial de color se explica en este apartado. Se parte del principio de que la camara posee un comando llamado "GM"(Get Mean), que al ser enviado a la camara, esta detecta el primer color que se le presente y devuelve una trama con los valores promedio del color del objeto.

Esto anterior surge por la necesidad de hacerle tracking al objeto de un determinado color, lo cual se realiza con el comando "TC"(Track Color), el cual recibe los paramentros de color del objeto al que se va a hacer tracking y devuelve la trama que contiene los valores de posicion requeridos con respecto al eje de la camara. La combinacion de ambos procesos (GM y TC) genera entonces 

 
```c
void Reconfiguracion_Facial()
  {
	 	  
	  AS1_SendChar('\r'); //limpiar info en cámara
	  
	  margarita = 0;
	  
	  while(margarita == 0)
	  {
	    if (estado_cam== 1){    //
	      for(i = 0; i < Reg_len; i++){
	        CodError = AS1_SendChar(Reg_code[i]);	//Configuración de registros
	        //Cpu_Delay100US(1);
	      }
	      margarita = 1;
	      estado_cam = 0;
	    }
	  }	    

	  while(margarita == 1)	
	  {
	    if(estado_cam == 1)
	      {
		 	AS1_SendChar('G');
		  	AS1_SendChar('M');
		  	AS1_SendChar('\r');
		  	estado_cam = 0;
	        margarita = 0;
	      }
	  }
	  
	  while(margarita == 0)	
	  {
	    if(estado_cam == 1)
	      {
	        CodError = AS1_SendChar('\r');	//limpiar info en cámara
	        estado_cam = 0;
	        margarita = 1;
	      }
	  }
	  	  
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
	    
	    }

	  }

}
```