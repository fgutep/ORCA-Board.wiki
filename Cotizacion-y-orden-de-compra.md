# Cotizacion y orden de compra

**Criterio 5 de la rubrica de [[Parte 2 Layout DRC y firmware base]] (peso 15).**

El peso de este criterio se ajusto al alza en la propuesta porque **habilita todo el segundo
tramo del proyecto**: si la orden no sale antes del receso, la placa no llega y la Entrega 3
se queda sin hardware.

Nivel Excelente: **orden emitida con fecha de entrega confirmada dentro del receso, con
ensamblaje SMD de poderse.**

---

## 1. Fabricante

**JLCPCB**, con stackup JLC04161H-3313 de 4 capas. Ver
[[DRC y cumplimiento de fabricante]].

| Placa | Tipo de pedido |
|---|---|
| Placa de potencia | **PCB desnuda** (ensamblaje en laboratorio) |
| Placa logica | **PCBA completa** (SMD automatico en JLCPCB) |

---

## 2. Cotizacion de componentes de la placa logica

Precios segun carrito JLCPCB del **23/09/2026**. Subtotales redondeados por linea.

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

> El **cargo Extended** de JLCPCB se aplica por cada referencia unica de tipo Extended, es
> decir, partes que no estan en el feeder permanente de la maquina y que obligan a montar un
> carrete especifico. Reducir el numero de referencias Extended es la palanca principal para
> bajar el costo de PCBA, por encima del precio de los componentes en si.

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

La validacion de la vista previa de ensamblaje es el ultimo filtro antes de emitir la orden:
ahi se detectan diodos y electroliticos invertidos, que es el error de PCBA mas frecuente.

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

**Componentes de un juego completo: USD 41.03.**

A eso hay que sumarle, y todavia no esta cotizado:

| Concepto | Estado |
|---|---|
| Fabricacion de las dos PCB de 4 capas | cotizando |
| Cargo por partes Extended de la placa logica | cotizando |
| Ensamblaje SMD de la placa logica | cotizando |
| Envio internacional | cotizando |

### Los dos numeros no son estrictamente comparables

- El de la **placa logica** sale de un carrito real de JLCPCB, con las cantidades del pedido y
  sus descuentos por volumen.
- El de la **placa de potencia** sale de consultar LCSC pieza por pieza a **cantidad 1**, que
  es el peor caso. Ademas, varias resistencias y condensadores 0603 tienen cantidad minima de
  50 o 100 unidades, asi que el carrito real costara mas que la suma, aunque el costo
  atribuible a una tarjeta siga siendo ~USD 16.

Para cerrar la cotizacion con cifras homogeneas hace falta **armar el carrito de JLCPCB de la
placa de potencia** y reemplazar la tabla de [[BOM de la placa de potencia]].

### Donde esta el dinero

| Linea | Placa | USD | Peso en su placa |
|---|---|---|---|
| 4x PSMN3R2-40YLDX | potencia | 6.13 | 37.7 % |
| LM5175PWPR | potencia | 3.77 | 23.2 % |
| INA226AQDGSRQ1 | logica | 4.16 | 17 % |
| ESP32-S3-WROOM-1-N4 | logica | 4.12 | 17 % |
| PCA9685PW | logica | 2.87 | 12 % |
| Inductor PA4344 | potencia | 1.95 | 12.0 % |

Comparando: la placa de potencia es **un tercio mas barata en componentes** que la logica, con
la mitad de piezas, pero su costo se concentra en tres referencias de potencia que son
justamente las de mayor riesgo de abastecimiento. Ver [[Riesgos y contingencias]].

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
PCB ya incluye margen para una **Revision B**.

---

## 6. Cronologia de la orden

| Hito | Fecha comprometida | Estado |
|---|---|---|
| Cerrar DRC y DFM, congelar Rev A | 25/09/2026 | comprometido |
| Exportar Gerber, BOM y CPL, validar vista previa | 25/09/2026 | comprometido |
| Emitir orden de la PCB de potencia | Semana de receso (28 sep a 3 oct) | comprometido |
| Emitir orden de PCBA de la placa logica | Semana de receso | comprometido |
| Manufactura y envio de la Rev A | Durante el receso | depende del fabricante |
| Recepcion de la Rev A | Semana 9 | depende del fabricante |

---

## 7. Evidencia a guardar

Para sostener el nivel Excelente, la rubrica pide **fecha de entrega confirmada dentro del
receso**. Hay que archivar:

1. Numero de orden de JLCPCB de cada placa.
2. Captura de la confirmacion con fecha estimada de despacho.
3. Guia de envio y transportadora.
4. Cotizacion final con el cargo Extended y el setup de PCBA ya resueltos.

Esta misma evidencia es la que activa, si hace falta, la clausula de continuidad por riesgo
externo R1 (atraso de fabricante o envio). Ver [[Riesgos y contingencias]].
