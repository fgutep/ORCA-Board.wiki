# Datasheets y referencias

Hojas de datos recopiladas y revisadas durante la Entrega 1. El criterio de BOM de la rubrica
exige explicitamente que los datasheets de los componentes candidatos esten recopilados y
revisados.

Ubicacion local de los archivos: `Datasheets/`

---

## 1. Procesamiento y comunicacion

| Componente | Archivo | Uso en ORCA-Board |
|---|---|---|
| ESP32-S3-WROOM-1 | `esp32-s3-wroom-1_wroom-1u_datasheet_en.pdf` | MCU principal. Pinout, strapping pins, restricciones de GPIO, PCNT, TWAI |
| SN65HVD230 | `sn65hvd230.pdf` | Transceptor CAN |
| TCA9548A | `tca9548a.pdf` | Multiplexor I2C de 8 canales |

Referencia en linea del ESP32-S3:
<https://documentation.espressif.com/esp32-s3_datasheet_en.pdf>

---

## 2. Potencia

| Componente | Archivo | Uso en ORCA-Board |
|---|---|---|
| LM5175 | `LM5175_controlador.pdf` | Controlador buck-boost sincrono de la placa de potencia |
| PSMN3R2-40YLD | `PSMN3R2-40YLD_mosfet.pdf` | Simbolo original de Q1–Q4. Desde `14a3aea` el KiCad declara BUK9Y3R5-40E, la pieza montada (marcado 93E540); ver [[Placa de potencia LM5175]] |
| TPS54331 | `TPS54331 (1).PDF` | Buck de 5 V de la placa logica |
| AMS1117 | `ds1117.pdf` | LDO de 3.3 V |
| S110FP-D | `S110FP-D_diodo.pdf` | Diodo de la etapa de potencia |
| KEMET A759 | `KEMET_A4072_A759_condensadores.pdf` | Condensadores polimericos de potencia |
| Inductor RL8 | `e_rl8_inductor.pdf` | Inductor de potencia |
| Inductor (serie) | `plei-s-a0011300640-1.pdf` | Referencia de inductor |

Referencia en linea del TPS54331:
<https://www.ti.com/product/TPS54331#tech-docs>

---

## 3. Actuacion

| Componente | Archivo | Uso en ORCA-Board |
|---|---|---|
| DRV8874 | `drv8874.pdf` | Driver de motor DC con sensado IPROPI |
| PCA9685 | `PCA9685.pdf` | Driver PWM de 16 canales para servos |

---

## 4. Sensado

| Componente | Archivo | Uso en ORCA-Board |
|---|---|---|
| BNO080 / BNO085 | `BNO080_085-Datasheet_v1.16.pdf` | IMU de 9 ejes con fusion integrada |
| INA226 | `ina226 (1).pdf` | Monitor de bateria, 0 a 36 V, ADC de 16 bits |
| ACS725 | `ACS725-Datasheet (1).pdf` | Sensor de corriente de efecto Hall, 10 A |

---

## 5. Otros

| Archivo | Contenido |
|---|---|
| `ENG_DS_1773449_4_D3.pdf` | Datasheet de componente adicional, por clasificar |

---

## 6. Notas de aplicacion

Ubicacion: `Datasheets/appnotes/`

| Archivo | Tema | Por que importa |
|---|---|---|
| `sincronos-vs-no-sincronos.pdf` | Convertidores sincronos frente a no sincronos | Sustento de la eleccion de topologia sincrona en la placa de potencia: mejor eficiencia a alta corriente, a costa de control de tiempos muertos |
| `slyt358.pdf` | Nota de aplicacion de Texas Instruments | Referencia de diseno de la etapa de potencia |

---

## 7. Documentos del proyecto

| Documento | Ubicacion |
|---|---|
| Propuesta del problema especial | `Problema_Especial_ORCA_Board.pdf` |
| BOM de la placa logica | [Google Sheets](https://docs.google.com/spreadsheets/d/1o2bpRf4tdiMUVkian9nO1NoXQ4LNSvZRDgK6svuyaUw/edit) |
| Esquematico de la placa de potencia | [assets/esquematico-potencia.pdf](assets/esquematico-potencia.pdf) |
| Layout de la placa de potencia | [assets/layout-potencia.pdf](assets/layout-potencia.pdf) |

---

## 8. Referencias externas

| Tema | Enlace |
|---|---|
| micro-ROS | <https://micro.ros.org/> |
| ESP-IDF | <https://docs.espressif.com/projects/esp-idf/> |
| JLCPCB, capacidades de fabricacion | <https://jlcpcb.com/capabilities/pcb-capabilities> |
| LCSC, catalogo de componentes | <https://www.lcsc.com/> |
