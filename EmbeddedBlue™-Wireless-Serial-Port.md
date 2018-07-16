El modulo Bluetooth sirvió de comunicación entre la PC y el microcontrolador abordo del robot.

Inicialmente se le cambio el nombre (eb501-SER -> Atreus) utilizando el comando "Set Name":

`
set name value<CR> 
`

Luego, los datos recibidos por bluetooth fueron tratados como si hubiesen sido recibidos por puerto serial, se utiliza el comando AS2_RecvChar() en el microcontrolador: 

```c
void  AS2_OnRxChar(void)
{
	Bit6_NegVal();
	AS2_RecvChar(&rChar);
	if(rChar==0xFF)
		bypass1=1;	//Recibi trama desde el bluetooth
	else if(bypass1)
	{	
		r_n=rChar;      //Lo siguiente en la trama son instrucciones para el motor r_n
		bypass1=0;
		bypass2=1;
	}
	else if (bypass2)
	{
		v_b=rChar;      //Lo siguiente en la trama son instrucciones para el motor v_b
		bypass2=0;
		
	}
	
	
	
}
```

Desde el pathplanner se envía desde el puerto rfcomm0, puerto que maneja los protocolos para transmisión bluetooth.

```python
ser = serial.Serial(
	    port='/dev/rfcomm0',
	    baudrate=9600,
	    parity=serial.PARITY_NONE,
	    stopbits=serial.STOPBITS_ONE,
	    bytesize=serial.EIGHTBITS
	)

try:
    if ser.isOpen():
        ser.close()
    ser.open()
except Exception:
    print('Error abriendo el puerto')

```