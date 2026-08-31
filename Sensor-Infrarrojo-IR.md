# Sensor Infrarrojo (IR)

## ¿Qué es?

Componente optoelectrónico que detecta y responde a radiación en el rango infrarrojo (aproximadamente 780 nm a 50 µm). Está compuesto por un **emisor IR** y un **receptor IR**.

## Características principales

- Incluye un potenciómetro (trimpot) para ajustar el umbral de distancia de detección.

- Salida digital (Digital Output Pin).

- Alimentación de 3.3V a 5V.

- Bajo costo y fabricación en masa.

- Detecta variaciones de calor/radiación infrarroja causadas por la presencia u movimiento de objetos.

## Función en el proyecto

Se utilizan **5 sensores IR** en total:

- **2 sensores** en las puertas de **entrada y salida**, para detectar cuándo llega o se va un vehículo.

- **3 sensores**, uno por cada **cajón de estacionamiento**, para determinar si el espacio está ocupado o libre.

Cada vez que un sensor detecta un auto, envía la señal al NodeMCU, que decide si abrir la barrera correspondiente y actualiza el estado de disponibilidad.
 
<img width="413" height="280" alt="image" src="https://github.com/user-attachments/assets/f9238c2e-9b73-4d3e-8dab-5e06877c2c0c" />
