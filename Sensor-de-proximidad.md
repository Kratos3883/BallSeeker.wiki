Para determinar la forma de la curva que describe el comportamiento del sensor de proximidad Sharp se utilizó una cinta métrica, de un lado el sensor y del otro una hoja blanca, centímetro a centímetro se registró el valor del voljate de salida del sensor y al graficar los resultados se obtuvo:

![Curva de caracterización](https://github.com/Kratos3883/BallSeeker/blob/master/Wiki/sharp.png)

Como se puede apreciar, a medida que algún objeto se acerca a más de 6cm del sensor ocurre una degeneración de la curva, es decir, objetos entre 0 y 6cm producen los mismo valores de voltaje que objetos entre 6 y 16cm, por esta razón se decidió trabajar con distancias mayores a 6cm.

Posteriormente se establecieron los rangos de distancias en los que se quería que el carro avanzara, retrocediera o se detuviera

 * ***Avanzar***: entre 15 y 60cm.
 * ***Retroceder***: distancias menores a 9cm.
 * ***Deterner***: distancias entre 9 y 15 cm y mayores de 60cm.

Según lo registrado en el ADC del microcontrolador estos rangos correspondían a:

 * ***Avanzar***: entre 1300-300.
 * ***Retroceder***: mayor de 2000.
 * ***Deterner***: entre 2000-1300 y menores a 300.
