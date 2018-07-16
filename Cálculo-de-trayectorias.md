El algoritmo funciona modelando los objetivos y los obstáculos como fuentes de potencial, con lo que se puede calcular el campo de fuerzas y el campo de velocidades correspondientes.

## Potencial atractivo

Para atraer el vehículo a los objetivos, se les asocia un potencial cuadrático con kobj = 0.2.

![Potencial cuadrático](https://github.com/Kratos3883/BallSeeker/blob/master/Wiki/potencial_cuadratico.png)

Sin embargo, para hacer la trayectoria más directa, sólo se calcula el potencial con el objetivo más cercano.

## Potencial repulsivo

Para evitar que el vehículo pase sobre los obstáculos, se les asocia un potencial inverso con kobs = 2500.

![Potencial inverso](https://github.com/Kratos3883/BallSeeker/blob/master/Wiki/potencial_inverso.png)

## Fuerza y velocidad

Por la definición de un potencial, se tiene que el campo de fuerzas en la cancha será menos el gradiente del potencial.

![Fuerza](https://github.com/Kratos3883/BallSeeker/blob/master/Wiki/fuerza.png)

A partir de aquí, se puede calcular el campo de velocidades.

![Velocidad](https://github.com/Kratos3883/BallSeeker/blob/master/Wiki/velocidad.png)

En nuestro caso, se ha utilizado una ventana de integración de tamaño 1, por lo que nuestro campo de velocidades no es más que un reescalamiento de dt/m del campo de fuerzas. Se ha utilizado dt = 0.1 y m = 1.

A continuación se muestra un ejemplo del campo de velocidad generado por un objetivo en la esquina superior derecha de la cancha y tres obstáculos alineados, formando una recta vertical.

#### Campo de velocidades:
![Campo de velocidades](https://github.com/Kratos3883/BallSeeker/blob/master/Wiki/ejemplo1.png)

#### Campo de velocidades normalizado:
![Campo de velocidades normalizado](https://github.com/Kratos3883/BallSeeker/blob/master/Wiki/ejemplo1_normalizado.png)

#### Campo de velocidades normalizado en una cancha más pequeña (kobs = 550):
![Campo de velocidades normalizado sobre una cancha más pequeña](https://github.com/Kratos3883/BallSeeker/blob/master/Wiki/ejemplo1_normalizado_zoom.png)

## Control angular

Se parte de un PWM base de 40%, para cada motor. Se ha implementado un controlador proporcional, tal que dependiendo del error angular en la orientación del carro, el PWM de cada motor pueda variar entre 0% y 80% para corregir este error.

## El algoritmo

1. Mientras no se haya capturado una pelota
    - Calcular el campo de velocidades y orientar el carro según este campo
2. Mientras se tenga la pelota capturada y no se haya llegado a la meta (x>15cm)
    - Orientar el carro con un ángulo de pi radianes
3. Mientras se esté en la meta (x<30cm)
    - Retroceder
4. Volver a 1.

## Posibles mejoras y cambios interesantes:
- Utilizar una ventana de integración de tamaño mayor a 1
- Sustituir el potencial inverso por un potencial cuadrático inverso
- Reajustar las constantes de los potenciales
- Agregar control lineal de velocidades, no sólo angular
- Utilizar un algoritmo de relajación para suavizar la curva del potencial repulsivo alrededor de los obstáculos

``` python
# Ejemplo de algoritmo de relajación para suavizar la curva del potencial alrededor de los obstáculos
for i in range(10):
    for j in range(22):
        for k in range(22):
            for l in range(Nobs):
                if Obsx[l] + j - 11 > 0 and Obsy[l] + k - 11 > 0 and Obsx[l] + j + 11 < nx -1 and Obsy[l] + k + 11 < ny -1:
                    Uesp[Obsy[l] + k-11][Obsx[l] + j-11] = 0.25 * (Uesp[Obsy[l] + k-12][Obsx[l] + j-12] + Uesp[Obsy[l] + k-12][Obsx[l] + j-10] + Uesp[Obsy[l] + k-10][Obsx[l] + j-12] + Uesp[Obsy[l] + k-10][Obsx[l] + j-10])
```