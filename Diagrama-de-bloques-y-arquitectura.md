# Diagrama de bloques y arquitectura

**Criterio 2 de la rubrica de [[Parte 1 Arquitectura y esquematico]] (peso 25).**

El criterio pide no solo los bloques, sino **las interfaces entre ellos** (I2C, SPI, CAN) y
la trazabilidad de cada bloque a un requerimiento del proyecto.

---

## 1. Vista general

El ESP32-S3 es el centro de la arquitectura. Todo lo demas cuelga de el por uno de cinco
caminos: I2C, PWM/DIR/IPROPI, PCNT, CAN o UART.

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
 BNO0xx (IMU)       |                                       auxiliar
 INA226 (bat)   borneras de                                 (futuro)
 TCA9548A       tornillo 15 A
 (mux I2C)
   |
 I2C secundario -> header de expansion
```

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
| Orientacion | BNO085 / BNO055 (ver nota) | I2C | Objetivo 1, sensado inercial |
| Monitoreo de bateria | INA226 | I2C | Estimacion de voltaje, corriente y capacidad |
| Corriente de riel | ACS725 (10 A, Hall) | analogica | Proteccion y telemetria de consumo |
| Encoders | 4 headers de cuadratura | PCNT (hardware) | Control de velocidad y posicion en lazo cerrado |
| Corriente por motor | IPROPI del DRV8874 | analogica | Deteccion de stall por canal |

> Sobre el sensor de orientacion hay una discrepancia entre fuentes (BNO085 en la propuesta,
> BNO055 en la BOM de semana 6). Ver [[BOM y seleccion de componentes]].

---

## 3. Interfaces y buses

| Bus | Participantes | Notas de diseno |
|---|---|---|
| **I2C primario** | PCA9685, IMU, INA226, TCA9548A | Pull-ups de 10 kOhm. Multiplexado con TCA9548A para evitar colision de direcciones |
| **I2C secundario** | header de expansion | Sale por una rama del TCA9548A, de modo que una tarjeta hija no puede colgar el bus interno |
| **SPI** | header de expansion | Reservado, sin periferico fijo en Rev A |
| **UART** | header de computo auxiliar | Reservado para tarjeta companion de vision |
| **CAN** | SN65HVD230, header dedicado | TWAI del ESP32-S3. Terminacion de 120 Ohm presente en la BOM |
| **PCNT** | 4 headers de encoder (B4B-EH-A, 1x4P) | Decodificacion en cuadratura por hardware, sin carga de CPU |
| **PWM/DIR/IPROPI** | DRV8874 | Senales de control y realimentacion analogica de corriente |
| **USB 2.0** | USB-C con TPD4E001 | Programacion, consola y alimentacion de banco |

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
- bus I2C secundario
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
