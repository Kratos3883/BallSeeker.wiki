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

 - Vemp es una variable que cambia con la rapidez del motor, leyendo la malla del modelo, V-RaI=Vemp (considerando que el inductor es un corto circuito) por lo que para d
* Vemp,Electromotive force, is a result of the motor motion and it depends on the incoming voltage.

   V-RaI=Vemp, considering the inductor as a short circuit.

* Ke, this constant is the relationship between angular velocity (w) and Vemp.

   Vemp=Kew

   For V=1V, I=0.16A -> during t=1min N=27rpm -> w=2.72rad/s 

   then Ke=0.29 for both motors

Before the controller programming we need to do a simulation of the motors, we used MATLAB to do that simulation. As a result of the simulation we obtained 

<img src="https://github.com/Kratos3883/BallSeeker/blob/master/Motores/Modelado/Step_response_M_R_N.jpg"  alt= "Motor diagram" height="400" width = "700">


<img src="https://github.com/Kratos3883/BallSeeker/blob/master/Motores/Modelado/Step_response_M_V_B.jpg"  alt= "Motor diagram" height="400" width = "700">
