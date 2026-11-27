# Parte 4: Integracion, validacion y documentacion

**Entrega Final del problema especial (fin de S16, lunes 30 de noviembre de 2026).** Validacion
sobre una plataforma robotica activa, manual de usuario, documentacion abierta y presentacion final.

## Que se pedia

1. **Prueba sobre plataforma robotica activa**: el enjambre SWARM de la universidad.
2. **Manual de usuario** que permita a un tercero flashear, configurar y operar la tarjeta.
3. **Documentacion tecnica abierta**: esquematicos, layout, BOM y guia de firmware.
4. **Presentacion final** del proceso y los resultados.

## Estado por criterio

| Criterio de rubrica | Peso | Estado | Evidencia |
|---|---|---|---|
| Validacion en plataforma robotica (SWARM) | 30 | ✅ Realizada | Seccion 1 |
| Cumplimiento de objetivos del proyecto | 20 | ✅ OE1 a OE4 cumplidos con el alcance revisado | [[Estado del proyecto frente a la propuesta]] |
| Documentacion abierta | 20 | ✅ Repositorio con licencia MIT | Seccion 3 |
| Manual de usuario | 15 | ✅ Guias de flasheo, operacion, ejemplos y solucion de problemas | Seccion 2 |
| Presentacion de resultados | 15 | ⏳ Programada para el 30-nov | [[Presentaciones]] |

---

## 1. Validacion en SWARM

**Validacion realizada.** La placa de control ORCA Rev A, montada en un robot del enjambre SWARM,
**respondio correctamente a senales de movimiento enviadas por Wi-Fi** desde ROS 2 corriendo en una
**Raspberry Pi 5**, que actuo como maestro y tuvo esclavizada a la placa de logica.

| | |
|---|---|
| Plataforma | Robot del enjambre SWARM |
| Host ROS 2 | Raspberry Pi 5 |
| Enlace | Wi-Fi, transporte UDP de micro-ROS (entorno `orca_wifi` de [`orca_micro_ros`][fw]) |
| Interfaz | Comandos de movimiento hacia la placa (`/cmd_vel`, `/motor_cmd`) |
| Resultado | Respuesta correcta a las senales de movimiento |
| Evidencia | Registro en video del equipo (no publicado en el repositorio) |

Validaciones previas sobre carga real que respaldan la integracion:

| Fecha | Validacion | Fuente |
|---|---|---|
| 20-nov | DRV8874 con motores N20 y Faulhaber a 12 V, alimentados por la placa de potencia | [ensayo 11][d11] |
| 24-nov | Brazo por gestos: PCA9685 con 4 servos (homing y pick & place hasta 90 °/s) y BNO085 como IMU | [`examples/README.md`][ex] |
| 26-nov | Nodo micro-ROS `/orca_board` con todos sus topicos y parametros | [[Funcionamiento en micro-ROS]] |

---

## 2. Manual de usuario

El manual esta repartido entre el repositorio y esta wiki:

| Tema | Donde |
|---|---|
| Inicio rapido: flashear la autoprueba y ver el informe | [README del repositorio][readme] |
| Configuracion de Arduino IDE, arduino-cli, PlatformIO y ESP-IDF; recuperacion sin botones | [`03_flasheo_bootloader.md`][d03] |
| Firmware micro-ROS: compilar, agente, topicos, parametros, seguridad, transportes, integracion y solucion de problemas | [`firmware/orca_micro_ros/README.md`][fw], [[Guia de uso de micro-ROS]] |
| Ejemplos de uso en un proyecto (brazo por gestos) | [`examples/README.md`][ex] |
| Banco de motores y de carga | [[Banco de pruebas]] |
| Pinout y conectores | [[Fanout y definicion de pines]] |

## 3. Documentacion abierta

| Elemento | Donde | Estado |
|---|---|---|
| Esquematicos y layout de control (KiCad) | [`Hardware/`][hw] | ✅ |
| Esquematicos y layout de potencia (KiCad), gerbers, BOM y CPL de fabricacion | [`Hardware-Potencia/`][hwp] | ✅ |
| BOM de la placa de control | [Google Sheets][bom-sheet], resumen en [[BOM y seleccion de componentes]] | ✅ |
| Guia de firmware | [`firmware/orca_micro_ros/README.md`][fw] | ✅ |
| Bring-up y pruebas | [`Hardware/physical_debug/`][hwd], [`Hardware-Potencia/physical_debug/`][hwpd], [`pruebas_carga/`][pc] | ✅ |
| Simulaciones | [`simulacion/`][sim] | ✅ |
| Licencia | [MIT][lic] | ✅ |
| Arquitectura de expansion | [[Modularidad y definición de board]] | ✅ |

## 4. Presentacion final

Programada para la Entrega Final del 30 de noviembre de 2026. El enlace se agrega en
[[Presentaciones]] cuando este publicada.

## Proximos pasos

- Exportar la BOM de la placa de control al repositorio junto a la de potencia.
- Publicar un registro breve de la prueba en SWARM (fecha, robot, comandos) junto al video.

[fw]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/firmware/orca_micro_ros/README.md
[ex]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/examples/README.md
[d03]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/Hardware/physical_debug/03_flasheo_bootloader.md
[d11]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/Hardware/physical_debug/11_ensayo_motores_N20_Faulhaber.md
[readme]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/README.md
[hw]: https://github.com/fgutep/ORCA-Board/tree/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/Hardware
[hwp]: https://github.com/fgutep/ORCA-Board/tree/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/Hardware-Potencia
[hwd]: https://github.com/fgutep/ORCA-Board/tree/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/Hardware/physical_debug
[hwpd]: https://github.com/fgutep/ORCA-Board/tree/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/Hardware-Potencia/physical_debug
[pc]: https://github.com/fgutep/ORCA-Board/tree/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/Hardware-Potencia/pruebas_carga
[sim]: https://github.com/fgutep/ORCA-Board/tree/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/simulacion
[lic]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/LICENSE
[bom-sheet]: https://docs.google.com/spreadsheets/d/1o2bpRf4tdiMUVkian9nO1NoXQ4LNSvZRDgK6svuyaUw/edit
