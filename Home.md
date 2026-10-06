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
| Estado | Revision A congelada, ordenes de fabricacion emitidas |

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
| Funcion | Riel de motores regulado 7.2 a 25 V | Nodo micro-ROS, drivers, sensado, buses |
| Salida | 8 A continuos, 15 A pico, f_sw 350 kHz | 5 V y 3.3 V para logica y perifericos |
| Capas | 4 | 4 |
| Conectores | XT60 de entrada y de salida | USB-C, CAN, encoders, servos, I2C |
| Responsable | Luis Angel Aristizabal | J. F. Angulo y F. Gutierrez Apraez |
| Tipo de pedido | PCB desnuda | PCBA completa (JLCPCB) |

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
- BOM de la placa logica (Google Sheets):
  <https://docs.google.com/spreadsheets/d/1o2bpRf4tdiMUVkian9nO1NoXQ4LNSvZRDgK6svuyaUw/edit>
- Presentacion semana 4: <https://canva.link/zuls99uxflp5b00>
- Presentacion semana 6: <https://canva.link/zmliug5votr85np>
- Presentacion semana 8: <https://canva.link/bvvc39yn42mhff2>
