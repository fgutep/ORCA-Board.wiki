# DRC y cumplimiento de fabricante

**Criterio 2 de la rubrica de [[Parte 2 Layout DRC y firmware base]] (peso 20).**

Niveles de la rubrica: sin DRC (insuficiente), DRC generico (aceptable), DRC ajustado al
fabricante seleccionado (bueno), DRC mas DFM sin violaciones, documentado (excelente).

---

## 1. Fabricante y proceso seleccionados

| | |
|---|---|
| Fabricante | **JLCPCB** |
| Stackup | **JLC04161H-3313** (4 capas) |
| Material | FR-4 |
| Espesor total | 1.6 mm |
| Acabado superficial | HASL |
| Cobre L1 / L4 | 1 oz |
| Cobre L2 / L3 | 0.5 oz |
| Traza / espacio minimo | 0.2 mm |

La eleccion de JLCPCB va atada a la eleccion de BOM: todas las partes de la placa logica se
cotizaron contra el catalogo LCSC del propio fabricante, lo que permite pedir PCBA
completa en lugar de solo la PCB desnuda. Ver [[Cotizacion y orden de compra]].

---

## 2. Reglas de diseno aplicadas

Las reglas que se cargan en KiCad derivan de las capacidades publicadas del proceso de 4
capas de JLCPCB. Valores leidos de `design_settings.rules` de cada `.kicad_pro` (corte `f164671`):

| Regla | Placa de control ([`.kicad_pro`][pro-ctrl]) | Placa de potencia ([`.kicad_pro`][pro-pot]) |
|---|---|---|
| Separacion minima entre cobre | 0.15 mm | 0.20 mm (0.15 mm entre pads de U1, regla `escape_fino_U1`) |
| Ancho de traza minimo | 0.15 mm | 0.1998 mm |
| Diametro de via minimo | 0.45 mm | 0.40 mm |
| Taladro minimo | 0.20 mm | 0.30 mm |
| Anillo anular minimo | 0.10 mm | 0.05 mm |
| Cobre a borde de placa | 0.50 mm | 0.50 mm |
| Hole clearance | 0.25 mm | 0.20 mm |
| Hole to hole | 0.25 mm | 0.25 mm |
| Altura minima de texto | 0.8 mm | 0.8 mm |
| Separacion de mascara (`pad_to_mask_clearance`) | 0 (la define cada huella) | 0 (la define cada huella) |

Regla personalizada de la potencia ([`.kicad_dru`][dru-pot]):

```
(rule "escape_fino_U1"
  (condition "A.insideCourtyard('U1') && B.insideCourtyard('U1')")
  (constraint clearance (min 0.15mm)))
```

Solo aplica entre pads del LM5175 (HTSSOP-28, paso de 0.65 mm). JLCPCB fabrica desde 0.09 mm de
clearance ([`REPORTE_DRC_Potencia.md`][rep-drc]).

Netclasses:

| Placa | Netclass | Clearance | Ancho | Via |
|---|---|---|---|---|
| Control | Default, Signal | 0.2 mm | 0.2 mm | 0.6/0.3 mm |
| Control | Vm | 0.25 mm | 0.5 mm | 0.6/0.6 mm |
| Potencia | Default | 0.2 mm | 0.1998 mm | 0.4/0.3 mm |
| Potencia | GATE | 0.25 mm | 0.3 mm | 0.4/0.3 mm |
| Potencia | POWER_HI | 0.3 mm | 2.0 mm | 0.4/0.3 mm |

En la potencia la corriente va por zonas de cobre apiladas en F.Cu, In1.Cu e In2.Cu, no por pistas
de 2 mm ([`REPORTE_DRC_Potencia.md`][rep-drc], seccion 3).

En las rutas de potencia el ancho de traza no se deja en el minimo: se dimensiona por
corriente. Ver la seccion de pendientes en
[[Layout PCB 4 capas]].

---

## 3. Separacion entre DCC y DRC

| | Entrega | Que verifica |
|---|---|---|
| **DCC** (Design Constraints Check) | Entrega 1 | Restricciones sobre el **esquematico**: niveles de potencia, coherencia con el diagrama de bloques, alta frecuencia, aislamiento. Ver [[Esquematico borrador]] |
| **DRC** (Design Rules Check) | Entrega 2 | Restricciones sobre el **layout fisico**: anchos, separaciones, taladros, tolerancias del fabricante |
| **DFM** (Design for Manufacturing) | Entrega 2 | Que el diseno sea ademas fabricable y ensamblable sin retrabajo: orientacion de componentes, acceso de la boquilla, paneles, fiduciales |

---

## 4. DFM y tipo de soldadura

La propuesta pide definir el tipo de soldadura en esta entrega, porque condiciona tanto la
manufactura como el banco de pruebas.

| Placa | Proceso planeado en la semana 8 | Proceso final |
|---|---|---|
| Placa logica | PCBA completa en JLCPCB (reflujo, SMD automatico) por los encapsulados finos (HTSSOP-16-EP, VSSOP-10, TSSOP-24, TSSOP-28, SOT-23-6, USB-C) | **PCBA en JLCPCB**, recibida el 10-nov ([bring-up][hw-dbg]) |
| Placa de potencia | PCB desnuda, ensamblaje en laboratorio | **PCBA en JLCPCB**, con BOM y CPL del 13-oct en [`jlcpcb.zip`][jlc-pot] ([bring-up][pot-dbg]) |

> **Decision que se aparto del plan.** La placa de potencia tambien se pidio ensamblada por JLCPCB.
> Motivo no documentado en el repositorio. Las dos placas llegaron ensambladas y se inspeccionaron
> segun [[Ensamblaje y soldadura]].

### Piezas THT que se sueldan en laboratorio

De la BOM de la placa logica, los conectores THT no entran en el PCBA automatico y se sueldan
a mano:

- 2x XT60-F
- 4x B4B-EH-A 1x4P (canales I2C del mux, J14–J17)
- 5x headers de 3 pines 2.54 mm
- 1x B2B-EH 1x2P
- 2x bornera de motor (J3, J4; huella Phoenix MPT de 2.54 mm en el PCB, WJ127 de 5.0 mm en la BOM)
- 1x B2B-ZR 1x2P

Esto es parte del punto "preparar piezas THT y banco de pruebas" de los proximos pasos de la
semana 8.

---

## 5. Checklist de cierre de la Revision A

Fecha comprometida en la semana 8: 25/09/2026. Casillas marcadas con la evidencia del repositorio
(corte `f164671`):

- [x] **DRC limpio en la placa de potencia**: 0 violaciones y 0 pads sin conectar sobre el diseno
  fabricado, regenerado el 26-nov con KiCad 10.0.1 ([`DRC.rpt`][drc-pot]). La paridad con el
  esquematico da 53 advertencias sin efecto electrico (campo `MANUFACTURER` y los 4 agujeros de
  montaje sin simbolo). El DRC anterior, del 4-oct, tambien dio 0 violaciones sobre la version de
  67 x 51.4 mm ([`REPORTE_DRC_Potencia.md`][rep-drc])
- [x] **DRC de la placa logica**: sin errores de potencia y 0 items sin conectar; 4 `hole_clearance`
  entre pads y agujeros NPTH propios de la huella del USB-C J1 ([07][d07])
- [x] DFM: placas fabricadas y ensambladas por JLCPCB sin rechazo de fabricacion
- [x] Ensamblaje de JLCPCB validado en la placa recibida: polaridad de D1–D3, C2, C19 y C20 y
  orientacion de Q1–Q4 y del LM5175 correctas en la inspeccion de la etapa 0 ([protocolo 02][p02])
- [x] Gerber: control en [`Quote_fab/`][quote] (regenerados el 9-oct), potencia en
  [`jlcpcb/gerber/`][gerber-pot] (13-oct)
- [x] BOM de la logica en [`BOM-ORCA-BOARD-control.csv`][bom-csv] (formato JLCPCB; Google Sheet
  como referencia secundaria, [hoja][bom-sheet]); BOM y CPL de la potencia en [`jlcpcb.zip`][jlc-pot]
  y sueltos en [`production_files/`][pot-prod]
- [x] Revision A congelada: control el 7-oct (commit `98bd294`), potencia con los archivos de
  produccion del 13-oct

---

## 6. Evidencia en el repositorio

| Evidencia | Archivo |
|---|---|
| Reporte de DRC de potencia | [`Hardware-Potencia/DRC.rpt`][drc-pot] |
| Reporte comentado de reglas, netclasses y capas | [`REPORTE_DRC_Potencia.md`][rep-drc] |
| Revision de potencia y DRC de la placa logica | [`07_revision_potencia.md`][d07] |
| Reglas de diseno | [`Hardware/ORCA-BOARD.kicad_pro`][pro-ctrl], [`Hardware-Potencia/ORCA-BOARD.kicad_pro`][pro-pot], [`ORCA-BOARD.kicad_dru`][dru-pot] |
| Paridad esquematico ↔ PCB de la logica | [`05_revision_CAN_I2C_sensores.md`][d05] |

[pro-ctrl]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/ORCA-BOARD.kicad_pro
[pro-pot]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware-Potencia/ORCA-BOARD.kicad_pro
[dru-pot]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware-Potencia/ORCA-BOARD.kicad_dru
[rep-drc]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware-Potencia/REPORTE_DRC_Potencia.md
[drc-pot]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware-Potencia/DRC.rpt
[d05]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/05_revision_CAN_I2C_sensores.md
[d07]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/07_revision_potencia.md
[quote]: https://github.com/fgutep/ORCA-Board/tree/f16467104bf1d58d64501bef024676ff70e74231/Hardware/Quote_fab
[gerber-pot]: https://github.com/fgutep/ORCA-Board/tree/f16467104bf1d58d64501bef024676ff70e74231/Hardware-Potencia/jlcpcb/gerber
[jlc-pot]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware-Potencia/jlcpcb.zip
[hw-dbg]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/README.md
[pot-dbg]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware-Potencia/physical_debug/README.md
[bom-csv]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/BOM-ORCA-BOARD-control.csv
[pot-prod]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware-Potencia/jlcpcb/production_files
[bom-sheet]: https://docs.google.com/spreadsheets/d/1o2bpRf4tdiMUVkian9nO1NoXQ4LNSvZRDgK6svuyaUw/edit
[p02]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware-Potencia/physical_debug/02_protocolo_bringup.md
