# Presentaciones

Registro de que se presento en cada sustentacion, para poder rastrear en que momento se tomo
cada decision.

Cada entrega del problema especial va acompanada de un espacio de sustentacion de una hora.

| Presentacion | Semana | Enlace |
|---|---|---|
| ORCA-Dossier: seleccion de componentes | 4 | <https://canva.link/zuls99uxflp5b00> |
| ORCA Board V1 | 6 |  <https://canva.link/zmliug5votr85np> |
| Layout final y fabricacion | 8 | <https://canva.link/bvvc39yn42mhff2> |

---

## Semana 4: ORCA-Dossier, seleccion de componentes

29 diapositivas. Es la presentacion de la **Entrega 1**.

### Contenido

| Seccion | Diapositivas | Que cubre |
|---|---|---|
| Contextualizacion del problema | 2 a 7 | El problema, la brecha, la propuesta. Objetivos del proyecto. Estado del arte en computo, actuacion y sensado |
| Seleccion de componentes clave | 8 | ESP32-S3, DRV8874 x4, TPS54331D mas LM5175 |
| Timeline de la tesis | 9 | Cronograma de 16 semanas |
| Pruebas necesarias | 10 | Simulacion LTspice (C1 a C5), verificacion Rev A, integracion final |
| Anexos | 11 a 29 | Justificacion por componente, comparativos, esquematicos y simulaciones |

### Lo que se decidio aqui

- **ESP32-S3** como MCU, por espectro de canales nativos sin gastar footprint ni pines.
- **DRV8874** como driver, por rango 4.5 a 37 V y sensado IPROPI integrado.
- **Dos topologias de potencia**: TPS54331D (buck fijo, logica) y LM5175 (buck-boost
  variable, motores).
- Esquematico del buck-boost con sus parametros: L1 de 4.7 uH, R8 de 5 mOhm, 350 kHz, CCM
  mas hiccup.
- Plan de pruebas: C1 a C5 en LTspice, con arranque con hiccup, bootstrap de QH2 y OCP en
  zona de transicion.
- Validacion final en el **enjambre SWARM** mas validacion en **CREA**.

### Anexos de esta presentacion

| Diapositiva | Tema |
|---|---|
| 12 a 15 | Comunicaciones: justificacion del ESP32-S3, esquema de comunicaciones, comparativo de criterios, idoneidad de protocolos por caso de uso |
| 16 a 18 | Drivers: justificacion del DRV8874, idoneidad para implementaciones abiertas, comparativo de criterios |
| 19 a 21 | IMU: justificacion, comparativa de alternativas comerciales, comparativo de criterios |
| 22 a 24 | Etapa de potencia de logica: justificacion del TPS54331D, esquematico del buck-boost de motores |
| 25 a 27 | Buck 2S-6S a 5 V: comparativo de criterios, esquematico, simulacion |
| 28 a 29 | Comparacion de placas controladoras comerciales, resumen de BOM |

---

## Semana 6: ORCA Board V1

14 diapositivas. Avance intermedio entre las Entregas 1 y 2.

### Contenido

| Tema | Que cubre |
|---|---|
| ORCA board V1 | Primeras vistas de la tarjeta |
| Tamano y limitaciones | Restricciones mecanicas y de factor de forma |
| Comparacion comercial | Dimensiones, capas, chip y voltaje de Acebott y las tres Hiwonder |
| BOM (Bill of Materials) | Tabla por referencia (U2 a U10) con funcion en la tarjeta |
| Resumen de BOM | 46 referencias, 81 componentes, 25 footprints, 8 categorias |
| Layout de referencia TPS54331 | Reglas de trazado del fabricante para el buck de 5 V |
| Timeline del proyecto | Cronograma actualizado |
| Potencia | Avance de la placa de potencia |

### Lo que aparece por primera vez aqui

- **Referencias U asignadas**: U2 (ESP32-S3), U3 (AMS1117-3.3), U4 (TCA9548A),
  U5 y U6 (DRV8874), U7 (SN65HVD230), U8 (TPS54331D), U9 (PCA9685), U10 (TPD4E001).
- **Solo 2 DRV8874** en lugar de los 4 de la propuesta.
- **IMU como modulo**: listada aqui como `BNO055_Adafruit1`, BNO055 de 9 ejes, sobre header.
  La Revision A terminó montando el footprint de la breakout Adafruit **BNO08x** (BNO085).
- **TCA9548A** (mux I2C) y la decision de segmentar el bus.

---

## Semana 8: Layout final y fabricacion

15 diapositivas, numeracion interna sobre 16. Es la presentacion de la **Entrega 2**.

### Contenido

| Seccion | Diapositiva | Que cubre |
|---|---|---|
| 01 Sistema | 02 | Arquitectura de 2 placas, con la bateria alimentando ambas en paralelo |
| 02 Placa de potencia | 03 a 04 | Layout final, render 3D y 2D en KiCad, stackup y parametros de fabricacion |
| 03 Placa logica | 05 a 06 | Layout final, 85 x 72 mm, zonas de MCU, USB-C, sensado y regulacion |
| 04 Comparativa | 07 | Tabla comparando ambas placas |
| 08 Cronograma | 08 | Tira simplificada del timeline, "estamos aqui, semana 8" |
| 05 BOM placa logica | 09 a 14 | Resumen, cotizacion JLCPCB, detalle en 3 partes, enlace al Google Sheet |
| Proximos pasos | 16 | Acciones, responsables y fechas |

### Lo que se cerro aqui

- **Stackup JLC04161H-3313**: 4 capas, FR-4, 1.6 mm, HASL, traza y espacio minimo de 0.2 mm,
  cobre 1 oz en L1 y L4, 0.5 oz en L2 y L3.
- **Placa de potencia**: 7.2 a 25 V ajustable, 8 A continuos, 15 A pico.
- **Placa logica**: 85 x 72 mm, 4 capas.
- **Tipo de pedido por placa**: potencia como PCB desnuda, logica como PCBA completa.
- **BOM congelada**: 44 referencias, 83 componentes, USD 24.79 en componentes (carrito del
  23/09/2026).

### Campos que quedaron marcados como "por completar"

En la diapositiva de comparativa de las dos placas:

- Dimensiones de la placa de potencia
- Numero de capas de la placa logica (consta como 4 en otras diapositivas)
- Numero de componentes de cada placa
- Alimentacion de la placa logica
- Modelo de los drivers de motor en el diagrama de sistema
- Modelo de los motores de carga

En la diapositiva de cronograma: fechas de verificacion, soldadura, pruebas y Rev B.

Esos huecos estan recogidos como pendientes en
[[Parte 2 Layout DRC y firmware base]] y en [[Modularidad y definición de board]].

### Proximos pasos acordados

| Accion | Responsable | Fecha |
|---|---|---|
| Cerrar DRC y DFM de ambas placas y congelar la Rev A | Todos | 25/09/2026 |
| Exportar Gerber, BOM y CPL, validar la vista previa de ensamblaje | J. F. Angulo y F. Gutierrez Apraez | 25/09/2026 |
| Re-simular el lazo del LM5175 con el ESR real de C_out | Luis Angel Aristizabal | Semana de receso |
| Emitir ordenes: PCB de potencia y PCBA de la placa logica | Todos | Semana de receso |
| Preparar piezas THT y banco de pruebas para verificacion | Todos | Semana 9 |

---

## Poster: Semana de la Innovacion

El proyecto se presento en la Semana de la Innovacion de la Facultad de Ingenieria. El poster esta en
el repositorio: [`docs/img/poster.jpg`][poster] (agregado el 18-nov-2026, commit `bfb878c`).

## Presentaciones de las Entregas 3 y Final

| Presentacion | Semana | Entrega asociada | Estado |
|---|---|---|---|
| Verificacion de la Revision A | 12 | Entrega 3 ([[Parte 3 Verificacion Revision A]]) | ⏳ Enlace por agregar en esta pagina |
| Integracion, validacion y documentacion | 16 | Entrega Final ([[Parte 4 Integracion validacion y documentacion]]) | ⏳ Programada para el 30-nov-2026 |

[poster]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/docs/img/poster.jpg
