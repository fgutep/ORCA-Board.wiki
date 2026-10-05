# Cronograma y entregas

Semestre **2026-II**. Inicio de clases: 3 de agosto de 2026. Semana de receso: 28 de
septiembre a 3 de octubre. Ultimo dia de clases: 28 de noviembre.

La semana de receso se usa especificamente para **esperar la llegada de la Revision A de la
PCB**, cuya fabricacion y envio se gestionan antes del receso. Esa dependencia es la que
convierte la emision de la orden de compra en el hito critico del proyecto.

---

## 1. Fechas de entrega

| Entrega | Semana evaluada | Fecha de entrega |
|---|---|---|
| Entrega 1, progreso | Fin S4 | Lunes 31 de agosto (inicio S5) |
| Entrega 2, progreso | Fin S8 | Lunes 5 de octubre (primer dia lectivo tras el receso) |
| Entrega 3, progreso | Fin S12 | Lunes 2 de noviembre (inicio S13) |
| Entrega Final | Fin S16 | Lunes 30 de noviembre (inicio de examenes) |

Cada entrega se realiza el primer dia lectivo de la semana siguiente a la semana evaluada, y
va acompanada de una sustentacion de una hora.

> Nota al pie de la propuesta: el 28 de noviembre es el ultimo dia de clases. La entrega del
> lunes 30 coincide con el inicio de la semana de examenes, y conviene confirmar con la
> asesora si debe adelantarse al viernes 27 de noviembre.

---

## 2. Diagrama de fases

Columnas: semanas S1 a S16. **R** marca la semana de receso.

| Fase / tarea | Semanas |
|---|---|
| **Arquitectura y BOM** | S1 a S4 |
| Componentes y datasheets | S1 a S3 |
| Esquematico borrador | S2 a S4 |
| Esquematico y DCC | S3 a S4 |
| Alta frecuencia y potencia | S3 a S4 |
| Modularidad y tamano | S4 |
| **Layout PCB y fabricacion** | S5 a S8 |
| Spec de fabricante y DRC | S5 a S6 |
| Routeado | S5 a S8 |
| Seleccion de soldadura | S7 |
| **Firmware base** | S6 a S8 |
| micro-ROS y fanout | S6 a S8 |
| **Orden de compra y pruebas** | S8 |
| Emision de orden PCB | S8 (hito critico) |
| **Manufactura Rev A** | R (semana de receso) |
| **Verificacion Rev A** | S9 a S12 |
| Soldadura | S9 |
| Banco de pruebas electricas | S9 a S11 |
| Validacion micro-ROS | S10 a S12 |
| **Revision B (si aplica)** | S12 a S14 |
| Ciclo DRC y layout | S12 a S13 |
| Fabricacion Rev B | S13 a S14 |
| **Integracion y cierre** | S13 a S16 |
| Prueba en SWARM | S13 a S15 |
| Documentacion y manual | S14 a S16 |
| Entrega final | S16 (hito) |

Las barras claras del diagrama original senalan tramos con **dependencia de terceros**
(fabricacion y envio). Los hitos en rojo son la emision de la orden de compra y la entrega
final.

Diagrama original: figura 4 de `Problema_Especial_ORCA_Board.pdf`.

---

## 3. Alcance de cada entrega

### Entrega 1: Arquitectura y esquematico borrador (fin S4)

Cierre de la arquitectura general y de la BOM, primer trazado del esquematico y su revision
de restricciones de diseno. Ver [[Parte 1 Arquitectura y esquematico]].

### Entrega 2: Layout, DRC y firmware base (fin S8)

Trazado fisico de la PCB de 4 capas y arranque del firmware base. **La orden de compra debe
emitirse en o antes de esta entrega.** Ver [[Parte 2 Layout DRC y firmware base]].

### Entrega 3: Verificacion de la Revision A (fin S12)

Recepcion de la PCB, verificacion de la Revision A y puesta en marcha del banco de pruebas:

1. Ensamblaje o soldadura de los componentes que no vinieran preinstalados de fabrica.
2. Inspeccion visual y funcional basica.
3. Revision en banco de pruebas y verificacion de caracteristicas electricas: continuidad de
   pistas, niveles de voltaje en los rieles, corrientes de reposo, respuesta de protecciones.
4. Validacion del entorno micro-ROS sobre hardware real, confirmando que el nodo inicializa
   y que los topicos basicos (IMU, encoders) responden.
5. **Decision documentada go/no-go** sobre la necesidad de una Revision B. Si hay fallos que
   comprometan el funcionamiento, se documentan con su causa raiz y se define el alcance de
   los cambios.

### Entrega Final: Integracion, validacion y documentacion (fin S16)

1. **Prueba sobre plataforma robotica activa**: el enjambre **SWARM** de la universidad, con
   validacion en **CREA**. Se valida control de motores y servos, lectura de sensores y
   comunicacion con un host ROS 2 en operacion real.
2. **Manual de usuario** que permita a un tercero flashear, configurar y operar la tarjeta
   sin haber participado en su desarrollo.
3. **Documentacion tecnica abierta**: esquematicos, archivos de layout, BOM y guia de
   firmware, organizados para que equipos futuros puedan replicar o iterar.
4. **Presentacion final** del proceso y los resultados.

Si en la Entrega 3 se determino la necesidad de una Revision B, esta etapa incluye ademas el
ciclo de correccion de esquematico y layout, el envio a fabricacion y su periodo de espera,
**siempre que el fabricante confirme el despacho antes del cierre de la semana S14**. Si para
esa fecha no hay confirmacion, se activa el riesgo R2: el proyecto continua sobre la Revision
A con el rework viable, y la Revision B queda documentada como trabajo futuro. Ver
[[Riesgos y contingencias]].

---

## 4. Plan de pruebas

| Etapa | Pruebas |
|---|---|
| **Simulacion (LTspice)** | Casos C1 a C5. Arranque con hiccup (C3, C_SS completo). Sostenimiento de bootstrap en QH2. Verificacion de OCP en zona de transicion (ITRIP) |
| **Verificacion Rev A** | Banco de pruebas electricas (continuidad, rieles, corrientes). Protecciones del DRV8874 ante stall y sobrecarga. Validacion de micro-ROS en hardware real. Decision go/no-go sobre la Revision B |
| **Integracion final** | Actuacion, sensado y ROS 2 en el enjambre SWARM, mas validacion en CREA. Verifica el objetivo 3. Documentacion abierta y manual de usuario. Presentacion final |

---

## 5. Estado actual

| Semana | Estado |
|---|---|
| S1 a S4 | Entrega 1 completada |
| S5 a S8 | Entrega 2 completada, layouts cerrados y BOM congelada |
| R | Manufactura de la Rev A en curso |
| S9 en adelante | Pendiente |
