The main part of the design and implementation of the BallSeeker Robot is the position and velocity control, wich will be the path that the robot will follow, how that path would be designed, wich the ideal velocity must be, how to turn right or left and how to keep track of the robot are elements of this control. In the below figure it is showed the Block Diagram of the position-velocity control.

<img src="https://github.com/Kratos3883/BallSeeker/blob/master/Wiki/project%20flow%20diagram.png"  alt= "Diagrama de Bloques" height="400" width = "500"> 

The first thing that should be get done is the motors model, we are working with two DC motors (M_r/n and M_v/b) wich simplified model is shown in the next figure

<img src="https://github.com/Kratos3883/BallSeeker/blob/master/Wiki/MathModel_DCmotor.jpg"  alt= "Motor diagram" height="400" width = "500"> 

Each of the motor parameter were determinate experimentally:
* Ra, Armature Resistance, was found through the VI characteristic curve of the motor while the axis motor was stopped, the result was a straight line and the slope of this curve is the Ra needed. Ra= 1.09+-0.02 Ohms.

* La, armature inductance, some manufactures establish this parameter about hundred micro Henry and we measured 286uH for M_r/n and 330uH for M_v/b.

* Vemp,Electromotive force, is a result of the motor motion and it depends on the incoming voltage.

   V-RaI=Vemp, considering the inductor as a short circuit.

* Ke, this constant is the relationship between angular velocity (w) and Vemp.

   Vemp=Kew

   For V=1V, I=0.16A -> during t=1min N=27rpm -> w=2.72rad/s 

   then Ke=0.29 for both motors

Before the controller programming we need to do a simulation of the motors, we used MATLAB to do that simulation. As a result of the simulation we obtained 

<img src="https://github.com/Kratos3883/BallSeeker/blob/master/Motores/Modelado/Step_response_M_R_N.jpg"  alt= "Motor diagram" height="400" width = "700">


<img src="https://github.com/Kratos3883/BallSeeker/blob/master/Motores/Modelado/Step_response_M_V_B.jpg"  alt= "Motor diagram" height="400" width = "700">
