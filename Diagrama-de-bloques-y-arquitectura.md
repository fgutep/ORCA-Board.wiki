# Diagrama de bloques y arquitectura

> **Registro historico de la Entrega 1.** La implementacion final (2 drivers, encoders por I2C, placa de potencia separada) esta en [[Placa logica ESP32-S3]] y [[Estado del proyecto frente a la propuesta]].

**Criterio 2 de la rubrica de [[Parte 1 Arquitectura y esquematico]] (peso 25).**

El criterio pide no solo los bloques, sino **las interfaces entre ellos** (I2C, SPI, CAN) y
la trazabilidad de cada bloque a un requerimiento del proyecto.

---

## 1. Vista general

![Diagrama de bloques del sistema ORCA-Board](assets/diagrama-de-bloques.png)

El ESP32-S3 es el centro de la arquitectura. Todo lo demas cuelga de el por uno de cinco
caminos: I2C, PWM/DIR/IPROPI, PCNT, CAN o UART.

Los cuatro dominios del diagrama:

| Dominio | Color en el diagrama | Contenido |
|---|---|---|
| **Alimentacion** | amarillo | Bateria LiPo 2S-6S (7.4 a 25.2 V), VBAT, reguladores de 5 V y 3.3 V |
| **Potencia y actuacion** | rojo | DRV8874 (puente H completo, sensado IPROPI), motores DC con encoders, PCA9685 y banco de servos, periferico PCNT x4 |
| **Sensado** | verde | BNO085 (IMU con fusion integrada), INA226 (monitor de bateria 0 a 36 V, 16 bits), encoders hacia PCNT |
| **Comunicacion industrial** | morado | TWAI interno mas transceptor SN65HVD230 hacia el bus CAN |

Fuera de esos dominios quedan el host ROS 2 (PC o Jetson con el agente micro-ROS, por
Wi-Fi o UART), el computo auxiliar de vision reservado para el futuro (UART y GPIO), y el
header de expansion estandar.

Version esquematica del mismo flujo:

```
                     Bateria LiPo 2S-6S (7.4 a 25.2 V)
                                  |
             +--------------------+--------------------+
             |                                         |
     [Placa de potencia]                        [Placa logica]
     LM5175 buck-boost                          TPS54331 -> 5 V
     7.2 a 25 V, 8 A cont.                      AMS1117  -> 3.3 V
             |                                         |
             +------------> riel de motores -----------+
                                                       |
                                                 ESP32-S3-WROOM-1
                                                       |
   +---------------+--------------+---------------+----+----------+-------------+
   |               |              |               |               |             |
  I2C            PWM/DIR        PCNT            TWAI            UART         USB-C
   |            /IPROPI           |               |               |             |
 PCA9685       DRV8874 x2    4x encoder     SN65HVD230      header de      programacion
 (16 servos)   (motores DC)  en cuadratura  (bus CAN)       computo        y consola
 BNO085 (IMU)       |                                       auxiliar
 INA226 (bat)   borneras de                                 (futuro)
 TCA9548A       tornillo 15 A
 (mux I2C)
   |
 I2C externo (bus propio) -> header de expansion
```

Leyenda de buses del diagrama: I2C hacia BNO085, INA226 y PCA9685. SPI hacia el header de
expansion. UART hacia el computo de vision futuro. CAN (TWAI mas SN65HVD230) hacia
perifericos. PWM, DIR e IPROPI hacia los DRV8874.

Diagrama de bloques original de la propuesta: figura 2 de
`Problema_Especial_ORCA_Board.pdf`.

---

## 2. Bloques y su justificacion

### Procesamiento y comunicacion

| Bloque | Parte | Interfaz hacia el MCU | Requerimiento que cubre |
|---|---|---|---|
| MCU | ESP32-S3-WROOM-1-N4 | n/a | Objetivo 2, nodo micro-ROS nativo |
| Bus CAN | TWAI interno mas SN65HVD230 | GPIO (TX/RX) | Perifericos industriales futuros |
| Wi-Fi / BLE | integrados en el SoC | n/a | Transporte micro-ROS y configuracion |
| Computo auxiliar | header reservado | UART y GPIO | Trabajo futuro: tarjeta companion de vision |
| Programacion | USB-C con TPD4E001 (ESD) | USB nativo | Flasheo y consola |

### Potencia y actuacion

| Bloque | Parte | Interfaz hacia el MCU | Requerimiento que cubre |
|---|---|---|---|
| Buck-boost de motores | LM5175 mas 4x PSMN3R2-40YLD | n/a (placa separada) | Riel fijo 7.2 a 25 V desde cualquier pack 2S-6S |
| Buck de logica | TPS54331D | n/a | 5 V de logica desde el mismo pack |
| LDO 3.3 V | AMS1117-3.3 | n/a | Riel de 3.3 V para el MCU y sensores |
| Drivers de motor | DRV8874 | PWM, DIR, IPROPI | Objetivo 1, actuacion con deteccion de stall |
| Banco de servos | PCA9685 | I2C | Hasta 16 servos sin gastar pines |

### Sensado

| Bloque | Parte | Interfaz hacia el MCU | Requerimiento que cubre |
|---|---|---|---|
| Orientacion | BNO085 (modulo Adafruit BNO08x) | I2C on-board | Objetivo 1, sensado inercial |
| Monitoreo de bateria | INA226 | I2C | Estimacion de voltaje, corriente y capacidad |
| Corriente de riel | ACS725 (10 A, Hall) | analogica | Proteccion y telemetria de consumo |
| Encoders | 4 headers de cuadratura | PCNT (hardware) | Control de velocidad y posicion en lazo cerrado |
| Corriente por motor | IPROPI del DRV8874 | analogica | Deteccion de stall por canal |

> Sobre el sensor de orientacion hay una discrepancia entre fuentes (BNO085 en la propuesta,
> BNO055 en la BOM de semana 6). Ver [[BOM y seleccion de componentes]].

---

## 3. Interfaces y buses

| Bus | GPIO | Participantes | Notas de diseno |
|---|---|---|---|
| **I2C on-board** (`OB_I2C`) | IO17 (SCL), IO18 (SDA) | PCA9685, IMU, INA226, TCA9548A | Pull-ups R2 y R3 de 10 kOhm a +3V3. TCA9548A disponible para resolver colision de direcciones |
| **I2C externo** (`EXT_I2C`) | IO38 (SCL), IO39 (SDA), IO40 (RST) | header de expansion | **Bus independiente por hardware**, con sus propios pull-ups R7 y R8 de 10 kOhm. Una tarjeta hija no puede colgar el bus interno |
| **SPI** | por asignar | header de expansion | Reservado, sin periferico fijo en Rev A |
| **UART 1** | IO47 (Tx), IO48 (Rx) | header J5, computo auxiliar | Reservado para tarjeta companion de vision |
| **CAN** | IO6 (TX), IO7 (RX) | SN65HVD230, header dedicado | TWAI del ESP32-S3. Terminacion de 120 Ohm presente en la BOM |
| **PCNT** | por asignar | 4 conectores B4B-EH-A 1x4P | Decodificacion en cuadratura por hardware, sin carga de CPU |
| **Control de motor** | IO11 a IO16 | DRV8874 U5 y U6 | `IN1`, `IN2` y `PMode` por driver |
| **Sensado analogico** | IO9 (ADC1) | `SensCurrent_IN` | ADC1, obligatorio porque el Wi-Fi inhabilita ADC2 |
| **USB 2.0** | IO19 (D-), IO20 (D+) | USB-C con TPD4E001 | Programacion, consola y alimentacion de banco |

Asignacion completa en [[Fanout y definicion de pines]].

---

## 4. Decision de arquitectura: dos placas

La propuesta describia una sola tarjeta. Durante el diseno el sistema se partio en dos, con
alimentacion en paralelo desde el mismo pack:

| | Placa de potencia | Placa logica |
|---|---|---|
| Controlador | TI LM5175PWP | ESP32-S3 |
| Entrada | 6 a 25.2 V (2S-6S LiPo) | Alimentacion directa de bateria |
| Salida | 25 V, 8 A continuos, 15 A pico | 5 V y 3.3 V internos |
| Conectores | XT60 e interconexion | USB-C, CAN e interconexion |
| Responsable | Luis Angel Aristizabal | J. F. Angulo y F. Gutierrez Apraez |
| Tipo de pedido | PCB desnuda | PCBA completa (JLCPCB) |

El razonamiento de esta particion esta en [[Modularidad y definición de board]].

---

## 5. Arquitectura de expansion

Se define un header estandar, con pinout y espaciado fijos, que expone:

- GPIO libres
- bus I2C externo, independiente del interno (EXT_I2C_SCL, EXT_I2C_SDA, EXT_I2C_RST)
- SPI
- UART
- CAN
- riel conmutado de 5 V y 3.3 V

El objetivo es que equipos futuros puedan disenar tarjetas hijas (sensores, interfaces
educativas, computo de vision) sin modificar la tarjeta base. **En este ciclo solo se
documenta el contrato de interfaz**: la fabricacion de tarjetas hijas queda como trabajo
futuro.

---

## 6. Arquitectura de software

La contraparte ROS 2 de este diagrama (nodos, topicos y servicios) esta en
[[Arquitectura ROS 2]].
