# Modularidad y definicion de board

**Criterio 4 de la rubrica de [[Parte 1 Arquitectura y esquematico]] (peso 20).**

Para el nivel Excelente la rubrica pide **estrategia de modularidad clara mas restricciones
mecanicas**, no solo una lista de piezas reemplazables.

---

## 1. Por que dos tarjetas y no solo una

La propuesta original describia una sola tarjeta. Durante el diseno el sistema se partio en
una **placa de potencia** y una **placa logica**, alimentadas en paralelo desde el mismo
pack LiPo. Las razones:

1. **Ruido y dV/dt.** El buck-boost sincrono del LM5175 conmuta a 350 kHz con corrientes de
   hasta 15 A pico. Su nodo conmutado es la fuente de ruido dominante del sistema. Separarlo
   en otra PCB es el aislamiento mas efectivo frente al MCU, al I2C y al par USB, mas que
   cualquier estrategia de planos dentro de una misma placa.
2. **Riesgo de fabricacion repartido.** Un error en la etapa de potencia no obliga a
   refabricar la placa logica, y al reves. Cada placa puede entrar en Revision B por separado.
3. **Tipos de pedido distintos.** La placa de potencia se pide como **PCB desnuda** (los
   MOSFET, el inductor y los electroliticos se sueldan en el laboratorio). La placa logica se
   pide como **PCBA completa** en JLCPCB, porque su componente critico va en encapsulados
   finos (HTSSOP-16-EP, VSSOP-10, TSSOP-24) dificiles de soldar a mano.
4. **Responsabilidades separables.** Permite que la potencia y la logica avancen en paralelo
   con responsables distintos sin bloquearse.
5. **Escalabilidad de la potencia.** Un robot que necesite mas corriente puede cambiar solo
   la placa de potencia, manteniendo la logica.

El costo de la decision es un conector de interconexion adicional y dos procesos de pedido
en lugar de uno.

---

## 2. Comparativa de las dos placas

| Caracteristica | Placa de potencia | Placa logica |
|---|---|---|
| Dimensiones (L x A) | por completar | 85 mm x 72 mm |
| Capas | 4 | 4 |
| Stackup | JLC04161H-3313 | JLC04161H-3313 |
| Controlador / MCU | TI LM5175PWP | ESP32-S3 |
| Alimentacion | 6 a 25.2 V (2S-6S LiPo) | directa de bateria |
| Salida | 7.2 a 25 V ajustable, 8 A cont., 15 A pico | 5 V y 3.3 V internos |
| Conectores | XT60 e interconexion | USB-C, CAN e interconexion |
| Numero de componentes | por completar | 83 (44 referencias) |
| Responsable | Luis Angel Aristizabal | J. F. Angulo y F. Gutierrez Apraez |
| Tipo de pedido | PCB desnuda | PCBA completa (JLCPCB) |

---

## 3. Elementos reemplazables

Estrategia: todo lo que tiene mayor probabilidad de fallar, de quedarse sin stock o de
cambiar entre robots, va en conector o en modulo, no soldado al cobre.

| Elemento | Forma de montaje | Por que |
|---|---|---|
| Sensor de orientacion (IMU) | breakout Adafruit BNO08x sobre socket | Permite cambiar el BNO085 por otro modulo sin tocar la PCB, y reorientar el eje de montaje |
| Motores | bornera de tornillo WJ127 de 5.0 mm, 15 A | Cableado grueso, reconectable en campo |
| Encoders | 4 conectores B4B-EH-A 1x4P | Un conector por canal, sin soldadura |
| Servos | headers de 3 pines (senal, 5 V, GND) | Estandar de la industria del servo |
| Bateria | XT60 | Estandar en robotica movil y RC |
| Bus CAN | header dedicado | Permite colgar nodos externos |
| Etapa de potencia completa | PCB separada | Reemplazable como bloque |
| MOSFET, inductor y electroliticos de potencia | THT / SMD soldados en laboratorio | Piezas de mayor esfuerzo termico, resoldables ante falla |

Los integrados de control (ESP32-S3, PCA9685, DRV8874, INA226, TCA9548A) van soldados: son
los que menos cambian entre proyectos y los que mas se benefician del ensamblaje automatico.

---

## 4. Restricciones mecanicas

| Restriccion | Valor / criterio |
|---|---|
| Tamano objetivo de la placa logica | 85 mm x 72 mm |
| Espesor de PCB | 1.6 mm (FR-4) |
| Acabado | HASL |
| Capas | 4, stackup JLC04161H-3313 |
| Conectores de alta corriente | en el borde de la placa, para que el cableado grueso salga sin cruzar la zona de senal |
| Conector USB-C | en angulo recto, al borde, accesible con la placa montada |
| Zona de potencia | agrupada y alejada del modulo de RF del ESP32-S3 |
| Antena del ESP32-S3 | sin cobre debajo, en el borde de la placa |
| Carcasas y soportes | impresion 3D en PLA o PETG, presupuestadas aparte |

### Referencia de tamano frente a las placas comerciales

Las dimensiones objetivo se fijaron mirando lo que existe en el mercado:

| Placa | Dimensiones (L x A) | Sep. orificios | Peso | Capas |
|---|---|---|---|---|
| Acebott V3 (ESP32 Max V3.0) | aprox. 68.6 x 53.4 mm | n/d | n/d | n/d |
| Hiwonder RCB | 85 x 60 mm | 57 x 49 mm | 39.5 g | 4 |
| Hiwonder RRC Lite | 85 x 56 x 17 mm | 57.5 x 48.5 mm | 32 g | 2 |
| Hiwonder miniROS | 78 x 39 mm | 48 x 32 mm | n/d | 4 |
| **ORCA-Board (logica)** | **85 x 72 mm** | por definir | por medir | 4 |

La Acebott no publica una medida oficial de PCB; se anuncia como compatible con el factor de
forma Arduino UNO R3 (tipicamente 68.6 x 53.4 mm).

ORCA-Board es mas ancha que las comerciales porque integra en la misma placa el banco de
16 servos, los 4 headers de encoder, el bus CAN, el monitoreo de bateria y el header de
expansion, que en las alternativas o no existen o van en shields separados. Ver
[[Estado del arte]].

---

## 5. Contrato de interfaz del header de expansion

El header de expansion es el mecanismo de modularidad hacia el futuro. Expone, con pinout y
espaciado fijos:

- GPIO libres
- bus I2C externo, independiente por hardware del bus interno, con pull-ups propios
- SPI
- UART
- CAN
- riel conmutado de 5 V y 3.3 V

**En este ciclo solo se documenta el contrato.** No se fabrica ninguna tarjeta hija. El
objetivo es que equipos futuros puedan disenar sensores, interfaces educativas o computo de
vision sin modificar la tarjeta base.

El header de **computo auxiliar** (UART y GPIO reservados) es un segundo punto de expansion,
pensado especificamente para una tarjeta companion de vision.

---

## 6. Trabajo futuro que esta modularidad habilita

- **Computo auxiliar de vision** sobre el header de expansion, sin modificar la base.
- **Firmware educativo alternativo**: el firmware se estructura con una capa HAL que separa
  logica de hardware, de modo que micro-ROS pueda reemplazarse por una capa simplificada de
  ensenanza sin rediseñar hardware. Ver [[Firmware base micro-ROS]].
- **Soporte BLDC/FOC** como tarjeta complementaria colgada del bus CAN, no como reemplazo
  del control DC actual.
