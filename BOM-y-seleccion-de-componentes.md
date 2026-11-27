# BOM y seleccion de componentes

**Criterio 1 de la rubrica de [[Parte 1 Arquitectura y esquematico]] (peso 25).**

Fuente principal de la BOM de la placa logica: el CSV del repositorio
[`Hardware/BOM-ORCA-BOARD-control.csv`][bom-csv] (formato JLCPCB). Referencia secundaria con precios y
estado de stock: el [Google Sheet](https://docs.google.com/spreadsheets/d/1o2bpRf4tdiMUVkian9nO1NoXQ4LNSvZRDgK6svuyaUw/edit).

---

## 1. Criterios de seleccion

Criterios declarados en la presentacion de semana 4:

| Subsistema | Criterio dominante |
|---|---|
| Comunicaciones | Mayor cantidad de canales y protocolos nativos sin gastar footprint ni presupuesto de pines |
| Drivers de motor | Cubrir 2S a 6S sin cambiar de componente, mas sensado de corriente integrado |
| Potencia | Dos topologias separadas, porque logica y motores tienen exigencias opuestas |
| Sensado | Fusion sensorial en el chip, para no gastar CPU del MCU en filtrado |

---

## 2. Justificacion por componente clave

### ESP32-S3 (comunicaciones y computo)

Se eligio por el ancho de espectro de canales nativos sin sacrificar footprint ni pines.
Al traer Wi-Fi y BLE integrados en el mismo SoC, resuelve transporte remoto y configuracion
sin hardware adicional, y deja UART, I2C y CAN libres para los tres frentes restantes:
enlace con otras tarjetas del robot, sensorica interna y comunicacion junto a la etapa de
potencia.

Caracteristicas que pesaron en la decision:

- Doble nucleo Xtensa LX7 a 240 MHz.
- Soporte oficial de micro-ROS.
- Periferico PCNT con 4 unidades independientes, capaz de decodificar 4 encoders en
  cuadratura por hardware sin carga de CPU.
- Controlador TWAI integrado para CAN.

Parte: `ESP32-S3-WROOM-1-N4`, LCSC `C2913197`, USD 4.1128.

### DRV8874 (drivers de motor DC)

El criterio de seleccion partio del rango de alimentacion. Un
driver que exige un voltaje minimo alto, o que se queda corto en 6S, obliga a rediseñar la
etapa de potencia cada vez que cambia el robot.

El DRV8874 cubre ambos extremos con margen (4.5 a 37 V, hasta 6 A pico, 2.1 A continuos por
canal) y suma sensado de corriente integrado por el pin IPROPI, sin resistencia shunt
externa. Eso da deteccion de stall y monitoreo de carga por motor de forma economica.

Parte: `DRV8874PWPR`, HTSSOP-16-EP, LCSC `C1855818`, USD 1.0234.

> **Decision de diseno.** La propuesta describe 4x DRV8874. La Revision A monta 2x DRV8874
> (U5, U6), es decir 2 canales de motor, por decision de diseno del equipo. Aparece por primera vez
> en la presentacion de la semana 6. Los dos canales se probaron con motores N20 y Faulhaber
> ([[Banco de pruebas]]). En la Rev A, IPROPI termina en 2.4 kΩ a GND y fija el limite de corriente
> del driver (ITRIP ≈ 3.06 A).

### TPS54331D (buck de logica)

La logica solo necesita bajar tension: el pack entrega 7.4 a 25.2 V y la logica consume 5 V,
asi que la entrada nunca cruza la salida. Un buck fijo y economico es suficiente, sin
necesidad de una topologia buck-boost.

Parte: `TPS54331DR`, SOIC-8, LCSC `C9865`, USD 0.3386.
Inductor asociado: `SRP7050WA-150M`, 15 uH, 5.5 A, LCSC `C7461222`.

### LM5175 (buck-boost de motores)

El riel de motores si debe sostener un punto de operacion fijo sin importar si el pack es
2S o 6S, lo que obliga a una topologia buck-boost. Vive en una placa separada. Detalle
completo en [[Placa de potencia LM5175]].

### PCA9685 (banco de servos)

16 canales PWM por I2C, con generador PWM propio. Libera al ESP32-S3 de generar 16 senales
de servo y mantiene el costo de pines en dos lineas de bus.

Parte: `PCA9685PW,118`, TSSOP-28, LCSC `C2678753`, USD 2.8686.

### INA226 (monitoreo de bateria)

Monitor de corriente y tension sobre el riel principal: rango 0 a 36 V, ADC de 16 bits,
deteccion high-side y low-side, alarma por umbral programable. Alimenta la estimacion de
voltaje, corriente y capacidad restante del pack.

Parte: `INA226AQDGSRQ1`, VSSOP-10, LCSC `C2653835`, USD 4.1551. Es la linea mas cara de la
BOM (17 % del costo de componentes).

### SN65HVD230 (transceptor CAN)

Completa el bus CAN junto al TWAI interno del ESP32-S3. Expuesto en un header dedicado para
habilitar perifericos industriales futuros: controladores BLDC externos, encoders absolutos,
nodos distribuidos.

Parte: `SN65HVD230DR`, SOIC-8, LCSC `C12084`, USD 0.6335.

### ACS725 y TCA9548A (anadidos durante el diseno)

Dos componentes que no estaban en el diagrama de bloques original de la propuesta y que
entraron durante el trazado del esquematico:

- **ACS725LLCTR-10AU-T** (`C459333`): sensor de corriente de efecto Hall, 10 A, 1.2 mOhm,
  120 kHz, 264 mV/A. Sensado de corriente en el riel principal.
- **TCA9548APWR** (`C130026`): multiplexor I2C de 8 canales. Resuelve colisiones de
  direccion y aisla ramas del bus interno, necesario porque el PCA9685 y el INA226
  comparten la direccion 0x40 por defecto. El bus de expansion no depende de el: es un
  segundo bus I2C independiente por hardware (`EXT_I2C`). Ver
  [[Fanout y definicion de pines]].

### Sensor de orientacion

> **Resuelto en la Revision A.** En el esquematico y el PCB congelados el 7-oct, U1 usa el simbolo y
> la huella `BNO085_Adafruit` (12 pines). El BNO085 esta montado y el firmware micro-ROS publica
> `/imu` a 50 y 100 Hz ([firmware][fw]). La tabla siguiente queda como registro de como se llego a
> esa decision.

| Fuente | Parte citada |
|---|---|
| Propuesta del problema especial | BNO085 |
| Presentacion semana 4 | BNO085 |
| BOM presentacion semana 6 | `BNO055_Adafruit1`, BNO055 |
| Titulo del bloque en el esquematico | `IMU-BNO085` |
| **Simbolo usado en el esquematico** | **`BNO055_Adafruit`**, con pines Vin, 3vo, GND, SDA, SCL, RST, PS0, PS1, INT y ADR (10 pines) |
| **Serigrafia de la huella en la PCB** | **`BNO08x 9-DoF`**, con pines 3Vo, GND, VIN, SDA, SCL, INT, RST, CS, DI, SD0, P0 y P1 (12 pines) |
| Nota TODO del esquematico | "Conectar IMU (BMO055)" |

La breakout Adafruit BNO055 tiene 10 pines y la BNO08x tiene 12, con orden distinto.
Si el simbolo del esquematico es el del BNO055 y la huella asignada es la del BNO08x, el
modulo no asienta bien y las conexiones de I2C quedan corridas. Hay que abrir el proyecto de
KiCad, mirar que huella tiene asignada el simbolo y dejar la decision registrada aqui.

Datasheet de referencia disponible: `BNO080_085-Datasheet_v1.16.pdf`.

En ambos casos la IMU va sobre socket, sin soldar, asi que el modulo se puede cambiar sin
tocar la PCB. Lo que no se puede cambiar sin refabricar es la huella.

---

## 3. BOM de la placa logica (Revision A)

Cifras del carrito JLCPCB con fecha **23/09/2026**.

| Metrica | Valor |
|---|---|
| Referencias unicas | 44 |
| Componentes totales | 83 |
| Footprints distintos | 21 |
| Categorias de parte | 6 |
| Costo de componentes | **USD 24.79** |

> La presentacion de semana 4 reporta 46 referencias / 81 componentes / 25 footprints / 8
> categorias; la de semana 8 reporta 44 / 83 / 21 / 6. La diferencia es el reagrupamiento de
> categorias y la limpieza de referencias entre ambas revisiones de la BOM.

### Por categoria

| Categoria | Referencias | Cantidad | Costo (USD) |
|---|---|---|---|
| Condensadores | 10 | 27 | 1.60 |
| Resistencias | 11 | 21 | 0.12 |
| Conectores | 7 | 16 | 3.09 |
| Circuitos integrados | 9 | 10 | 18.00 |
| Diodos y LED | 5 | 6 | 0.60 |
| Otros | 2 | 3 | 1.38 |
| **Total** | **44** | **83** | **24.79** |

Los circuitos integrados son el 73 % del costo. Las 5 lineas mas caras suman el 64 %.

### Circuitos integrados y modulos

| Ref | Parte | Footprint | LCSC | Cant | Unit (USD) | Funcion |
|---|---|---|---|---|---|---|
| U2 | ESP32-S3-WROOM-1-N4 | Modulo SMD 25.5x18 mm | C2913197 | 1 | 4.1128 | MCU principal, Wi-Fi/BLE, micro-ROS |
| U3 | AMS1117-3.3 | SOT-223 | C6186 | 1 | 0.2175 | Regulador lineal 3.3 V |
| U4 | TCA9548APWR | TSSOP-24 | C130026 | 1 | 0.8463 | Multiplexor I2C de 8 canales |
| U5, U6 | DRV8874PWPR | HTSSOP-16-EP | C1855818 | 2 | 1.0234 | Driver de motor DC |
| U7 | SN65HVD230DR | SOIC-8 | C12084 | 1 | 0.6335 | Transceptor CAN |
| U8 | TPS54331DR | SOIC-8 | C9865 | 1 | 0.3386 | Regulador buck 3 A |
| U9 | PCA9685PW,118 | TSSOP-28 | C2678753 | 1 | 2.8686 | Driver PWM 16 canales (servos) |
| U10 | TPD4E001DBVR | SOT-23-6 | C465736 | 1 | 0.3320 | Proteccion ESD del USB |
| (sin ref U) | ACS725LLCTR-10AU-T | SOIC-8 | C459333 | 1 | 2.7435 | Sensor de corriente 10 A |
| (sin ref U) | INA226AQDGSRQ1 | VSSOP-10 | C2653835 | 1 | 4.1551 | Monitor de bateria 0 a 36 V |

### Conectores

| Parte | Footprint | LCSC | Cant | Uso |
|---|---|---|---|---|
| XT60-F | THT | C98734 | 2 | Entrada y salida de potencia |
| B4B-EH-A(LF)(SN) | THT 1x4P, 2.5 mm | C160258 | 4 | J14–J17: canales CH0–CH3 del TCA9548A (sensores I2C y encoders) |
| 2.54-1*3PPin | THT 1x3P, 2.54 mm | C49257 | 5 | J6–J10: servos (LED0–LED4 del PCA9685) |
| B2B-EH(LF)(SN) | THT 1x2P, 2.5 mm | C265281 | 1 | J5: UART 1 |
| WJ127-5.0-02P-14-00A | THT 2P, 5.0 mm | C3703 | 2 | J3, J4: salidas de motor (la huella del PCB es Phoenix MPT de 2.54 mm) |
| B2B-ZR(LF)(SN) | THT 1x2P, 1.5 mm | C158011 | 1 | J2: CAN |
| USB4105-GF-A-060 | SMD USB-C, angulo recto | C3025063 | 1 | USB-C de programacion y alimentacion |

### Proteccion, diodos y pasivos destacados

| Parte | Footprint | LCSC | Cant | Funcion |
|---|---|---|---|---|
| TPD4E001DBVR | SOT-23-6 | C465736 | 1 | ESD de 4 canales en el USB |
| SMBJ5.0A | SMB (DO-214AA) | C499855 | 1 | TVS unidireccional 5 V, 600 W |
| B340A-E3/61T | SMA (DO-214AC) | C15570 | 1 | Schottky 3 A / 40 V |
| SS54 | SMA (DO-214AC) | C22452 | 2 | Schottky 5 A / 40 V |
| KT-0603R | 0603 | C2286 | 1 | LED rojo de estado |
| SRP7050WA-150M | SMD 7.3x7.3 mm | C7461222 | 1 | Inductor 15 uH, 5.5 A (buck TPS54331) |
| B3S-1002 | SMD 6x6 mm | C2733654 | 2 | Pulsadores (BOOT y RESET) |
| 63SEV100M10X10.5 | SMD D10x10.5 mm | C88801 | 2 | Electrolitico 100 uF / 63 V |

Resistencias: 11 valores entre 120 Ohm y 200 kOhm, todas 0603 al 1 % (la de 10 kOhm aparece
9 veces, tipicamente pull-ups de I2C y lineas de habilitacion).
Condensadores: 10 valores entre 120 pF y 100 uF; 100 nF X7R 0603 es el desacople general
con 10 unidades.

La lista completa de partes esta en el CSV del repositorio ([`BOM-ORCA-BOARD-control.csv`][bom-csv]); los subtotales y el estado de stock, en el
[Google Sheet de la BOM](https://docs.google.com/spreadsheets/d/1o2bpRf4tdiMUVkian9nO1NoXQ4LNSvZRDgK6svuyaUw/edit).

---

## 4. Disponibilidad y segundas fuentes

Todas las lineas del carrito JLCPCB figuraban **En stock** al 23/09/2026.

El riesgo R3 de la matriz de la propuesta (ver [[Riesgos y contingencias]]) exige tener una
segunda fuente pin-to-pin identificada en la BOM desde la semana 3, en particular para
el DRV8874. Todas las lineas estuvieron en stock y las placas se ensamblaron completas, asi que la
contingencia no hizo falta. Proximo paso: agregar la columna de alternativas a la hoja de calculo.

---

## 5. Enlaces

- [[Datasheets y referencias]]: hojas de datos recopiladas por componente.
- [[Cotizacion y orden de compra]]: precios, cargos Extended y emision de la orden.
- [[Estado del arte]]: comparacion con las tarjetas comerciales equivalentes.

> **Donde vive la BOM de la placa logica.** La fuente principal es el CSV del repositorio,
> [`Hardware/BOM-ORCA-BOARD-control.csv`][bom-csv] (formato JLCPCB: Comment, Designator, Footprint,
> LCSC, Quantity). Se genero del carrito JLCPCB del 23-sep-2026 casado con los designadores del
> esquematico: 44 lineas con LCSC que suman 83 piezas, mas U1 (breakout Adafruit BNO085, montado
> aparte y sin LCSC). Desde el commit 14a3aea los simbolos del esquematico de control llevan el
> campo LCSC (75 simbolos en las 6 hojas). El Google Sheet queda como referencia secundaria. La BOM y
> el CPL de la placa de potencia estan en [`Hardware-Potencia/jlcpcb/production_files/`][pot-prod]
> ([[BOM de la placa de potencia]]).

---

## 6. Observaciones del cruce BOM / KiCad

Al casar el carrito con el esquematico y con el bring-up quedaron estas diferencias a tener en cuenta
al leer la BOM:

| Elemento | En la BOM / carrito | En KiCad o en el bring-up |
|---|---|---|
| J3, J4 | Borne WJ127-5.0 (paso de 5.0 mm) | Huella Phoenix MPT de 2.54 mm |
| D_2 (B340) | B340A-E3/61T, encapsulado SMA | Huella D_SMC |
| Condensadores de VBUS | Cin1 y otros de 10 uF y los de 22 uF del buck son de 25 V; los bulk de 100 uF son de 63 V | Tension nominal de VBUS por revisar contra el margen de cada condensador |
| R6 | 680 Ω | El bring-up registra que se monto 0 Ω |
| D1 (LED) | Presente en la BOM | El bring-up registra D1 sin poblar ([`physical_debug`][hw-dbg]) |

Estas observaciones se resuelven al sincronizar la BOM y las huellas en la siguiente revision.

[bom-csv]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/BOM-ORCA-BOARD-control.csv
[pot-prod]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware-Potencia/jlcpcb/production_files
[hw-dbg]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/README.md
[fw]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/firmware/orca_micro_ros/README.md
