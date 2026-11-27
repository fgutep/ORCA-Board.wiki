# ORCA-Board

**Open Robotics Control Architecture**

Plataforma electronica de control para robotica movil academica que integra potencia,
actuacion y sensado, y que se comporta como **nodo nativo de ROS 2** mediante micro-ROS,
sin necesidad de un nodo puente externo.

| | |
|---|---|
| Universidad | Universidad de los Andes, Departamento de Ingenieria Electrica y Electronica |
| Equipo | Juan Felipe Angulo, Luis Angel Aristizabal Correa, Felipe Gutierrez Apraez |
| Asesora | Alba Avila |
| Semestre | 2026-II (clases 3 ago, receso 28 sep a 3 oct, fin de clases 28 nov) |
| Estado | Revision A de ambas placas fabricada, verificada y validada en SWARM. Entrega Final el 30-nov-2026 |
| Corte del repositorio | [`f164671`](https://github.com/fgutep/ORCA-Board/tree/f16467104bf1d58d64501bef024676ff70e74231) (26-nov-2026); las cifras de esta wiki enlazan a ese commit |

## Estado por placa

| Placa | Estado |
|---|---|
| Control Rev A (ESP32-S3) | ✅ Autoprueba 8 PASS, 0 FAIL; VBUS de 8 a 22 V; DRV8874 probados con N20 y Faulhaber; servos con el brazo por gestos; BNO085 montado; nodo micro-ROS `/orca_board` (ROS 2 Jazzy); validada en SWARM por Wi-Fi con una Raspberry Pi 5 ([video](https://youtu.be/ohQkxq8agtg)) |
| Robot diferencial | ✅ ORCA integrada con micro-ROS, ROS 2 y reconocimiento visual tipo TurtleBot ([video](https://youtube.com/shorts/Cfd5DdbkZio), [[Parte 4 Integracion validacion y documentacion]]) |
| Potencia (LM5175) | ✅ Placa 2 caracterizada en las cuatro esquinas de diseno, hasta 198.7 W; continuo practico ≈ 120 W sin disipador. Placa 1 con LM5175 defectuoso de fabrica, reclamo a JLCPCB. Rev 2 simulada |

Resumen frente a la propuesta en [[Estado del proyecto frente a la propuesta]].

---

## Como esta organizada esta wiki

La wiki sigue la estructura de entregables del problema especial. Cada entrega tiene una
pagina indice con su rubrica, y debajo una pagina por criterio de esa rubrica.

### Parte 1 (Entrega 1): Arquitectura y esquematico

Cierre de arquitectura, lista de materiales y primer trazado del esquematico.
Presentada en la **semana 4**.

- [[Parte 1 Arquitectura y esquematico]] (indice y rubrica)
- [[BOM y seleccion de componentes]] (placa logica)
- [[BOM de la placa de potencia]]
- [[Diagrama de bloques y arquitectura]]
- [[Esquematico borrador]]
- [[Modularidad y definición de board]]

### Parte 2 (Entrega 2): Layout, DRC y firmware base

Trazado fisico de las PCB de 4 capas, reglas de diseno del fabricante, arranque del
firmware y emision de la orden de compra. Presentada en la **semana 8**.

- [[Parte 2 Layout DRC y firmware base]] (indice y rubrica)
- [[Layout PCB 4 capas]]
- [[DRC y cumplimiento de fabricante]]
- [[Firmware base micro-ROS]]
- [[Guia de uso de micro-ROS]]
- [[Fanout y definicion de pines]]
- [[Cotizacion y orden de compra]]

### Parte 3 (Entrega 3): Verificacion de la Revision A

Recepcion, verificacion y banco de pruebas de las dos placas, micro-ROS sobre hardware real y decision sobre la Revision B.

- [[Parte 3 Verificacion Revision A]] (indice y rubrica)
- [[Ensamblaje y soldadura]]
- [[Verificacion electrica]]
- [[Banco de pruebas]]
- [[Funcionamiento en micro-ROS]]
- [[Decision Rev A B]]
- [[Pruebas de carga de la placa de potencia]]

### Parte 4 (Entrega Final): Integracion, validacion y documentacion

- [[Parte 4 Integracion validacion y documentacion]] (indice y rubrica)
- [[Estado del proyecto frente a la propuesta]]

### Paginas tecnicas transversales

- [[Placa de potencia LM5175]]
- [[Placa logica ESP32-S3]]
- [[Arquitectura ROS 2]]
- [[Estado del arte]]
- [[Datasheets y referencias]]

### Gestion del proyecto

- [[Presentaciones]] (que se mostro en cada semana, con enlaces)
- [[Cronograma y entregas]]
- [[Rubricas de evaluacion]]
- [[Riesgos y contingencias]]

---

## Resumen de la arquitectura

El sistema esta repartido en **dos tarjetas** que se alimentan en paralelo del mismo pack
LiPo 2S a 6S:

| | Placa de potencia | Placa logica |
|---|---|---|
| Nucleo | TI LM5175PWP (buck-boost sincrono de 4 interruptores) | ESP32-S3-WROOM-1-N4 |
| Funcion | Riel de motores regulado ≈ 6.8 a 25 V | Nodo micro-ROS, 2 drivers, servos, sensado, buses |
| Salida | Diseno 8 A continuos, 15 A pico, f_sw 350 kHz; 198.7 W medidos | 5 V y 3.3 V para logica y perifericos |
| Capas | 4 | 4 |
| Dimensiones | 77.50 x 52.02 mm | 85 x 72 mm |
| Conectores | XT60 de entrada y de salida | USB-C, CAN, UART, I2C externo (4 canales), servos, motores, XT60 |
| Responsable | Luis Angel Aristizabal | J. F. Angulo y F. Gutierrez Apraez |
| Tipo de pedido | PCBA (JLCPCB) | PCBA completa (JLCPCB) |

El detalle de cada una esta en [[Placa de potencia LM5175]] y [[Placa logica ESP32-S3]].

---

## Objetivos del proyecto

**General.** Disenar e implementar una plataforma electronica de control estandarizada para
robotica movil academica, que integre potencia, actuacion y sensado como nodo nativo de
ROS 2, reduciendo la duplicacion de esfuerzo de hardware y comunicacion.

**Especificos.**

1. **Integracion de hardware.** Integrar en una unica tarjeta los subsistemas de potencia,
   actuacion y sensado (motores DC, servos, sensado inercial), con protecciones y deteccion
   de corriente.
2. **Comunicacion ROS 2 nativa.** Implementar la capa de comunicacion con micro-ROS, que
   exponga actuacion y sensado como topicos y servicios estandar.
3. **Validacion en robot real.** Verificar la plataforma sobre una plataforma robotica activa
   de la universidad (enjambre SWARM, validacion en CREA).
4. **Documentacion abierta.** Documentar de forma reproducible esquematicos, layout, BOM y
   guia de firmware, incluyendo la arquitectura de expansion modular.

---

## Enlaces rapidos

- Propuesta del problema especial: `Problema_Especial_ORCA_Board.pdf`
- BOM de la placa logica (CSV en el repositorio): [`BOM-ORCA-BOARD-control.csv`](https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/BOM-ORCA-BOARD-control.csv)
- BOM de la placa logica (Google Sheets, referencia):
  <https://docs.google.com/spreadsheets/d/1o2bpRf4tdiMUVkian9nO1NoXQ4LNSvZRDgK6svuyaUw/edit>
- Video de la prueba en SWARM: <https://youtu.be/ohQkxq8agtg>
- Presentacion semana 4: <https://canva.link/zuls99uxflp5b00>
- Presentacion semana 6: <https://canva.link/zmliug5votr85np>
- Presentacion semana 8: <https://canva.link/bvvc39yn42mhff2>
- Repositorio: <https://github.com/fgutep/ORCA-Board>
- Poster de la Semana de la Innovacion: [`docs/img/poster.jpg`](https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/docs/img/poster.jpg)
