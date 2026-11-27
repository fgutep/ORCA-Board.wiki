# BOM de la placa de potencia

Lista de materiales del convertidor buck-boost. Complementa la
[[BOM de la placa logica|BOM y seleccion de componentes]].

Fuente de la lista: `production_files/BOM-ORCA-BOARD.csv` dentro de
[`Hardware-Potencia/jlcpcb.zip`][jlc-pot] (archivos de produccion de JLCPCB del **13-oct-2026**,
junto con el CPL), corte `dfe509c`. Las 31 lineas de la tabla coinciden con ese archivo.
Fuente de los precios: fichas de producto de **LCSC**, precio unitario a cantidad 1+,
consultado el **5 de octubre de 2026**.

> **Q1–Q4.** En el CSV de fabricacion la linea de los MOSFET tiene Comment `~` y LCSC `C553274`; el
> simbolo del esquematico se llama `PSMN3R2-40YLD`. La pieza montada en la placa es la **Nexperia
> BUK9Y3R5-40E** (marcado 93E540, [protocolo 02][p02]). El borrador de cambios de la Rev 2 cita para
> esa pieza el LCSC `C478247` y pide corregir simbolo y BOM (C12 de
> [`CAMBIOS_Mejoras_Rev2_borrador.md`][cambios]). Detalle en [[Placa de potencia LM5175]].

| Metrica | Valor |
|---|---|
| Lineas de BOM | 31 |
| Referencias LCSC unicas | 30 |
| Componentes totales | **47** |
| Costo de componentes | **USD 16.24** |

> El CSV exportado de KiCad **no trae precios**. Los de esta pagina se consultaron uno a uno
> en LCSC a cantidad 1, que es el peor caso. Un carrito real de JLCPCB con las cantidades del
> pedido dara un numero menor. Cuando exista ese carrito, conviene reemplazar esta tabla, como
> ya se hizo con la placa logica.

---

## 1. Tabla completa

| Valor | Designadores | Huella | LCSC | Cant | Unit (USD) | Subtotal |
|---|---|---|---|---|---|---|
| LM5175PWPR | U1 | HTSSOP-28 | `C113356` | 1 | 3.7744 | **3.7744** |
| PSMN3R2-40YLDX | Q1, Q2, Q3, Q4 | LFPAK56 | `C553274` | 4 | 1.5321 | **6.1284** |
| 4.7 uH, PA4344 | L1 | `L_Pulse_PA4344` | `C2453762` | 1 | 1.9500 | **1.9500** |
| XT60-F | J1, J2 | `AMASS_XT60-F` | `C98734` | 2 | 0.4172 | 0.8344 |
| Trimmer 5k, 3296W | RV1 | Bourns 3296W vertical | `C60620` | 1 | 0.7818 | 0.7818 |
| 10 uF / 50 V | C14, C15, C4 | 1210 | `C18739` | 3 | 0.3556 | 1.0668 |
| 220 uF / 50 V | C19, C20 | Radial D8 | `C48970419` | 2 | 0.4023 | 0.8046 |
| 100 uF / 50 V | C2 | Radial D8 | `C171434` | 1 | 0.1912 | 0.1912 |
| 100 nF | C16, C9 | 1210 | `C76567` | 2 | 0.0847 | 0.1694 |
| 1 uF / 50 V | C11, C18 | 0805 | `C28323` | 2 | 0.0403 | 0.0806 |
| 0.1 uF | C10, C3, C5 | 0603 | `C1591` | 3 | 0.0085 | 0.0255 |
| 100 nF | C1 | 0603 | `C1591` | 1 | 0.0085 | 0.0085 |
| 120 nF | C7 | 0603 | `C282672` | 1 | 0.0136 | 0.0136 |
| 270 pF | C6 | 0603 | `C1657` | 1 | 0.0099 | 0.0099 |
| 470 pF | C12 | 0603 | `C36252` | 1 | 0.0097 | 0.0097 |
| 100 pF | C17 | 0603 | `C14858` | 1 | 0.0087 | 0.0087 |
| 27 nF | C13 | 0603 | `C107086` | 1 | 0.0074 | 0.0074 |
| 39 nF | C8 | 0603 | `C107091` | 1 | 0.0056 | 0.0056 |
| B5819W SL | D1, D2, D3 | SOD-123 | `C8598` | 3 | 0.0283 | 0.0849 |
| R_SENSE 0 Ohm | R8 | `RES_1-2176421-2` | `C556651` | 1 | 0.0719 | 0.0719 |
| R_SENSE 5 mOhm | R12 | 2512 Kelvin TLRP | `C393074` | 1 | 0.0681 | 0.0681 |
| 1.65 k | R14 | 0603 | `C705743` | 1 | 0.0670 | 0.0670 |
| 49.9 k | R13 | 0603 | `C705780` | 1 | 0.0415 | 0.0415 |
| 100 Ohm | R7, R9, R10, R11 | 0603 | `C22775` | 4 | 0.0032 | 0.0128 |
| 93.1 k | R4 | 0603 | `C305035` | 1 | 0.0044 | 0.0044 |
| 10 Ohm | R1 | 0603 | `C22859` | 1 | 0.0032 | 0.0032 |
| 2.43 k | R6 | 0603 | `C22906` | 1 | 0.0029 | 0.0029 |
| 66.5 k | R2 | 0603 | `C23225` | 1 | 0.0024 | 0.0024 |
| 200 k | R3 | 0603 | `C25811` | 1 | 0.0023 | 0.0023 |
| 71.5 k | R5 | 0603 | `C23103` | 1 | 0.0016 | 0.0016 |
| 0 Ohm | R15 | 0603 | `C15402` | 1 | 0.0015 | 0.0015 |
| | | | | **47** | | **16.2350** |

El 0.1 uF y el 100 nF son la misma parte (`C1591`): el export de KiCad los separa porque el
campo de valor esta escrito distinto en el esquematico. En total son 4 unidades.

---

## 2. Donde esta el dinero

| Categoria | Componentes | Costo (USD) | Peso |
|---|---|---|---|
| MOSFET | 4 | 6.1284 | 37.7 % |
| Circuito integrado (LM5175) | 1 | 3.7744 | 23.2 % |
| Condensadores | 20 | 2.4015 | 14.8 % |
| Inductor | 1 | 1.9500 | 12.0 % |
| Conectores | 2 | 0.8344 | 5.1 % |
| Potenciometro | 1 | 0.7818 | 4.8 % |
| Resistencias | 15 | 0.2796 | 1.7 % |
| Diodos | 3 | 0.0849 | 0.5 % |
| **Total** | **47** | **16.2350** | **100 %** |

Tres lineas concentran el **73 %** del costo: los cuatro MOSFET, el controlador y el inductor.
Es el reparto esperable en una etapa de potencia: el cobre y el silicio de conmutacion pesan,
los pasivos de senal no.

---

## 3. Riesgos de abastecimiento

> **Riesgo alto, revisar antes de ordenar.** El MOSFET **PSMN3R2-40YLDX** (`C553274`) figuraba
> con **6 unidades en stock** en LCSC al momento de la consulta, y la placa necesita **4**.
> Una sola tarjeta se puede armar; dos ya no, y no queda margen para repuestos ni para una
> Revision B.

Esto activa el riesgo **R3** de la matriz del proyecto, que pedia tener una segunda fuente
pin-to-pin identificada en la BOM desde la semana 3. Ver [[Riesgos y contingencias]].

**Resultado:** la placa se ensamblo con BUK9Y3R5-40E (Nexperia, LFPAK56, 40 V), que actua de hecho
como la pieza montada de esta posicion. Queda registrar formalmente el alterno en la BOM (C12 del
borrador de la Rev 2).

Acciones sugeridas en la semana 8:

1. Verificar el stock actual antes de emitir la orden.
2. Identificar un alterno en LFPAK56 con VDS de 40 V o mas y RDS(on) comparable, y anotarlo
   en el CSV como segunda fuente.
3. Si se compra, comprar unidades de repuesto en el mismo pedido.

Otras lineas con stock bajo frente al resto:

| Parte | LCSC | Stock observado | Necesarias |
|---|---|---|---|
| PSMN3R2-40YLDX | `C553274` | 6 | 4 |
| 10 uF / 50 V 1210 | `C18739` | 145 | 3 |
| 220 uF / 50 V | `C48970419` | 245 | 2 |
| 71.5 k 0603 | `C23103` | 300 | 1 |
| 4.7 uH PA4344 | `C2453762` | 186 | 1 |

---

## 4. Notas sobre los precios

- Todos los precios son **unitarios a cantidad 1+**, salvo `C556651` (R_SENSE de 0 Ohm), cuya
  ficha solo publica el escalon de 10+. Se uso ese valor, asi que el costo real de esa linea
  puede ser algo mayor.
- Varias partes tienen **cantidad minima de pedido** de 50 o 100 unidades (las resistencias y
  condensadores 0603). Comprando de a uno no se pueden pedir: el costo real del carrito sera
  mayor que la suma de esta tabla, aunque el costo atribuible a una tarjeta siga siendo
  ~USD 16.
- En la semana 8 el tipo de pedido previsto era PCB desnuda. La placa se pidio finalmente como
  **PCBA de JLCPCB** con esta BOM y su CPL (47 posiciones) ([`jlcpcb.zip`][jlc-pot]). Ver
  [[DRC y cumplimiento de fabricante]].

[jlc-pot]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/Hardware-Potencia/jlcpcb.zip
[p02]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/Hardware-Potencia/physical_debug/02_protocolo_bringup.md
[cambios]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/simulacion/rev2/CAMBIOS_Mejoras_Rev2_borrador.md

---

## 5. Enlaces

- [[Placa de potencia LM5175]]: funcionamiento, esquematico y layout
- [[Esquematico borrador]], seccion 4: desglose del esquematico por grupo
- [[Cotizacion y orden de compra]]: costo de las dos placas y estado de la orden
- [[Datasheets y referencias]]: hojas de datos de LM5175, PSMN3R2-40YLD y pasivos
