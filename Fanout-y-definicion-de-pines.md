# Fanout y definicion de pines

**Criterio 4 de la rubrica de [[Parte 2 Layout DRC y firmware base]] (peso 15).**

Niveles de la rubrica: sin asignacion (insuficiente), asignacion parcial (aceptable),
**fanout completo y coherente con el esquematico** (bueno), **fanout validado contra
perifericos: UART, CAN, I2C** (excelente).

Fuente: netlist exportado con `kicad-cli` (KiCad 10.0.1) del esquematico de la Revision A
([`Hardware/ORCA-BOARD.kicad_sch`][sch], corte `dfe509c`), contrastado con el bring-up de
[`Hardware/physical_debug/`][hw-dbg].

![Hoja de MCU del esquematico](assets/esquematico-mcu.png)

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

## 2. Tabla de fanout de la Revision A

La columna "Pin" es el numero de pin fisico del modulo ESP32-S3-WROOM-1 (U2).

### Control y arranque

| Senal | GPIO | Pin | Destino | Notas |
|---|---|---|---|---|
| RESET | EN | 3 | SW1 `RESET1` | Pull-up R1 de 10k, filtro C3 de 0.1 uF. **SW1 desoldado** por errata de huella ([02][d02]) |
| BOOT | IO0 | 27 | SW2 `BOOT` | Filtro C4 de 0.1 uF. Strapping pin. **SW2 desoldado** ([04][d04]) |

### Buses

| Senal | GPIO | Pin | Red del esquematico | Notas |
|---|---|---|---|---|
| I2C on-board, reloj | IO17 | 10 | `OB_I2C_SCL` | Pull-up R2 de 10k a +3V3 |
| I2C on-board, datos | IO18 | 11 | `OB_I2C_SDA` | Pull-up R3 de 10k a +3V3 |
| I2C externo, reloj | IO38 | 31 | `EXT_I2C_SCL` | Pull-up R7 de 10k a +3V3 |
| I2C externo, datos | IO39 | 32 | `EXT_I2C_SDA` | Pull-up R8 de 10k a +3V3 |
| I2C externo, reset | IO40 | 33 | `EXT_I2C_RST` | `RESET` del multiplexor TCA9548A (sin pull-up: el firmware lo pone en alto) |
| CAN, transmision | IO6 | 6 | `CAN_TX` | Hacia SN65HVD230 (U7) |
| CAN, recepcion | IO7 | 7 | `CAN_RX` | Hacia SN65HVD230 (U7) |
| UART 1, transmision | IO47 | 24 | `UART_1_Tx` | Hacia J5 |
| UART 1, recepcion | IO48 | 25 | `UART_1_Rx` | Hacia J5 |
| USB, D- | IO19 | 13 | `USB_N` | USB nativo, con U10 TPD4E001 |
| USB, D+ | IO20 | 14 | `USB_P` | USB nativo, con U10 TPD4E001 |

> **Dos buses I2C independientes por hardware**, no uno multiplexado. `OB_I2C` es el bus
> interno de la tarjeta y `EXT_I2C` el que sale a expansion a traves del TCA9548A, cada uno con
> su propio par de pull-ups de 10k.

### Actuacion (drivers de motor)

| Senal | GPIO | Pin | Red del esquematico | Pin real del DRV8874 |
|---|---|---|---|---|
| Motor 1, entrada 1 | IO16 | 9 | `DRV1_IN1` | `EN/IN1` de U5 |
| Motor 1, entrada 2 | IO15 | 8 | `DRV1_IN2` | `PH/IN2` de U5 |
| Motor 1, sleep | IO14 | 22 | `DRV1_PMode` | **`NSLEEP`** de U5, pull-up R11 de 10k |
| Motor 2, entrada 1 | IO12 | 20 | `DRV2_IN1` | `EN/IN1` de U6 |
| Motor 2, entrada 2 | IO13 | 21 | `DRV2_IN2` | `PH/IN2` de U6 |
| Motor 2, sleep | IO11 | 19 | `DRV2_PMode` | **`NSLEEP`** de U6, pull-up R13 de 10k |

> **Nombre de red.** La red se llama `DRVx_PMode`, pero va al pin `NSLEEP` del DRV8874. `PMODE`
> e `IMODE` estan atados a GND (modo PH/EN, off-time fijo con reintento) y `VREF` a +3V3. Salidas:
> U5 → J3 (M1), U6 → J4 (M2).

### Senales del driver que se resuelven en la placa (confirmado en la Rev A)

| Senal | Donde termina | Funcion |
|---|---|---|
| `IPROPI` | R9 (U5) y R14 (U6) de **2.4 kΩ** a GND | Fija el limite de corriente del driver: ITRIP ≈ 3.3 V / (2.4 kΩ × 450 µA/A) ≈ **3.06 A** ([10][d10]) |
| `nFAULT` | Solo pull-up R10 (U5) y R12 (U6) de 10k a +3V3 | El driver se protege solo (OCP con reintento, TSD); la corriente se vigila con el ACS725 |

La medida de corriente del sistema es la total de VM con el ACS725 en IO9, y el firmware aplica un
limite propio con HALT enclavado ([10][d10], [firmware micro-ROS][fw]).

### Sensado

| Senal | GPIO | Pin | Red del esquematico | Notas |
|---|---|---|---|---|
| Corriente de motores (ACS725, U12) | **IO9** | 17 | `SensCurrent_IN` | **ADC1_CH8**, funciona con Wi-Fi activo. 0 A = 0.33 V, 264 mV/A |

---

## 3. Direcciones I2C (verificadas en la placa)

| Dispositivo | Bus | Direccion | Fuente |
|---|---|---|---|
| INA226 (U11) | `OB_I2C` | **0x40** | [06][d06], [09][d09] |
| PCA9685 (U9) | `OB_I2C` | **0x41** tras el retrabajo (A0 a VDD) | [06][d06] |
| PCA9685 LED All Call | `OB_I2C` | 0x70 | [09][d09] |
| BNO085 (U1, breakout Adafruit) | `OB_I2C` | **0x4A** (0x4B segun el modulo) | [firmware micro-ROS][fw] |
| TCA9548A (U4) | `EXT_I2C` | **0x70** (A0–A2 a GND) | [05][d05], [09][d09] |

La colision de 0x40 entre el PCA9685 y el INA226 que preveia la Entrega 2 se confirmo en la placa y se
resolvio moviendo el PCA9685 a 0x41 ([06][d06]).

---

## 4. Conectores de la placa

| Designador | Huella | Uso | Pinout |
|---|---|---|---|
| J1 | USB-C GCT USB4105 | Programacion, consola y transporte micro-ROS | D-/D+ a IO19/IO20 |
| J2 | JST ZH 1x2P, 1.5 mm | **CAN** | 1 = CANH, 2 = CANL, R15 = 120 Ω entre ambos (sin pin de GND) |
| J3, J4 | Phoenix MPT 1x2P, 2.54 mm | Salidas de motor M1 (U5) y M2 (U6) | OUT1, OUT2 |
| J5 | JST EH 1x2P, 2.5 mm | **UART 1** (computo auxiliar) | 1 = Tx (IO47), 2 = Rx (IO48) |
| J6–J10 | Header 1x3P, 2.54 mm | **Servos**: `pwm1`–`pwm5` = LED0–LED4 del PCA9685 | 1 = GND, 2 = 5V_SERVOS, 3 = PWM |
| J14, J15 | JST EH 1x4P, 2.5 mm | **I2C externo, canales CH0 y CH1 del TCA9548A** | 1 = GND, 2 = **5 V**, 3 = SCL, 4 = SDA |
| J16, J17 | JST EH 1x4P, 2.5 mm | **I2C externo, canales CH2 y CH3 del TCA9548A** | 1 = GND, 2 = **3.3 V**, 3 = SCL, 4 = SDA |
| J19 | XT60-F | VBUS (bateria 2S–6S) | 1 = GND, 2 = VBUS |
| J20 | XT60-F | VM (riel de motores, desde la placa de potencia) | 1 = GND, 2 = VM → ACS725 |

> **J14–J17.** Las etiquetas del esquematico dicen `I2C_SDA_CHn` en el pin 3 y `I2C_SCL_CHn` en el
> pin 4, pero el TCA9548A tiene SDn = dato y SCn = reloj: el pin 3 lleva **SCL** y el 4 **SDA**. En la
> Rev A se cruza en el cable. Los canales no tienen pull-ups propios: se usan modulos que traen las
> suyas ([05][d05], [09][d09]).
>
> **Encoders.** Por decision de diseno, los encoders se conectan como sensores I2C en J14–J17. No hay
> lineas de cuadratura hacia PCNT.

El PCA9685 tiene 16 canales; en la Rev A se rutearon **5** (LED0–LED4 a J6–J10). LED5–LED15 no estan
conectados. `~OE` esta a GND ([`orca_gesture_arm`][arm]).

---

## 5. Pines libres de la Revision A

| GPIO | Pin | Observacion |
|---|---|---|
| IO1 | 39 | Libre. ADC1_CH0 |
| IO2 | 38 | Libre. ADC1_CH1 |
| IO3 | 15 | Libre. ADC1_CH2. **Strapping pin** (JTAG source select) |
| IO4 | 4 | Libre. ADC1_CH3 |
| IO5 | 5 | Libre. ADC1_CH4 |
| IO8 | 12 | Libre. ADC1_CH7 |
| IO10 | 18 | Libre. ADC1_CH9 |
| IO21 | 23 | Libre. Digital |
| IO35, IO36, IO37 | 28, 29, 30 | Marcados **PSRAM** en el simbolo (el modulo N4 no tiene PSRAM) |
| IO41 | 34 | Libre. Digital |
| IO42 | 35 | Libre. Digital |
| IO45 | 26 | Libre. **Strapping pin** (VDD_SPI) |
| IO46 | 16 | Libre. **Strapping pin** |
| TXD0 (IO43), RXD0 (IO44) | 37, 36 | Libres. UART0 (la consola va por USB-Serial/JTAG) |

Los pines de ADC1 libres (IO1–IO5, IO8, IO10) son los propuestos para llevar IPROPI y nFAULT en una
Rev B ([10][d10]).

---

## 6. Restricciones del ESP32-S3-WROOM-1

| Restriccion | Efecto sobre el fanout |
|---|---|
| **Strapping pins** (IO0, IO3, IO45, IO46) | IO0 estaba en el pulsador BOOT. IO3, IO45 e IO46 quedan libres |
| **IO19 y IO20** | USB nativo (D- y D+). Reservados |
| **IO26 a IO32** | SPI flash interna del modulo. No disponibles en el simbolo |
| **ADC2** | Deja de funcionar con Wi-Fi activo. El sensado analogico va en **ADC1** (IO9) |
| **TWAI (CAN)** | TX y RX asignables por la matriz GPIO. Asignados a IO6 e IO7 |

---

## 7. Validacion del fanout contra perifericos

| Bus | Como se valido | Resultado | Fuente |
|---|---|---|---|
| I2C on-board (IO17/IO18) | Escaneo y lectura/escritura de registros | ✅ `0x40 0x41 0x70`; INA226 ID `0x5449`; PCA9685 MODE1 `0x11` | [09][d09] |
| I2C on-board, IMU | `/imu` del BNO085 en 0x4A | ✅ 50 y 100 Hz | [fw] |
| I2C externo (IO38/IO39/IO40) | Escritura `0x01` en el control del TCA9548A y lectura | ✅ | [09][d09] |
| CAN (IO6/IO7) | Eco por el transceptor a 500 kbit/s; puente micro-ROS a 25 kbit/s | ✅ 0 errores de bus | [09][d09], [fw] |
| ADC1 (IO9) | VIOUT del ACS725 sin carga y con motores | ✅ 318 mV en cero; corriente de VM en el banco de motores | [09][d09], [11][d11] |
| UART 1 (IO47/IO48) | Asignado en J5 | ✅ Coherente con el netlist | [sch] |
| Drivers (IO11–IO16) | Banco de motores con N20 y Faulhaber | ✅ | [11][d11] |
| Servos (J6–J9) | Brazo por gestos con 4 servos | ✅ | [examples][ex] |

---

## 8. Fuente de verdad

El esquematico de KiCad es la fuente de verdad del fanout. Esta tabla es su copia legible, y
debe actualizarse cada vez que el esquematico cambie. El firmware la consume en
[`firmware/orca_micro_ros`][fw] y en los sketches de [`Hardware/physical_debug/`][hw-dbg].

[sch]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/Hardware/ORCA-BOARD.kicad_sch
[hw-dbg]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/Hardware/physical_debug/README.md
[d02]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/Hardware/physical_debug/02_errata_SW1_SW2.md
[d04]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/Hardware/physical_debug/04_retiro_SW2.md
[d05]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/Hardware/physical_debug/05_revision_CAN_I2C_sensores.md
[d06]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/Hardware/physical_debug/06_retrabajo_I2C_INA226_PCA9685.md
[d09]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/Hardware/physical_debug/09_autoprueba.md
[d10]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/Hardware/physical_debug/10_banco_motores.md
[d11]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/Hardware/physical_debug/11_ensayo_motores_N20_Faulhaber.md
[fw]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/firmware/orca_micro_ros/README.md
[arm]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/examples/orca_gesture_arm/orca_gesture_arm.ino
[ex]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/examples/README.md
