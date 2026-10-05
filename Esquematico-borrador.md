# Esquematico borrador

**Criterio 3 de la rubrica de [[Parte 1 Arquitectura y esquematico]] (peso 30, el mas alto
de la entrega).**

Para el nivel Excelente la rubrica pide esquematico **completo, con revision de alta
frecuencia y aislamiento de potencia**, no solo cobertura de subsistemas.

Archivos en esta wiki:

- [Esquematico de la placa de potencia (PDF)](assets/esquematico-potencia.pdf)

---

## 1. Alcance

El esquematico se trazo en **KiCad** y esta repartido en dos proyectos, uno por placa:

| Proyecto | Contenido | Responsable |
|---|---|---|
| Placa de potencia | LM5175, 4 MOSFET, inductor, sensado y realimentacion | Luis Angel Aristizabal |
| Placa logica | ESP32-S3, drivers, sensado, buses, USB-C, reguladores | J. F. Angulo y F. Gutierrez Apraez |

---

## 2. Hojas de la placa logica

| Hoja | Contenido |
|---|---|
| Alimentacion | TPS54331D (5 V, inductor 15 uH SRP7050WA), AMS1117-3.3 (3.3 V), proteccion de entrada con TVS SMBJ5.0A y Schottky |
| MCU | ESP32-S3-WROOM-1-N4, pulsadores BOOT y RESET (B3S-1002), LED de estado, divisores y pull-ups |
| USB | USB4105-GF-A-060 (USB-C a 90 grados) con TPD4E001DBVR para ESD de 4 canales |
| Actuacion | 2x DRV8874PWPR con PWM, DIR e IPROPI; borneras de tornillo de 15 A para salidas de motor |
| Servos | PCA9685PW en I2C, bus de 16 canales, headers de 3 pines |
| Sensado | INA226 (monitor de bateria), ACS725 (corriente de riel, 10 A Hall), IMU en header |
| Buses | TCA9548A (mux I2C de 8 canales), SN65HVD230 (CAN) con terminacion de 120 Ohm |
| Encoders | 4 headers B4B-EH-A 1x4P hacia el periferico PCNT |
| Expansion | GPIO libres, I2C externo independiente, SPI, UART, CAN, rieles de 5 V y 3.3 V |

---

## 3. Hojas de la placa de potencia

Buck-boost sincrono de 4 interruptores. Resumen del funcionamiento tal como se presento:

> Buck-boost sincrono de 4 interruptores (LM5175 mas 4x PSMN3R2-40YLD) que entrega 7.2 a
> 25 V regulados a los DRV8874 desde cualquier pack LiPo 2S-6S. QH1/QL1 (buck) y QH2/QL2
> (boost) comparten el inductor L1 por el nodo SW1-SW2. El sensado por R8 = 5 mOhm protege
> ciclo a ciclo, en modo valle (buck) y modo pico (boost).

| Parametro | Valor |
|---|---|
| Controlador | LM5175 (LM5175PWP) |
| Interruptores | 4x PSMN3R2-40YLD |
| Inductor | L1 = 4.7 uH |
| Resistencia de sensado | R8 = 5 mOhm, lineas CS y CSG |
| Frecuencia de conmutacion | 350 kHz |
| Modo | CCM mas hiccup |
| Capacitancia de entrada | C7 de 100 uF mas C16 y C17 |
| Capacitancia de salida | C8 de 220 uF mas C13 a C15 |

Detalle completo en [[Placa de potencia LM5175]].

---

## 4. Revision de alta frecuencia

La rubrica exige revision de integridad de senal en los buses rapidos. Puntos atendidos:

- **I2C**: pull-ups dimensionados y bus segmentado con el TCA9548A, de modo que la
  capacitancia total por rama se mantiene dentro del presupuesto del estandar y una tarjeta
  hija mal disenada no degrada el bus interno.
- **CAN**: par diferencial con terminacion de 120 Ohm (resistencia presente en la BOM) y
  transceptor SN65HVD230 cerca del conector.
- **USB 2.0**: par diferencial D+/D- con proteccion ESD TPD4E001DBVR colocada en el
  conector, antes de cualquier via de senal.
- **SPI**: lineas llevadas al header de expansion, sin stub largo.

## 5. Aislamiento entre potencia y control

- Separacion fisica de las etapas en **dos PCB distintas**, que es el aislamiento mas fuerte
  posible: el nodo conmutado del LM5175 (el de mayor dV/dt del sistema) no comparte plano con
  el MCU ni con los buses de sensado.
- Dentro de la placa logica, la etapa de los DRV8874 y sus borneras quedan agrupadas, con
  retorno de corriente de motor separado del retorno de senal.
- Proteccion de entrada con TVS y Schottky antes de los reguladores.
- Desacople distribuido: 10 unidades de 100 nF X7R 0603 repartidas por alimentacion de cada
  integrado, mas electroliticos de 100 uF / 63 V en la entrada.

## 6. Design Constraints Check (DCC)

El DCC de la Entrega 1 es la revision de restricciones **sobre el esquematico**, previa al
layout. Cubre:

1. Niveles de potencia por subsistema y margenes de tension y corriente.
2. Coherencia entre el esquematico y el diagrama de bloques.
3. Verificacion de que ninguna linea rapida cruza la etapa de potencia.
4. Revision de que cada integrado tenga su desacople y sus pines de configuracion atados.

Las reglas de diseno **fisicas** (DRC del fabricante) pertenecen a la Entrega 2 y estan en
[[DRC y cumplimiento de fabricante]].

## 7. Simulacion

El lazo de potencia se valido en **LTspice** antes de congelar el esquematico. Casos C1 a C5,
con enfasis en:

- Arranque con hiccup (caso C3, con C_SS completo).
- Sostenimiento del bootstrap en QH2.
- Verificacion de OCP en la zona de transicion (ITRIP).

Pendiente abierto de la semana 8: **re-simular el lazo del LM5175 con el ESR real de C_out**
(responsable Luis Angel Aristizabal, durante la semana de receso).
