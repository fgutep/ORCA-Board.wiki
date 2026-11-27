# Riesgos y contingencias

El proyecto depende de terceros (fabricacion y envio de PCB, disponibilidad de componentes) y
de recurso humano. La propuesta separa explicitamente **lo que el equipo controla de lo que
no controla**, mediante una matriz de riesgos y dos mecanismos de proteccion de la
calificacion.

---

## 1. Matriz de riesgos

| # | Riesgo | Prob. | Impacto | Mitigacion preventiva y contingencia |
|---|---|---|---|---|
| **R1** | Atraso de fabricante o envio de PCB | Media | Alto | **Prev.**: emitir orden en o antes de S8, envio expres cotizado. **Cont.**: estado "PCB en transito" con reponderacion de criterios |
| **R2** | Rev. B no llega a tiempo | Media | Alto | **Prev.**: Rev. A conservadora, footprints y jumpers de correccion para evitar refabricar. **Cont.**: si al cierre de S14 el fabricante no ha confirmado despacho, se valida sobre Rev. A con rework y la Rev. B queda como trabajo futuro |
| **R3** | Componente critico sin stock (p. ej. DRV8874) | Media | Medio | **Prev.**: segunda fuente pin-to-pin identificada en la BOM desde S3. **Cont.**: sustituir por alterno pre-validado o aislar el subsistema y validar el resto |
| **R4** | Ausencia de un integrante (hasta 2 semanas) | Baja | Medio | **Prev.**: documentacion viva y repositorio compartido, ninguna fase depende de una sola persona. **Cont.**: redistribuir tareas de ruta critica, congelar tareas no criticas |
| **R5** | Fallo funcional en el bring-up | Media | Medio | **Prev.**: validacion por subsistema, no big-bang, mas puntos de prueba en el layout. **Cont.**: aislar el subsistema afectado y validar los demas, el diagnostico cuenta como resultado |

---

## 2. Clausula de continuidad ante riesgos externos

Cuando un factor fuera del control del equipo (retraso de fabricacion o envio, ruptura de
stock de un componente critico, o ausencia justificada de un integrante por hasta dos
semanas) impida completar un criterio de una entrega, **dicho criterio se evalua sobre la
evidencia de gestion del riesgo en lugar del entregable fisico**, atendiendo a:

1. que el riesgo estuviera identificado en la matriz de arriba,
2. que la mitigacion preventiva se hubiera ejecutado en la fecha prevista, y
3. que se demuestre el maximo avance posible en la ruta alterna (firmware, simulacion, banco
   de pruebas, documentacion).

La activacion requiere **evidencia verificable** del evento (orden de compra con fecha,
correspondencia del proveedor, incapacidad) y **no cubre demoras atribuibles a la
organizacion interna del equipo**.

---

## 3. Reponderacion por criterio no ejecutable

Un criterio cuya ejecucion dependa de un entregable bloqueado por un riesgo externo
verificado se **retira del computo**, y su peso se redistribuye proporcionalmente entre los
criterios restantes de la misma entrega. La entrega conserva su escala sobre 100 puntos.

### Ejemplo: estado "PCB en transito" en la Entrega 3

| Criterio | Peso original | Resultado |
|---|---|---|
| Ensamblaje y soldadura SMD | 10 % | **Retirado** (inejecutable sin placa) |
| Verificacion electrica | 30 % | **Retirado** (inejecutable sin placa) |
| Banco de pruebas | 20 % | Se mantiene, con peso aumentado |
| Funcionamiento en micro-ROS | 20 % | Se mantiene, con peso aumentado |
| Decision Rev. A/B documentada | 20 % | Se mantiene, con peso aumentado |

El 40 % retirado se redistribuye entre los tres criterios restantes, que si son cumplibles
mediante firmware, simulacion y documentacion. La nota maxima alcanzable permanece en 100,
evaluando unicamente lo que estuvo dentro del control del equipo.

---

## 4. Estado de las mitigaciones

Estado al corte `dfe509c` (26-nov-2026), con lo que muestra el repositorio:

| Riesgo | Mitigacion preventiva | Estado |
|---|---|---|
| R1 | Orden de fabricacion y envio | ✅ **No se materializo.** Las dos placas llegaron ensambladas y el bring-up empezo el 10-nov ([control][hw-dbg], [potencia][pot-dbg]). Archivos de fabricacion del 9-oct (control) y 13-oct (potencia). La clausula de continuidad de R1 no fue necesaria. Ver [[Cotizacion y orden de compra]] |
| R2 | Rev. A conservadora, con puntos de correccion | ✅ La Rev A de control se dejo operativa con retrabajos simples: SW1/SW2 desoldados y PCA9685 movido a 0x41 levantando una pata ([02][d02], [06][d06]). La Placa 2 de potencia opera sin retrabajo |
| R2 | Contingencia si la Rev B no se despacha antes de S14 | ✅ **Aplica la contingencia prevista**: la validacion se hizo sobre la Rev A y la Rev B de control y la Rev 2 de potencia (simulada) quedan documentadas como trabajo futuro en [[Decision Rev A B]] |
| R3 | Segunda fuente pin-to-pin | ✅ No hubo ruptura de stock; las placas se ensamblaron completas. En la potencia, la posicion Q1–Q4 se monto con BUK9Y3R5-40E, un MOSFET de 40 V en el mismo LFPAK56 ([protocolo 02][p02]) |
| R4 | Documentacion viva y repositorio compartido | ✅ Repositorio con bring-up por documento, registros de prueba y esta wiki |
| R5 | Validacion por subsistema, no big-bang | ✅ **Aplicada.** Cada subsistema se verifico por separado: USB, I2C, CAN, sensado, potencia de logica, motores, servos, convertidor y micro-ROS ([[Banco de pruebas]]). La falla del LM5175 de la Placa 1 se aislo con el protocolo por etapas y la Placa 2 siguio adelante ([01][p01], [02][p02]) |

---

## 5. Limitaciones de alcance declaradas

Estas no son riesgos, sino decisiones de alcance tomadas de forma deliberada para priorizar
un prototipo funcional, verificable y bien documentado:

| Limitacion | Que queda fuera | Como se deja preparado |
|---|---|---|
| **Motores brushless (BLDC/FOC)** | Driver, etapa de potencia y estrategia de control distintos | Bus CAN y header de expansion dejan espacio fisico y de comunicacion para una tarjeta BLDC complementaria |
| **Fabricacion de tarjetas de expansion** | Ninguna tarjeta hija se fabrica ni valida | El header de expansion se diseno y documento como contrato de interfaz |
| **Firmware educativo alternativo** | El reemplazo de micro-ROS por una capa simplificada no se implementa ni se prueba | El firmware se estructura con capa HAL que separa hardware de aplicacion |
| **Revision B** | Condicionada a los hallazgos de la Revision A | Si el cronograma no lo permite, queda documentada como trabajo futuro |

Cada una se apoya en interfaces fisicas **ya incluidas en el diseno** (header de computo
auxiliar, bus CAN, header de expansion estandar), de modo que abordarlas en el futuro no
requiere rediseñar la tarjeta base.

---

## 6. Trabajo futuro habilitado por la arquitectura

- **Computo auxiliar de vision**: el header de expansion expone UART, SPI, I2C externo y
  GPIO libres, reservados para una tarjeta companion, sin modificar la base.
- **Migracion o coexistencia de firmware educativo**: la separacion HAL frente a logica de
  aplicacion permite introducir una capa de firmware simplificada orientada a la ensenanza,
  sin rediseñar hardware.
- **Soporte BLDC/FOC como linea de extension**: complemento, no reemplazo, del control DC
  actual.
- **Validacion en mas plataformas roboticas**: este ciclo valida en una sola plataforma
  activa de la universidad (SWARM). Una siguiente iteracion podria extender la validacion para
  consolidar ORCA-Board como punto de entrada estandarizado en distintos contextos.

[hw-dbg]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/Hardware/physical_debug/README.md
[pot-dbg]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/Hardware-Potencia/physical_debug/README.md
[d02]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/Hardware/physical_debug/02_errata_SW1_SW2.md
[d06]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/Hardware/physical_debug/06_retrabajo_I2C_INA226_PCA9685.md
[p01]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/Hardware-Potencia/physical_debug/01_diagnostico_placa1.md
[p02]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/Hardware-Potencia/physical_debug/02_protocolo_bringup.md
