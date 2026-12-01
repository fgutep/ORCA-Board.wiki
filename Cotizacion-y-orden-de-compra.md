# Cotizacion y orden de compra

**Criterio 5 de la rubrica de [[Parte 2 Layout DRC y firmware base]] (peso 15).**

El peso de este criterio se ajusto al alza en la propuesta porque habilita todo el segundo
tramo del proyecto: si la orden no sale antes del receso, la placa no llega y la Entrega 3
se queda sin hardware.

Nivel Excelente: orden emitida con fecha de entrega confirmada dentro del receso, con
ensamblaje SMD de poderse.

---

## 1. Fabricante

**JLCPCB**, con stackup JLC04161H-3313 de 4 capas. Ver
[[DRC y cumplimiento de fabricante]].

| Placa | Tipo de pedido planeado (semana 8) | Pedido final |
|---|---|---|
| Placa de potencia | PCB desnuda (ensamblaje en laboratorio) | **PCBA de JLCPCB** ([`jlcpcb.zip`][jlc-pot]: gerbers, BOM y CPL del 13-oct) |
| Placa logica | PCBA completa (SMD automatico en JLCPCB) | **PCBA de JLCPCB** (gerbers de [`Quote_fab/`][quote] del 9-oct) |

## Estado de la orden

| | |
|---|---|
| Estado | ✅ **Orden emitida y recibida.** Las dos placas llegaron ensambladas; el bring-up empezo el 10 de noviembre de 2026 ([control][hw-dbg], [potencia][pot-dbg]) |
| Evidencia | Placas fisicas en el laboratorio y archivos de fabricacion versionados en el repositorio |
| Archivos de fabricacion | Control: [`Hardware/Quote_fab/`][quote], `.gbrjob` del 9-oct. Potencia: [`Hardware-Potencia/jlcpcb/`][jlc-dir], 13-oct |
| Posventa | Reclamo a JLCPCB por el LM5175 de la Placa 1, abierto el 10-nov ([`03_reclamo_jlcpcb.md`][p03]) |

Las secciones 2 a 5 conservan la cotizacion de componentes de la semana 8 como registro del
presupuesto.

---

## 2. Cotizacion de componentes de la placa logica

Precios segun carrito JLCPCB del **23/09/2026**. Subtotales redondeados por linea. Ese carrito se
conservo en el repositorio como [`BOM-ORCA-BOARD-control.csv`][bom-csv], casado con los designadores del
esquematico (44 lineas con LCSC, 83 piezas, mas U1 montado aparte).

| Categoria | Referencias | Cantidad | Costo (USD) |
|---|---|---|---|
| Condensadores | 10 | 27 | 1.60 |
| Resistencias | 11 | 21 | 0.12 |
| Conectores | 7 | 16 | 3.09 |
| Circuitos integrados | 9 | 10 | 18.00 |
| Diodos y LED | 5 | 6 | 0.60 |
| Otros | 2 | 3 | 1.38 |
| **Total** | **44** | **83** | **24.79** |

### Lineas de mayor peso

| Parte | Costo (USD) | Peso |
|---|---|---|
| INA226AQDGSRQ1 | 4.16 | 17 % |
| ESP32-S3-WROOM-1-N4 | 4.12 | 17 % |
| PCA9685PW,118 | 2.87 | 12 % |

Las 5 lineas mas caras suman el **64 %** del costo de componentes. Los circuitos integrados
en conjunto son el 73 %.

### Resumen de costos

| Concepto | USD |
|---|---|
| Costo de componentes | 24.79 |
| Cargo por partes Extended | cotizando |
| Estimado PCBA (ensamblaje mas setup) | cotizando |
| **Total estimado** | **cotizando** |

> El cargo Extended de JLCPCB se aplica por cada referencia unica de tipo Extended, es
> decir, partes que no estan en el feeder permanente de la maquina y que obligan a montar un
> carrete especifico. Reducir el numero de referencias Extended es la palanca principal para
> bajar el costo de PCBA, mas que el precio de los componentes.

Carrito completo:
<https://docs.google.com/spreadsheets/d/1o2bpRf4tdiMUVkian9nO1NoXQ4LNSvZRDgK6svuyaUw/edit>

---

## 3. Archivos a enviar

| Archivo | Para que | Placa |
|---|---|---|
| **Gerber** | Fabricacion de la PCB | ambas |
| **BOM** | Compra de componentes | logica |
| **CPL** (archivo de posicion) | Pick and place | logica |
| Vista previa de ensamblaje | Validacion de orientacion y polaridad antes de pagar | logica |

La vista previa de ensamblaje es el ultimo filtro antes de emitir la orden: ahi se detectan
diodos y electroliticos invertidos, el error de PCBA mas frecuente.

---

## 4. Costo de las dos placas

| | Placa logica | Placa de potencia |
|---|---|---|
| Referencias unicas | 44 | 30 |
| Componentes totales | 83 | 47 |
| **Costo de componentes** | **USD 24.79** | **USD 16.24** |
| Tipo de pedido | PCBA completa (JLCPCB) | PCB desnuda |
| Cargo por partes Extended | cotizando | no aplica |
| Ensamblaje y setup | cotizando | mano de obra propia |
| Fuente del precio | carrito JLCPCB del 23/09/2026 | fichas LCSC, cantidad 1+, 5/10/2026 |
| Detalle | [[BOM y seleccion de componentes]] | [[BOM de la placa de potencia]] |

Componentes de un juego completo: USD 41.03.

A eso hay que sumarle lo siguiente, que todavia no esta cotizado:

| Concepto | Estado |
|---|---|
| Fabricacion de las dos PCB de 4 capas | cotizando |
| Cargo por partes Extended de la placa logica | cotizando |
| Ensamblaje SMD de la placa logica | cotizando |
| Envio internacional | cotizando |

### Los dos numeros no son estrictamente comparables

- El de la placa logica sale de un carrito real de JLCPCB, con las cantidades del pedido y
  sus descuentos por volumen.
- El de la placa de potencia sale de consultar LCSC pieza por pieza a cantidad 1, que
  es el peor caso. Ademas, varias resistencias y condensadores 0603 tienen cantidad minima de
  50 o 100 unidades, asi que el carrito real costara mas que la suma, aunque el costo
  atribuible a una tarjeta siga siendo ~USD 16.

Para cerrar la cotizacion con cifras homogeneas hace falta armar el carrito de JLCPCB de la
placa de potencia y reemplazar la tabla de [[BOM de la placa de potencia]].

### Donde esta el dinero

| Linea | Placa | USD | Peso en su placa |
|---|---|---|---|
| 4x PSMN3R2-40YLDX | potencia | 6.13 | 37.7 % |
| LM5175PWPR | potencia | 3.77 | 23.2 % |
| INA226AQDGSRQ1 | logica | 4.16 | 17 % |
| ESP32-S3-WROOM-1-N4 | logica | 4.12 | 17 % |
| PCA9685PW | logica | 2.87 | 12 % |
| Inductor PA4344 | potencia | 1.95 | 12.0 % |

La placa de potencia es un tercio mas barata en componentes que la logica, con
la mitad de piezas, pero su costo se concentra en tres referencias de potencia, las de
mayor riesgo de abastecimiento. Ver [[Riesgos y contingencias]].

---

## 5. Presupuesto del proyecto

Del presupuesto estimado en la propuesta (pesos colombianos):

| Rubro | Descripcion | Costo estimado |
|---|---|---|
| Diseno y fabricacion PCB | 4 capas, ensamblaje SMD, envio, con margen para una segunda revision | $900.000 |
| Componentes electronicos | ESP32-S3, DRV8874, PCA9685, BNO085, INA226, transceptor CAN, reguladores, conectores, headers | $750.000 |
| Materiales de impresion 3D | Carcasas y soportes mecanicos (PLA/PETG) | $100.000 |
| Taller abierto de socializacion | Materiales impresos y consumibles | $200.000 |
| **Total estimado** | | **$1.950.000** |

Cifras sujetas a ajuste final una vez confirmadas las cotizaciones de fabricacion. El rubro de
PCB ya incluye margen para una Revision B.

---

## 6. Cronologia de la orden

Las fechas de la semana 8 se fijaron como referencia para planear cuando iniciar las pruebas. Las
fechas reales salen de los archivos y del `git log` del repositorio.

| Hito | Fecha de referencia | Fecha real | Fuente |
|---|---|---|---|
| Cerrar DRC y DFM, congelar Rev A de control | 25/09/2026 | 7-oct-2026 | commit `98bd294` |
| Gerbers finales de control | 25/09/2026 | 9-oct-2026 | [`ORCA-BOARD-job.gbrjob`][gbrjob] |
| Gerbers, BOM y CPL de potencia | 25/09/2026 | 13-oct-2026 | [`jlcpcb.zip`][jlc-pot] |
| Recepcion de la Rev A e inicio del bring-up | Semana 9 | 10-nov-2026 | [control][hw-dbg], [potencia][pot-dbg] |

---

## 7. Evidencia de la orden

| Evidencia | Donde |
|---|---|
| Archivos enviados a fabricacion | [`Hardware/Quote_fab/`][quote], [`Hardware-Potencia/jlcpcb/`][jlc-dir] |
| Recepcion de las placas ensambladas | Bring-up del 10-nov ([control][hw-dbg], [potencia][pot-dbg]) |
| Comunicacion con el fabricante | Reclamo de posventa del 10-nov ([`03_reclamo_jlcpcb.md`][p03]) |

Ver tambien [[Riesgos y contingencias]] (R1).

[jlc-pot]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware-Potencia/jlcpcb.zip
[jlc-dir]: https://github.com/fgutep/ORCA-Board/tree/f16467104bf1d58d64501bef024676ff70e74231/Hardware-Potencia/jlcpcb
[quote]: https://github.com/fgutep/ORCA-Board/tree/f16467104bf1d58d64501bef024676ff70e74231/Hardware/Quote_fab
[gbrjob]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/Quote_fab/ORCA-BOARD-job.gbrjob
[hw-dbg]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/README.md
[pot-dbg]: https://github.com/fgutep/ORCA-Board/blob/4bdcc963c6be39283b8cc23248df4234750d27cf/Hardware-Potencia/physical_debug/README.md
[p03]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware-Potencia/physical_debug/03_reclamo_jlcpcb.md
[bom-csv]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/BOM-ORCA-BOARD-control.csv
