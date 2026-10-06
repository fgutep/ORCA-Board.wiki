# Rubricas de evaluacion

> **Nota de la propuesta.** Lo que sigue es una propuesta de rubrica elaborada por el equipo,
> pensada como punto de partida. Los criterios, pesos y descriptores de nivel estan sujetos a
> ajuste una vez se discutan y validen formalmente.

Cada rubrica usa una escala de 4 niveles (Insuficiente, Aceptable, Bueno, Excelente) y suma
100 puntos. Los pesos reflejan que **el riesgo del proyecto se concentra en las fases
tempranas** (arquitectura y layout), mientras que **el valor demostrable se concentra al
cierre** (validacion sobre hardware real).

---

## Entrega 1: Arquitectura y esquematico

Paginas de la wiki: [[Parte 1 Arquitectura y esquematico]]

| Criterio | Peso | Insuficiente (0 a 59) | Aceptable (60 a 74) | Bueno (75 a 89) | Excelente (90 a 100) |
|---|---|---|---|---|---|
| BOM y seleccion de componentes | 25 | Lista incompleta, sin justificacion de potencia | BOM completa pero sin criterios claros | BOM justificada con niveles de potencia | BOM con alternativas, disponibilidad y margenes verificados |
| Diagrama de bloques y arquitectura | 25 | Ausente o inconsistente con la propuesta | Bloques principales presentes | Bloques mas interfaces (I2C, SPI, CAN) definidos | Arquitectura trazable a requerimientos, con riesgos identificados |
| Esquematico borrador | 25 | Incompleto o con errores de conexion graves | Cubre subsistemas principales | Cubre subsistemas principales y aislamiento de potencia | Completo, con revision de alta frecuencia y aislamiento de potencia |
| Modularidad y definicion de board | 25 | No considerada | Mencionada sin criterio | Elementos reemplazables identificados, tamano estimado | Estrategia de modularidad clara mas restricciones mecanicas |

---

## Entrega 2: Layout, DRC y firmware base

Paginas de la wiki: [[Parte 2 Layout DRC y firmware base]]

El peso de la orden de compra se ajusta al alza porque se vuelve critica: habilita todo el
segundo tramo del proyecto durante la semana de receso.

| Criterio | Peso | Insuficiente (0 a 59) | Aceptable (60 a 74) | Bueno (75 a 89) | Excelente (90 a 100) |
|---|---|---|---|---|---|
| Layout PCB (4 capas) | 25 | Routing incompleto o sin plano de referencia | Routing funcional basico | Routing con buenas practicas de potencia y retorno | Layout optimizado para cumplimiento IPC/NTC |
| DRC y cumplimiento de fabricante | 25 | Sin DRC | DRC generico | DRC ajustado al fabricante seleccionado | DRC mas DFM sin violaciones, documentado |
| Firmware base (micro-ROS) | 25 | No compila | Compila micro-ROS en ESP-IDF | Compila mas estructura de nodo definida | Nodo publica y suscribe topicos de prueba |
| Fanout y definicion de pines | 12.5 | Sin asignacion | Asignacion parcial | Fanout completo y coherente con esquematico | Fanout validado contra perifericos (UART, CAN, I2C) |
| Cotizacion y orden de compra emitida antes del receso | 12.5 | Sin cotizacion | Cotizacion preliminar | Cotizacion final mas sustrato seleccionado | Orden emitida con fecha de entrega confirmada dentro del receso, ensamblaje SMD de poderse |

---

## Entrega 3: Verificacion de la Revision A

| Criterio | Peso | Insuficiente (0 a 59) | Aceptable (60 a 74) | Bueno (75 a 89) | Excelente (90 a 100) |
|---|---|---|---|---|---|
| Ensamblaje y soldadura SMD | 10 | Placa no ensamblada | Ensamblada con defectos mayores | Ensamblada, defectos menores corregidos | Ensamblaje limpio, inspeccionado y documentado |
| Verificacion electrica | 30 | Sin pruebas | Continuidad y alimentacion verificadas | Rieles, corrientes y protecciones verificados | Caracterizacion electrica completa frente a especificacion |
| Banco de pruebas | 20 | Inexistente | Planteado pero no ejecutado | Ejecutado en subsistemas clave | Metodologia reproducible con resultados registrados |
| Funcionamiento en micro-ROS | 20 | No arranca | Nodo arranca | Topicos basicos operativos (IMU, encoders) | Topicos completos demostrados |
| Decision Rev. A/B documentada | 20 | Sin analisis | Lista de fallos | Fallos mas causa raiz | Plan de correccion con criterio go/no-go para Rev. B |

---

## Entrega Final: Integracion, validacion y documentacion

Entregable asociado: presentacion final.

| Criterio | Peso | Insuficiente (0 a 59) | Aceptable (60 a 74) | Bueno (75 a 89) | Excelente (90 a 100) |
|---|---|---|---|---|---|
| Validacion en plataforma robotica (SWARM) | 30 | No probada | Integracion fisica unicamente | Control de motores y servos operativo | Robot operado end-to-end via host ROS 2 |
| Cumplimiento de objetivos del proyecto | 20 | Menos del 50 % cumplidos | Objetivos 1 y 2 cumplidos | Objetivos 1 a 3 cumplidos | Todos los objetivos cumplidos |
| Documentacion abierta | 20 | Ausente o incompleta | Esquematicos y BOM | Mas layout y guia de firmware | Repositorio reproducible con licencia abierta |
| Manual de usuario | 15 | Ausente | Instrucciones basicas | Guia completa de uso y flasheo | Manual mas ejemplos y troubleshooting |
| Presentacion de resultados | 15 | Deficiente | Cubre lo hecho | Clara, con evidencia | Profesional, con metricas y lecciones aprendidas |

---

## Ponderacion sugerida sobre la nota del curso

Se recomienda que cada entrega de progreso pese menos que la entrega final, porque el
hardware concentra el valor demostrable al cierre, pero que **en conjunto las tres entregas
de progreso superen el 50 %**, de modo que el riesgo de las fases tempranas tenga
consecuencia real en la nota.

| Entrega | Peso sugerido | Justificacion |
|---|---|---|
| Entrega 1 | 25 % | Cierre de arquitectura: reduce el riesgo de rediseno posterior |
| Entrega 2 | 25 % | Layout y orden de compra: habilita todo el tramo de fabricacion |
| Entrega 3 | 25 % | Verificacion Rev. A: primera evidencia de hardware funcional |
| Entrega Final | 25 % | Validacion integral, documentacion y socializacion |
| **Total** | **100 %** | |

### Nota de riesgo

El envio internacional de la PCB durante la semana de receso es el punto de mayor
incertidumbre del cronograma. Emitir la orden de compra a mas tardar en la Entrega 2 y
contemplar la clausula de contingencia de la Entrega 3 son las dos salvaguardas que protegen
la ruta critica. Ver [[Riesgos y contingencias]].
