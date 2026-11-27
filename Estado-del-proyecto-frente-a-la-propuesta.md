# Estado del proyecto frente a la propuesta

Matriz de cumplimiento de los objetivos (§2) y de la metodologia (§3) de la propuesta
`Problema_Especial_ORCA_Board.pdf` (17 de julio de 2026), con el alcance revisado por el equipo
durante el semestre. Corte del repositorio: `f164671`.

Las decisiones que se apartaron de la propuesta original se marcan como **decision de diseno**, con el
motivo que declara el equipo.

---

## 1. Objetivos

| Objetivo | Estado | Evidencia | Decisiones de alcance |
|---|---|---|---|
| **General**: plataforma de control estandarizada que integra potencia, actuacion y sensado como nodo nativo de ROS 2 | ✅ | Placas de control y de potencia fabricadas y verificadas ([[Parte 3 Verificacion Revision A]]), nodo micro-ROS `/orca_board` ([[Funcionamiento en micro-ROS]]), validacion en SWARM ([[Parte 4 Integracion validacion y documentacion]]) | — |
| **OE1**: integrar potencia, actuacion y sensado, con protecciones y deteccion de corriente | ✅ | Motores DC: 2×DRV8874 probados con N20 y Faulhaber ([ensayo 11][d11]). Servos: PCA9685 con el brazo por gestos ([examples][ex]). Sensado inercial: BNO085 montado y publicando `/imu` ([fw]). Corriente: ACS725 en VM y limite por firmware ([09][d09], [10][d10]). Voltaje de bateria: INA226 ([09][d09]). Potencia: LM5175 hasta 198.7 W ([[Pruebas de carga de la placa de potencia]]) | Dos placas en vez de una ([[Modularidad y definición de board]]). 2 drivers por diseno. Encoders externos por I2C (J14–J17). Protecciones por XT60 polarizado y diodos, sin fusible |
| **OE2**: capa de comunicacion nativa con ROS 2 mediante micro-ROS | ✅ | Nodo `/orca_board` (ROS 2 Jazzy) validado en firmware el 26-nov: 4 topicos publicados, 5 suscritos y 20 parametros ([fw]) | Framework Arduino/PlatformIO con `micro_ros_platformio` en lugar de ESP-IDF puro (motivo no documentado). Interfaz de topicos ajustada al hardware ([[Arquitectura ROS 2]]) |
| **OE3**: verificar sobre una plataforma robotica activa | ✅ | Validacion en SWARM: respuesta correcta a senales de movimiento por Wi-Fi desde ROS 2 en una Raspberry Pi 5 ([video publico][yt-swarm], fotos [antes][img-antes] y [con ORCA][img-con]). Validacion adicional en un robot diferencial con micro-ROS, ROS 2 y reconocimiento visual tipo TurtleBot ([[Parte 4 Integracion validacion y documentacion]]) | — |
| **OE4**: documentacion abierta y reproducible, incluida la expansion modular | ✅ | Repositorio con licencia MIT: KiCad de ambas placas, gerbers, BOM, firmware con guia, bring-up, simulaciones y esta wiki ([[Parte 4 Integracion validacion y documentacion]]) | BOM de la placa de control en el repositorio ([CSV][bom-ctrl], formato JLCPCB, 44 lineas, 83 piezas; U1 BNO085 aparte). KiCad de control con campo LCSC; MOSFET de potencia Nexperia BUK9Y3R5-40E declarados en el KiCad |

---

## 2. Metodologia

### §3.1 Procesamiento y comunicacion

| Item de la propuesta | Estado | Implementado en la Rev A | Evidencia |
|---|---|---|---|
| ESP32-S3, doble nucleo, soporte micro-ROS | ✅ | ESP32-S3-WROOM-1-N4 (v0.2, 4 MB, sin PSRAM) | [01][d01] |
| Bus CAN: TWAI + SN65HVD230 en header dedicado | ✅ | J2 (JST ZH), 120 Ω de terminacion; eco a 500 kbit/s en la autoprueba y puente `/can_rx`/`/can_tx` en micro-ROS | [05][d05], [09][d09], [fw] |
| Header de computo auxiliar (UART y GPIO) | ✅ | UART 1 en J5 (IO47/IO48) | [[Fanout y definicion de pines]] |
| Wi-Fi como transporte | ✅ | Transporte UDP `orca_wifi`, usado en la validacion en SWARM | [fw] |
| Integracion en un robot diferencial (validacion adicional) | ✅ | ORCA con micro-ROS y ROS 2 en un robot diferencial con reconocimiento visual tipo TurtleBot ([video](https://youtube.com/shorts/Cfd5DdbkZio)) | [[Parte 4 Integracion validacion y documentacion]] |

### §3.2 Potencia y motores

| Item de la propuesta | Estado | Implementado en la Rev A | Evidencia |
|---|---|---|---|
| Entrada 2S–6S (7.4–25.2 V) | ✅ | Control: VBUS de 8 a 22 V verificado. Potencia: Vin de 6 a 25.2 V caracterizado | [07][d07], [registro][reg] |
| Drivers de motor DRV8874 con IPROPI | ✅ | 2×DRV8874 (decision de diseno); IPROPI fija ITRIP ≈ 3.06 A | [10][d10] |
| Servos: PCA9685 de 16 canales | ✅ | PCA9685 en 0x41; 5 canales ruteados a J6–J10 | [06][d06], [ex] |
| Monitoreo de bateria: INA226 | ✅ | INA226 en 0x40, mide VBUS (8.002 V medido) | [09][d09] |
| Riel de motores regulado | ✅ | Buck-boost LM5175, 6.8–25 V ajustable | [[Placa de potencia LM5175]] |

### §3.3 Sensado

| Item de la propuesta | Estado | Implementado en la Rev A | Evidencia |
|---|---|---|---|
| Orientacion: BNO085 con fusion integrada | ✅ | BNO085 montado en U1, `/imu` a 50 y 100 Hz | [fw], [ex] |
| Encoders: 4 headers de cuadratura | ✅ | Decision de diseno: encoders como sensores I2C en J14–J17 a traves del TCA9548A | [[Fanout y definicion de pines]] |
| Sensores adicionales por I2C secundario y UART | ✅ | Bus `EXT_I2C` independiente con mux de 4 canales (5 V y 3.3 V) y UART en J5 | [05][d05] |

### §3.4 Arquitectura de expansion

| Item de la propuesta | Estado | Implementado en la Rev A | Evidencia |
|---|---|---|---|
| Contrato de interfaz documentado | ✅ | Contrato y su implementacion en la Rev A en [[Modularidad y definición de board]] | — |
| Interfaces expuestas | ✅ | I2C externo (J14–J17), UART (J5), CAN (J2), servos (J6–J10) | [[Fanout y definicion de pines]] |

## 3. Proximos pasos

| Linea | Paso siguiente |
|---|---|
| Encoders | Topico y odometria con el sensor I2C que se elija |
| Expansion | Header unico con SPI y riel conmutado en la Rev B ([[Decision Rev A B]], B9) |
| Potencia | Rev 2 con las mejoras P1–P18 y la proteccion de sistema simulada |

[yt-swarm]: https://youtu.be/ohQkxq8agtg
[img-antes]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/docs/img/swarm_antes_orca.jpg
[img-con]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/docs/img/swarm_con_orca.jpg
[bom-ctrl]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/BOM-ORCA-BOARD-control.csv
[d01]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/01_deteccion_USB.md
[d05]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/05_revision_CAN_I2C_sensores.md
[d06]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/06_retrabajo_I2C_INA226_PCA9685.md
[d07]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/07_revision_potencia.md
[d09]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/09_autoprueba.md
[d10]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/10_banco_motores.md
[d11]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/11_ensayo_motores_N20_Faulhaber.md
[ex]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/examples/README.md
[fw]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/firmware/orca_micro_ros/README.md
[reg]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware-Potencia/pruebas_carga/registro.md
