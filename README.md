# Préstamo de cargadores en la biblioteca

Práctica 3 de Teoría de Sistemas. El modelo representa un mostrador que presta cargadores durante una jornada de 9:00 a 19:00. Los datos corresponden a un caso hipotético.

## Reproducir la simulación

1. Abrir `prestamo_cargadores.mdl` en Vensim PLE.
2. Con la herramienta de ecuaciones, elegir un valor de `Escenario` de la tabla. El fichero parte del escenario 0.
3. Dar un nombre distinto a cada ejecución en `Run Name` y pulsar `Simulate`.
4. Consultar `Solicitudes no atendidas` en la hora 10. Los valores decimales corresponden a la simulación agregada.

| Escenario | Cargadores iniciales | Tiempo medio | Solicitudes no atendidas | Solicitudes atendidas |
|---|---:|---:|---:|---:|
| 0. Base | 12 | 2 h | 17,80 | 73,03 % |
| 1. Más cargadores | 16 | 2 h | 7,05 | 89,32 % |
| 2. Devolución más rápida | 12 | 1,5 h | 10,57 | 83,98 % |
| 3. Medidas combinadas | 16 | 1,5 h | 1,64 | 97,51 % |

`simulaciones.csv` recoge el cálculo de las cuatro trayectorias cada cuarto de hora con la misma regla de Euler que usa el modelo. Las columnas de tasas indican el valor aplicable al intervalo que empieza en el instante indicado. La fila final recoge el estado al cierre.
