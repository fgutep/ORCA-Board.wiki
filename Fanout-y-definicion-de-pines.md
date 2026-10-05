# Fanout y definicion de pines

**Criterio 4 de la rubrica de [[Parte 2 Layout DRC y firmware base]] (peso 15).**

Niveles de la rubrica: sin asignacion (insuficiente), asignacion parcial (aceptable),
**fanout completo y coherente con el esquematico** (bueno), **fanout validado contra
perifericos: UART, CAN, I2C** (excelente).

---

## 1. Que es el fanout en este proyecto

La propuesta lo define como **la asignacion concreta de cada periferico (encoders, I2C, SPI,
UART, CAN) a un pin fisico del microcontrolador**, de forma coherente con el esquematico ya
cerrado.

No es una tarea de layout: es el contrato entre el esquematico y el firmware. Si el fanout
cambia despues de fabricar, el firmware se corrige; si el firmware asume un pin que el
esquematico no conecta, la placa no funciona y no hay rework posible en pines internos del
modulo.

---

## 2. Restricciones del ESP32-S3-WROOM-1

El fanout no es libre. Las restricciones que lo condicionan:

| Restriccion | Efecto sobre el fanout |
|---|---|
| **Strapping pins** (GPIO0, GPIO3, GPIO45, GPIO46) | Determinan el modo de arranque. No pueden quedar forzados a un nivel incorrecto por un periferico |
| **GPIO19 y GPIO20** | Usados por el USB nativo (D- y D+). Quedan reservados para el USB-C |
| **GPIO26 a GPIO32** | Conectados a la SPI flash y PSRAM internas del modulo. **No utilizables** |
| **GPIO33 a GPIO37** | Pueden estar ocupados segun la variante del modulo (octal PSRAM) |
| **ADC2** | Deja de funcionar cuando el Wi-Fi esta activo. El sensado analogico (IPROPI, ACS725) debe ir en **ADC1** |
| **PCNT** | 4 unidades independientes, cada una con entradas de pulso y de control, asignables por la matriz GPIO |
| **TWAI (CAN)** | TX y RX asignables por la matriz GPIO |
| **Antena** | El modulo tiene antena PCB integrada, lo que fija su orientacion en la placa |

La consecuencia practica: **las senales analogicas (IPROPI de los DRV8874 y salida del
ACS725) tienen que caer en pines de ADC1**, porque el Wi-Fi se usa como transporte de
micro-ROS y eso inhabilita ADC2.

---

## 3. Tabla de fanout

> **Esta tabla esta pendiente de poblar con los pines reales del esquematico de la Rev A.**
> Es el entregable principal de este criterio. Rellenarla desde el esquematico de KiCad y
> marcarla como validada.

### Buses

| Funcion | Senal | GPIO | Periferico destino | Validado |
|---|---|---|---|---|
| I2C primario | SDA | por definir | PCA9685, IMU, INA226, TCA9548A | no |
| I2C primario | SCL | por definir | idem | no |
| I2C secundario | SDA | por definir | header de expansion (via TCA9548A) | no |
| I2C secundario | SCL | por definir | idem | no |
| CAN (TWAI) | TX | por definir | SN65HVD230 | no |
| CAN (TWAI) | RX | por definir | SN65HVD230 | no |
| UART | TX | por definir | header de computo auxiliar | no |
| UART | RX | por definir | header de computo auxiliar | no |
| SPI | MOSI / MISO / SCK / CS | por definir | header de expansion | no |
| USB | D+ / D- | GPIO20 / GPIO19 | USB4105-GF-A-060 | fijo por el SoC |

### Actuacion

| Funcion | Senal | GPIO | Periferico destino | Validado |
|---|---|---|---|---|
| Motor 1 | PWM | por definir | DRV8874 U5 | no |
| Motor 1 | DIR | por definir | DRV8874 U5 | no |
| Motor 1 | IPROPI | por definir (**ADC1**) | DRV8874 U5 | no |
| Motor 1 | nFAULT / nSLEEP | por definir | DRV8874 U5 | no |
| Motor 2 | PWM | por definir | DRV8874 U6 | no |
| Motor 2 | DIR | por definir | DRV8874 U6 | no |
| Motor 2 | IPROPI | por definir (**ADC1**) | DRV8874 U6 | no |
| Motor 2 | nFAULT / nSLEEP | por definir | DRV8874 U6 | no |
| Servos | OE del PCA9685 | por definir | PCA9685 U9 | no |

### Sensado

| Funcion | Senal | GPIO | Periferico destino | Validado |
|---|---|---|---|---|
| Encoder 1 | A / B | por definir (**PCNT u0**) | header B4B-EH-A | no |
| Encoder 2 | A / B | por definir (**PCNT u1**) | header B4B-EH-A | no |
| Encoder 3 | A / B | por definir (**PCNT u2**) | header B4B-EH-A | no |
| Encoder 4 | A / B | por definir (**PCNT u3**) | header B4B-EH-A | no |
| Corriente de riel | salida ACS725 | por definir (**ADC1**) | ACS725 | no |
| Alerta INA226 | ALERT | por definir | INA226 | no |
| IMU | INT / RST | por definir | header de IMU | no |

### Control y estado

| Funcion | Senal | GPIO | Notas | Validado |
|---|---|---|---|---|
| BOOT | pulsador B3S-1002 | GPIO0 | strapping pin | fijo |
| RESET | pulsador B3S-1002 | EN | n/a | fijo |
| LED de estado | KT-0603R | por definir | LED rojo | no |
| Reset del TCA9548A | RST | por definir | mux I2C | no |

---

## 4. Direcciones I2C

| Dispositivo | Direccion por defecto | Rama del TCA9548A |
|---|---|---|
| TCA9548A | 0x70 (configurable 0x70 a 0x77) | n/a, es el mux |
| PCA9685 | 0x40 (configurable) | por definir |
| INA226 | 0x40 a 0x4F (configurable por A0 y A1) | por definir |
| IMU (BNO055) | 0x28 o 0x29 | por definir |

> **Colision conocida**: el PCA9685 y el INA226 comparten 0x40 por defecto. El TCA9548A
> existe precisamente para resolver esto, pero hay que documentar en que rama queda cada uno,
> o que resistencias de direccion se montan.

---

## 5. Validacion del fanout

Para el nivel Excelente la rubrica pide fanout **validado contra perifericos (UART, CAN,
I2C)**. Plan de validacion:

| Bus | Como se valida | Cuando |
|---|---|---|
| I2C | Barrido de direcciones (`i2cdetect`) con el firmware base, confirmando que aparecen TCA9548A, PCA9685, INA226 e IMU | Entrega 3, bring-up |
| CAN | Loopback del TWAI, y luego trama real contra un nodo externo | Entrega 3 |
| UART | Eco por el header de computo auxiliar | Entrega 3 |
| PCNT | Giro manual de un encoder, lectura del contador | Entrega 3 |
| ADC1 | Lectura de IPROPI con motor cargado y comparacion contra pinza amperimetrica | Entrega 3 |

Antes de recibir la placa, la validacion posible es **de escritorio**: confirmar pin por pin
que la tabla de arriba coincide con la netlist exportada de KiCad.

---

## 6. Fuente de verdad

El esquematico de KiCad es la fuente de verdad del fanout. Esta tabla es su copia legible, y
debe actualizarse cada vez que el esquematico cambie. El firmware consume esta asignacion a
traves de la capa `bsp/` descrita en [[Firmware base micro-ROS]].
