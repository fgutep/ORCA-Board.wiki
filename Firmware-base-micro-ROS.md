# Firmware base (micro-ROS)

**Criterio 3 de la rubrica de [[Parte 2 Layout DRC y firmware base]] (peso 25).**

Niveles de la rubrica: no compila (insuficiente), **compila micro-ROS en ESP-IDF**
(aceptable), **compila mas estructura de nodo definida** (bueno), **nodo publica y suscribe
topicos de prueba** (excelente).

Firmware: [`firmware/orca_micro_ros/`][fw], version 1.1.0, probado el **26 de noviembre de 2026** en
la placa Rev A. Corte del repositorio: `f164671`.

---

## 1. Por que micro-ROS y no un puente

El problema que motiva el proyecto es la deuda tecnica de la capa de comunicacion: el patron
tipico de firmware propio mas un nodo bridge hacia ROS 2 implica que cada actualizacion
de hardware obliga a reescribir tanto el firmware como el puente, lo que genera bugs y rompe
funcionalidad ya implementada.

micro-ROS permite que un microcontrolador sea un nodo real de ROS 2
con topicos, servicios y parametros, sin puente externo. Eso elimina la capa de abstraccion
de firmware y reduce el mantenimiento a un unico codigo base. Esta decision define el
objetivo especifico 2 del proyecto.

---

## 2. Entorno de desarrollo

> Instalacion y uso paso a paso en [[Guia de uso de micro-ROS]].

| | |
|---|---|
| Target | ESP32-S3-WROOM-1-N4 (v0.2, 4 MB de flash, sin PSRAM) |
| Distribucion de ROS 2 | Jazzy |
| Libreria | `micro_ros_platformio`, fijada en el commit `cfee17f`, compilada desde fuente con colcon |
| Plataforma | PlatformIO espressif32 6.5.0 (Arduino core 2.0.14, ESP-IDF 4.4) |
| Agente | `microros/micro-ros-agent:jazzy` en Docker (`agent.sh`) |
| Transportes | USB-CDC nativo (`orca_usb`, por defecto) y UDP sobre Wi-Fi (`orca_wifi`) |
| Memoria (v1.1.0) | `orca_usb`: 119 KB de RAM estatica (36 %), 559 KB de flash (43 %). `orca_wifi`: 145 KB y 972 KB (74 %) |

Fuente: [README del firmware][fw]. El README es del 26-nov, previo a la integracion con SWARM, y lista el transporte Wi-Fi como "compila; sin probar contra un agente"; la prueba por Wi-Fi esta en la integracion con SWARM (video).

> Decision que se aparto de la propuesta: la propuesta pedia micro-ROS sobre ESP-IDF. El firmware
> usa PlatformIO con el core de Arduino (que corre sobre ESP-IDF 4.4) y `micro_ros_platformio`, la
> misma plataforma de los demas firmwares del repositorio. Motivo no documentado en el repositorio.
> En la Entrega 2 la wiki describia la libreria `micro_ros_arduino` 2.0.8-kilted; el firmware final
> usa Jazzy.

---

## 3. Estructura del nodo

El nodo que corre en el ESP32-S3 se llama `/orca_board`. Interfaz completa en
[[Arquitectura ROS 2]].

| Direccion | Topico | Tipo |
|---|---|---|
| Publica | `/battery_state` | `sensor_msgs/BatteryState` (INA226 + ACS725), 2 Hz |
| Publica | `/imu` | `sensor_msgs/Imu` (BNO085), 50 Hz configurable |
| Publica | `/diagnostics` | `diagnostic_msgs/DiagnosticArray`, 1 Hz |
| Publica | `/can_rx` | `can_msgs/Frame` |
| Suscribe | `/cmd_vel` | `geometry_msgs/Twist` (traccion diferencial en lazo abierto) |
| Suscribe | `/motor_cmd` | `std_msgs/Float32MultiArray` (duty de M1 y M2) |
| Suscribe | `/servo_cmd` | `std_msgs/Float32MultiArray` (grados por canal del PCA9685) |
| Suscribe | `/orca/estop` | `std_msgs/Bool` (HALT enclavado) |
| Suscribe | `/can_tx` | `can_msgs/Frame` |
| Parametros | 20 (`motor.*`, `drive.*`, `servo.*`, `imu.*`, `power.*`, `can.*`) | Validados y guardados en NVS |

---

## 4. Organizacion del firmware

```text
 PC (ROS 2 Jazzy)                     Placa ORCA (ESP32-S3)
 micro_ros_agent (Docker)  <--XRCE-->  nodo /orca_board (rclc)
                            USB o UDP   |- executor: estop, cmd_vel, motor_cmd, servo_cmd,
                                        |            can_tx, timers, parametros (13 handles)
                                        |- loop(): control de motores cada 5 ms, BNO085,
                                        |          cola CAN, ping al agente
                                        '- tarea ACS725 (nucleo 1): corriente y sobrecorriente
                                                   a 4 kmuestras/s
```

La capa de hardware sigue las reglas ya probadas en el banco de motores (`orca_motor_bench`):
drivers dormidos al arrancar, deadman, motores libres sin agente, HALT enclavado por estop o
sobrecorriente y watchdog del loop.

La separacion entre la logica de hardware y la capa de comunicacion deja preparado, como trabajo
futuro, el reemplazo de micro-ROS por una capa simplificada orientada a la ensenanza.

---

## 5. Perifericos que maneja el firmware

| Periferico | API | Notas |
|---|---|---|
| Motores DC (U5, U6) | LEDC para PWM (20 kHz por defecto, hasta 75 kHz), GPIO para PH y nSLEEP | 2 canales; ITRIP del driver ≈ 3 A |
| Servos | I2C hacia PCA9685 (0x41) | 50 Hz, 500–2400 µs configurables, calibracion del oscilador |
| IMU | I2C hacia BNO085 (U1, 0x4A), reportes SH-2 | Game Rotation Vector, giroscopo y acelerometro |
| Bateria | I2C hacia INA226 (0x40) | VBUS |
| Corriente de VM | ADC1 (IO9) hacia ACS725 | 264 mV/A, cero calibrado al arrancar |
| CAN | TWAI + SN65HVD230 | 25 kbit/s por defecto, de 25 k a 1 Mbit/s |
| USB | USB-Serial/JTAG nativo | Flasheo y transporte de micro-ROS |

---

## 6. Proteccion de motores

El DRV8874 limita la corriente por si mismo con ITRIP ≈ 3 A y reintento
automatico. El firmware suma un limite propio sobre la corriente total de VM medida por el ACS725:
si la media de 100 ms supera `motor.i_limit_a` (2.0 A por defecto), la tarea de corriente baja nSLEEP
directamente y deja la placa en HALT enclavado ([README del firmware][fw], seccion Seguridad).

---

## 7. Estado

| Item | Estado | Evidencia |
|---|---|---|
| micro-ROS compilando para el ESP32-S3 | ✅ | `orca_usb` y `orca_wifi` compilan ([fw]) |
| Estructura de nodo definida | ✅ | Nodo `/orca_board`, 13 handles en el executor |
| Publicacion y suscripcion de topicos | ✅ | Todos los topicos probados el 26-nov ([fw]) |
| Validacion sobre hardware real | ✅ | Placa Rev A por USB (README, 26-nov). Aparte, el equipo reporta que en la integracion con SWARM la placa respondio por Wi-Fi a senales de movimiento desde ROS 2 en una Raspberry Pi 5 ([video](https://youtu.be/ohQkxq8agtg), [[Parte 4 Integracion validacion y documentacion]]) |

## 8. Otros firmwares del repositorio

| Firmware | Uso |
|---|---|
| [`bringup_hello`][hello] | Primer arranque: modelo, flash, MAC y uptime por USB |
| [`perif_test`][perif] | Prueba de perifericos de solo lectura |
| [`wifi_telemetry`][wifi] | Telemetria de potencia por Wi-Fi |
| [`orca_selftest`][self] | Autoprueba completa (8 PASS, 0 FAIL) |
| [`orca_motor_bench`][bench] | Banco de motores con panel web |
| [`orca_gesture_imu`][gimu], [`orca_gesture_arm`][garm] | Ejemplos del brazo por gestos (BNO085 y servos) |

[fw]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/firmware/orca_micro_ros/README.md
[hello]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/bringup_hello/bringup_hello.ino
[perif]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/perif_test/perif_test.ino
[wifi]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/wifi_telemetry/wifi_telemetry.ino
[self]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/orca_selftest/orca_selftest.ino
[bench]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/orca_motor_bench/src/main.cpp
[gimu]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/examples/orca_gesture_imu/src/main.cpp
[garm]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/examples/orca_gesture_arm/orca_gesture_arm.ino
