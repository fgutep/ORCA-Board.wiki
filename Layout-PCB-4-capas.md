# Layout PCB 4 capas

**Criterio 1 de la rubrica de [[Parte 2 Layout DRC y firmware base]] (peso 25).**

Para el nivel Excelente la rubrica pide **layout optimizado para cumplimiento IPC/NTC**, por
encima de simplemente tener buenas practicas de potencia y retorno.

Herramienta: **KiCad**. Ambas placas usan el mismo stackup de 4 capas de JLCPCB.

---

## 1. Stackup

Ambas placas comparten el stackup **JLC04161H-3313**. Espesores leidos del `(stackup ...)` de
cada `.kicad_pcb` (corte `dfe509c`):

| Capa | Cobre | Dielectrico debajo |
|---|---|---|
| F.Cu | 35 µm (1 oz) | Prepreg 0.0994 mm |
| In1.Cu | 15.2 µm (0.5 oz) | Nucleo 1.265 mm |
| In2.Cu | 15.2 µm (0.5 oz) | Prepreg 0.0994 mm |
| B.Cu | 35 µm (1 oz) | — |

| Parametro | Valor |
|---|---|
| Material | FR-4 |
| Espesor total | 1.6 mm nominal (1.584 mm en el stackup de KiCad) |
| Acabado | HASL |

Uso real de las capas internas (zonas de cobre del `.kicad_pcb`):

| Placa | In1.Cu | In2.Cu |
|---|---|---|
| Control | Plano de **GND** | Zonas de **+3V3**, **5V_SERVOS** y **VMout** (y GND) |
| Potencia | Zonas de GND (1668 mm²) y de las redes de potencia; sin pistas | Zonas de GND, VBUS, VOUT, SW1, SW2; 170 mm de pistas |

En la placa de control In1.Cu da un plano de GND continuo bajo F.Cu, que es donde van las senales
rapidas (USB, CAN, I2C). En la de potencia las capas no siguen el esquema Senal / GND / VCC / Senal:
las redes de potencia se apilan en F.Cu, In1.Cu e In2.Cu en la misma region para multiplicar la
seccion de cobre, y GND rellena el resto en las cuatro capas ([`REPORTE_DRC_Potencia.md`][rep-drc], §4).

---

## 2. Placa de potencia

| Parametro | Valor |
|---|---|
| Dimensiones | **77.50 x 52.02 mm** (Edge.Cuts del `.kicad_pcb` y [gerber de fabricacion][edge-pot] del 13-oct) |
| Componentes | 47, todos en la cara superior (CPL de fabricacion), mas las huellas de montaje de las esquinas |
| Vias | 169, de 0.4/0.3 mm |
| Vout | ≈ 6.8 a 25 V, ajustable |
| Iout | Diseno: 8 A continuos, 15 A pico. Medido: 7.98 A a 25 V |
| Capas | 4 |
| Stackup | JLC04161H-3313 |
| Controlador | TI LM5175PWP |
| Conectores | XT60 de entrada (J1) y de salida (J2) |
| Tipo de pedido | PCBA de JLCPCB |
| DRC | 0 violaciones, 0 pads sin conectar ([`DRC.rpt`][drc-pot], 26-nov) |
| Responsable | Luis Angel Aristizabal |

> La version del 4-oct que describen las imagenes de esta pagina y `REPORTE_DRC_Potencia.md` media
> 67.00 x 51.40 mm con 134 vias. El diseno se modifico antes de generar los archivos de produccion del
> 13-oct; el `.kicad_pcb` de `main` corresponde a la version fabricada.

### Vista superior

![Layout de la placa de potencia, cara superior](assets/layout-potencia-top.png)

### Vista inferior

![Layout de la placa de potencia, cara inferior](assets/layout-potencia-bottom.png)

PDF del layout: [layout-potencia.pdf](assets/layout-potencia.pdf)

### Organizacion del trazado

Leyendo el render superior, el flujo de potencia va de izquierda a derecha:

1. **J1 (XT60 de entrada)** arriba a la izquierda, con C2 (electrolitico de entrada) justo
   debajo.
2. **Q1, Q2, Q4, Q3**: los cuatro MOSFET (montados BUK9Y3R5-40E), alineados en fila bajo el inductor.
   Q1/Q2 forman la media puente del lado buck y Q3/Q4 la del lado boost.
3. **L1**: el inductor, centrado arriba, entre ambas medias puentes. Su posicion minimiza la
   longitud del nodo conmutado SW1-SW2, que es el lazo de mayor dV/dt del sistema.
4. **R12 y C5**: R12 es la resistencia de sensado de 5 mOhm y C5 el bootstrap de BOOT2.
5. **J2 (XT60 de salida)** arriba a la derecha, con C19 y C20 (electroliticos de salida)
   debajo, mas R8 (puente de 0 Ohm) a su lado.
6. **U1 (LM5175)**: el controlador abajo al centro, separado de la zona de conmutacion, con
   toda su red de compensacion y configuracion (R1 a R15, C1 a C18) alrededor.
7. **RV1**: trimmer a la derecha, para el ajuste de la tension de salida.
8. **D1, D2, D3**: diodos de bootstrap y proteccion.

### Buenas practicas aplicadas

- **Lazos de conmutacion cortos**: los MOSFET quedan pegados al inductor y a sus capacitores
  de desacople, de modo que el area del lazo de alta di/dt sea minima.
- **Controlador alejado del nodo conmutado**: el LM5175 y su red de compensacion ocupan la
  mitad inferior de la placa, lejos de SW1-SW2.
- **Plano de retorno solido**: la cara inferior se usa principalmente como cobre de retorno,
  con stitching de vias denso (visible como las columnas de vias en el render inferior)
  cosiendo los planos alrededor del nodo conmutado y de los conectores de potencia.
- **Entrada y salida en bordes opuestos**: evita que la corriente de salida regrese por
  encima de la corriente de entrada.
- **Vias termicas** bajo las zonas de disipacion.

### Lecciones de la verificacion

Las pruebas de la Rev A dejaron medidas concretas del entorno del LM5175 ([`04_falla_placa2_y_mejoras.md`][p04], §4):

| Elemento | Distancia a U1 en la placa fabricada | Objetivo para la Rev 2 |
|---|---|---|
| C11 (bypass de VCC) | 16.3 mm | < 2 mm entre los pines 22 y 23 |
| Bootstrap C3/C5, D2/D3 | ~18 mm | Pegados a BOOT1/SW1 y BOOT2/SW2 |
| Gates (HDRV/LDRV) | 15.3–28.4 mm | < 10 mm |
| EN (R2/R3) | 20.5 / 25.5 mm, traza de 28.8 mm | Junto al pin, con C_EN |

Termicamente, Q3/Q4 (pierna de boost) son el punto caliente: 71 °C tras 10 min a 59.5 W y 180 °C a
200 W ([[Pruebas de carga de la placa de potencia]]). La mejora P18 pide cobre y vias termicas bajo las
pestanas en ambas caras y espacio para disipador.

---

## 3. Placa logica

![Layout de la placa de logica](assets/render-placa-logica.png)

| Parametro | Valor |
|---|---|
| Dimensiones | 85 mm x 72 mm (Edge.Cuts del `.kicad_pcb`) |
| Entrada | VBUS 2S–6S directo de bateria (verificado de 8 a 22 V); VM desde la placa de potencia |
| Capas | 4 |
| Stackup | JLC04161H-3313 |
| MCU | ESP32-S3 |
| Componentes | 86 huellas en el PCB, 159 vias |
| Conectores | USB-C, CAN (J2), UART (J5), I2C externo (J14–J17), servos (J6–J10), motores (J3, J4), XT60 (J19, J20) |
| Tipo de pedido | PCBA completa (JLCPCB) |
| Responsables | J. F. Angulo y F. Gutierrez Apraez |

### Zonas del layout

La presentacion de semana 8 identifica cuatro zonas en el detalle de la placa logica:

1. **MCU (ESP32-S3)**: con la antena del modulo en el borde de la placa y sin cobre debajo.
2. **USB-C**: conector en angulo recto al borde, con la proteccion ESD en el conector.
3. **Sensado de voltaje y corriente**: INA226 y ACS725 sobre el riel principal.
4. **Regulacion**: TPS54331D (5 V) con su inductor de 15 uH, y AMS1117-3.3 (3.3 V).

### Buenas practicas aplicadas

- **Separacion de la etapa de motor**: los DRV8874 y sus borneras de 15 A quedan agrupados,
  con el retorno de corriente de motor separado del retorno de senal.
- **Desacople junto a cada pin de alimentacion**: 10 condensadores de 100 nF X7R 0603
  repartidos entre todos los integrados.
- **Pares diferenciales**: USB (D+/D-) y CAN (CANH/CANL) ruteados como par, con longitudes
  igualadas y sin cambio de plano de referencia.
- **I2C segmentado**: el bus que sale al header de expansion pasa por el TCA9548A, de modo
  que su capacitancia no se suma al bus interno.

### Layout de referencia del TPS54331

La etapa de 5 V se trazo siguiendo el layout de referencia del fabricante para el TPS54331,
revisado en la presentacion de semana 6. Las reglas que importan ahi son:

- el lazo VIN, interruptor, diodo y capacitor de entrada debe ser lo mas pequeno posible,
- la via de retorno del capacitor de entrada va directa al plano de GND,
- la red de realimentacion se rutea lejos del nodo conmutado.

---

## 4. Dimensionamiento por corriente (IPC-2221)

| Placa | Ruta | Geometria | Capacidad estimada (ΔT = 20 °C) | Fuente |
|---|---|---|---|---|
| Control | VBUS hacia el buck | 0.7 mm × 40 mm + 1.5 mm × 22 mm, 35 µm | ~2.5 A (la entrada del buck con 2S a plena carga ronda 2.4 A) | [07][d07] |
| Control | VM de U5/U6 | 0.45 / 0.40 mm × ~7 mm | ~1.8 A | [07][d07] |
| Control | OUT2 de U6 | 0.35 mm × 3.6 mm, luego 1.5 mm | ~1.5 A | [07][d07] |
| Control | OUT1 de U5/U6 | 1.5 mm | — | [07][d07] |
| Potencia | VBUS, VOUT, SW1, SW2 | Zonas de cobre apiladas en F.Cu, In1.Cu e In2.Cu (p. ej. VBUS 305 mm² por capa) | Medido: 12.6 A de entrada y 7.98 A de salida | [REPORTE][rep-drc], [[Pruebas de carga de la placa de potencia]] |

El firmware micro-ROS fija por defecto el limite de corriente de motores en 2.0 A
(`motor.i_limit_a`) de acuerdo con la capacidad de las pistas VM/OUT2.

Clearance de las zonas de potencia: 0.7 mm (0.8 mm en GNDA), por encima del minimo de la netclass
POWER_HI de 0.3 mm ([REPORTE][rep-drc], §3).

[rep-drc]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/Hardware-Potencia/REPORTE_DRC_Potencia.md
[drc-pot]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/Hardware-Potencia/DRC.rpt
[edge-pot]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/Hardware-Potencia/jlcpcb/gerber/ORCA-BOARD-EdgeCuts.gbr
[p04]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/Hardware-Potencia/physical_debug/04_falla_placa2_y_mejoras.md
[d07]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/Hardware/physical_debug/07_revision_potencia.md
