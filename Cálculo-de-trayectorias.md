El algoritmo funciona modelando los objetivos y los obstáculos como fuentes de potencial, con lo que se puede calcular el campo de fuerzas y el campo de velocidades correspondientes.

## Potencial atractivo:

$$Uobj = \sum\limits_i k_{obj_i} * r_{obj_i}^2$$


## Potencial atractivo:

$$Uobs = \sum\limits_i k_{obs_i} * r_{obs_i}^{-1}$$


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