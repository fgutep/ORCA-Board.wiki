# Placa de potencia (LM5175)

Convertidor **buck-boost sincrono de 4 interruptores** que entrega un riel de motores
regulado desde cualquier pack LiPo de 2S a 6S.

Responsable: **Luis Angel Aristizabal**.

---

## 1. Por que buck-boost y no buck

La logica y los motores tienen exigencias opuestas:

- La **logica** solo necesita bajar tension. El pack entrega 7.4 a 25.2 V y la logica consume
  5 V, asi que la entrada nunca cruza la salida. Un **buck fijo** (TPS54331D) basta.
- El **riel de motores** debe sostener un punto de operacion fijo sin importar si el pack
  conectado es 2S o 6S. Con un objetivo de salida dentro del rango 7.2 a 25 V, la entrada
  puede quedar por encima **o por debajo** de la salida segun el pack. Eso obliga a una
  topologia **buck-boost**.

El resultado: dos topologias distintas alimentadas del mismo pack. El numero de celdas
conectadas no cambia el comportamiento de ninguno de los dos rieles.

---

## 2. Especificaciones

| Parametro | Valor |
|---|---|
| Controlador | TI **LM5175PWP** |
| Topologia | Buck-boost sincrono de 4 interruptores |
| Entrada | 6 a 25.2 V (LiPo 2S a 6S) |
| Salida | **≈ 6.8 a 25.0 V**, ajustable con el trimmer RV1 (V_OUT = 0.8 × (1 + 49.9 k / (1.65 k + RV1))) ([protocolo 02][p02]) |
| Corriente de salida | Diseno: 8 A continuos, 15 A pico. Medido: 7.98 A a 25 V (198.7 W) |
| Frecuencia de conmutacion | 350 kHz (R5 = 71.5 k) |
| Modo | CCM mas hiccup (R4 = 93.1 k) |
| Interruptores | 4x MOSFET N de 40 V en LFPAK56. **Montados: Nexperia BUK9Y3R5-40E** (marcado 93E540); el simbolo del esquematico dice PSMN3R2-40YLD (ver nota) |
| Inductor | L1 = 4.7 uH, Pulse PA4344 |
| Sensado de corriente | **R12 = 5 mOhm** (2512 Kelvin), lineas CS y CSG. R8 es un puente de 0 Ohm |
| Capacitancia de entrada | C2 de 100 uF (polimero) mas ceramicos |
| Capacitancia de salida | C19 y C20 de 220 uF (polimero) mas C4, C14 y C15 de 10 uF |
| Conectores | XT60 de entrada (J1) y de salida (J2) |
| Capas | 4, stackup JLC04161H-3313 |
| Dimensiones | **77.50 x 52.02 mm** (Edge.Cuts del diseno fabricado, gerber del 13-oct) |
| Componentes | 47 (BOM de fabricacion) |
| Tipo de pedido | **PCBA de JLCPCB** (la semana 8 planeaba PCB desnuda; motivo del cambio no documentado) |

> **MOSFET: discrepancia documentada.** El README del repositorio y el simbolo de Q1–Q4 en el
> esquematico dicen `PSMN3R2-40YLD` (LCSC `C553274`). El bring-up identifico en la placa el marcado
> **93E540**, que corresponde al **BUK9Y3R5-40E** ([protocolo 02][p02]), y la simulacion de la Rev 2
> usa ese modelo ([`README_rev2.md`][rev2]). El borrador de cambios de la Rev 2 lo registra como
> correccion documental del simbolo y la BOM (C12 de [`CAMBIOS_Mejoras_Rev2_borrador.md`][cambios]).
> Gana la pieza fisica: BUK9Y3R5-40E, nivel logico, V_GS max ±10 V, Q_G ≈ 30 nC a 5 V.

---

## 3. Como funciona

Resumen tal como se presento en la semana 4:

> Buck-boost sincrono de 4 interruptores (LM5175 mas 4x PSMN3R2-40YLD) que entrega 7.2 a
> 25 V regulados a los DRV8874 desde cualquier pack LiPo 2S-6S. QH1/QL1 (buck) y QH2/QL2
> (boost) comparten el inductor L1 por el nodo SW1-SW2. El sensado por R8 = 5 mOhm protege
> ciclo a ciclo, en modo valle (buck) y modo pico (boost).

Los cuatro interruptores se agrupan en dos medias puentes alrededor del mismo inductor:

| Media puente | Interruptores | Modo en que conmuta |
|---|---|---|
| Lado de entrada | QH1 y QL1 | **Buck**, cuando Vin > Vout |
| Lado de salida | QH2 y QL2 | **Boost**, cuando Vin < Vout |

Cuando Vin y Vout estan cerca, el controlador entra en la **zona de transicion**, en la que
ambas medias puentes conmutan. Es la condicion mas exigente del lazo y la que requiere mas
atencion en la verificacion de OCP.

El sensado por R8 funciona en **modo valle en buck** y **modo pico en boost**, lo que da
proteccion ciclo a ciclo en ambos modos sin cambiar de red de sensado.

---

## 4. Esquematico

![Esquematico de la placa de potencia](assets/esquematico-potencia.png)

PDF: [esquematico-potencia.pdf](assets/esquematico-potencia.pdf).
Desglose por grupo de componentes en [[Esquematico borrador]], seccion 4.

Valores leidos del esquematico, por si difieren de lo citado en las presentaciones:

| Designador | Valor | Funcion |
|---|---|---|
| U1 | `LM5175PWPR` | Controlador buck-boost sincrono |
| R12 | `R_SENSE_5mohm` | Resistencia de sensado de corriente, hacia `CS` y `CSG` |
| R8 | `R_SENSE` 0 Ohm | Jumper en la red de salida |
| R15 | 0 Ohm | Union entre `GND` y `GNDA` |
| R3, R2 | 200k, 66.5k | Divisor de `EN/UVLO` |
| R4, R5 | 93.1k, 71.5k | Divisor de `FB` |
| R13, R14, RV1 | 49.9k, 1.65k, trimmer | Ajuste de la tension de salida |
| C19, C20 | 220 uF | Bulk de salida |
| C2 | 100 uF | Bulk de entrada |

---

## 5. Layout

| Vista | |
|---|---|
| Cara superior | ![Layout de potencia, top](assets/layout-potencia-top.png) |
| Cara inferior | ![Layout de potencia, bottom](assets/layout-potencia-bottom.png) |

Archivos: [layout-potencia.pdf](assets/layout-potencia.pdf) y
[esquematico-potencia.pdf](assets/esquematico-potencia.pdf)

### Referencias del layout

| Designador | Componente |
|---|---|
| J1, J2 | XT60 de entrada y de salida |
| L1 | Inductor del buck-boost |
| Q1, Q2, Q3, Q4 | MOSFET (montados BUK9Y3R5-40E) |
| U1 | LM5175 |
| R8 | Puente de 0 Ohm |
| R12 | Resistencia de sensado de 5 mOhm |
| C5 | Bootstrap de BOOT2 |
| RV1 | Trimmer de ajuste de la tension de salida |
| C2 | Electrolitico de entrada |
| C19, C20 | Electroliticos de salida |
| D1, D2, D3 | Diodos de bootstrap y proteccion |
| R1 a R15, C1 a C18 | Red de compensacion y configuracion del LM5175 |

El analisis del trazado esta en [[Layout PCB 4 capas]].

---

## 6. Simulacion

El lazo se valido en **LTspice** antes de congelar el diseno. Casos **C1 a C5**, con enfasis
en:

| Caso | Que verifica |
|---|---|
| Arranque con hiccup (C3, con C_SS completo) | Que el arranque suave no dispare la proteccion y que el hiccup se recupere |
| Sostenimiento del bootstrap en QH2 | Que el capacitor de bootstrap del lado boost no se descargue en operacion prolongada, que es el modo de falla clasico de esta topologia |
| Verificacion de OCP en zona de transicion (ITRIP) | Que la proteccion de sobrecorriente se comporte igual en buck, en boost y en el cruce entre ambos |

La referencia vigente de la Rev 1 es el **barrido de 4 esquinas** (29-ago) del
[README del repositorio][readme-sim]: las cuatro esquinas regulan dentro de ±0.01 % con el pico del
inductor bajo 15 A y eficiencias simuladas de 87.2 a 95.7 %. El barrido de 16 esquinas (28-ago) quedo
como corrida preliminar descartada.

**Rev 2 (simulada, no fabricada).** LTspice 26.0.2 con el modelo de TI corregido (`xorfix`) y los
BUK9Y3R5-40E. C_OUT de 440 uF / 12 mOhm; S5 (escalon 1 ↔ 4 A a 12 V) da 2.33 % de desviacion y 89 µs
de asentamiento. Bancos S1–S5 de polaridad, hot-plug, interruptor de salida, convertidor completo y
escalon en [`RESULTADOS_Sim_Rev2.md`][res]. Lista de cambios en [[Decision Rev A B]].

---

## 6b. Bring-up y pruebas de carga

| Placa | Resultado | Fuente |
|---|---|---|
| Placa 1 | LM5175 con la etapa high-side 2 danada (BOOT2–SW2 = 28 Ω): salida en ~3 V con rafagas a ~21 kHz. La Placa 2 del mismo pedido es sana, lo que descarta el diseno. Reclamo a JLCPCB abierto | [01][p01], [03][p03] |
| Placa 2 | Etapas 0 y 1 del protocolo cumplidas; arranca y regula 12.025 V con Vin = 12 V | [pot-dbg] |
| Placa 2, carga | Cuatro esquinas caracterizadas, hasta **198.7 W** (η ≈ 87.6 %), soak de 10 min a 59.5 W, eficiencia maxima 92.3 % | [[Pruebas de carga de la placa de potencia]] |
| Placa 2, uso real | Alimento VM de la placa de control a 12 V en el ensayo de motores del 20-nov, con la entrada barrida de 8 a 24 V | [ensayo 11][d11] |

**Comportamientos caracterizados:**

- **Zona de transicion:** con Vout/Vin entre ≈ 1.0 y 1.2 el convertidor corta (≈ 4.8 A a 12 → 12 V,
  2.75–3 A a 22.2 → 25 V). Fuera de esa zona entrega hasta 198.7 W sin cortes. Causa probable:
  sensado de corriente o compensacion de pendiente (P6, P17).
- **Limite termico:** Q3/Q4 (pierna de boost) son el punto caliente: 71 °C a 60 W en regimen, 180 °C a
  200 W. Potencia continua practica sin disipador: **≈ 120 W**.
- **Falla transitoria de EN** el 23-nov (fuga de ≈ 90 µA), recuperada sola el 24-nov.

### Lecciones de layout ([`04_falla_placa2_y_mejoras.md`][p04], §4)

| Elemento | Placa fabricada | Recomendacion del datasheet / regla del proyecto |
|---|---|---|
| C11, bypass de VCC | 16.3 mm de U1; red de 30.2 mm | Junto al pin (< 2 mm), 2.2–4.7 uF |
| Bootstrap C3/C5 y D2/D3 | ~18 mm; BOOT1 28.5 mm, BOOT2 29.4 mm | Pegados a BOOT/SW |
| Gates HDRV/LDRV | 15.3 a 28.4 mm; Q1–Q4 a 17–22 mm de U1 | < 10 mm |
| C1, bypass del pin VIN | 25.0 mm | Junto al pin, 1 uF |
| EN (R2/R3) | Traza de 28.8 mm, sin capacitor | R2/R3 en el pin y C_EN de 1–10 nF |
| C17/C18 (CS, ISNS) | 11.1 y 14.0 mm; R9/R10 sin Kelvin en R12 | En los pines, toma Kelvin |
| PGOOD | Sin conectar | Test point |

[p01]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/Hardware-Potencia/physical_debug/01_diagnostico_placa1.md
[p02]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/Hardware-Potencia/physical_debug/02_protocolo_bringup.md
[p03]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/Hardware-Potencia/physical_debug/03_reclamo_jlcpcb.md
[p04]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/Hardware-Potencia/physical_debug/04_falla_placa2_y_mejoras.md
[pot-dbg]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/Hardware-Potencia/physical_debug/README.md
[d11]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/Hardware/physical_debug/11_ensayo_motores_N20_Faulhaber.md
[rev2]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/simulacion/rev2/README_rev2.md
[res]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/simulacion/rev2/RESULTADOS_Sim_Rev2.md
[cambios]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/simulacion/rev2/CAMBIOS_Mejoras_Rev2_borrador.md
[readme-sim]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/README.md#simulación-de-la-etapa-de-potencia

---

## 7. Componentes y datasheets

| Componente | Archivo de datasheet |
|---|---|
| LM5175 | `LM5175_controlador.pdf` |
| PSMN3R2-40YLD | `PSMN3R2-40YLD_mosfet.pdf` |
| Diodo S110FP-D | `S110FP-D_diodo.pdf` |
| Condensadores KEMET A759 | `KEMET_A4072_A759_condensadores.pdf` |
| Inductor | `e_rl8_inductor.pdf` |
| Nota de aplicacion | `appnotes/sincronos-vs-no-sincronos.pdf` |
| Nota de aplicacion | `appnotes/slyt358.pdf` |

Ver [[Datasheets y referencias]].

---

## 8. Interfaz con la placa logica

La salida de esta placa alimenta la etapa de los DRV8874 de la
[[placa logica|Placa logica ESP32-S3]]. Ambas placas se alimentan en paralelo del mismo pack:
la logica toma su alimentacion **directa de bateria** (y la baja con el TPS54331D), no del
riel de motores. Eso evita que un transitorio de motor haga caer el MCU.

```
 Bateria LiPo 2S-6S
        |
        +----> Placa de potencia (LM5175) ----> riel motores 7.2 a 25 V ----> DRV8874
        |
        +----> Placa logica (TPS54331 -> 5 V, AMS1117 -> 3.3 V) --------------> MCU y sensores
```
