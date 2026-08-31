# NodeMCU (ESP8266)

## ¿Qué es?
Placa de desarrollo de bajo costo y código abierto, basada en el chip WiFi **ESP8266**. Se parece a una placa Arduino, pero incluye conectividad WiFi integrada.

## Características principales
- Chip WiFi ESP8266-12E integrado.
- Sistema de archivos SPIFFS (flash) basado en el SDK de Espressif.
- Pines digitales programables.
- Conexión micro-USB para programación y alimentación.
- Regulador de voltaje de 3.3V integrado.
- Programable desde varias plataformas de software (incluyendo Arduino IDE).
<img width="876" height="712" alt="ESP8266-2" src="https://github.com/user-attachments/assets/bc359501-0035-4780-9caa-d092b941b592" />


## Función en el proyecto
Es el **microcontrolador principal** del sistema. Se encarga de:
- Recibir las señales de los 5 sensores infrarrojos.
- Controlar el movimiento de los 2 servomotores (barreras de entrada/salida).
- Determinar si el estacionamiento alcanzó su capacidad máxima.
- Conectarse a WiFi y enviar/sincronizar los datos de disponibilidad y horarios a la plataforma Adafruit IO.