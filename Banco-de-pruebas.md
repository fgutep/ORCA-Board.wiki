# Banco de pruebas

**Criterio 3 de la rubrica de [[Parte 3 Verificacion Revision A]] (peso 20).**

Niveles de la rubrica: inexistente (insuficiente), planteado pero no ejecutado (aceptable),
**ejecutado en subsistemas clave** (bueno), **metodologia reproducible con resultados registrados**
(excelente).

El banco se organizo por subsistema y no en big-bang (mitigacion R5 de [[Riesgos y contingencias]]).
Cada banco tiene su firmware o script en el repositorio, su procedimiento y sus resultados.

---

## 1. Resumen

| Banco | Herramienta | Que verifica | Resultado | Fuente |
|---|---|---|---|---|
| Autoprueba de perifericos | [`orca_selftest`][selftest] | I2C de placa, INA226, PCA9685, TCA9548A, ACS725 y CAN | ✅ **8 PASS, 0 FAIL** por USB y por Wi-Fi (10-nov) | [09][d09] |
| Telemetria de potencia | [`wifi_telemetry`][wifi] + [`orca_monitor.py`][mon] | Vbus, Isens, reinicios y brownouts durante el barrido de VBUS | ✅ VBUS de 8 a 22 V, 0 brownouts | [08][d08] |
| Banco de motores | [`orca_motor_bench`][bench] + [`plot_runs.py`][plot] | DRV8874 U5/U6: barridos, escalon, inversion, soak, dos canales | ✅ Motor N20 y motor Faulhaber a 12 V (20-nov, Placa 2) | [10][d10], [11][d11] |
| Servos con carga real | [`orca_gesture_arm`][arm] | PCA9685 con los 4 servos del brazo por gestos | ✅ Homing y pick & place hasta 90 °/s a 9 V (24-nov) | [examples][ex] |
| Banco de carga de potencia | [`carga.py`][carga] (DL3021 + EA PS 10060-170) | LM5175: regulacion, eficiencia, transitorios, termica | ✅ R01–R22, hasta 198.7 W (23 y 24-nov) | [[Pruebas de carga de la placa de potencia]] |
| Protocolo de bring-up de potencia | [`02_protocolo_bringup.md`][p02] | Etapas 0 a 7 con criterios de paso y de parada | ✅ Placa 2 etapas 0, 1 y 4; Placa 1 diagnosticada | [pot-dbg] |
| Nodo micro-ROS | [`orca_micro_ros`][fw] | Topicos, parametros, seguridad, CAN | ✅ 26-nov | [[Funcionamiento en micro-ROS]] |

---

## 2. Autoprueba (`orca_selftest`)

Cada 5 s corre todas las pruebas y publica el informe por USB (115200) y por Wi-Fi
(AP `ORCA-Board`, `http://192.168.4.1/`, tambien `/status.json` y `/report.txt`).

Resultado al flashear ([09][d09]):

```
dispositivos: 0x40 0x41 0x70 (esperado 0x40 0x41 0x70)
[PASS] INA226 en 0x40: ID 0x5449 (esperado 0x5449) | Vbus = 0.000 V
[PASS] INA226 escritura/lectura de config: 0x4127
[PASS] PCA9685 en 0x41: MODE1 = 0x11 (0x11 al encender = SLEEP + ALLCALL)
[PASS] PCA9685 escritura/lectura LED0_ON_L: escrito 0x5A, leido 0x5A
[PASS] PCA9685 LED All Call en 0x70
[PASS] TCA9548A en 0x70: control escrito 0x01, leido 0x01
[PASS] VIOUT = 318 mV -> I = -0.001 A (cero calibrado 319 mV, max 0.039 A)
[PASS] eco recibido | estado RUNNING, TEC 0, REC 0, errores de bus 0
===== RESUMEN: 8 PASS, 0 FAIL =====
```

**Como reproducirla:**

```bash
FQBN="esp32:esp32:esp32s3:USBMode=hwcdc,CDCOnBoot=cdc,UploadMode=default,FlashMode=qio,FlashSize=4M,PartitionScheme=default,PSRAM=disabled"
arduino-cli compile -b "$FQBN" Hardware/physical_debug/orca_selftest
arduino-cli upload  -b "$FQBN" -p /dev/ttyACM0 Hardware/physical_debug/orca_selftest
```

Con el BNO085 montado, poner `BNO085_MOUNTED = true` en el sketch para que la prueba del IMU entre al
resumen ([09][d09]).

---

## 3. Banco de motores (`orca_motor_bench`)

Firmware PlatformIO que maneja U5/U6 con rampa, limite de corriente (`ilim`, HALT enclavado) y
deadman, desde un panel web. Mide la corriente de alimentacion de VM con el ACS725 (IO9) y registra
un CSV a 10 Hz ([10][d10]).

| Ensayo (20-nov, VM = 12 V desde la Placa 2) | Resultado ([11][d11]) |
|---|---|
| N20 libre, M2, `sweep` 20–100 % | I_motor ≈ 0.17 A constante, asimetria ≤ 4 % |
| Faulhaber libre, M2 | Maximo 0.257 A a 60 %, 0.110 A a 100 % (rizado de PWM con PMODE = GND) |
| Faulhaber bloqueado, M2 (2 ensayos) | Hasta 1.373 A sostenidos y 2.280 A de pico (10 ms) |
| Faulhaber en M1 y M2, ambos al 100 % | Pico de 4.246 A sin HALT por `ilim` |

Motores usados: N20 con reductora (referencia exacta no disponible); Faulhaber, indicado por el equipo como M124 (referencia exacta no disponible).

![Corriente de VM contra duty][curvas]

**Como reproducirlo:** `pio run -t upload` en `Hardware/physical_debug/orca_motor_bench/`, conectarse
al AP `ORCA-Board`, abrir `http://192.168.4.1/`, correr la secuencia `full` y descargar el CSV. Las
graficas se regeneran con `plot_runs.py` ([11][d11], seccion "Regenerar las graficas").

---

## 4. Banco de carga de la placa de potencia (`carga.py`)

Carga Rigol DL3021 y fuente EA PS 10060-170 controladas por `carga.py`. Cada corrida deja `.csv`
(20 Hz), `.md` y `.png` en `logs/`, y recibe un ID `R##` con veredicto en el registro. Detalle,
resultados y fotos termicas en [[Pruebas de carga de la placa de potencia]].

```bash
pip install pyvisa pyvisa-py pyserial pandas matplotlib
python carga.py --vin 12 cc 2.5 --t 60
python carga.py --vin 12 --imax 10 plan --vins 9 12 16.8
python carga.py report logs/<archivo>.csv
```

---

## 5. Equipos usados

| Equipo | Uso |
|---|---|
| Fuente de laboratorio con limite de corriente | VBUS y VM de la placa de control |
| EA PS 10060-170 | Entrada de la placa de potencia |
| Rigol DL3021 | Carga electronica |
| Osciloscopio TDS1012B | SW1/SW2 de la placa de potencia, rizado |
| Camara termica Keysight U5855A | Termografia de ambas placas |

Fuentes: [`01_diagnostico_placa1.md`][p01], [`pruebas_carga/README.md`][carga-readme].

[selftest]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/orca_selftest/orca_selftest.ino
[wifi]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/wifi_telemetry/wifi_telemetry.ino
[mon]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/wifi_telemetry/orca_monitor.py
[bench]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/orca_motor_bench/src/main.cpp
[plot]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/orca_motor_bench/plot_runs.py
[arm]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/examples/orca_gesture_arm/orca_gesture_arm.ino
[ex]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/examples/README.md
[carga]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware-Potencia/pruebas_carga/carga.py
[carga-readme]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware-Potencia/pruebas_carga/README.md
[fw]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/firmware/orca_micro_ros/README.md
[d08]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/08_telemetria_wifi.md
[d09]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/09_autoprueba.md
[d10]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/10_banco_motores.md
[d11]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/11_ensayo_motores_N20_Faulhaber.md
[p01]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware-Potencia/physical_debug/01_diagnostico_placa1.md
[p02]: https://github.com/fgutep/ORCA-Board/blob/f16467104bf1d58d64501bef024676ff70e74231/Hardware-Potencia/physical_debug/02_protocolo_bringup.md
[pot-dbg]: https://github.com/fgutep/ORCA-Board/blob/4bdcc963c6be39283b8cc23248df4234750d27cf/Hardware-Potencia/physical_debug/README.md
[curvas]: https://raw.githubusercontent.com/fgutep/ORCA-Board/f16467104bf1d58d64501bef024676ff70e74231/Hardware/physical_debug/ensayos_motores/2026-11-20/graficas/curvas_corriente_duty.png
