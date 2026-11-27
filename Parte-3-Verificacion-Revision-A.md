# Parte 3: Verificacion de la Revision A

**Entrega 3 del problema especial (fin de S12).** Recepcion de las PCB fabricadas, verificacion de la
Revision A de las dos placas, banco de pruebas, funcionamiento con micro-ROS y decision sobre una
Revision B.

Las dos placas llegaron ensambladas por JLCPCB y el bring-up arranco el **10 de noviembre de 2026**
([control][hw-dbg], [potencia][pot-dbg]). Corte del repositorio usado en esta parte: `f164671`.

## Que se pedia

1. Ensamblaje o soldadura de los componentes que no vinieran preinstalados de fabrica.
2. Inspeccion visual y funcional basica.
3. Banco de pruebas y verificacion electrica: continuidad, rieles, corrientes, protecciones.
4. Validacion del entorno micro-ROS sobre hardware real.
5. Decision documentada go/no-go sobre la necesidad de una Revision B.

## Paginas de esta parte

| Criterio de rubrica | Peso | Pagina | Estado |
|---|---|---|---|
| Ensamblaje y soldadura SMD | 10 | [[Ensamblaje y soldadura]] | ✅ Dos placas ensambladas, inspeccionadas y con retrabajos documentados |
| Verificacion electrica | 30 | [[Verificacion electrica]] | ✅ Rieles, VBUS de 8 a 22 V, termografia, carga hasta 198.7 W |
| Banco de pruebas | 20 | [[Banco de pruebas]] | ✅ Autoprueba 8/8, banco de motores y banco de carga, reproducibles |
| Funcionamiento en micro-ROS | 20 | [[Funcionamiento en micro-ROS]] | ✅ Nodo `/orca_board` con IMU, bateria, diagnostico, motores, servos y CAN |
| Decision Rev. A/B documentada | 20 | [[Decision Rev A B]] | ✅ Hallazgos, causa raiz y propuesta go/no-go para que el equipo la confirme |

Los descriptores de nivel estan en [[Rubricas de evaluacion]]. Los resultados de carga de la placa
de potencia tienen pagina propia: [[Pruebas de carga de la placa de potencia]].

## Resumen por placa

| Placa | Resultado de la verificacion |
|---|---|
| **Control Rev A** (ESP32-S3) | Enumera por USB y flashea tras retirar SW1/SW2 (errata de huella). PCA9685 movido a 0x41 con retrabajo. Autoprueba **8 PASS, 0 FAIL**. VBUS estable de 8 a 22 V. DRV8874 probados con N20 y Faulhaber a 12 V. Nodo micro-ROS operativo. BNO085 (U1) montado. Validada en SWARM, [video publico](https://youtu.be/ohQkxq8agtg) (ver [[Parte 4 Integracion validacion y documentacion]]) |
| **Potencia** (LM5175) | Placa 1: LM5175 con la etapa BOOT2/SW2 danada de fabrica, reclamo abierto a JLCPCB. Placa 2: regula en las cuatro esquinas de diseno, hasta **198.7 W**, soak de 10 min a 59.5 W. La Placa 2 alimento VM de la placa de control en el ensayo de motores del 20-nov. MOSFET de potencia montados: BUK9Y3R5-40E |

[hw-dbg]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/README.md
[pot-dbg]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware-Potencia/physical_debug/README.md
