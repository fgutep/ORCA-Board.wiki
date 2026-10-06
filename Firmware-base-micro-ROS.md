# Firmware base (micro-ROS)

**Criterio 3 de la rubrica de [[Parte 2 Layout DRC y firmware base]] (peso 25).**

Niveles de la rubrica: no compila (insuficiente), **compila micro-ROS en ESP-IDF**
(aceptable), **compila mas estructura de nodo definida** (bueno), **nodo publica y suscribe
topicos de prueba** (excelente).

---

## 1. Por que micro-ROS y no un puente

El problema que motiva el proyecto es la deuda tecnica de la capa de comunicacion: el patron
tipico de **firmware propio mas un nodo bridge hacia ROS 2** implica que cada actualizacion
de hardware obliga a reescribir tanto el firmware como el puente, lo que genera bugs y rompe
funcionalidad ya implementada.

micro-ROS resuelve eso de raiz: permite que un microcontrolador sea un **nodo real de ROS 2**
con topicos, servicios y ciclo de vida, sin puente externo. Eso elimina la capa de abstraccion
de firmware y reduce el mantenimiento a un unico codigo base.

Esta decision es la que define el objetivo especifico 2 del proyecto.

---

## 2. Entorno de desarrollo

> **Instalacion y uso paso a paso en [[Guia de uso de micro-ROS]]**: version instalada,
> transportes, agente, estructura minima de un nodo y como comprobar que funciona.

| | |
|---|---|
| Target | ESP32-S3 (modulo WROOM-1-N4) |
| Framework | **Arduino core** con la libreria `micro_ros_arduino` 2.0.8-kilted. La propuesta decia ESP-IDF, ver [[Guia de uso de micro-ROS]] seccion 9 |
| Middleware | **micro-ROS** (componente para ESP-IDF) |
| Transporte | Serie por USB-C, y Wi-Fi via UDP como alternativa |
| Lado host | Agente micro-ROS corriendo sobre PC, Jetson o Raspberry Pi con ROS 2 |

El ESP32-S3 fue elegido, entre otras razones, porque **soporta micro-ROS de forma oficial**.
Ver [[BOM y seleccion de componentes]].

---

## 3. Estructura del nodo

El nodo que corre en el ESP32-S3 se llama `/orca_board_node`. Su interfaz de topicos y
servicios esta documentada en [[Arquitectura ROS 2]].

Resumen de la interfaz:

| Direccion | Topico | Tipo |
|---|---|---|
| Suscribe | `/cmd_vel` | `geometry_msgs/Twist` |
| Suscribe | `/servo_cmd` | `std_msgs/Float32MultiArray` |
| Publica | `/imu` | `sensor_msgs/Imu` |
| Publica | `/encoders` | `sensor_msgs/JointState` |
| Publica | `/corriente` | `std_msgs/Float32MultiArray` |
| Publica | `/battery_state` | `sensor_msgs/BatteryState` |
| Sirve | `/set_stall_threshold` | `std_srvs/SetBool` |

---

## 4. Capa HAL

El firmware se estructura con una **capa de configuracion y HAL** que separa la logica de
hardware de la de aplicacion. El objetivo declarado es permitir, en trabajo futuro, un
reemplazo de micro-ROS por una capa simplificada orientada a la ensenanza de robotica, sin
rediseñar hardware.

Division sugerida:

```
app/            logica de aplicacion: control, limites, maquina de estados
 |
ros/            capa micro-ROS: publishers, subscribers, servicios, executor
 |
hal/            abstraccion de hardware
 |-- motor.c        PWM, DIR e IPROPI de los DRV8874
 |-- encoder.c      unidades PCNT en cuadratura
 |-- servo.c        PCA9685 por I2C
 |-- imu.c          BNO085 por I2C
 |-- battery.c      INA226 y ACS725
 |-- can.c          TWAI mas SN65HVD230
 |
bsp/            pinout concreto de la Rev A (ver Fanout y definicion de pines)
```

**Limitacion declarada del ciclo actual**: la capa HAL se estructura con miras a facilitar el
reemplazo, pero el firmware educativo alternativo **no se implementa ni se prueba** en esta
iteracion. Queda como trabajo futuro habilitado por la arquitectura.

---

## 5. Perifericos que el firmware debe manejar

| Periferico | Driver / API de ESP-IDF | Notas |
|---|---|---|
| Encoders en cuadratura | **PCNT**, 4 unidades independientes | Decodificacion por hardware, sin carga de CPU. Es una de las razones de elegir el ESP32-S3 |
| Motores DC | LEDC o MCPWM para PWM, GPIO para DIR, ADC para IPROPI | 2 canales en la Rev A (ver nota en [[BOM y seleccion de componentes]]) |
| Servos | I2C hacia PCA9685 | 16 canales, PWM generado por el PCA9685 |
| IMU | I2C | Fusion sensorial hecha en el chip, el MCU solo lee cuaterniones |
| Bateria | I2C hacia INA226 | Voltaje, corriente y capacidad restante |
| Corriente de riel | ADC hacia ACS725 | 264 mV/A, 10 A de rango |
| Mux I2C | I2C hacia TCA9548A | Seleccion de rama antes de cada transaccion |
| CAN | **TWAI** | Transceptor SN65HVD230 |
| USB | USB-Serial-JTAG nativo | Flasheo, consola y transporte serie de micro-ROS |

---

## 6. Deteccion de stall

El DRV8874 entrega la corriente del motor por el pin **IPROPI**, sin shunt externo. El diseno
previsto es que el firmware use esa lectura para:

1. estimar la carga por motor,
2. detectar estancamiento (stall) cuando la corriente supera un umbral durante un tiempo,
3. publicar la corriente en `/corriente`,
4. exponer el umbral como servicio `/set_stall_threshold` para ajuste en caliente.

> **Bloqueante conocido.** En el esquematico publicado (borrador del 27 de agosto),
> `IPROPI` termina en una resistencia de 3.92 kOhm a GND y **no llega a ninguna entrada
> analogica del ESP32-S3**; `nFAULT` tampoco esta conectado. Con ese cableado, los puntos 1,
> 2 y 4 no se pueden implementar y `/corriente` solo podria publicar la lectura del ACS725
> del riel principal, no la corriente por motor. Hay que verificarlo contra el esquematico de
> la Revision A antes de planear el firmware de stall. Ver
> [[Fanout y definicion de pines]].

---

## 7. Estado y pendientes

| Item | Estado |
|---|---|
| micro-ROS compilando sobre ESP-IDF | por confirmar y documentar aqui |
| Estructura de nodo definida | definida en [[Arquitectura ROS 2]] |
| Publicacion y suscripcion de topicos de prueba | pendiente, es lo que separa el nivel Bueno del Excelente |
| Validacion sobre hardware real | Entrega 3, depende de la llegada de la Rev A |

Para cerrar este criterio al nivel Excelente hace falta registrar aqui:

- version de ESP-IDF y del componente micro-ROS usados,
- comando de compilacion y salida de `idf.py build` exitosa,
- salida de `ros2 topic list` y `ros2 topic echo` contra el nodo corriendo,
- repositorio donde vive el firmware.
