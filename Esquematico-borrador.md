# Esquematico borrador

> **Registro historico de la Entrega 1** (borrador del 27 de agosto). El esquematico vigente de la Revision A y su fanout estan en [[Fanout y definicion de pines]] y [[Placa logica ESP32-S3]].

**Criterio 3 de la rubrica de [[Parte 1 Arquitectura y esquematico]] (peso 30, el mas alto
de la entrega).**

Para el nivel Excelente la rubrica pide esquematico **completo, con revision de alta
frecuencia y aislamiento de potencia**, no solo cobertura de subsistemas.

Herramienta: **KiCad 10.0.5**. El esquematico esta repartido en dos proyectos, uno por placa:

| Proyecto | Archivo raiz | Hojas | Responsable |
|---|---|---|---|
| Placa logica (control) | `ORCA-BOARD.kicad_sch` | 4 | J. F. Angulo y F. Gutierrez Apraez |
| Placa de potencia | `ORCA-BOARD.kicad_sch` (Hardware-Potencia/) | 1 | Luis Angel Aristizabal |

Archivos en esta wiki:

- [Esquematico de la placa logica (PDF, 4 hojas)](assets/esquematico-logica.pdf)
- [Esquematico de la placa de potencia (PDF)](assets/esquematico-potencia.pdf)

> **Version.** El export de la placa logica publicado aqui es el **borrador de la Entrega 1**:
> `Rev V.1.0.0`, fechado **27 de agosto de 2026**. Es anterior al congelado del layout
> (4 de octubre), asi que todavia no incluye el PCA9685 (servos), el INA226 ni el ACS725, que
> si estan en la BOM y en la placa fabricada. Cuando se exporte el esquematico de la Rev A hay
> que reemplazar este archivo y actualizar esta pagina.

---

## 1. Placa logica, hoja 1 de 4: raiz

![Esquematico de la placa logica, hoja 1 de 4](assets/esquematico-logica-1.png)

Bloques de la hoja raiz:

| Bloque | Contenido |
|---|---|
| **ESP-32-S3-WROOM-1** | U2 con C1 (0.1 uF) y C2 (10 uF) de desacople, SW1 `RESET1` con R1 de 10k y C3 de 0.1 uF, SW2 `BOOT` con C4 de 0.1 uF. Pull-ups R2 y R3 de 10k en el I2C on-board, R7 y R8 de 10k en el I2C externo. J5 `Conn_01x02_Socket` para UART 1 |
| **I2C MuX** | U4 `TCA9548APWR`. Entrada por `EXT_I2C_SCL` y `EXT_I2C_SDA`, reset por `EXT_I2C_RST`, habilitacion por `mux_s_en`. Direccion fijada por A0, A1 y A2. Salidas `I2C_SDA_CH0` a `CH4` y `I2C_SCL_CH0` a `CH4` |
| **Drivers** | Dos instancias de la hoja jerarquica `Driver.kicad_sch`. Cada una expone IN1, IN2, nSleep, OUT1D, OUT2D y nFaultD. Salidas a J3 y J4, borneras `Screw_Terminal_01x02` |
| **USB-IN + EDC** | J1 `USB_C_Receptacle_USB2.0_16P` con R4 y R5 de 5.1k en CC1 y CC2, y U1 `D3V3XA4B10LP` como arreglo ESD sobre `USB_P` y `USB_N` |
| **POWER (Vbat a 5V)** | Hoja jerarquica `2s_6s_to_5v` en `logic.kicad_sch`: entra VBAT, sale 5V hacia la red `5VUSB` |
| **IMU** | Simbolo `BNO055_Adafruit` bajo el titulo de bloque `IMU-BNO085`. Conectados Vin, 3vo, GND, `OB_I2C_SDA` y `OB_I2C_SCL`. Sin conectar: RST, PS0, PS1, INT y ADR |
| **CAN-Transciever** | U7 `SN65HVD230` con `CAN_TX` y `CAN_RX`, R15 de 120 Ohm de terminacion, R16 de 1k en Rs, y J2 `Conn_01x02_Socket` hacia el bus |
| **5V-3V3 BUCK** | U3 `AMS1117-3.3` con C5 de 10 uF, C6 de 22 uF, R6 de 680 Ohm y D1 (LED de estado) |

### Notas TODO de la hoja raiz

La hoja lleva dos cajas de pendientes, utiles para entender el estado de este borrador:

- `[X]` Conectar Drivers
- `[ ]` **Conectar MuX Servos (PWM)** (sin marcar: el PCA9685 todavia no estaba en el esquematico)
- `[X]` Conectar IMU (BMO055)
- `[X]` Conectar Tranceptor CAN (sn65hvd230)
- `[X]` Salida UART
- `[X]` Salida GPIO General

En el bloque del mux: "Conectar las salidas a headers I2C".
En el buck de 3.3 V: "Agregar entrada Bornera / XT-60 Entrada 5VDC. Revisar protecciones".

---

## 2. Placa logica, hojas 2 y 3 de 4: drivers de motor

![Esquematico de la placa logica, hoja 2 de 4](assets/esquematico-logica-2.png)

Las hojas 2 (`/Driver/`) y 3 (`/Driver1/`) son dos instancias del mismo archivo
`Driver.kicad_sch`, una por canal de motor, con el mismo contenido y distinta numeracion de
referencias: [hoja 3](assets/esquematico-logica-3.png).

| Elemento | Valor | Funcion |
|---|---|---|
| U5 | `DRV8874PWPR` | Puente H completo |
| R10, R11 | 10k | Pull-up a +3V3 en `NSLEEP` y `NFAULT` |
| R9 | 3.92k | Resistencia de `IPROPI` a GND |
| C7 | 220 nF | Condensador de la bomba de carga, `VCP` a `VM` |
| C8 | 22 nF | Condensador volante `CPH` a `CPL` |
| C9 | 0.1 uF | Desacople de `VM` |
| C10_Bulk | 100 uF | Bulk de `VM` |

Configuracion fija dentro de la hoja: `IMODE` a GND, `PMODE` a GND y `VREF` a +3V3.
`PGND` y `GND` a tierra.

### Dos hallazgos importantes

1. **`IPROPI` termina en R9 hacia GND y no llega al MCU.** El pin que entrega la corriente del
   motor no esta ruteado a ninguna entrada analogica del ESP32-S3 en esta version. Tal como
   esta, la **deteccion de stall por corriente no se puede implementar en firmware**, aunque
   es parte del objetivo 1 del proyecto y del topico `/corriente` descrito en
   [[Arquitectura ROS 2]].
2. **`nFaultD` queda sin conectar en la hoja raiz.** El MCU tampoco recibe la senal de falla
   del driver.

Ademas, el pin de la hoja llamado `nSleep` se alimenta desde la red `DRV1_PMode` /
`DRV2_PMode` del MCU: el nombre de la red sugiere el pin `PMODE` del DRV8874, pero
electricamente lo que controla es `NSLEEP`, porque `PMODE` esta atado a GND dentro de la
hoja. Conviene renombrar esa red para evitar confusiones en el firmware.

---

## 3. Placa logica, hoja 4 de 4: buck de 5 V

![Esquematico de la placa logica, hoja 4 de 4](assets/esquematico-logica-4.png)

Hoja `/2s-6s_to_5v/`, archivo `logic.kicad_sch`. Convertidor reductor de VBAT (2S a 6S) a 5 V.

| Elemento | Valor | Funcion |
|---|---|---|
| U8 | `TPS54331D` | Controlador buck, huella `ORCAVO:SOIC127P599X175-8N` |
| L1 | 15 uH | Inductor de salida |
| D_2 | `B340` | Diodo de rectificacion |
| Cin1, Chf1 | 10 uF, 0.01 uF | Entrada |
| Cout1, Cout2 | 22 uF cada uno | Salida |
| R_1, R_2 | 200k, 42.2k | Divisor de `EN` (UVLO de entrada) |
| R_5, R_6 | 10.2k, 1.91k | Divisor de realimentacion `vsns` hacia `VSENSE` |
| R_3, C_6, C_7 | 16.2k, 1800 pF, 120 pF | Red de compensacion en `COMP` |
| C_4, C_5 | 0.1 uF, 0.01 uF | `BOOT` y arranque suave `SS` |

El trazado de esta etapa sigue el layout de referencia del fabricante para el TPS54331,
revisado en la presentacion de semana 6. Ver [[Layout PCB 4 capas]].

---

## 4. Placa de potencia: hoja unica

![Esquematico de la placa de potencia](assets/esquematico-potencia.png)

Buck-boost sincrono de 4 interruptores alrededor de **U1 `LM5175PWPR`**.

| Grupo | Elementos |
|---|---|
| Entrada | `VBUS` y `VIN`, C2 de 100 uF, C4 de 10 uF, C9 de 100 nF. J1 `Conn_01x02_Socket` (XT60 en la placa) |
| Habilitacion | R3 de 200k y R2 de 66.5k hacia `EN/UVLO` |
| Alimentacion interna | D1, D2 y D3 `B5819W SL`, R1 de 10 Ohm, C1 de 100 nF, C3 y C5 de 0.1 uF, C11 de 1 uF en `VCC`, C10 de 0.1 uF en `BIAS` |
| Interruptores | Q1 (`HDRV1`), Q2 (`LDRV1`), Q3 (`HDRV2`), Q4 (`LDRV2`) con L1 entre los nodos `SW1` y `SW2` |
| Sensado de corriente | R12 `R_SENSE_5mohm` con R9 y R10 de 100 Ohm y C17 de 100 pF, hacia `CS` y `CSG` |
| Realimentacion | R4 de 93.1k y R5 de 71.5k hacia `FB`; R13 de 49.9k, R14 de 1.65k y RV1 (trimmer) en la red `FB` de salida |
| Compensacion y temporizacion | C12 de 470 pF, R6 de 2.43k y C13 de 27 nF en `COMP`; C6 de 270 pF en `SLOPE`; C7 de 120 nF en `SS`; C8 de 39 nF en `DITH` |
| Sensado de salida | R7 y R11 de 100 Ohm, C18 de 1 uF en `ISNS+` e `ISNS-`; R8 `R_SENSE` de 0 Ohm |
| Salida | C14 y C15 de 10 uF, C16 de 100 nF, C19 y C20 de 220 uF. J2 `Conn_01x02_Socket` (XT60 en la placa) |
| Tierras | `GND` y `GNDA` unidas por R15, jumper de 0 Ohm |

Detalle de operacion y simulacion en [[Placa de potencia LM5175]].

> La presentacion de semana 4 describe el sensado como "R8 = 5 mOhm". En el esquematico
> actual la resistencia de sensado de 5 mOhm es **R12**, y **R8** es la de 0 Ohm en la red de
> salida. Al citar valores, usar los designadores del esquematico.

---

## 5. Revision de alta frecuencia

La rubrica exige revision de integridad de senal en los buses rapidos. Puntos atendidos:

- **I2C**: dos buses separados por hardware, cada uno con su par de pull-ups de 10k
  (R2 y R3 en el on-board, R7 y R8 en el externo), mas el TCA9548A para segmentar ramas y
  resolver colisiones de direccion.
- **CAN**: par diferencial con terminacion R15 de 120 Ohm y R16 de 1k en `Rs` del
  SN65HVD230, con el transceptor cerca del conector.
- **USB 2.0**: par `USB_P` y `USB_N` con el arreglo ESD `D3V3XA4B10LP` colocado en el
  conector, antes de cualquier via de senal, y R4 y R5 de 5.1k en CC1 y CC2.
- **SPI**: lineas llevadas al header de expansion, sin stub largo.

## 6. Aislamiento entre potencia y control

- Separacion fisica de las etapas en **dos PCB distintas**, que es el aislamiento mas fuerte
  posible: el nodo conmutado del LM5175 (el de mayor dV/dt del sistema) no comparte plano con
  el MCU ni con los buses de sensado.
- En la placa de potencia, `GND` y `GNDA` se unen en un solo punto a traves de R15, un jumper
  de 0 Ohm, para controlar por donde circula el retorno analogico.
- Dentro de la placa logica, cada DRV8874 lleva su propio bulk de 100 uF y su desacople de
  0.1 uF en `VM`, con el retorno de corriente de motor separado del retorno de senal.
- Proteccion de entrada con TVS y Schottky antes de los reguladores.
- Desacople distribuido: 10 unidades de 100 nF X7R 0603 repartidas por alimentacion de cada
  integrado.

## 7. Design Constraints Check (DCC)

El DCC de la Entrega 1 es la revision de restricciones **sobre el esquematico**, previa al
layout. Cubre:

1. Niveles de potencia por subsistema y margenes de tension y corriente.
2. Coherencia entre el esquematico y el diagrama de bloques.
3. Verificacion de que ninguna linea rapida cruza la etapa de potencia.
4. Revision de que cada integrado tenga su desacople y sus pines de configuracion atados.

Las reglas de diseno **fisicas** (DRC del fabricante) pertenecen a la Entrega 2 y estan en
[[DRC y cumplimiento de fabricante]].

## 8. Simulacion

El lazo de potencia se valido en **LTspice** antes de congelar el esquematico. Casos C1 a C5,
con enfasis en:

- Arranque con hiccup (caso C3, con C_SS completo).
- Sostenimiento del bootstrap en QH2.
- Verificacion de OCP en la zona de transicion (ITRIP).

Pendiente abierto de la semana 8: **re-simular el lazo del LM5175 con el ESR real de C_out**
(responsable Luis Angel Aristizabal, durante la semana de receso).

## 9. Pendientes de esta pagina

- Exportar y publicar el esquematico de la **Revision A** de la placa logica, que si incluye
  PCA9685, INA226 y ACS725.
- Resolver si `IPROPI` y `nFAULT` se cablean al MCU en la Rev A o en una Revision B.
- Confirmar la IMU: el bloque se titula BNO085, el simbolo es `BNO055_Adafruit` y la huella
  de la placa dice `BNO08x 9-DoF`. Ver [[BOM y seleccion de componentes]].
