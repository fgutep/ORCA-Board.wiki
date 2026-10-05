# DRC y cumplimiento de fabricante

**Criterio 2 de la rubrica de [[Parte 2 Layout DRC y firmware base]] (peso 20).**

Niveles de la rubrica: sin DRC (insuficiente), DRC generico (aceptable), **DRC ajustado al
fabricante seleccionado** (bueno), **DRC mas DFM sin violaciones, documentado** (excelente).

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
cotizaron contra el catalogo LCSC del propio fabricante, lo que permite pedir **PCBA
completa** en lugar de solo la PCB desnuda. Ver [[Cotizacion y orden de compra]].

---

## 2. Reglas de diseno aplicadas

Las reglas que se cargan en KiCad derivan de las capacidades publicadas del proceso de 4
capas de JLCPCB:

| Regla | Valor configurado |
|---|---|
| Ancho de traza minimo | 0.2 mm |
| Separacion minima entre cobre | 0.2 mm |
| Diametro de via minimo | por documentar |
| Taladro de via minimo | por documentar |
| Anillo anular minimo | por documentar |
| Cobre a borde de placa | por documentar |
| Separacion de mascara de soldadura | por documentar |

> Los valores marcados como "por documentar" deben copiarse del archivo de reglas de KiCad
> de cada proyecto y anotarse aqui para cerrar el criterio al nivel documentado que exige la
> rubrica.

El ancho de traza **no** se deja en el minimo en las rutas de potencia: ahi se dimensiona por
corriente, no por capacidad del proceso. Ver la seccion de pendientes en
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
manufactura como el banco de pruebas. La decision tomada es **mixta, distinta por placa**:

| Placa | Proceso | Razon |
|---|---|---|
| Placa logica | **PCBA completa en JLCPCB** (reflujo con pasta, SMD automatico) | Encapsulados finos: HTSSOP-16-EP con pad termico, VSSOP-10, TSSOP-24, TSSOP-28, SOT-23-6 y USB-C SMD. Soldar eso a mano tiene alta tasa de defecto |
| Placa de potencia | **PCB desnuda**, ensamblaje en laboratorio | Componentes grandes y accesibles: MOSFET SO-8, inductor, electroliticos, XT60 y trimmer. Permite ademas resoldar durante el bring-up |

Consecuencia para la verificacion de la Entrega 3: la placa logica llega ensamblada y se
inspecciona, mientras que la de potencia requiere una sesion de soldadura previa y una
inspeccion visual mas estricta.

### Piezas THT que se sueldan en laboratorio

De la BOM de la placa logica, los conectores THT no entran en el PCBA automatico y se sueldan
a mano:

- 2x XT60-F
- 4x B4B-EH-A 1x4P (encoders)
- 5x headers de 3 pines 2.54 mm
- 1x B2B-EH 1x2P
- 2x bornera WJ127 de 5.0 mm
- 1x B2B-ZR 1x2P

Esto es parte del punto "preparar piezas THT y banco de pruebas" de los proximos pasos de la
semana 8.

---

## 5. Checklist de cierre de la Revision A

Estado al 25/09/2026 (fecha comprometida para congelar la Rev A):

- [ ] DRC limpio en la placa de potencia, sin violaciones
- [ ] DRC limpio en la placa logica, sin violaciones
- [ ] DFM revisado en ambas placas
- [ ] Exportacion de **Gerber**
- [ ] Exportacion de **BOM**
- [ ] Exportacion de **CPL** (archivo de posicion de componentes para el pick and place)
- [ ] Validacion de la vista previa de ensamblaje de JLCPCB
- [ ] Revision A congelada

> Marcar cada casilla aqui a medida que se cierre, con la fecha. La rubrica pide el criterio
> **documentado**, no solo ejecutado.

---

## 6. Evidencia a adjuntar

Para sostener el nivel Excelente conviene guardar en esta wiki o en el repositorio:

1. Captura del reporte de DRC de KiCad sin errores, por placa.
2. Captura de la vista previa de ensamblaje de JLCPCB.
3. Archivo de reglas de diseno exportado de KiCad.
4. Hoja de capacidades del proceso JLC04161H-3313 usada como referencia.
