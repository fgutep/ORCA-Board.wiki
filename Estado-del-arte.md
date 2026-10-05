# Estado del arte

Comparacion de ORCA-Board frente a las tarjetas controladoras comerciales equivalentes.
Presentado en la semana 4 y reutilizado en la semana 6.

La brecha que se busca llenar: **no existe, en el entorno universitario, una tarjeta
estandarizada y de bajo costo que integre potencia multi-celda (2S-6S), actuacion, sensado
inercial y protecciones, con comunicacion nativa ROS 2.**

---

## 1. Computo y comunicacion

| Parametro | Acebott V3 | Hiwonder RCB | ORCA-Board |
|---|---|---|---|
| Estado / precio | En venta, USD 19 | En venta, USD 49.99 | Propuesta, sin fabricar (al momento de la comparacion) |
| MCU | ESP32 (LX6) | STM32F407VET6 | ESP32-S3 (LX7) |
| Nucleo / reloj | Doble nucleo, 240 MHz | Cortex-M4, 168 MHz | Doble nucleo, 240 MHz |
| RAM / Flash | 520 KB / 4 MB | 192 KB / 512 KB | 512 KB / segun modulo |
| Inalambrico nativo | Wi-Fi mas BT 4.2 | Ninguno | Wi-Fi mas BLE |
| Bus CAN | No disponible | Controlador integrado | TWAI mas SN65HVD230 |
| Enlace ROS | No soportado | Via host USB (puente) | **Nodo micro-ROS nativo** |

La diferencia estructural no es el MCU: es que la Hiwonder llega a ROS 2 **a traves de un
puente en el host**, mientras ORCA-Board es un nodo del grafo.

---

## 2. Actuacion y alimentacion

| Parametro | Acebott V3 | Hiwonder RCB | ORCA-Board |
|---|---|---|---|
| Driver de motor | L293D (shield aparte) | Integrado, 4 canales | DRV8874 (MOSFET) |
| Corriente de motor | 3 A total en 5 salidas | aprox. 2 A por motor | 2.1 A continuos, 6 A pico por canal |
| Sensado de corriente | No | No publicado | **Si, IPROPI por canal** |
| Canales de servo | 3 (GPIO directo) | 4 PWM mas 2 bus serie | **16 (PCA9685 por I2C)** |
| Entrada de voltaje | 8.4 V max (solo 2S) | 7 a 14 V (aprox. 2S a 3S) | **7.4 a 25.2 V (2S a 6S)** |

El rango de entrada es la ventaja mas clara. Las alternativas obligan a cambiar de tarjeta
cuando el robot cambia de pack; ORCA-Board cubre de 2S a 6S con el mismo hardware, que es
exactamente el criterio con el que se escogio el DRV8874.

---

## 3. Sensado embebido

| Parametro | Acebott V3 | Hiwonder RCB | ORCA-Board |
|---|---|---|---|
| IMU | No incluida | MPU6050 (6 ejes) | BNO085 (9 ejes, fusion en el chip) |
| Monitoreo de bateria | No (solo LED de carga) | No especificado | **INA226, 0 a 36 V, ADC de 16 bits** |
| Encoders por hardware | No soportado | 4 (timers del MCU) | **4 (PCNT dedicado)** |

Dos distinciones de fondo:

- **Fusion sensorial en el chip.** El MPU6050 entrega datos crudos y obliga al MCU a correr
  el filtro. El BNO085 entrega orientacion ya fusionada, lo que libera CPU para el lazo de
  control y para micro-ROS.
- **PCNT frente a timers.** Decodificar cuadratura en timers consume interrupciones. El PCNT
  del ESP32-S3 lo hace por hardware, con 4 unidades independientes y carga de CPU nula.

---

## 4. Dimensiones fisicas

| Placa | Dimensiones (L x A) | Sep. orificios | Peso | Capas | Chip | Vin | Precio |
|---|---|---|---|---|---|---|---|
| Acebott V3 (ESP32 Max V3.0) | aprox. 68.6 x 53.4 mm | n/d | n/d | n/d | ESP-WROOM-32 | 6 a 18 V | n/d |
| Hiwonder RCB | 85 x 60 mm | 57 x 49 mm | 39.5 g | 4 | STM32F407VET6 | 7 a 14 V | USD 49.99 |
| Hiwonder RRC Lite | 85 x 56 x 17 mm | 57.5 x 48.5 mm | 32 g | 2 | STM32F407VET6 | 6 a 14 V | USD 39.99 |
| Hiwonder miniROS | 78 x 39 mm | 48 x 32 mm | n/d | 4 | STM32F407VET6 | 6 a 14 V | USD 29.99 |
| **ORCA-Board (logica)** | **85 x 72 mm** | por definir | por medir | 4 | ESP32-S3 | 7.2 a 25 V | componentes USD 24.79 |

La Acebott no publica una medida oficial de PCB; se anuncia como compatible con el factor de
forma Arduino UNO R3 (tipicamente 68.6 x 53.4 mm).

ORCA-Board es mas ancha porque integra en la misma placa lo que en las alternativas o no
existe o va en shields separados: el banco de 16 servos, los 4 headers de encoder, el bus
CAN, el monitoreo de bateria y el header de expansion.

---

## 5. Diferenciacion frente a soluciones comerciales

Del planteamiento de la propuesta:

- Los controladores comerciales de gama alta estan orientados a **motores brushless con
  control FOC**, que es otro problema de potencia y de control.
- Las tarjetas centradas en Arduino no tienen **ROS 2 nativo**.
- ORCA-Board apunta especificamente al rango de **robots de motor DC escobillado de pequena
  y mediana escala**, el mas comun en proyectos universitarios, combinando en una sola
  tarjeta lo que normalmente exige tres o cuatro modulos separados.

El soporte BLDC/FOC queda explicitamente fuera de alcance en este ciclo, y se deja preparado
como linea de extension sobre el bus CAN y el header de expansion. Ver
[[Modularidad y definición de board]].
