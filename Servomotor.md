# Servomotor

## ¿Qué es?
Motor de alta precisión que gira a ángulos o distancias específicas, gracias a un sistema de engranajes que produce una fuerza rotacional potente en unidades pequeñas y ligeras.

## Características principales
- Puede operar con corriente directa (DC) o alterna (AC).
- Alimentación típica de 5V (cable rojo +5V, negro/marrón GND, naranja PWM/señal).
- Usado comúnmente en robótica, autos de juguete, aviones RC, etc.
- Permite controlar con precisión el ángulo de giro.
<img width="458" height="327" alt="micro-servo-miniatura-sg90" src="https://github.com/user-attachments/assets/dca29031-25fd-4873-b5c5-13c15e0a5ead" />

## Función en el proyecto
Se utilizan **2 servomotores**, que funcionan como las **barreras de entrada y salida** del estacionamiento:
- Al detectar un vehículo (mediante el sensor IR correspondiente), el servomotor gira autónomamente de **45° a 140°** para abrir la barrera.
- Después de un periodo de tiempo, el motor **regresa a su posición original**, cerrando la barrera.
