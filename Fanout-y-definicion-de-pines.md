# Fanout y definicion de pines

**Criterio 4 de la rubrica de [[Parte 2 Layout DRC y firmware base]] (peso 15).**

Niveles de la rubrica: sin asignacion (insuficiente), asignacion parcial (aceptable),
**fanout completo y coherente con el esquematico** (bueno), **fanout validado contra
perifericos: UART, CAN, I2C** (excelente).

Fuente: hoja de MCU del esquematico de KiCad de la Revision A (U2, ESP32-S3-WROOM-1).

![Hoja de MCU del esquematico](assets/esquematico-mcu.png)

---

## 1. Que es el fanout en este proyecto

La propuesta lo define como **la asignacion concreta de cada periferico (encoders, I2C, SPI,
UART, CAN) a un pin fisico del microcontrolador**, de forma coherente con el esquematico ya
cerrado.

No es una tarea de layout: es el contrato entre el esquematico y el firmware. Si el fanout
cambia despues de fabricar, el firmware se corrige; si el firmware asume un pin que el
esquematico no conecta, la placa no funciona y no hay rework posible en pines internos del
modulo.

---

## 2. Tabla de fanout de la Revision A

Pines segun el esquematico. La columna "Pin" es el numero de pin fisico del modulo
ESP32-S3-WROOM-1.

### Control y arranque

| Senal | GPIO | Pin | Destino | Notas |
|---|---|---|---|---|
| RESET | EN | 3 | SW1 `RESET1` | Pull-up R1 de 10k, filtro C3 de 0.1 uF |
| BOOT | IO0 | 27 | SW2 `BOOT` | Filtro C4 de 0.1 uF. Strapping pin |

### Buses

| Senal | GPIO | Pin | Red del esquematico | Notas |
|---|---|---|---|---|
| I2C on-board, reloj | IO17 | 10 | `OB_I2C_SCL` | Pull-up R2 de 10k a +3V3 |
| I2C on-board, datos | IO18 | 11 | `OB_I2C_SDA` | Pull-up R3 de 10k a +3V3 |
| I2C externo, reloj | IO38 | 31 | `EXT_I2C_SCL` | Pull-up R7 de 10k a +3V3 |
| I2C externo, datos | IO39 | 32 | `EXT_I2C_SDA` | Pull-up R8 de 10k a +3V3 |
| I2C externo, reset | IO40 | 33 | `EXT_I2C_RST` | `RESET` del multiplexor TCA9548A |
| Habilitacion del mux | IO41 | 34 | `mux_s_en` | Senal de habilitacion del banco de canales I2C |
| CAN, transmision | IO6 | 6 | `CAN_TX` | Hacia SN65HVD230 |
| CAN, recepcion | IO7 | 7 | `CAN_RX` | Hacia SN65HVD230 |
| UART 1, transmision | IO47 | 24 | `UART_1_Tx` | Hacia J5, `Conn_01x02_Socket` |
| UART 1, recepcion | IO48 | 25 | `UART_1_Rx` | Hacia J5 |
| USB, D- | IO19 | 13 | `USB_N` | USB nativo. Fijo por el SoC |
| USB, D+ | IO20 | 14 | `USB_P` | USB nativo. Fijo por el SoC |

> **Dos buses I2C independientes por hardware**, no uno multiplexado. `OB_I2C` es el bus
> interno de la tarjeta y `EXT_I2C` el que sale a expansion, cada uno con su propio par de
> pull-ups de 10k. Eso significa que una tarjeta hija no puede colgar el bus interno ni
> aunque sature el suyo.

### Actuacion (drivers de motor)

| Senal | GPIO | Pin | Red del esquematico | Pin real del DRV8874 |
|---|---|---|---|---|
| Motor 1, entrada 1 | IO16 | 9 | `DRV1_IN1` | `EN/IN1` |
| Motor 1, entrada 2 | IO15 | 8 | `DRV1_IN2` | `PH/IN2` |
| Motor 1, sleep | IO14 | 22 | `DRV1_PMode` | **`NSLEEP`** |
| Motor 2, entrada 1 | IO12 | 20 | `DRV2_IN1` | `EN/IN1` |
| Motor 2, entrada 2 | IO13 | 21 | `DRV2_IN2` | `PH/IN2` |
| Motor 2, sleep | IO11 | 19 | `DRV2_PMode` | **`NSLEEP`** |

> **Cuidado con el nombre.** La red se llama `DRVx_PMode`, pero dentro de la hoja
> `Driver.kicad_sch` ese pin jerarquico es `nSleep` y va al pin `NSLEEP` del DRV8874. El pin
> `PMODE` real esta atado a GND, igual que `IMODE`, y `VREF` a +3V3. Es decir, el MCU no
> selecciona el modo de control: lo unico que controla por esa linea es dormir y despertar el
> driver. Conviene renombrar la red antes de que el firmware la use.

### Senales del driver que NO llegan al MCU

| Senal | Donde termina | Consecuencia |
|---|---|---|
| `IPROPI` | R9 de 3.92 kOhm a GND, dentro de la hoja del driver | **No hay realimentacion de corriente por motor.** La deteccion de stall y el topico `/corriente` no se pueden implementar con el hardware de esta version |
| `nFAULT` | Pin jerarquico `nFaultD` sin conectar en la hoja raiz | El MCU no se entera de sobrecorriente, sobretemperatura ni falla del driver |

Ambas estan pendientes de confirmar contra el esquematico de la Revision A, porque el export
publicado es el borrador del 27 de agosto. Ver [[Esquematico borrador]].

### Sensado

| Senal | GPIO | Pin | Red del esquematico | Notas |
|---|---|---|---|---|
| Corriente | IO9 | 17 | `SensCurrent_IN` | Entrada analogica. **IO9 es ADC1_CH8**, correcto para usarse con Wi-Fi activo |

---

## 3. Pines libres de la Revision A

Pines del modulo que quedan sin conectar en la hoja de MCU (marcados con circulo de no
conexion en el esquematico):

| GPIO | Pin | Observacion |
|---|---|---|
| IO1 | 39 | Libre. ADC1_CH0 |
| IO2 | 38 | Libre. ADC1_CH1 |
| IO3 | 15 | Libre. ADC1_CH2. **Strapping pin** (JTAG source select) |
| IO4 | 4 | Libre. ADC1_CH3 |
| IO5 | 5 | Libre. ADC1_CH4 |
| IO8 | 12 | Libre. ADC1_CH7 |
| IO10 | 18 | Libre. ADC1_CH9 |
| IO21 | 23 | Libre. Digital |
| IO35 | 28 | Marcado **PSRAM** en el simbolo. Evitar |
| IO36 | 29 | Marcado **PSRAM** en el simbolo. Evitar |
| IO37 | 30 | Marcado **PSRAM** en el simbolo. Evitar |
| IO42 | 35 | Libre. Digital |
| IO45 | 26 | Libre. **Strapping pin** (VDD_SPI) |
| IO46 | 16 | Libre. **Strapping pin**. Solo entrada en algunos modos |
| TXD0 (IO43) | 37 | Libre. UART0 de consola |
| RXD0 (IO44) | 36 | Libre. UART0 de consola |

Hay **7 GPIO completamente libres y sin restriccion** (IO1, IO2, IO4, IO5, IO8, IO10, IO21),
mas IO42, mas los dos de UART0. Los marcados como strapping o PSRAM conviene no usarlos para
funciones criticas.

> Esos 7 pines libres **no alcanzan** para lo que falta: 8 lineas de encoder en cuadratura,
> 2 de `IPROPI`, 2 de `nFAULT`, el `OE` del PCA9685, el `ALERT` del INA226 y el SPI del header
> de expansion suman mas de 15 senales. Si todas esas funciones deben existir, el presupuesto
> de pines de la Revision A no da y hay que decidir cuales se sacrifican, cuales pasan por el
> mux I2C y cuales esperan a una Revision B.

---

## 4. Restricciones del ESP32-S3-WROOM-1

| Restriccion | Efecto sobre el fanout |
|---|---|
| **Strapping pins** (IO0, IO3, IO45, IO46) | Determinan el modo de arranque. IO0 ya esta ocupado por el pulsador BOOT. IO3, IO45 e IO46 quedan libres pero no deberian forzarse a un nivel fijo |
| **IO19 y IO20** | USB nativo (D- y D+). Reservados |
| **IO26 a IO32** | SPI flash interna del modulo. No disponibles en el simbolo |
| **IO35, IO36, IO37** | PSRAM en variantes octal. El simbolo los marca, conviene evitarlos |
| **ADC2** | Deja de funcionar con Wi-Fi activo. Todo el sensado analogico debe ir en **ADC1** |
| **PCNT** | 4 unidades independientes, asignables por la matriz GPIO |
| **TWAI (CAN)** | TX y RX asignables por la matriz GPIO. Asignados a IO6 e IO7 |

`SensCurrent_IN` esta en IO9, que pertenece a **ADC1**. Correcto: el Wi-Fi se usa como
transporte de micro-ROS y eso inhabilitaria ADC2.

---

## 5. Direcciones I2C

| Dispositivo | Direccion por defecto | Bus |
|---|---|---|
| TCA9548A (U4) | 0x70, configurable 0x70 a 0x77 | por confirmar |
| PCA9685 (U9) | 0x40, configurable | por confirmar |
| INA226 | 0x40 a 0x4F, configurable por A0 y A1 | por confirmar |
| BNO08x (modulo) | 0x4A o 0x4B | por confirmar |

> **Colision potencial**: el PCA9685 y el INA226 comparten 0x40 por defecto. Hay que
> documentar que resistencias de direccion se montan, o en que rama del TCA9548A queda cada
> uno.

---

## 6. Lo que falta por definir

Las siguientes senales **no aparecen en la hoja de MCU** del esquematico. Pueden estar en
otras hojas, ir a un header de GPIO general, o no estar conectadas en la Revision A:

| Senal | Estado en el borrador del 27-ago |
|---|---|
| Encoders (4 canales, 8 lineas A y B hacia PCNT) | **sin asignar**, no aparecen en ninguna hoja |
| `IPROPI` de los DRV8874 | **no llega al MCU**, termina en R9 a GND |
| `nFAULT` de los DRV8874 | **no llega al MCU**, pin jerarquico sin conectar |
| `nSLEEP` de los DRV8874 | asignado, pero bajo el nombre de red `DRVx_PMode` |
| PCA9685 completo (servos, incluido `OE`) | **no esta en el esquematico**. El TODO de la hoja raiz lo marca sin hacer |
| INA226 y su `ALERT` | **no estan en el esquematico**, aunque si en la BOM |
| ACS725 | **no esta en el esquematico**, aunque si en la BOM. `SensCurrent_IN` (IO9) es la red que lo esperaria |
| `INT`, `RST`, `PS0`, `PS1` y `ADR` de la IMU | marcados como no conectados en la hoja raiz. La IMU queda solo por I2C, sin interrupcion |
| LED de estado | D1, conectado al riel de 3.3 V a traves de R6 de 680 Ohm. **No es controlable por el MCU**, solo indica que hay 3.3 V |
| SPI del header de expansion | sin asignar |
| Salidas del mux I2C | `I2C_SDA_CH0` a `CH4` y `I2C_SCL_CH0` a `CH4` existen como redes; el TODO pide conectarlas a headers |

Ver la seccion de preguntas abiertas al final de esta pagina.

---

## 7. Conectores de la placa

Designadores leidos del render 3D de la Revision A:

| Designador | Tipo | Uso probable |
|---|---|---|
| J5 | `Conn_01x02_Socket` | UART 1 (Tx y Rx) |
| J6, J7, J8, J9, J10 | Header 1x3P, 2.54 mm | 5 salidas, por confirmar si son servos |
| J14, J15, J16, J17 | JST B4B-EH-A 1x4P | 4 conectores, por confirmar si son encoders |
| J19, J20 | XT60 | Entrada y salida de potencia |
| 2x bornera verde | WJ127 5.0 mm | Salidas de motor |

> El PCA9685 tiene 16 canales, pero solo hay **5 headers de 3 pines** en la placa. Hay que
> documentar si los 11 canales restantes salen por el header de expansion o si simplemente
> no se rutearon en la Revision A.

---

## 8. Validacion del fanout

Para el nivel Excelente la rubrica pide fanout **validado contra perifericos (UART, CAN,
I2C)**. Plan:

| Bus | Como se valida | Cuando |
|---|---|---|
| I2C on-board | Barrido de direcciones en IO17 e IO18, confirmando TCA9548A, PCA9685, INA226 e IMU | Entrega 3, bring-up |
| I2C externo | Barrido en IO38 e IO39, con un dispositivo de prueba en el header | Entrega 3 |
| CAN | Loopback del TWAI en IO6 e IO7, luego trama real contra un nodo externo | Entrega 3 |
| UART 1 | Eco por J5 en IO47 e IO48 | Entrega 3 |
| ADC1 | Lectura de `SensCurrent_IN` en IO9 con carga conocida, contrastada con pinza amperimetrica | Entrega 3 |
| PCNT | Pendiente de asignar pines | Entrega 3 |

Antes de recibir la placa, la validacion posible es **de escritorio**: confirmar pin por pin
que esta tabla coincide con la netlist exportada de KiCad.

---

## 9. Fuente de verdad

El esquematico de KiCad es la fuente de verdad del fanout. Esta tabla es su copia legible, y
debe actualizarse cada vez que el esquematico cambie. El firmware consume esta asignacion a
traves de la capa `bsp/` descrita en [[Firmware base micro-ROS]].
