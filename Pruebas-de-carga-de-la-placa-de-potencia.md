# Pruebas de carga de la placa de potencia

Caracterizacion con carga del buck-boost LM5175 ([[Placa de potencia LM5175]]), Placa 2, los dias
**23 y 24 de noviembre de 2026**. Es la evidencia de banco del criterio de verificacion electrica de
[[Parte 3 Verificacion Revision A]].

Fuente de todos los datos: [`pruebas_carga/registro.md`][reg] (veredicto por corrida) y los logs
crudos de [`pruebas_carga/logs/`][logs]. Corte del repositorio: `dfe509c`.

---

## 1. Montaje

| | |
|---|---|
| Carga electronica | **Rigol DL3021** por USB |
| Fuente | **EA PS 10060-170** |
| Control | [`carga.py`][carga-py] (pyvisa), muestreo a 20 Hz. Uso en [`pruebas_carga/README.md`][carga-readme] |
| Camara termica | Keysight U5855A, e = 0.97 (solo el 24-nov) |
| Medicion | Vout en los terminales de la carga, Vin e Iin en los de la fuente (Iin con resolucion de 0.1 A) |
| Codificacion de archivos | [`CODIGOS.md`][codigos] |

Como reproducir una corrida (ejemplos tomados del registro):

```bash
python carga.py --vin 12 steps 0.5 1 1.5 2 2.5 3 3.5 4 4.5 5 --dwell 30         # R08, pasos de 0.5 A
python carga.py --vin 9 plan --etapas D --soak 600                              # R16, soak termico
python carga.py --vin 18 --imax 8 --pmax 200 steps 2 4 6 7 7.5 8 --dwell 10     # R22, 200 W
python carga.py report logs/<archivo>.csv                                       # regenerar tabla y grafica
```

---

## 2. Resultados por corrida

Veredictos tal como estan en el [registro][reg]. Se resumen las corridas validas o parciales con
datos utiles.

| ID | Fecha | Vin | Vout | Rango de carga | Resultado | Eficiencia |
|---|---|---|---|---|---|---|
| R01 | 23-nov | 12 V | 12 V | 0.5 A | PARCIAL, prueba de humo | no fiable a 6 W |
| R03 | 23-nov | 12 V | 12 V | hasta 1.25 A (15 W) | PARCIAL | ≈ 89 % a 15 W |
| R08 | 24-nov | 12 V | 12 V | 0.5 a 4.5 A (6 a 54 W) | **VALIDA hasta 4.5 A** | 71.5 % (6 W) a 92.3 % (30 W) |
| R09 | 24-nov | 16 V (buck) | 12 V | 3 a 5 A | **VALIDA** | 89.6 % (36 W) a 90.7 % (59.5 W) |
| R10 | 24-nov | 9 V (boost) | 12 V | 3 a 5 A | **VALIDA** | 90.4 % (36 W) a 87.0 % (59.5 W) |
| R11 | 24-nov | 20 V (buck) | 12 V | 3 a 5 A | **VALIDA** | ≈ 90.1 % a 59.5 W |
| R12–R15 | 24-nov | 10.5 / 11 / 13 / 14 V | 12 V | 4 a 5 A | **VALIDAS** | 89.5 a 92.0 % |
| R16 | 24-nov | 9 V (boost) | 12 V | 5 A, 10 min | **VALIDA**, soak termico | ≈ 87.0 % constante |
| R17 | 24-nov | 25.2 V (buck) | 7.2 V | 1 a 5 A | **VALIDA**, esquina 4 | 82.4 % a 35.3 W |
| R18 | 24-nov | 6 V (boost) | 7.2 V | 1 a 5 A | **VALIDA hasta 4 A**, esquina 1 | 85.4 a 88.2 %; ≈ 82.9 % a 5 A |
| R19, R20 | 24-nov | 22.2 V | 25 V | 1 a 2.75 A | **VALIDA hasta 2.75 A**, esquina 3 | 91.1 % a 68.7 W |
| R21 | 24-nov | 18 V (boost) | 25 V | 1 a 7 A | **VALIDA hasta 174.4 W** | 91.2 % a 124.8 W |
| R22 | 24-nov | 18 V (boost) | 25 V | 2 a 7.98 A | **VALIDA hasta 198.7 W** | ≈ 87.6 % a 198.7 W |

Puntos destacados ([registro][reg]):

- **Maxima potencia entregada: 198.7 W** (R22): Vout 24.897 V, Iin 12.6 A, ≈ 28 W de perdidas.
- **Regulacion de carga:** 0.95 % entre 0.5 y 4.5 A a 12 V (R08); −0.5 % de 1 a 7.98 A a 25 V (R21, R22).
- **Soak de 10 min a 59.5 W** (R16): Vout 11.896 → 11.905 V, sin deriva electrica por temperatura.
- **Las cuatro esquinas de diseno** quedaron caracterizadas: 6 → 7.2 V (R18), 12 → 12 V (R08),
  22.2 → 25 V (R19, R20) y 25.2 → 7.2 V (R17). Comparacion con la simulacion de 4 esquinas en el
  [README del repositorio][readme-sim].

Las corridas R02, R05 y R07 tienen veredicto DESCARTADA en el registro (perdida de la DL3021 por USB
o placa sin arrancar) y no se usan.

---

## 3. Zona de transicion buck-boost

El barrido de Vin a Vout = 12 V (R08–R15) muestra que la placa entrega 5 A con Vin = 9, 10.5, 11,
13, 14, 16 y 20 V. El corte aparece solo cuando **Vout/Vin esta entre ≈ 1.0 y 1.2**, es decir, en la
zona de transicion donde conmutan las dos medias puentes ([`04_falla_placa2_y_mejoras.md`][p04]):

| Punto | Comportamiento |
|---|---|
| 12 → 12 V | Corta a ≈ 4.8 A (58 W) |
| 22.2 → 25 V | Corta entre 2.75 y 3 A (≈ 70 W), con escalones de 1 A o de 0.25 A |
| 6 → 7.2 V | Sostiene 5 A durante 12 s y luego corta |
| Buck (16, 20, 25.2 V) y boost claro (9 → 12, 10.5 → 12, 18 → 25 V) | Sin cortes |

Causas descartadas en el registro: resistencia de cables, R8 (puente de 0 Ω), valor de R12 (5 mΩ) y
saturacion del inductor (sostiene 7.6 A en boost). Causa probable: sensado de corriente o compensacion
de pendiente en la transicion (C6 = 270 pF frente a ≈ 376 pF del *dead-beat*). Las correcciones P6
y P17 estan en [[Decision Rev A B]].

---

## 4. Limite termico

| Condicion | T max | Componente | Foto |
|---|---|---|---|
| R16, 59.5 W, minuto ~1 | ≈ 55 °C | — | [ver][f1] |
| R16, 59.5 W, final del soak | **71.0 °C** (ambiente 20 °C, ≈ 8.9 W de perdidas) | MOSFET del lado de Vout (Q3/Q4) | [ver][f2] |
| R22, rampa a 200 W, antes del pico | **142.1 °C** y subiendo | Q3/Q4 | [ver][f3] |
| R22, pico visto en pantalla | **180 °C** (corte manual de la alimentacion) | Q3/Q4 | — |

Sin disipador ni aire forzado, la **potencia continua practica de la Rev A ronda los 120 W**
(P18 en [`04_falla_placa2_y_mejoras.md`][p04]). Por encima de eso la placa entrega potencia en
regimen transitorio: 198.7 W durante 4.3 s en R22.

| Soak a 59.5 W, final (71 °C) | Rampa a 200 W (142 °C) |
|---|---|
| ![R16, 71 °C][f2] | ![R22, 142 °C][f3] |

---

## 5. Observaciones registradas

- **Falla transitoria de EN del 23-nov** (R03–R06): el pin EN del LM5175 hundia ≈ 90 µA con energia.
  La placa volvio a funcionar el 24-nov sin intervencion. Detalle en [`04_falla_placa2_y_mejoras.md`][p04].
- **Rizado de salida:** ≈ 300 mV pico a pico con cualquier Vin del rango ([registro][reg]).
- **Regla de procedimiento adoptada:** `--max-abortos 0` por defecto en `carga.py`, para no
  re-energizar una placa que se apago.

## Proximos pasos

- Repetir el barrido de la zona de transicion tras probar P6/P17 en la Placa 2.
- Soak de 10 min a 120 W con foto termica tras la mejora termica P18.
- Anotar las condiciones de medida del rizado (punto, sonda, ancho de banda).

[reg]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/Hardware-Potencia/pruebas_carga/registro.md
[logs]: https://github.com/fgutep/ORCA-Board/tree/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/Hardware-Potencia/pruebas_carga/logs
[carga-py]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/Hardware-Potencia/pruebas_carga/carga.py
[carga-readme]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/Hardware-Potencia/pruebas_carga/README.md
[codigos]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/Hardware-Potencia/pruebas_carga/CODIGOS.md
[p04]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/Hardware-Potencia/physical_debug/04_falla_placa2_y_mejoras.md
[readme-sim]: https://github.com/fgutep/ORCA-Board/blob/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/README.md#simulación-de-la-etapa-de-potencia
[f1]: https://raw.githubusercontent.com/fgutep/ORCA-Board/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/Hardware-Potencia/pruebas_carga/fotos_termicas/20261124_1802_R16_soak_min1.png
[f2]: https://raw.githubusercontent.com/fgutep/ORCA-Board/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/Hardware-Potencia/pruebas_carga/fotos_termicas/20261124_1808_R16_soak_71C.png
[f3]: https://raw.githubusercontent.com/fgutep/ORCA-Board/dfe509c9ac104e451487e4ffe2b012f5739a9ba6/Hardware-Potencia/pruebas_carga/fotos_termicas/20261124_1837_R22_200W_142C.png
