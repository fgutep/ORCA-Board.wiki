# Placa logica (ESP32-S3)

Tarjeta principal del sistema. Corre el nodo micro-ROS, maneja los drivers de motor y los
servos, concentra el sensado y expone los buses de expansion.

Responsables: **J. F. Angulo y F. Gutierrez Apraez**.

---

## 1. Especificaciones

| Parametro | Valor |
|---|---|
| MCU | **ESP32-S3-WROOM-1-N4** (Xtensa LX7 doble nucleo, 240 MHz) |
| Dimensiones | 85 mm x 72 mm |
| Capas | 4, stackup JLC04161H-3313 |
| Entrada | 7.2 a 25 V (alimentacion directa de bateria) |
| Rieles internos | 5 V (TPS54331D), 3.3 V (AMS1117-3.3) |
| Canales de motor | 2 (DRV8874, ver nota) |
| Canales de servo | 16 (PCA9685) |
| Encoders | 4 headers de cuadratura hacia PCNT |
| Conectividad | Wi-Fi, BLE, CAN, USB-C, I2C, SPI, UART |
| Componentes | 83 (44 referencias unicas) |
| Tipo de pedido | PCBA completa (JLCPCB) |

> **Nota.** La propuesta describe 4 canales de motor (4x DRV8874). La BOM congelada de la
> Revision A monta 2. Ver [[BOM y seleccion de componentes]].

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
| | ACS725LLCTR-10AU-T | Sensor de corriente de efecto Hall, 10 A |
| | INA226AQDGSRQ1 | Monitor de bateria, 0 a 36 V, ADC de 16 bits |
| | BNO055 / BNO085 | IMU de 9 ejes, sobre header (ver nota en la BOM) |

---

## 3. Zonas de la placa

1. **MCU**: ESP32-S3 con antena PCB en el borde, pulsadores BOOT y RESET, LED de estado.
2. **USB-C**: conector en angulo recto con proteccion ESD en el conector.
3. **Sensado de voltaje y corriente**: INA226 e ACS725 sobre el riel principal.
4. **Regulacion**: TPS54331D con inductor de 15 uH para 5 V, AMS1117-3.3 para 3.3 V.
5. **Actuacion**: DRV8874 con borneras de tornillo de 15 A.
6. **Servos y buses**: PCA9685, TCA9548A, SN65HVD230.
7. **Expansion**: headers de encoder, header de computo auxiliar, header de expansion.

Detalle del trazado en [[Layout PCB 4 capas]].

---

## 4. Alimentacion

```
 Bateria LiPo 2S-6S (7.4 a 25.2 V)
        |
        +--> TVS SMBJ5.0A + Schottky (proteccion de entrada)
        |
        +--> TPS54331D (buck, inductor 15 uH SRP7050WA) --> 5 V
        |                                                     |
        |                                                     +--> servos, PCA9685
        |                                                     |
        |                                                     +--> AMS1117-3.3 --> 3.3 V
        |                                                                            |
        |                                                                            +--> ESP32-S3
        |                                                                            +--> sensores I2C
        |                                                                            +--> SN65HVD230
        |
        +--> (riel de motores, desde la placa de potencia) --> DRV8874
```

Dos electroliticos de 100 uF / 63 V en la entrada, y desacople distribuido de 100 nF X7R en
cada integrado.

---

## 5. Buses y perifericos

| Bus | Participantes |
|---|---|
| I2C primario | PCA9685, INA226, IMU, TCA9548A |
| I2C secundario | header de expansion, aislado por el TCA9548A |
| CAN | SN65HVD230 mas TWAI interno, header dedicado, terminacion de 120 Ohm |
| UART | header de computo auxiliar (reservado para tarjeta de vision) |
| SPI | header de expansion |
| PCNT | 4 headers de encoder B4B-EH-A 1x4P |
| USB 2.0 | USB-C para flasheo, consola y transporte micro-ROS |

Asignacion de pines en [[Fanout y definicion de pines]].

---

## 6. Conectores

| Conector | Cantidad | Uso |
|---|---|---|
| XT60-F | 2 | Entrada y salida de potencia |
| Bornera WJ127 5.0 mm, 15 A | 2 | Salidas de motor |
| B4B-EH-A 1x4P, 2.5 mm | 4 | Encoders en cuadratura |
| Header 1x3P 2.54 mm | 5 | Servos y expansion |
| B2B-EH 1x2P, 2.5 mm | 1 | Auxiliar |
| B2B-ZR 1x2P, 1.5 mm | 1 | Auxiliar |
| USB4105-GF-A-060 (USB-C) | 1 | Programacion y consola |

---

## 7. Software

El nodo que corre en esta placa es `/orca_board_node`. Ver [[Firmware base micro-ROS]] y
[[Arquitectura ROS 2]].
