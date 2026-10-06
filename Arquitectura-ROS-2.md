# Arquitectura ROS 2

Interfaz de software de ORCA-Board. El ESP32-S3 corre `/orca_board_node` mediante micro-ROS
y aparece en el grafo de ROS 2 como un nodo mas, sin puente externo.

> Esta arquitectura es un **ejemplo de referencia**, tal como se declara en la propuesta. No
> representa un diseno final ni definitivo.

---

## 1. Topologia

![Arquitectura de nodos y topicos ROS 2](assets/arquitectura-ros2.png)

El diagrama separa dos dominios: a la izquierda el **host** (PC, Jetson o Raspberry Pi
corriendo ROS 2) y a la derecha el **ESP32-S3** como nodo micro-ROS. Entre ambos solo hay
topicos y servicios estandar, sin puente.

Version en texto del mismo grafo:

```
   Host (PC / Jetson / Raspberry Pi) - ROS 2        |   ESP32-S3 - nodo micro-ROS
                                                    |
  /teleop_node (joystick / app) ---pub--> /cmd_vel --+--sub--> 
  /navigation_stack (Nav2, futuro) -pub-> /cmd_vel   |
                                                     |
  /arm_control_node (servos) ------pub--> /servo_cmd -+--sub--> /orca_board_node
                                                     |
  /safety_supervisor -----------call--> /set_stall_threshold --serve-->
                                                     |
  /state_monitor (rviz2 / dashboard) <--sub-- /imu <--+--pub--
  /state_monitor                      <--sub-- /encoders <--pub--
  /safety_supervisor (stall/bateria)  <--sub-- /corriente <--pub--
  /safety_supervisor                  <--sub-- /battery_state <--pub--
```

Leyenda del diagrama original: ovalo igual a nodo, rectangulo igual a topico. Ambar es
comando (suscrito por el ESP32), verde es sensado (publicado por el ESP32), morado es
servicio. Linea punteada indica uso opcional o futuro.

Diagrama original: figura 3 de `Problema_Especial_ORCA_Board.pdf`.

---

## 2. Interfaz de `/orca_board_node`

### Topicos suscritos (comandos hacia la tarjeta)

| Topico | Tipo | Que hace |
|---|---|---|
| `/cmd_vel` | `geometry_msgs/Twist` | Velocidad lineal y angular deseada. El nodo la convierte a consignas por motor y las aplica por PWM/DIR a los DRV8874 |
| `/servo_cmd` | `std_msgs/Float32MultiArray` | Posicion objetivo de cada uno de los 16 canales del PCA9685 |

### Topicos publicados (sensado desde la tarjeta)

| Topico | Tipo | Fuente de hardware |
|---|---|---|
| `/imu` | `sensor_msgs/Imu` | IMU de 9 ejes por I2C, con fusion hecha en el chip |
| `/encoders` | `sensor_msgs/JointState` | 4 unidades PCNT en cuadratura |
| `/corriente` | `std_msgs/Float32MultiArray` | Pines IPROPI de los DRV8874, mas ACS725 en el riel |
| `/battery_state` | `sensor_msgs/BatteryState` | INA226 sobre el riel principal |

### Servicios

| Servicio | Tipo | Que hace |
|---|---|---|
| `/set_stall_threshold` | `std_srvs/SetBool` | Ajusta en caliente el umbral de deteccion de estancamiento, sin reflashear |

---

## 3. Nodos del lado host

Son consumidores de ejemplo de esta interfaz, no parte del entregable:

| Nodo | Rol |
|---|---|
| `/teleop_node` | Teleoperacion por joystick o app, publica `/cmd_vel` |
| `/navigation_stack` | Nav2, trabajo futuro, publica `/cmd_vel` |
| `/arm_control_node` | Control de brazo, publica `/servo_cmd` |
| `/state_monitor` | rviz2 o dashboard, suscribe `/imu`, `/encoders` y `/corriente` |
| `/safety_supervisor` | Supervision de stall y bateria, suscribe `/corriente` y `/battery_state`, llama `/set_stall_threshold` |

---

## 4. Por que esto importa

El patron habitual en robotica academica es **firmware propio mas un nodo bridge**. Cada vez
que cambia el hardware hay que reescribir dos cosas: el firmware y el puente. Eso genera
bugs y rompe funcionalidad ya probada.

Con micro-ROS el microcontrolador **es** un nodo de ROS 2, con topicos, servicios y ciclo de
vida. Hay un unico codigo base que mantener. Esa es la razon de ser del objetivo especifico 2
y de la eleccion del ESP32-S3, que soporta micro-ROS de forma oficial.

---

## 5. Transporte

| Transporte | Uso |
|---|---|
| Serie sobre USB-C | Desarrollo, bring-up, depuracion |
| Wi-Fi (UDP) | Operacion sobre el robot, sin cable |

En ambos casos hace falta un **agente micro-ROS** corriendo en el host ROS 2.

> Consecuencia de hardware: usar Wi-Fi inhabilita ADC2 en el ESP32-S3, asi que todo el
> sensado analogico (IPROPI, ACS725) debe caer en ADC1. Ver
> [[Fanout y definicion de pines]].

---

## 6. Implementacion

Estructura del firmware y capa HAL en [[Firmware base micro-ROS]].
