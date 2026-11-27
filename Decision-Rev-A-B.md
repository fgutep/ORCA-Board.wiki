# Decision Rev A/B

**Criterio 5 de la rubrica de [[Parte 3 Verificacion Revision A]] (peso 20).**

Niveles de la rubrica: sin analisis (insuficiente), lista de fallos (aceptable), **fallos mas causa
raiz** (bueno), **plan de correccion con criterio go/no-go para Rev. B** (excelente).

> **Estado de esta pagina: propuesta de decision para que el equipo la confirme.** Consolida los
> hallazgos de las dos placas registrados en el repositorio (corte `f164671`). La decision final la
> toma el equipo con la asesora.

---

## 1. Hallazgos y causa raiz

### Placa de control Rev A

| # | Hallazgo | Causa raiz | Correccion aplicada en la Rev A | Fuente |
|---|---|---|---|---|
| C1 | ESP32 en reset permanente, no enumera | Huella custom de SW1/SW2 con los pares internos cruzados: EN e IO0 en corto a GND | SW1 y SW2 desoldados; reset y descarga por USB-Serial/JTAG | [02][d02], [04][d04] |
| C2 | INA226 y PCA9685 en 0x40 | Pines de direccion de ambos a GND en el esquematico | A0 del PCA9685 a VDD → 0x41 | [05][d05], [06][d06] |
| C3 | Canales del mux con SDA/SCL invertidos en J14–J17 | Etiquetas de red al reves frente al datasheet (SDn = dato) | Se corrige en el cable (hilos 3 ↔ 4) | [05][d05] |
| C4 | Canales del mux sin pull-ups | No se pusieron resistencias por canal | Modulos con pull-ups propios | [05][d05] |
| C5 | nFAULT e IPROPI no llegan al ESP32 | Decision de esquematico: IPROPI a 2.4 kΩ a GND (fija ITRIP ≈ 3.06 A), nFAULT solo con pull-up | Corriente total de VM con el ACS725 y limite por firmware | [10][d10] |
| C6 | Faulhaber consume mas a duty parcial | PMODE fijo a GND: decay lento por freno con un rotor de baja inductancia | PWM configurable en firmware (`motor.pwm_hz` hasta 75 kHz) | [11][d11], [fw] |
| C7 | Pistas VM (0.40–0.45 mm) y OUT2 (0.35–0.45 mm) delgadas en U5/U6 | Ruteo | `motor.i_limit_a` por defecto en 2.0 A | [07][d07], [fw] |
| C8 | VBUS solo con ceramicos | Sin bulk en J19 | Conexion con la fuente o bulk externo para 4S o mas | [07][d07] |

### Placa de potencia

| # | Hallazgo | Causa raiz | Fuente |
|---|---|---|---|
| P-a | Placa 1: salida ≈ 3 V, rafagas a ~21 kHz | LM5175 con la etapa BOOT2/SW2 danada (BOOT2–SW2 = 28 Ω); la Placa 2 del mismo pedido es sana, lo que descarta el diseno | [01][p01] |
| P-b | Placa 2: apagados el 23-nov | Fuga transitoria en el pin EN (≈ 90 µA); la placa volvio a funcionar el 24-nov. Hipotesis principal: layout del entorno del LM5175 (componentes a 16–29 mm de U1) | [04][p04] |
| P-c | Corte en la zona de transicion (Vout/Vin ≈ 1.0–1.2) | Probable sensado de corriente (CS no Kelvin) o compensacion de pendiente (C6 = 270 pF frente a ≈ 376 pF) | [04][p04], [registro][reg] |
| P-d | Q3/Q4 a 142–180 °C a 200 W | Disipacion de la pierna de boost sin disipador; continuo practico ≈ 120 W | [04][p04] |
| P-e | MOSFET montado distinto al del esquematico | Simbolo `PSMN3R2-40YLD`; en la placa estan los BUK9Y3R5-40E (marcado 93E540). Resuelto en documentacion: el KiCad declara BUK9Y3R5-40E desde `14a3aea` | [02][p02], [kicad_sch][sch] |

---

## 2. Correcciones propuestas

### Rev B de la placa de control

| # | Cambio | Origen |
|---|---|---|
| B1 | Huella stock `Button_Switch_SMD:SW_SPST_B3S-1000`, o pads 2 y 4 intercambiados; test pads en EN e IO0 | C1, [02][d02] |
| B2 | Direccion I2C fija en el esquematico: A0 del INA226 a VS, o A0 del PCA9685 a VDD | C2, [06][d06] |
| B3 | Etiquetas SDA/SCL corregidas en J14–J17 y pull-ups de 4.7–10 kΩ por canal; pull-up de 10 kΩ en RESET del mux | C3, C4, [05][d05] |
| B4 | nFAULT a un GPIO (compartido, open-drain) e IPROPI a dos pines ADC1 (libres IO1–IO5, IO8, IO10) | C5, [10][d10] |
| B5 | PMODE configurable (resistencia opcional o GPIO) | C6, [11][d11] |
| B6 | Pistas VM y OUT2 de U5/U6 en zona o ≥ 1.5 mm | C7, [07][d07] |
| B7 | Electrolitico de bulk en VBUS; resistencia de 100 kΩ de 5VUSB a GND (opcional) | C8, [07][d07] |
| B8 | Canales adicionales de driver y de PWM si el robot destino los requiere | Alcance |
| B9 | Header de expansion con SPI y riel conmutado, segun el contrato de [[Modularidad y definición de board]] | Alcance |

### Rev 2 de la placa de potencia

Entorno del LM5175 (P1–P18 de [`04_falla_placa2_y_mejoras.md`][p04]): acercar U1 a Q1–Q4 por debajo
de 10 mm, C11 a menos de 2 mm de VCC, bootstrap pegado a BOOT/SW, C_EN en el pin EN, Kelvin en R12,
resistencias de gate y snubbers opcionales, test points, R1 de 2.2–4.7 Ω, compensacion de pendiente
(P17) y mejora termica de Q3/Q4 (P18).

Proteccion de sistema (secciones 3 y 4 de [`RESULTADOS_Sim_Rev2.md`][res]): Q5 SiRS4401DP de
polaridad (aprobado por simulacion), F1 0456025.ER (aprobado por simulacion), interruptor de salida
Q6 con PGOOD (red de gate recomendada, provisional), snubber de hot-plug en VBUS (no comprometido,
falta la SOA de Q5).

**Estado de la Rev 2 de potencia: simulada, no fabricada.** Simulaciones S1–S5 en LTspice 26.0.2;
resultados en [`RESULTADOS_Sim_Rev2.md`][res]. S1, S2, S3 y S5 corridas; S4c con remedio, S4d y S4e
en curso.

---

## 3. Propuesta go/no-go

| Placa | Propuesta | Criterio |
|---|---|---|
| **Control** | **GO para la Rev A** como placa de trabajo. Rev B como iteracion de mejora con B1–B9 | La Rev A funciona con los retrabajos documentados: autoprueba 8/8, motores, servos con el brazo, micro-ROS y validacion en SWARM. Ningun hallazgo impide operar |
| **Potencia** | **GO para la Rev A hasta ≈ 120 W fuera de la zona de transicion**; Rev 2 cuando cierren S4c–S4e y se valide P6/P17 en la Placa 2 | 198.7 W en boost, 4 esquinas caracterizadas; el corte en transicion y el limite termico tienen causa y correccion identificadas |

**Clausula R2.** La propuesta pide confirmacion de despacho de la Rev B antes del cierre de S14. Con
la Rev A operativa en ambas placas, la Rev B y la Rev 2 quedan documentadas como trabajo futuro
habilitado por esta lista, segun la contingencia de R2 en [[Riesgos y contingencias]].

[d02]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/02_errata_SW1_SW2.md
[d04]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/04_retiro_SW2.md
[d05]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/05_revision_CAN_I2C_sensores.md
[d06]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/06_retrabajo_I2C_INA226_PCA9685.md
[d07]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/07_revision_potencia.md
[d10]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/10_banco_motores.md
[d11]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/11_ensayo_motores_N20_Faulhaber.md
[fw]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/firmware/orca_micro_ros/README.md
[p01]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware-Potencia/physical_debug/01_diagnostico_placa1.md
[p02]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware-Potencia/physical_debug/02_protocolo_bringup.md
[p04]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware-Potencia/physical_debug/04_falla_placa2_y_mejoras.md
[reg]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware-Potencia/pruebas_carga/registro.md
[sch]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware-Potencia/ORCA-BOARD.kicad_sch
[res]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/simulacion/rev2/RESULTADOS_Sim_Rev2.md
