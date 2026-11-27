# Verificacion electrica

**Criterio 2 de la rubrica de [[Parte 3 Verificacion Revision A]] (peso 30).**

Niveles de la rubrica: sin pruebas (insuficiente), continuidad y alimentacion verificadas (aceptable),
**rieles, corrientes y protecciones verificados** (bueno), **caracterizacion electrica completa frente
a especificacion** (excelente).

---

## 1. Placa de control

### Revision de papel antes de energizar

Netlist de `ORCA-BOARD.kicad_sch` y geometria de `ORCA-BOARD.kicad_pcb` contra los datasheets
([05][d05], [07][d07]). Paridad esquematico ↔ PCB sin diferencias en componentes reales y 0 items sin
conectar.

| Bloque | Calculo de diseno | Fuente |
|---|---|---|
| Buck U8 TPS54331 | Vout = 0.8 × (1 + 10.2/1.91) = **5.07 V**; UVLO arranca en 6.97 V y para en 6.37 V; soft-start 4 ms | [07][d07] |
| /5V desde bateria | 5.07 − ~0.4 V (D3) ≈ 4.65 V | [07][d07] |
| ITRIP de cada DRV8874 | 3.3 V / (2.4 kΩ × 450 µA/A) ≈ **3.06 A** | [07][d07], [10][d10] |
| ACS725 | 0 A = 0.33 V, 264 mV/A | [05][d05] |

### Medido en la placa

| Prueba | Resultado | Fuente |
|---|---|---|
| +3V3 en el pin 2 de U2 (alimentacion por USB) | 3.3 V | [01][d01] |
| USB nativo | Enumera como `303a:1001`; ESP32-S3 v0.2, 4 MB de flash, sin PSRAM | [01][d01] |
| **VBUS de 8 a 22 V** con fuente de laboratorio y Wi-Fi activo | Estable en todo el rango. A 8 V la fuente necesita ≥ 300 mA de limite por los picos de transmision Wi-Fi | [07][d07] |
| Vsens (INA226) con la fuente a 8 V | **8.002 V** | [09][d09] |
| Isens (ACS725) sin carga | VIOUT 318 mV, cero calibrado 319 mV | [09][d09] |
| 5VUSB con alimentacion solo por VBUS | ~2 V sin carga = fuga de D2; 0 mV con 10 kΩ. VBUS y USB a la vez es seguro | [07][d07] |
| Telemetria durante la prueba de VBUS | `boot_count` 662, `brownouts` 0 | [08][d08] |
| VM con motores (12 V desde la Placa 2, 20-nov) | Hasta 1.37 A sostenidos y 4.246 A de pico (media de 10 ms) con los dos canales, sin fallas. Motores: N20 con reductora (referencia exacta no disponible); Faulhaber, indicado por el equipo como M124 (referencia exacta no disponible) | [11][d11] |
| 5V_SERVOS con el brazo por gestos a 9 V | Cuatro servos con homing y pick & place hasta 90 °/s | [`examples/README.md`][ex] |

### Termografia

![Termografia de la placa de control con VBUS aplicado][termo]

Placa de control con VBUS aplicado: maximo **39.6 °C** ([README][readme]).

### Protecciones de entrada

| Entrada | Proteccion implementada | Fuente |
|---|---|---|
| J19 VBUS (bateria) | XT60 polarizado: no se puede conectar invertido | [07][d07] |
| J20 VM (motores) | XT60 polarizado y 2 × 100 µF de bulk | [07][d07] |
| J1 USB | TVS D4 SMBJ5.0A | [07][d07] |
| OR de 5 V | Diodos SS54: D2 impide que VBUS alimente al PC, D3 impide que el USB alimente 5V_SERVOS | [07][d07] |
| Motores | ITRIP del DRV8874 con reintento automatico (≈ 3.06 A) y limite por firmware (`ilim`, HALT enclavado) | [10][d10] |

> **Decision de diseno.** La propuesta pedia "protecciones"; la Rev A no lleva fusible y se protege
> con el XT60 polarizado, diodos (TVS y OR de diodos) y la limitacion de corriente de los drivers.
> Decision declarada por el equipo.

---

## 2. Placa de potencia

| Prueba | Resultado | Fuente |
|---|---|---|
| Placa 2, primer arranque | Arranca y regula: 12.025 V con Vin = 12 V (23-nov) | [pot-dbg] |
| Cuatro esquinas de diseno | 6 → 7.2 V, 12 → 12 V, 22.2 → 25 V y 25.2 → 7.2 V caracterizadas con carga | [[Pruebas de carga de la placa de potencia]] |
| Potencia maxima | 198.7 W a 25 V (η ≈ 87.6 %) | [registro][reg] |
| Eficiencia | Hasta 92.3 % (12 → 12 V, 30 W) y 91.2 % a 124.8 W | [registro][reg] |
| Termografia | 71.0 °C en Q3/Q4 tras 10 min a 59.5 W | [registro][reg] |
| Placa 1, diagnostico | Camara termica a 7.2 V / 100 mA: el LM5175 es el unico punto caliente (~34.5 °C) | [01][p01] |

Protecciones del convertidor: limite de corriente ciclo a ciclo por R12 (5 mΩ, modo valle en buck y
pico en boost) con hiccup (MODE = CCM con hiccup habilitado), y UVLO por EN en Vin ≈ 4.93 V
([protocolo 02][p02]).

---

## 3. Proximos pasos de caracterizacion

| Medicion | Plan |
|---|---|
| Respuesta de ITRIP/OCP del DRV8874 | Bloqueo rigido con mordaza a duty bajo, `step` o `soak` corto ([11][d11]) |
| Corrientes de reposo | Medir Iin de cada placa sin carga con la fuente de laboratorio |
| Temperatura de pistas VM y OUT2 (P3/P4) | `soak` a 1, 2 y 3 A con camara termica en M1 y M2 ([10][d10]) |
| Voltaje nominal de los condensadores de VBUS/VM (P1) | Confirmar antes de operar con 6S (25.2 V) ([07][d07]) |
| Hot-plug con 4S o mas en J19 (P2) | Electrolitico de bulk en J19 o conexion con la fuente ([07][d07]) |

[d01]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/01_deteccion_USB.md
[d05]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/05_revision_CAN_I2C_sensores.md
[d07]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/07_revision_potencia.md
[d08]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/08_telemetria_wifi.md
[d09]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/09_autoprueba.md
[d10]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/10_banco_motores.md
[d11]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/11_ensayo_motores_N20_Faulhaber.md
[ex]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/examples/README.md
[readme]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/README.md
[termo]: https://raw.githubusercontent.com/fgutep/ORCA-Board/f16467104bf1d58d64501bef024676ff70e74231/docs/img/termografia.jpg
[pot-dbg]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware-Potencia/physical_debug/README.md
[p01]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware-Potencia/physical_debug/01_diagnostico_placa1.md
[p02]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware-Potencia/physical_debug/02_protocolo_bringup.md
[reg]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware-Potencia/pruebas_carga/registro.md
