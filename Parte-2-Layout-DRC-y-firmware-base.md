# Parte 2: Layout, DRC y firmware base

**Entrega 2 del problema especial. Cierre de la semana 8, entregada el lunes 5 de octubre
(primer dia lectivo tras el receso).** Presentada en
[[la presentacion de semana 8|Presentaciones]].

Esta entrega cubre el trazado fisico de las PCB de 4 capas y el arranque del firmware base.
**La orden de compra de la PCB debe emitirse en o antes de esta entrega**, de manera que la
fabricacion y el envio ocurran durante la semana de receso y la tarjeta este disponible al
regreso de clases. Ese es el hito critico de todo el proyecto.

## Que se pedia

1. **Revision de la hoja de especificaciones del fabricante** seleccionado, para que el
   diseno respete sus capacidades (espesores de cobre, separaciones minimas, tolerancias de
   perforacion), y **formulacion de las reglas de DRC** que garanticen ese cumplimiento.
2. **Routing completo** de la tarjeta de 4 capas, cuidando los planos de referencia y las
   trayectorias de retorno de corriente en las etapas de potencia.
3. **Definicion del tipo de soldadura** para el ensamblaje (reflujo con pasta de estano
   frente a soldadura manual de componentes THT), decision que condiciona manufactura y banco
   de pruebas.
4. **Firmware base**: compilar micro-ROS sobre ESP-IDF como base del nodo que correra en el
   ESP32-S3.
5. **Fanout de pines**: asignacion concreta de cada periferico (encoders, I2C, SPI, UART,
   CAN) a un pin fisico del MCU, coherente con el esquematico ya cerrado.
6. **Cotizacion final** del proceso de fabricacion y ensamblaje, y **emision formal de la
   orden de compra**.

## Paginas de esta parte

| Criterio de rubrica | Peso | Pagina |
|---|---|---|
| Layout PCB (4 capas) | 25 | [[Layout PCB 4 capas]] |
| DRC y cumplimiento de fabricante | 20 | [[DRC y cumplimiento de fabricante]] |
| Firmware base (micro-ROS) | 25 | [[Firmware base micro-ROS]] |
| Fanout y definicion de pines | 15 | [[Fanout y definicion de pines]] |
| Cotizacion y orden de compra emitida antes del receso | 15 | [[Cotizacion y orden de compra]] |

El detalle de los descriptores de nivel esta en [[Rubricas de evaluacion]].

## Rubrica propuesta, Entrega 2

El peso de la orden de compra se ajusta al alza porque se vuelve critica: habilita todo el
segundo tramo del proyecto durante la semana de receso.

| Criterio | Peso | Insuficiente (0 a 59) | Aceptable (60 a 74) | Bueno (75 a 89) | Excelente (90 a 100) |
|---|---|---|---|---|---|
| Layout PCB (4 capas) | 25 | Routing incompleto o sin plano de referencia | Routing funcional basico | Routing con buenas practicas de potencia y retorno | Layout optimizado para cumplimiento IPC/NTC |
| DRC y cumplimiento de fabricante | 20 | Sin DRC | DRC generico | DRC ajustado al fabricante seleccionado | DRC mas DFM sin violaciones, documentado |
| Firmware base (micro-ROS) | 25 | No compila | Compila micro-ROS en ESP-IDF | Compila mas estructura de nodo definida | Nodo publica y suscribe topicos de prueba |
| Fanout y definicion de pines | 15 | Sin asignacion | Asignacion parcial | Fanout completo y coherente con esquematico | Fanout validado contra perifericos (UART, CAN, I2C) |
| Cotizacion y orden de compra | 15 | Sin cotizacion | Cotizacion preliminar | Cotizacion final mas sustrato seleccionado | Orden emitida con fecha de entrega confirmada dentro del receso, ensamblaje SMD de poderse |

## Estado real de cada criterio (corte `dfe509c`, 26-nov-2026)

| Criterio | Estado | Evidencia |
|---|---|---|
| Layout PCB (4 capas) | ✅ | Dos placas de 4 capas (JLC04161H-3313) fabricadas y operativas: control de 85 x 72 mm y potencia de 77.50 x 52.02 mm. Ver [[Layout PCB 4 capas]] |
| DRC y cumplimiento de fabricante | ✅ | Potencia: [`DRC.rpt`][drc-pot] regenerado el 26-nov sobre el diseno fabricado, 0 violaciones y 0 pads sin conectar. Control: sin errores de potencia, 4 `hole_clearance` propios de la huella USB-C ([07][d07]). Reglas por placa en [[DRC y cumplimiento de fabricante]] |
| Firmware base (micro-ROS) | ✅ | Nodo `/orca_board` (ROS 2 Jazzy) que publica y se suscribe a topicos, probado en la placa el 26-nov ([firmware][fw]). Ver [[Firmware base micro-ROS]] |
| Fanout y definicion de pines | ✅ | Fanout completo confirmado contra el netlist de la Rev A y validado contra I2C, CAN y ADC1 en la autoprueba. Ver [[Fanout y definicion de pines]] |
| Cotizacion y orden de compra | ✅ | Archivos de fabricacion y BOM/CPL en el repositorio; placas recibidas ensambladas el 10-nov. Ver [[Cotizacion y orden de compra]] |

Decisiones que se apartaron del plan de esta entrega:

| Decision | Motivo |
|---|---|
| Placa de potencia pedida con ensamblaje de JLCPCB, no como PCB desnuda | Motivo no documentado en el repositorio |
| micro-ROS sobre PlatformIO (Arduino core sobre ESP-IDF 4.4) con `micro_ros_platformio`, no ESP-IDF puro | Motivo no documentado en el repositorio |
| Archivos de fabricacion finales del 9-oct (control) y 13-oct (potencia) | Las fechas de la propuesta se usaron como referencia para planear el inicio de las pruebas |

## Registro historico: estado al cierre de la semana 8

Tabla tal como se presento el 5 de octubre de 2026. El estado vigente es el de la seccion anterior.

| Item | Estado |
|---|---|
| Layout de la placa de potencia | Completo, 4 capas, render y 2D en KiCad |
| Layout de la placa logica | Completo, 85 x 72 mm, 4 capas |
| Stackup seleccionado | JLC04161H-3313, FR-4, 1.6 mm, HASL |
| BOM congelada | 44 referencias, 83 componentes, USD 24.79 en componentes |
| Cotizacion de PCBA | En proceso (cargo Extended y setup pendientes) |
| Firmware base | Por documentar en esta wiki |
| Fanout de pines | Buses, drivers y sensado analogico asignados. Pendientes encoders, IPROPI, OE del PCA9685 y SPI. Ver [[Fanout y definicion de pines]] |

## Proximos pasos definidos en la presentacion de semana 8

| Accion | Responsable | Fecha |
|---|---|---|
| Cerrar DRC y DFM de ambas placas y congelar la Rev A | Todos | 25/09/2026 |
| Exportar Gerber, BOM y CPL, validar la vista previa de ensamblaje | J. F. Angulo y F. Gutierrez Apraez | 25/09/2026 |
| Re-simular el lazo del LM5175 con el ESR real de C_out | Luis Angel Aristizabal | Semana de receso |
| Emitir ordenes: PCB de potencia y PCBA de la placa logica | Todos | Semana de receso |
| Preparar piezas THT y banco de pruebas para verificacion | Todos | Semana 9 |

La verificacion de la Revision A continua en [[Parte 3 Verificacion Revision A]].

[drc-pot]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/Hardware-Potencia/DRC.rpt
[d07]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/Hardware/physical_debug/07_revision_potencia.md
[fw]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/firmware/orca_micro_ros/README.md
