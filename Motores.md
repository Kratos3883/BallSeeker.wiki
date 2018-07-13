Lo primero que se hizo es el modelado de los motores con los que se trabajó para determinar el tiempo de respuesta de estos y así implementar un controlador para procurar movimientos suaves y lo más precisos posibles. En la siguiente figura se presenta el modelo simplificado de un motor DC.

<img src="https://github.com/Kratos3883/BallSeeker/blob/master/Wiki/MathModel_DCmotor.jpg"  alt= "Motor diagram" height="400" width = "500"> 

Se trabajó con dos motores DC acoplados cada uno a una rueda y ambos sujetos a un chasis redondo, en el siguiente link se presentan sus especificaciones ([datasheet motores DC](https://github.com/Kratos3883/BallSeeker/blob/master/Motores/Modelado/Documentacion/Chassis_Pololu/rrc01a_user_guide.pdf)).

Los parámetros necesarios para realizar el modelo son:
     * Resistencia de armadura (Ra)

     * Inductancia de armadura (La)

     * Fuerza contraelectromotriz (Vemf)

     * Constante de fuerza contraelectromotriz (Ke)

     * Constante de torque (Kt)

Todas estas constantes son medidas de forma experimental pues los parámetros especificados por el fabricante cambian de ejemplar en ejemplar.
 - **Ra** se determinó por la curva característica de voltaje corriente del motor, deteniendo el eje del motor Vemf es cero y para tiempos mayores al tiempo característicos del sistema (unos pocos segundos) La es un corto circuito, para diferentes valores de Voltaje de entrada se mide la corriente que consume el motor.

<img src="https://github.com/Kratos3883/BallSeeker/blob/master/Wiki/motores_VI.jpg"  alt= "motor VI" height="400" width = "500">

La pendiente de cada curva es la Ra de cada motor, para v_b Ra=2.53 Ohms y para r_n Ra=1.9 Ohms.

 - La fue determinado utilizando un dispositivo dispuesto para esto, resultando 300uH para cada motor.

 - Ke y Kt son constantes que relacionan voltaje con revoluciones(w) y torque con corriente respectivamente

                                    Vemp=Kew      T=Kti

  En las unidades adecuadas estas dos constantes tienen el mismo valor por lo que Ke=Kt=K y para poder determinarlas se conoce Vemp para luego determinar su valor de forma indirecta.

 - Vemp es una variable que cambia con la rapidez del motor, leyendo la malla del modelo V-RaI=Vemp (considerando que el inductor es un corto circuito), por lo que para determinarlo se contaron las revoluciones por minuto del motor a distintos voltajes de entrada, con la corriente que consumía y la Ra conocida del apartado anterior, se obtuvo que en el motor v_b K=0.34 V/(rad/s) y para el motor r_n K=0.32 V/(rad/s)

Con los parámetros del modelo se realizó el modelado en MATLAB ([Scipt disponible](https://github.com/Kratos3883/BallSeeker/blob/master/Motores/Modelado/Modelado_motores.m))con un escalón de amplitud 1.1V como entrada. El modelo arrojó la siguiente respuesta: 

<img src="https://github.com/Kratos3883/BallSeeker/blob/master/Motores/Modelado/Step_response_M_R_N.jpg"  alt= "Motor diagram" height="400" width = "700">


<img src="https://github.com/Kratos3883/BallSeeker/blob/master/Motores/Modelado/Step_response_M_V_B.jpg"  alt= "Motor diagram" height="400" width = "700">
