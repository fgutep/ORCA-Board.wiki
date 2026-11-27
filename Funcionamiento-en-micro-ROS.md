# Funcionamiento en micro-ROS

**Criterio 4 de la rubrica de [[Parte 3 Verificacion Revision A]] (peso 20).**

Niveles de la rubrica: no arranca (insuficiente), nodo arranca (aceptable), **topicos basicos
operativos: IMU, encoders** (bueno), **topicos completos demostrados** (excelente).

Firmware: [`firmware/orca_micro_ros/`][fw] (version 1.1.0). Uso paso a paso en
[[Guia de uso de micro-ROS]]; estructura y justificacion en [[Firmware base micro-ROS]]; interfaz en
[[Arquitectura ROS 2]].

---

## 1. Que se valido

Prueba del 26 de noviembre de 2026 en la placa Rev A (MAC `80:45:6b:52:f6:2c`) por USB
([README del firmware][fw]):

| Item | Resultado |
|---|---|
| Nodo `/orca_board` en ROS 2 Jazzy | ✅ Sesion estable con `micro_ros_agent`; reconexion del agente sin reiniciar la placa |
| Topicos publicados | ✅ `/battery_state`, `/imu`, `/diagnostics`, `/can_rx` |
| Topicos suscritos | ✅ `/cmd_vel`, `/motor_cmd`, `/servo_cmd`, `/can_tx`, `/orca/estop` |
| `/imu` (BNO085, U1) | ✅ A 50 Hz y a 100 Hz, con cambio de frecuencia en caliente |
| Parametros | ✅ 20 parametros: cambio, rechazo, persistencia en NVS tras un reinicio, `dump` y `load` |
| `/cmd_vel` → motores | ✅ Traccion diferencial: `linear.x = 0.2`, `angular.z = −1.0` da 60 % y 20 % de duty |
| Seguridad | ✅ `max_duty`, deadman, paso a libre, HALT por `/orca/estop` y liberacion |
| CAN | ✅ Tramas estandar y extendidas de `/can_tx` de vuelta en `/can_rx` por el transceptor (autoprueba); *error passive* reportado en `/diagnostics` sin otro nodo |
| Transporte Wi-Fi (`orca_wifi`) | ✅ Compila (README, 26-nov: sin probar contra un agente). Probado en la integracion con SWARM: la placa respondio a senales de movimiento por Wi-Fi desde ROS 2 en una Raspberry Pi 5 ([video](https://youtu.be/ohQkxq8agtg), [[Parte 4 Integracion validacion y documentacion]]) |

![rqt_graph de /orca_board][graph]

Grafo exportado con `tools/rqt_graph_export.py` sobre el firmware real ([`docs/img/`][img]).

## 2. Encoders

La Rev A no lee encoders en la placa: por decision de diseno, los encoders se conectan como sensores
I2C a traves del multiplexor TCA9548A (J14–J17, canales CH0–CH3; ver [[Fanout y definicion de pines]]).
El firmware actual hace traccion en lazo abierto; el topico de encoders y la odometria se integran al
sumar el sensor I2C concreto.

## 3. Uso en un robot diferencial

El equipo tambien uso ORCA en un robot diferencial con micro-ROS, ROS 2 y reconocimiento visual tipo
TurtleBot ([video](https://youtube.com/shorts/Cfd5DdbkZio)).

![Robot diferencial con ORCA][robot]

## 4. Como reproducirlo

```bash
cd firmware/orca_micro_ros
env -i HOME=$HOME PATH=$HOME/.platformio/penv/bin:/usr/bin:/bin pio run -t upload
./agent.sh                                   # micro_ros_agent Jazzy en Docker, por USB
source /opt/ros/jazzy/setup.bash
ros2 topic echo /diagnostics
ros2 topic hz /imu
ros2 param list /orca_board
```

## Proximos pasos

- Topico de encoders y odometria con el sensor I2C que se elija para J14–J17.
- CAN contra otro nodo real a 25 kbit/s.

[fw]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/firmware/orca_micro_ros/README.md
[robot]: https://raw.githubusercontent.com/fgutep/ORCA-Board/f16467104bf1d58d64501bef024676ff70e74231/docs/img/robot_diferencial_orca_1.jpg
[img]: https://github.com/fgutep/ORCA-Board/tree/f16467104bf1d58d64501bef024676ff70e74231/firmware/orca_micro_ros/docs/img
[graph]: https://raw.githubusercontent.com/fgutep/ORCA-Board/f16467104bf1d58d64501bef024676ff70e74231/firmware/orca_micro_ros/docs/img/rqt_graph_orca_board.png
