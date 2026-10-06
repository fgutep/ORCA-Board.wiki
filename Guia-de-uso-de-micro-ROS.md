# Guia de uso de micro-ROS

Como instalar, compilar y correr el stack de micro-ROS que usa ORCA-Board. Esta pagina es
operativa: dice que hacer. El porque y la estructura del nodo estan en
[[Firmware base micro-ROS]], y la interfaz de topicos en [[Arquitectura ROS 2]].

---

## 1. Que es micro-ROS y para que sirve aqui

Un microcontrolador normal no puede correr ROS 2: el stack de DDS es demasiado pesado. La
solucion habitual es escribir firmware propio y, aparte, un **nodo puente** en el host que
traduzca ese protocolo a ROS 2. Eso significa mantener dos codigos que tienen que cambiar
juntos cada vez que cambia el hardware, y es exactamente el problema que motiva el proyecto.

**micro-ROS elimina el puente.** El ESP32-S3 corre un cliente ligero (Micro XRCE-DDS) que
habla con un **agente** en el host. El agente traduce a DDS de verdad, asi que desde el grafo
de ROS 2 la tarjeta aparece como un nodo mas, con sus topicos, servicios y tipos estandar.
`ros2 topic list`, `ros2 topic echo` y rviz2 funcionan sin nada adicional.

```
  ESP32-S3                         Host (PC / Jetson / Raspberry Pi)
 +------------------+            +---------------------+        +------------------+
 | sketch de Arduino|            | micro-ROS Agent     |        | resto de ROS 2   |
 | + libmicroros.a  |<==========>| (docker o apt)      |<======>| rviz2, Nav2, ... |
 | (cliente XRCE)   |  serie o   |                     |  DDS   |                  |
 +------------------+   Wi-Fi    +---------------------+        +------------------+
```

Sin el agente corriendo, la tarjeta **no aparece** en el grafo. No es un fallo del firmware:
el cliente simplemente no tiene con quien hablar.

---

## 2. Que hay instalado

Carpeta: `micro_ros_arduino/`

| Dato | Valor |
|---|---|
| Libreria | `micro_ros_arduino` |
| Version | **2.0.8-kilted** |
| Distribucion de ROS 2 | **Kilted Kaiju** (`kilted`) |
| Origen | <https://github.com/micro-ROS/micro_ros_arduino> |
| Forma de distribucion | **Precompilada**: binario estatico, no se compila desde fuente |

> **Es la libreria oficial sin modificar**, no codigo propio del equipo. Lo que esta instalado
> es la base sobre la que se escribe el nodo de ORCA-Board.

### Contenido relevante

| Ruta | Que es |
|---|---|
| `src/esp32s3/libmicroros.a` | **El binario para ESP32-S3**, 22 MB. Es el que importa para esta tarjeta |
| `src/esp32/libmicroros.a` | Variante para ESP32 clasico |
| `src/micro_ros_arduino.h` | Cabecera principal, define los transportes |
| `src/rcl/`, `src/rclc/` | API de cliente de ROS 2 |
| `src/geometry_msgs/`, `src/sensor_msgs/`, `src/std_msgs/`, `src/std_srvs/` | Cabeceras de los tipos de mensaje |
| `examples/` | 13 ejemplos listos para compilar |
| `available_ros2_types` | Lista de los tipos incluidos en el binario |
| `extras/library_generation/` | Archivos `.meta` para recompilar la libreria |

### Los tipos que ORCA-Board necesita ya estan incluidos

Verificado contra `available_ros2_types`:

| Tipo | Uso en ORCA-Board |
|---|---|
| `geometry_msgs/Twist` | `/cmd_vel` |
| `std_msgs/Float32MultiArray` | `/servo_cmd` y `/corriente` |
| `sensor_msgs/Imu` | `/imu` |
| `sensor_msgs/JointState` | `/encoders` |
| `sensor_msgs/BatteryState` | `/battery_state` |
| `std_srvs/SetBool` | `/set_stall_threshold` |

No hay que recompilar la libreria para la interfaz definida en [[Arquitectura ROS 2]].

---

## 3. Instalacion

### Lado tarjeta (Arduino IDE)

1. Instalar el **core de Arduino para ESP32** desde el gestor de tarjetas.
2. Copiar la carpeta `micro_ros_arduino` dentro de `Documents/Arduino/libraries/`,
   o usar `Sketch -> Include Library -> Add .ZIP Library...` con el zip de la release.
3. Seleccionar la tarjeta ESP32-S3 y el puerto.
4. Abrir un ejemplo de `examples/` y compilar.

> La tabla de tarjetas soportadas del README oficial menciona "ESP32 Dev Module". El ESP32-S3
> funciona porque la libreria trae su propio `libmicroros.a` en `src/esp32s3/`, pero no esta
> en la lista de tarjetas probadas oficialmente. Si aparece un error de enlazado, casi siempre
> es que el core de Arduino seleccionado no corresponde al binario.

### Lado host (agente)

La forma mas simple es Docker. La etiqueta del agente **tiene que coincidir con la
distribucion de la libreria**, en este caso `kilted`:

Transporte serie (USB-C):

```bash
docker run -it --rm -v /dev:/dev --privileged --net=host microros/micro-ros-agent:kilted serial --dev /dev/ttyACM0 -v6
```

Transporte Wi-Fi (UDP):

```bash
docker run -it --rm --net=host microros/micro-ros-agent:kilted udp4 --port 8888 -v6
```

Reemplazar `/dev/ttyACM0` por el puerto real. En Windows el agente se corre desde WSL o desde
la maquina Linux que hace de host ROS 2, no desde el Windows nativo.

---

## 4. Transportes disponibles

Definidos en `src/micro_ros_arduino.h`:

| Funcion | Transporte | Cuando usarlo |
|---|---|---|
| `set_microros_transports()` | Serie por USB | Desarrollo, bring-up y depuracion |
| `set_microros_wifi_transports(ssid, pass, agent_ip, port)` | Wi-Fi, UDP | Operacion sobre el robot, sin cable |
| `set_microros_native_ethernet_udp_transports(mac, client_ip, agent_ip, port)` | Ethernet | No aplica a ORCA-Board |

Se llama **uno solo**, al inicio de `setup()`, antes de crear el soporte.

> Consecuencia de hardware: usar Wi-Fi inhabilita **ADC2** en el ESP32-S3. Todo el sensado
> analogico debe caer en ADC1. Ver [[Fanout y definicion de pines]].

---

## 5. Estructura minima de un nodo

Todos los ejemplos siguen el mismo molde. Este es el de `micro-ros_subscriber_twist`, que es
el mas cercano a lo que necesita ORCA-Board para `/cmd_vel`:

```cpp
#include <micro_ros_arduino.h>
#include <rcl/rcl.h>
#include <rclc/rclc.h>
#include <rclc/executor.h>
#include <geometry_msgs/msg/twist.h>

rcl_subscription_t subscriber;
geometry_msgs__msg__Twist msg;
rclc_executor_t executor;
rcl_allocator_t allocator;
rclc_support_t support;
rcl_node_t node;

#define RCCHECK(fn) { rcl_ret_t rc = fn; if (rc != RCL_RET_OK) { error_loop(); } }

void subscription_callback(const void *msgin) {
  const geometry_msgs__msg__Twist *m = (const geometry_msgs__msg__Twist *)msgin;
  // aqui va la conversion a consignas de motor
}

void setup() {
  set_microros_transports();              // 1. transporte
  delay(2000);
  allocator = rcl_get_default_allocator();
  RCCHECK(rclc_support_init(&support, 0, NULL, &allocator));          // 2. soporte
  RCCHECK(rclc_node_init_default(&node, "orca_board_node", "", &support));  // 3. nodo
  RCCHECK(rclc_subscription_init_default(                             // 4. suscriptor
    &subscriber, &node,
    ROSIDL_GET_MSG_TYPE_SUPPORT(geometry_msgs, msg, Twist),
    "cmd_vel"));
  RCCHECK(rclc_executor_init(&executor, &support.context, 1, &allocator));  // 5. executor
  RCCHECK(rclc_executor_add_subscription(&executor, &subscriber, &msg,
                                         &subscription_callback, ON_NEW_DATA));
}

void loop() {
  delay(100);
  RCCHECK(rclc_executor_spin_some(&executor, RCL_MS_TO_NS(100)));
}
```

Los cinco pasos son siempre los mismos: **transporte, soporte, nodo, entidades
(publicadores, suscriptores, servicios, timers) y executor**. El `executor` hay que
dimensionarlo con el numero total de entidades: para la interfaz completa de ORCA-Board son
2 suscriptores, 4 publicadores, 1 servicio y al menos 1 timer, es decir **8**.

Para publicar se usa un `rcl_timer_t` con su callback, como en `micro-ros_publisher`.

---

## 6. Ejemplos incluidos y para que sirve cada uno

| Ejemplo | Util para |
|---|---|
| `micro-ros_publisher` | Molde de publicador con timer. Base de `/imu`, `/encoders`, `/corriente` y `/battery_state` |
| `micro-ros_subscriber` | Molde de suscriptor simple |
| `micro-ros_subscriber_twist` | **Base directa de `/cmd_vel`** |
| `micro-ros_addtwoints_service` | Molde de servicio. Base de `/set_stall_threshold` |
| `micro-ros_publisher_wifi` | Transporte Wi-Fi, para operacion sobre el robot |
| `micro-ros_reconnection_example` | Reconexion cuando el agente se cae. **Importante para un robot real** |
| `micro-ros_time_sync` | Sincronizacion de reloj con el host, necesaria para estampar `/imu` |
| `micro-ros_tf_publisher` | Publicacion de transformadas, util si mas adelante se integra con Nav2 |
| `micro-ros_types_handling` | Manejo de mensajes con arreglos dinamicos, como `Float32MultiArray` |

---

## 7. Comprobar que funciona

Con el agente corriendo y la tarjeta conectada:

```bash
ros2 node list
```

```bash
ros2 topic list
```

```bash
ros2 topic echo /imu
```

Para probar el lado de comando:

```bash
ros2 topic pub --once /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.2}, angular: {z: 0.0}}"
```

Si `ros2 node list` no muestra nada, el orden de revision es: agente corriendo, etiqueta del
agente igual a `kilted`, puerto correcto, y la tarjeta reiniciada despues de arrancar el
agente.

---

## 8. Recompilar la libreria

Solo hace falta si se necesitan tipos que no esten en `available_ros2_types`, o cambiar
parametros internos del RMW (numero maximo de publicadores, tamano de los buffers, etc.).
Esos parametros viven en los `.meta` de `extras/library_generation/`.

```bash
docker pull microros/micro_ros_static_library_builder:kilted
```

```bash
docker run -it --rm -v $(pwd):/project --env MICROROS_LIBRARY_FOLDER=extras microros/micro_ros_static_library_builder:kilted
```

Para ORCA-Board **no es necesario**: los seis tipos de la interfaz ya vienen incluidos.

---

## 9. Diferencia con lo que dice la propuesta

| | Propuesta y Entrega 2 | Lo que esta implementado |
|---|---|---|
| Framework | micro-ROS sobre **ESP-IDF** | micro-ROS sobre **Arduino core** (`micro_ros_arduino`) |
| Forma de compilacion | Desde fuente con `colcon` | Binario **precompilado** |

No es un problema: el resultado para el grafo de ROS 2 es identico, y el camino de Arduino es
mas rapido para el bring-up. Pero conviene decidir y dejar escrito cual de los dos es el
stack oficial del proyecto, porque la rubrica de la Entrega 2 habla explicitamente de
"compila micro-ROS en ESP-IDF". Si se queda Arduino, hay que actualizar esa redaccion.

La capa HAL descrita en [[Firmware base micro-ROS]] sigue aplicando igual en los dos casos.

---

## 10. Pendientes

- Publicar el **sketch propio de ORCA-Board** en el repositorio. Lo que hay hoy en disco es la
  libreria sin modificar, no el nodo.
- Registrar la version del core de Arduino para ESP32 usada.
- Dejar evidencia de ejecucion: salida de `ros2 topic list` y de un `ros2 topic echo` contra
  el nodo. Es lo que separa el nivel Bueno del Excelente en la rubrica.
- Decidir el transporte por defecto en operacion (serie o Wi-Fi) y fijarlo en el firmware.
