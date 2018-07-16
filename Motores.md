Lo primero que se hizo es el modelado de los motores con los que se trabajó para determinar el tiempo de respuesta de estos y así implementar un controlador para procurar movimientos suaves y lo más precisos posibles. En la siguiente figura se presenta el modelo simplificado de un motor DC.

<img src="https://github.com/Kratos3883/BallSeeker/blob/master/Wiki/MathModel_DCmotor.jpg"  alt= "Motor diagram" height="400" width = "500"> 

Se trabajó con dos motores DC acoplados cada uno a una rueda y ambos sujetos a un chasis redondo, en el siguiente link se presentan sus especificaciones ([datasheet motores DC](https://github.com/Kratos3883/BallSeeker/blob/master/Motores/Documentacion/Chassis_Pololu/rrc01a_user_guide.pdf)).

Los parámetros necesarios para realizar el modelo son:
 * Resistencia de armadura (Ra)
 * Inductancia de armadura (La)
 * Fuerza contraelectromotriz (Vemf)
 * Constante de fuerza contraelectromotriz (Ke)
 * Constante de torque (Kt)
 * Momento de inercia (Ja)

Todas estas constantes son medidas de forma experimental pues los parámetros especificados por el fabricante cambian de ejemplar en ejemplar.
 - **Ra** se determinó por la curva característica de voltaje corriente del motor, deteniendo el eje del motor Vemf es cero y para tiempos mayores al tiempo característicos del sistema (unos pocos segundos) La es un corto circuito, para diferentes valores de Voltaje de entrada se mide la corriente que consume el motor.


<img src="https://github.com/Kratos3883/BallSeeker/blob/master/Wiki/motores_VI.png"  alt= "motor VI" height="300" width = "700">


  La pendiente de cada curva es la Ra de cada motor, para v_b Ra=2.53 Ohms y para r_n Ra=1.9 Ohms.

 - **La** fue determinado utilizando un dispositivo dispuesto para esto, resultando 300uH para cada motor.

 - **Ke** y **Kt** son constantes que relacionan voltaje con revoluciones(w) y torque con corriente respectivamente

                                    Vemp=Kew      T=Kti

  En las unidades adecuadas estas dos constantes tienen el mismo valor por lo que Ke=Kt=K y para poder determinarlas se conoce Vemp para luego determinar su valor de forma indirecta.

 - **Vemp** cambia con la rapidez del motor, leyendo la malla del modelo V-RaI=Vemp (considerando que el inductor es un corto circuito), por lo que para determinarlo se contaron las revoluciones por minuto del motor a distintos voltajes de entrada, con la corriente que consumía y la Ra conocida del apartado anterior, se obtuvo que en el motor v_b K=0.34 V/(rad/s) y para el motor r_n K=0.32 V/(rad/s)

 - Para conocer el mometno de inercia del motor, se calculó el momento de inercia del eje (Jeje= mr^2/2) del motor y considerando que la relación de dientes en los engranajes de la transmisión era 203 Ja=m(203r)^2=19.309x10^6 [Kg*m^2]

Con los parámetros definidos se realizó el modelado en MATLAB ([Scipt disponible](https://github.com/Kratos3883/BallSeeker/blob/master/Motores/Modelado/Modelado_motores.m)) con un escalón de amplitud 1.1V como entrada. El modelo arrojó la siguiente respuesta: 

<img src="https://github.com/Kratos3883/BallSeeker/blob/master/Wiki/motores_step_resp.png"  alt= "Modelo motores" height="300" width = "700">

La respuesta transitoria de ambos motores no es sustancialmente diferente, ninguno de los dos tiene un máximo pico representativo y son lo suficientemente rápidos, sin embargo, aun cuando tienen el mismo tiempo de establecimiento 0.8ms, el motor r_n tiene un error en estado estacionario de 9% que el v_b no tiene. El error en estado estacionario del motor r_n significó una diferencia en el duty cycle de la onda PWM que alimentaba al driver de cada motor.

Para procurar el movimiento de cada motor se utilizó un integrado que en su interior tenía dos puentes H ([L293D](https://github.com/Kratos3883/BallSeeker/blob/master/Motores/Documentacion/l293.pdf))

<img src="https://github.com/Kratos3883/BallSeeker/blob/master/Wiki/L293D.png"  alt= "L293D" height="400" width = "500">

En las entradas 1A se conectó la salida del PWM del microcontrolador y la 2A la salida TTL del micro, cuando 2A es "0" el motor avanza hacia adelante y cuando es "1" el motor anda hacia atrás. 1A y 2A pueden invertirse, lo importante es que una sea PWM y la otra TTL para lograr la inversión del giro del motor en ambos sentidos.

Para setear el porcentaje de dutycycle que le correspondía a cada onda PWM se utilizaron las funciones en [main.c](https://github.com/Kratos3883/BallSeeker/blob/master/BallSeeker/main.c) SetPWM_v_b y SetPWM_r_n

```c
void SetPWM_v_b(unsigned short porc, bool dir)
{
  	PWM2_SetDutyUS(porc);
	Bit2_PutVal(dir);
	Bit4_PutVal(dir);
	
}
void SetPWM_v_b(unsigned short porc, bool dir)
{
  	PWM1_SetDutyUS(porc);
	Bit1_PutVal(dir);
	Bit3_PutVal(dir);
	
}

```


En vista de que cada motor necesitaba de un mínimo de voltaje para arrancar, en el archivo [Events.h](https://github.com/Kratos3883/BallSeeker/blob/master/BallSeeker/Events.h) se les asignó una velocidad media a partir de la cual se le sumaría o restaría porcentaje al dutycycle para ir más rápido o más lento respectivamente. 



```c
//Ir hacia adelante
#define PWMf_r_n 423  
#define PWMf_v_b 450
//Ir hacia atrás
#define PWMb_r_n 530
#define PWMb_v_b 510
```

La onda de PWM era una onda cuadrada de 1ms de período y la función función PWMx_SetDutyUS(porc) le asigna a la onda PWM el tiempo de alza de la señal 
 * Si carro va hacia adelante y se le asigna 30% de duty cycle a la onda PWM del micro, en el controlador ocurre que:
<img src="https://github.com/Kratos3883/BallSeeker/blob/master/Wiki/PWM adelante.png"  alt= "PWM adelante" height="400" width = "700">


Como resultado el carro andará como si se le hubiese pedido avanzar a 70% de su velocidad máxima por lo que PWMf_r_n y PWMf_v_b deben ser números más bajos si se quiere ir más rápido 

 * Si carro va hacia atras y se le asigna 30% de duty cycle a la onda PWM del micro, en el controlador ocurre que:
<img src="https://github.com/Kratos3883/BallSeeker/blob/master/Wiki/PWM atras.png"  alt= "PWM atras" height="400" width = "700">

Como resultado el carro andará como si se le hubiese pedido avanzar a 30% de su velocidad máxima por lo que PWMb_r_n y PWMb_v_b deben ser números más altos si se quiere ir más rápido. 