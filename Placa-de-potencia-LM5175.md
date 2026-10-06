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
| Salida | 7.2 a 25 V, ajustable (trimmer RV1) |
| Corriente de salida | 8 A continuos, 15 A pico |
| Frecuencia de conmutacion | 350 kHz |
| Modo | CCM mas hiccup |
| Interruptores | 4x **PSMN3R2-40YLD** |
| Inductor | L1 = 4.7 uH |
| Sensado de corriente | R8 = 5 mOhm, lineas CS y CSG |
| Capacitancia de entrada | C7 de 100 uF mas C16 y C17 |
| Capacitancia de salida | C8 de 220 uF mas C13 a C15 |
| Conectores | XT60 de entrada (J1) y de salida (J2) |
| Capas | 4, stackup JLC04161H-3313 |
| Tipo de pedido | PCB desnuda |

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
| Q1, Q2, Q3, Q4 | MOSFET PSMN3R2-40YLD |
| U1 | LM5175 |
| R8 | Resistencia de sensado de 5 mOhm |
| R12, C5 | Red cerca del nodo conmutado |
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

**Pendiente abierto**: re-simular el lazo con el **ESR real de C_out**, durante la semana de
receso. La compensacion depende del cero que introduce el ESR del capacitor de salida, y los
valores de datasheet rara vez coinciden con la pieza que efectivamente llega.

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
