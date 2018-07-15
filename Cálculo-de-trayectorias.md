El algoritmo funciona modelando los objetivos y los obstáculos como fuentes de potencial, con lo que se puede calcular el campo de fuerzas y el campo de velocidades correspondientes.

## Potencial atractivo:

![Potencial cuadrático][https://github.com/Kratos3883/BallSeeker/blob/master/Wiki/potencial_cuadratico.png]

## Potencial atractivo:

![Potencial inverso][https://github.com/Kratos3883/BallSeeker/blob/master/Wiki/potencial_inverso.png]

## Posibles mejoras:
- Utilizar una ventana de integración de tamaño mayor a 1
- Sustituir el potencial inverso por un potencial cuadrático inverso
- Reajustar las constantes de los potenciales
- Agregar control lineal de velocidades, no sólo angular
- Utilizar un algoritmo de relajación para suavizar la curva del potencial repulsivo alrededor de los obstáculos

```
# Ejemplo de algoritmo de relajación para suavizar la curva del potencial alrededor de los obstáculos
for i in range(10):
    for j in range(22):
        for k in range(22):
            for l in range(Nobs):
                if Obsx[l] + j - 11 > 0 and Obsy[l] + k - 11 > 0 and Obsx[l] + j + 11 < nx -1 and Obsy[l] + k + 11 < ny -1:
                    Uesp[Obsy[l] + k-11][Obsx[l] + j-11] = 0.25 * (Uesp[Obsy[l] + k-12][Obsx[l] + j-12] + Uesp[Obsy[l] + k-12][Obsx[l] + j-10] + Uesp[Obsy[l] + k-10][Obsx[l] + j-12] + Uesp[Obsy[l] + k-10][Obsx[l] + j-10])
```