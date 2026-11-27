# Placa logica (ESP32-S3)

Tarjeta principal del sistema. Corre el nodo micro-ROS, maneja los drivers de motor y los
servos, concentra el sensado y expone los buses de expansion.

Responsables: **J. F. Angulo y F. Gutierrez Apraez**.

| Placa fabricada | Render 3D de la Revision A |
|---|---|
| ![Placa de control fabricada][foto] | ![Render 3D de la placa logica, Revision A](assets/render-placa-logica.png) |

## Esquematico

El esquematico vigente de la Revision A esta en el repositorio:
[`Hardware/ORCA-BOARD.kicad_sch`][sch] y sus hojas `Driver`, `MuxServos`, `Sensor_corriente`,
`Sensor_voltaje` y `logic`. Las imagenes de abajo son del borrador del 27 de agosto.

Hoja raiz del esquematico borrador (`Rev V.1.0.0`, 27 de agosto de 2026, KiCad 10.0.5):

[foto]: https://raw.githubusercontent.com/fgutep/ORCA-Board/f16467104bf1d58d64501bef024676ff70e74231/docs/img/placa-control.png

![Esquematico de la placa logica, hoja raiz](assets/esquematico-logica-1.png)

Las cuatro hojas (raiz, dos drivers y el buck de 5 V) estan explicadas una a una en
[[Esquematico borrador]]. PDF completo:
[esquematico-logica.pdf](assets/esquematico-logica.pdf)

---

## 1. Especificaciones

| Parametro | Valor |
|---|---|
| MCU | **ESP32-S3-WROOM-1-N4** (Xtensa LX7 doble nucleo, 240 MHz; v0.2, 4 MB de flash, sin PSRAM) |
| Dimensiones | 85 mm x 72 mm |
| Capas | 4, stackup JLC04161H-3313 |
| Entrada | VBUS de bateria 2S–6S por J19 (verificado de 8 a 22 V) y VM de motores por J20 |
| Rieles internos | 5 V (TPS54331D, 5.07 V de diseno), 3.3 V (AMS1117-3.3) |
| Canales de motor | **2** (2x DRV8874, U5 y U6), por decision de diseno |
| Canales de servo | PCA9685 de 16 canales; **5 ruteados** a J6–J10 |
| Encoders | Sensores I2C en los 4 canales del mux (J14–J17), por decision de diseno |
| IMU | BNO085 (breakout Adafruit) en U1, **montado**, I2C 0x4A |
| Conectividad | Wi-Fi, BLE, CAN, USB-C, I2C (dos buses), UART |
| Componentes | 83 (44 referencias unicas) en la [BOM CSV][bom-csv]; 86 huellas en el PCB |
| Tipo de pedido | PCBA completa (JLCPCB) |
| Estado | ✅ Fabricada y verificada: autoprueba 8 PASS, 0 FAIL; nodo micro-ROS; validada en SWARM ([[Parte 3 Verificacion Revision A]]) |

> **Decisiones de diseno frente a la propuesta.** La propuesta describe 4 canales de motor, 4
> encoders por PCNT y 16 servos. La Rev A monta 2 DRV8874, lee encoders como sensores I2C y saca 5
> canales del PCA9685 a conectores. Ver [[Estado del proyecto frente a la propuesta]].
>
> **Variantes de ensamblaje:** D1 (LED de estado) sin poblar y R6 = 0 Ω ([bring-up][hw-dbg]).

---

## 2. Integrados

| Ref | Parte | Funcion |
|---|---|---|
| U2 | ESP32-S3-WROOM-1-N4 | MCU principal, Wi-Fi/BLE, micro-ROS |
| U3 | AMS1117-3.3 | Regulador lineal 3.3 V |
| U4 | TCA9548APWR | Multiplexor I2C de 8 canales |
| U5, U6 | DRV8874PWPR | Drivers de motor DC con sensado IPROPI |
| U7 | SN65HVD230DR | Transceptor CAN |
| U8 | TPS54331DR | Regulador buck 3 A, riel de 5 V |
| U9 | PCA9685PW,118 | Driver PWM de 16 canales para servos |
| U10 | TPD4E001DBVR | Proteccion ESD de 4 canales en el USB |
| U12 | ACS725LLCTR-10AU-T | Sensor de corriente de efecto Hall, 10 A, en VM |
| U11 | INA226AQDGSRQ1 | Monitor de bateria, 0 a 36 V, ADC de 16 bits (mide VBUS) |
| U1 | BNO085 (breakout Adafruit) | IMU de 9 ejes con fusion en el chip |

> **IMU resuelta.** En la Rev A el simbolo y la huella son `BNO085_Adafruit` (12 pines). Solo VIN,
> GND, SDA y SCL estan conectados; INT y RST quedan libres y el firmware sondea el sensor y lo
> reinicia por software ([netlist][sch], [firmware][fw]).

---

## 3. Zonas de la placa

1. **MCU**: ESP32-S3 con antena PCB en el borde, pulsadores BOOT y RESET, LED de estado.
2. **USB-C**: conector en angulo recto con proteccion ESD en el conector.
3. **Sensado de voltaje y corriente**: INA226 e ACS725 sobre el riel principal.
4. **Regulacion**: TPS54331D con inductor de 15 uH para 5 V, AMS1117-3.3 para 3.3 V.
5. **Actuacion**: DRV8874 con borneras de tornillo de 15 A.
6. **Servos y buses**: PCA9685, TCA9548A, SN65HVD230.
7. **Expansion**: conectores I2C del mux (J14–J17), UART de computo auxiliar (J5) y CAN (J2).

Detalle del trazado en [[Layout PCB 4 capas]].

---

## 4. Alimentacion

```
 J19 VBUS (bateria 2S-6S) --+--> INA226 (Vbus)
                            +--> TPS54331D (buck, L1 15 uH) --> 5V_SERVOS --+--> servos J6-J10
                                                                            +--> D3 SS54 --+
 J1 USB-C (5VUSB, TVS D4 SMBJ5.0A) --> D2 SS54 ------------------------------------------+--> /5V --+--> J14/J15
                                                                                                    +--> AMS1117-3.3 --> +3V3
 J20 VM (desde la placa de potencia) --> ACS725 --> VMout --+--> U5 DRV8874 --> J3
                                                            +--> U6 DRV8874 --> J4
```

Fuente: [`07_revision_potencia.md`][d07]. VBUS lleva ceramicos (10 uF + 10 nF + 0.1 uF); los dos
electroliticos de 100 uF (C10_Bulk1/2) estan en VMout, junto a los drivers. Desacople distribuido de
100 nF X7R en los integrados.

[d07]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/07_revision_potencia.md

---

## 5. Buses y perifericos

| Bus | Red del esquematico | GPIO | Participantes |
|---|---|---|---|
| I2C on-board | `OB_I2C_SCL` / `OB_I2C_SDA` | IO17 / IO18 | INA226 (0x40), PCA9685 (0x41), BNO085 (0x4A) |
| I2C externo | `EXT_I2C_SCL` / `EXT_I2C_SDA` / `EXT_I2C_RST` | IO38 / IO39 / IO40 | TCA9548A (0x70) → J14–J17 |
| CAN | `CAN_TX` / `CAN_RX` | IO6 / IO7 | SN65HVD230 mas TWAI interno, terminacion de 120 Ohm, J2 |
| UART 1 | `UART_1_Tx` / `UART_1_Rx` | IO47 / IO48 | J5, computo auxiliar |
| USB 2.0 | `USB_P` / `USB_N` | IO20 / IO19 | USB-C, flasheo, consola y transporte micro-ROS |
| Analogico | `SensCurrent_IN` | IO9 (ADC1) | ACS725, corriente de VM |

Son **dos buses I2C independientes por hardware**, cada uno con su propio par de pull-ups de
10k: `OB_I2C` para los perifericos de la tarjeta y `EXT_I2C` para la expansion, mas una linea
de reset `EXT_I2C_RST`. Una tarjeta hija no puede colgar el bus interno.

Asignacion completa de pines en [[Fanout y definicion de pines]].

---

## 6. Conectores

| Designador | Conector | Cantidad | Uso |
|---|---|---|---|
| J19 | XT60-F | 1 | VBUS (bateria 2S–6S) |
| J20 | XT60-F | 1 | VM (riel de motores desde la placa de potencia) |
| J3, J4 | Bornera de 2 polos (huella Phoenix MPT de 2.54 mm en el PCB; la BOM lista WJ127 de 5.0 mm) | 2 | Salidas de motor M1 y M2 |
| J14 a J17 | B4B-EH-A 1x4P, 2.5 mm | 4 | Canales CH0–CH3 del TCA9548A (J14/J15 a 5 V, J16/J17 a 3.3 V); sensores I2C y encoders |
| J6 a J10 | Header 1x3P 2.54 mm | 5 | Servos: LED0–LED4 del PCA9685 (GND, 5V_SERVOS, PWM) |
| J5 | B2B-EH 1x2P, 2.5 mm | 1 | UART 1 hacia computo auxiliar |
| J2 | B2B-ZR 1x2P, 1.5 mm | 1 | CAN (CANH, CANL) |
| J1 | USB4105-GF-A-060 (USB-C) | 1 | Programacion, consola y micro-ROS |
| SW1, SW2 | B3S-1002 | 2 | RESET y BOOT, **retirados** por la errata de huella ([02][d02]) |

Pinout detallado en [[Fanout y definicion de pines]].

---

## 7. Software

El nodo que corre en esta placa es **`/orca_board`** ([`firmware/orca_micro_ros`][fw], ROS 2 Jazzy).
Ver [[Firmware base micro-ROS]], [[Guia de uso de micro-ROS]] y [[Arquitectura ROS 2]]. El firmware de
bring-up y de ejemplo esta listado en [[Banco de pruebas]].

[bom-csv]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/BOM-ORCA-BOARD-control.csv
[hw-dbg]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/README.md
[d02]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/02_errata_SW1_SW2.md
[sch]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/ORCA-BOARD.kicad_sch
[fw]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/firmware/orca_micro_ros/README.md
