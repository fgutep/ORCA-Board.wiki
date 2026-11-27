# Guia de uso de micro-ROS

Como compilar, flashear y operar el nodo micro-ROS de ORCA-Board. Esta pagina es operativa: dice
que hacer. El porque y la estructura del nodo estan en [[Firmware base micro-ROS]], y la interfaz de
topicos en [[Arquitectura ROS 2]].

Referencia completa: [`firmware/orca_micro_ros/README.md`][fw] (corte `f164671`).

---

## 1. Que es micro-ROS y para que sirve aqui

Un microcontrolador normal no puede correr ROS 2: el stack de DDS es demasiado pesado. La
solucion habitual es escribir firmware propio y, aparte, un nodo puente en el host que
traduzca ese protocolo a ROS 2. Eso significa mantener dos codigos que tienen que cambiar
juntos cada vez que cambia el hardware, y es el problema que motiva el proyecto.

micro-ROS elimina el puente. El ESP32-S3 corre un cliente ligero (Micro XRCE-DDS) que
habla con un agente en el host. El agente crea las entidades DDS en nombre de la placa, asi que
desde el grafo de ROS 2 la tarjeta aparece como un nodo mas. `ros2 topic list`, `ros2 topic echo`,
`ros2 param` y rqt funcionan sin nada adicional.

```
  ESP32-S3                         Host (PC / Raspberry Pi 5)
 +------------------+            +---------------------+        +------------------+
 | nodo /orca_board |            | micro_ros_agent     |        | resto de ROS 2   |
 | (rclc, Jazzy)    |<==========>| (Docker, jazzy)     |<======>| teleop, rqt, ... |
 | cliente XRCE     |  USB o UDP |                     |  DDS   |                  |
 +------------------+            +---------------------+        +------------------+
```

La placa hace ping al agente cada 500 ms. Al encontrarlo crea sus entidades; si el agente se cae,
las destruye y vuelve a esperar. El agente se puede reiniciar sin reiniciar la placa.

---

## 2. Que se usa

| Dato | Valor |
|---|---|
| Distribucion de ROS 2 | Jazzy (`/opt/ros/jazzy`). Agente y libreria deben ser de la misma |
| Libreria | `micro_ros_platformio`, commit `cfee17f`, compilada desde fuente |
| Plataforma | PlatformIO espressif32 6.5.0 (Arduino core 2.0.14) |
| Agente | `microros/micro-ros-agent:jazzy` en Docker, lanzado con [`agent.sh`][agent] |
| Mensajes propios | `can_msgs` 2.0.0 en `extra_packages/`, compilado dentro de la libreria |
| Configuracion | [`platformio.ini`][pio] (entornos `orca_usb` y `orca_wifi`, dominio y namespace), [`colcon.meta`][colcon] (limites del RMW) |

---

## 3. Compilar y flashear

```bash
cd firmware/orca_micro_ros
env -i HOME=$HOME PATH=$HOME/.platformio/penv/bin:/usr/bin:/bin pio run -t upload
```

- No compilar con ROS sourceado: las variables de `/opt/ros/jazzy/setup.bash` rompen la
  construccion de la libreria. `env -i ...` arranca un entorno limpio.
- La primera compilacion descarga y construye micro-ROS Jazzy (~2–3 min, requiere red). Las
  siguientes tardan ~10 s.
- Si tras flashear la placa queda en `waiting for download` (el reset por USB no relee los straps):

  ```bash
  ~/.platformio/penv/bin/python ~/.platformio/packages/tool-esptoolpy/esptool.py \
    --port /dev/ttyACM0 --before no_reset --after watchdog_reset chip_id
  ```

---

## 4. Transportes

| Entorno | Transporte | Agente |
|---|---|---|
| `orca_usb` (por defecto) | USB-CDC nativo del ESP32-S3 | `./agent.sh` |
| `orca_wifi` | UDP sobre Wi-Fi, la placa se une a una red como estacion | `./agent.sh udp` |

Wi-Fi: la red y la IP del host con el agente se pasan al compilar.

```bash
env -i HOME=$HOME PATH=$HOME/.platformio/penv/bin:/usr/bin:/bin \
  ORCA_WIFI_SSID="MiRed" ORCA_WIFI_PASS="clave" ORCA_AGENT_IP=192.168.1.50 \
  pio run -e orca_wifi -t upload
./agent.sh udp          # en el host con esa IP (puerto UDP 8888)
```

El host y la placa deben estar en la misma red sin aislamiento de clientes. El README del firmware (26-nov, previo a la integracion con SWARM) lo lista como "compila; sin probar contra un agente". El equipo lo probo despues en la integracion con SWARM: la placa respondio por Wi-Fi a senales de movimiento desde ROS 2 en una Raspberry Pi 5 ([video](https://youtu.be/ohQkxq8agtg), [[Parte 4 Integracion validacion y documentacion]]).

> Consecuencia de hardware: con Wi-Fi activo no se puede usar ADC2. El sensado analogico de la
> placa esta en ADC1 (IO9). Ver [[Fanout y definicion de pines]].

---

## 5. Comprobar que funciona

Con el agente corriendo y la placa conectada:

```bash
source /opt/ros/jazzy/setup.bash
ros2 node list                         # /orca_board
ros2 topic echo /diagnostics           # estado legible de la placa
ros2 topic hz /imu                     # 50 Hz por defecto
ros2 param list /orca_board
```

Mover los motores y los servos:

```bash
ros2 topic pub -r 10 /motor_cmd std_msgs/msg/Float32MultiArray "{data: [20, 20]}"   # Ctrl-C: se detiene en 0.5 s
ros2 topic pub -t 3 /servo_cmd std_msgs/msg/Float32MultiArray "{data: [90, 90, 180, 90]}"
ros2 run teleop_twist_keyboard teleop_twist_keyboard                                # publica /cmd_vel
ros2 topic pub -t 3 /orca/estop std_msgs/msg/Bool "{data: true}"                     # HALT enclavado
```

Los motores y los servos necesitan VBUS (J19) y VM (J20): con solo USB no se mueven. Para CAN, el PC
necesita `sudo apt install ros-jazzy-can-msgs`.

---

## 6. Parametros

Los 20 parametros se leen y escriben con `ros2 param` y se guardan en la flash de la placa.

```bash
ros2 param set /orca_board drive.wheel_separation 0.235   # se guarda en la placa
ros2 param dump /orca_board > config/mi_robot.yaml        # respaldo
ros2 param load /orca_board config/defaults.yaml          # valores de fabrica
```

Los tipos no se convierten: `drive.wheel_separation 1` falla con `Type mismatch`, hay que escribir
`1.0`. Tabla completa de parametros, rangos y efectos en el [README del firmware][fw].

---

## 7. Solucion de problemas

| Sintoma | Revisar |
|---|---|
| `ros2 node list` no muestra `/orca_board` | Agente corriendo con la etiqueta `jazzy`; puerto correcto; placa no quedo en `waiting for download` |
| `/imu` no se ve con un suscriptor propio | `/imu` es *best effort*: suscribirse con QoS "sensor data" |
| `orca_board: power` en WARN | Sin VBUS: normal si solo hay USB |
| `orca_board: can` en *error passive* | No hay otro nodo en el bus, bitrate distinto o falta la tierra comun (J2 no tiene GND). Para probar sola: `can.self_test = true` |
| No se puede flashear | El agente tiene el puerto USB abierto: cerrarlo antes |

---

## 8. Version anterior de esta guia

En la Entrega 2 esta pagina describia la libreria precompilada `micro_ros_arduino` 2.0.8-kilted con
el Arduino IDE. El firmware final usa `micro_ros_platformio` con ROS 2 Jazzy y PlatformIO; esa
carpeta no forma parte del repositorio.

[fw]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/firmware/orca_micro_ros/README.md
[agent]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/firmware/orca_micro_ros/agent.sh
[pio]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/firmware/orca_micro_ros/platformio.ini
[colcon]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/firmware/orca_micro_ros/colcon.meta
