# Ensamblaje y soldadura

**Criterio 1 de la rubrica de [[Parte 3 Verificacion Revision A]] (peso 10).**

Niveles de la rubrica: placa no ensamblada (insuficiente), ensamblada con defectos mayores
(aceptable), **ensamblada, defectos menores corregidos** (bueno), **ensamblaje limpio, inspeccionado
y documentado** (excelente).

---

## 1. Recepcion

| Placa | Ensamblaje | Evidencia |
|---|---|---|
| Control Rev A | PCBA de JLCPCB. Variantes de montaje: D1 sin poblar, R6 = 0 Ω; BNO085 (U1) montado. BOM de control: [`BOM-ORCA-BOARD-control.csv`][bom-csv] | [`Hardware/physical_debug/README.md`][hw-dbg] |
| Potencia | PCBA de JLCPCB, con BOM y CPL del 13-oct en [`jlcpcb.zip`][jlc-pot]. Dos placas recibidas (Placa 1 y Placa 2) | [`Hardware-Potencia/physical_debug/README.md`][pot-dbg] |

> **Decision que se aparto de la propuesta y de la Entrega 2.** La wiki de la semana 8 decia que la
> placa de potencia se pediria como PCB desnuda para soldarla en el laboratorio. Se pidio ensamblada
> por JLCPCB, igual que la de control. Motivo no documentado en el repositorio.

---

## 2. Inspeccion

| Placa | Inspeccion | Resultado |
|---|---|---|
| Potencia, Placa 2 | Etapa 0 del [protocolo de bring-up][p02] (lupa): pin 1 del LM5175, puentes, polaridad de D1–D3 y de C2/C19/C20, R15, Q1–Q4 marcados 93E540 | ✅ todos los puntos (10-nov) |
| Potencia, Placa 2 | Etapa 1 (12 mediciones sin energia) | ✅ las 12 cumplen |
| Potencia, Placa 1 | Etapa 1 | BOOT2–SW2 = 28 Ω: LM5175 danado ([01][p01]) |
| Control | Revision de ruteo y DRC, continuidad de EN e IO0 | Errata de SW1/SW2 identificada ([01][d01], [02][d02]) |

---

## 3. Retrabajos en la placa de control

| # | Retrabajo | Por que | Resultado |
|---|---|---|---|
| 1 | SW1 (RESET) desoldado | Huella custom `SW_SPST_B3S-1000_1_4_labels` con los pares internos cruzados: EN en corto a GND | EN alto, el ESP32 enumera como `303a:1001` ([02][d02]) |
| 2 | SW2 (BOOT) desoldado | Mismo defecto de huella: IO0 en corto a GND, siempre en modo descarga | El firmware arranca desde la flash ([04][d04]) |
| 3 | PCA9685 movido a 0x41: pata 1 (A0) de U9 levantada y puenteada al pin 28 (VDD) | Colision en 0x40 con el INA226 (ID leido `0x1408` en vez de `0x5449`) | Escaneo `0x40 0x41 0x70`, INA226 ID `0x5449`, PCA9685 MODE1 `0x11` ([06][d06]) |

Sin botones, el reset y el modo descarga se hacen por USB-Serial/JTAG; la recuperacion manual es
puentear C4 (IO0) y C3 (EN) a GND ([03][d03]).

## 4. Placa de potencia

| Placa | Estado |
|---|---|
| Placa 1 | LM5175 con la etapa high-side 2 danada internamente. Reclamo a JLCPCB abierto el 10-nov ([03][p03]) |
| Placa 2 | Pasa las etapas 0 y 1 y es la usada en las pruebas: [[Pruebas de carga de la placa de potencia]] y el ensayo de motores del 20-nov, donde alimento VM |

## Proximos pasos

- Correccion de la huella de SW1/SW2 en la Rev B: huella stock `Button_Switch_SMD:SW_SPST_B3S-1000`
  o intercambio de los pads 2 y 4 ([02][d02]).
- Direccion I2C fijada en el esquematico de la Rev B (A0 del INA226 a VS, o A0 del PCA9685 a VDD).

[bom-csv]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/BOM-ORCA-BOARD-control.csv
[hw-dbg]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/README.md
[pot-dbg]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware-Potencia/physical_debug/README.md
[jlc-pot]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware-Potencia/jlcpcb.zip
[p01]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware-Potencia/physical_debug/01_diagnostico_placa1.md
[p02]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware-Potencia/physical_debug/02_protocolo_bringup.md
[p03]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware-Potencia/physical_debug/03_reclamo_jlcpcb.md
[d01]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/01_deteccion_USB.md
[d02]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/02_errata_SW1_SW2.md
[d03]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/03_flasheo_bootloader.md
[d04]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/04_retiro_SW2.md
[d06]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/06_retrabajo_I2C_INA226_PCA9685.md
