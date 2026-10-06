# Layout PCB 4 capas

**Criterio 1 de la rubrica de [[Parte 2 Layout DRC y firmware base]] (peso 25).**

Para el nivel Excelente la rubrica pide **layout optimizado para cumplimiento IPC/NTC**, por
encima de simplemente tener buenas practicas de potencia y retorno.

Herramienta: **KiCad**. Ambas placas usan el mismo stackup de 4 capas de JLCPCB.

---

## 1. Stackup

Ambas placas comparten el stackup **JLC04161H-3313**:

| Capa | Funcion | Cobre |
|---|---|---|
| L1 | Signal (top) | 1 oz |
| L2 | VCC | 0.5 oz |
| L3 | GND | 0.5 oz |
| L4 | Signal (bottom) | 1 oz |

| Parametro | Valor |
|---|---|
| Material | FR-4 |
| Espesor total | 1.6 mm |
| Acabado | HASL |
| Traza / espacio minimo | 0.2 mm |

El orden de capas **Signal / VCC / GND / Signal** pone un plano de referencia continuo
adyacente a cada capa de senal, lo que da a cada traza un camino de retorno corto y
predecible. Es la razon principal de ir a 4 capas en lugar de 2: en una placa de 2 capas el
retorno de las senales rapidas (USB, CAN, I2C) tendria que compartir cobre con el retorno de
las corrientes de motor.

---

## 2. Placa de potencia

| Parametro | Valor |
|---|---|
| Vout | 7.2 a 25 V, ajustable |
| Iout | 8 A continuos, 15 A pico |
| Capas | 4 |
| Stackup | JLC04161H-3313 |
| Controlador | TI LM5175PWP |
| Conectores | XT60 de entrada (J1) y de salida (J2) |
| Tipo de pedido | PCB desnuda |
| Responsable | Luis Angel Aristizabal |

### Vista superior

![Layout de la placa de potencia, cara superior](assets/layout-potencia-top.png)

### Vista inferior

![Layout de la placa de potencia, cara inferior](assets/layout-potencia-bottom.png)

PDF del layout: [layout-potencia.pdf](assets/layout-potencia.pdf)

### Organizacion del trazado

Leyendo el render superior, el flujo de potencia va de izquierda a derecha:

1. **J1 (XT60 de entrada)** arriba a la izquierda, con C2 (electrolitico de entrada) justo
   debajo.
2. **Q1, Q2, Q4, Q3**: los cuatro MOSFET PSMN3R2-40YLD, alineados en fila bajo el inductor.
   Q1/Q2 forman la media puente del lado buck y Q3/Q4 la del lado boost.
3. **L1**: el inductor, centrado arriba, entre ambas medias puentes. Su posicion minimiza la
   longitud del nodo conmutado SW1-SW2, que es el lazo de mayor dV/dt del sistema.
4. **R12 y C5**: snubber y sensado en la zona del nodo conmutado.
5. **J2 (XT60 de salida)** arriba a la derecha, con C19 y C20 (electroliticos de salida)
   debajo, mas R8 (la resistencia de sensado de 5 mOhm) a su lado.
6. **U1 (LM5175)**: el controlador abajo al centro, separado de la zona de conmutacion, con
   toda su red de compensacion y configuracion (R1 a R15, C1 a C18) alrededor.
7. **RV1**: trimmer a la derecha, para el ajuste de la tension de salida.
8. **D1, D2, D3**: diodos de bootstrap y proteccion.

### Buenas practicas aplicadas

- **Lazos de conmutacion cortos**: los MOSFET quedan pegados al inductor y a sus capacitores
  de desacople, de modo que el area del lazo de alta di/dt sea minima.
- **Controlador alejado del nodo conmutado**: el LM5175 y su red de compensacion ocupan la
  mitad inferior de la placa, lejos de SW1-SW2.
- **Plano de retorno solido**: la cara inferior se usa principalmente como cobre de retorno,
  con stitching de vias denso (visible como las columnas de vias en el render inferior)
  cosiendo los planos alrededor del nodo conmutado y de los conectores de potencia.
- **Entrada y salida en bordes opuestos**: evita que la corriente de salida regrese por
  encima de la corriente de entrada.
- **Vias termicas** bajo las zonas de disipacion.

---

## 3. Placa logica

![Layout de la placa de logica](assets/render-placa-logica.png)

| Parametro | Valor |
|---|---|
| Dimensiones | 85 mm x 72 mm |
| Entrada | 7.2 a 25 V, ajustable |
| Capas | 4 |
| Stackup | JLC04161H-3313 |
| MCU | ESP32-S3 |
| Conectores | USB-C, CAN, interconexion, encoders, servos, borneras de motor |
| Tipo de pedido | PCBA completa (JLCPCB) |
| Responsables | J. F. Angulo y F. Gutierrez Apraez |

### Zonas del layout

La presentacion de semana 8 identifica cuatro zonas en el detalle de la placa logica:

1. **MCU (ESP32-S3)**: con la antena del modulo en el borde de la placa y sin cobre debajo.
2. **USB-C**: conector en angulo recto al borde, con la proteccion ESD en el conector.
3. **Sensado de voltaje y corriente**: INA226 y ACS725 sobre el riel principal.
4. **Regulacion**: TPS54331D (5 V) con su inductor de 15 uH, y AMS1117-3.3 (3.3 V).

### Buenas practicas aplicadas

- **Separacion de la etapa de motor**: los DRV8874 y sus borneras de 15 A quedan agrupados,
  con el retorno de corriente de motor separado del retorno de senal.
- **Desacople junto a cada pin de alimentacion**: 10 condensadores de 100 nF X7R 0603
  repartidos entre todos los integrados.
- **Pares diferenciales**: USB (D+/D-) y CAN (CANH/CANL) ruteados como par, con longitudes
  igualadas y sin cambio de plano de referencia.
- **I2C segmentado**: el bus que sale al header de expansion pasa por el TCA9548A, de modo
  que su capacitancia no se suma al bus interno.

### Layout de referencia del TPS54331

La etapa de 5 V se trazo siguiendo el layout de referencia del fabricante para el TPS54331,
revisado en la presentacion de semana 6. Las reglas que importan ahi son:

- el lazo VIN, interruptor, diodo y capacitor de entrada debe ser lo mas pequeno posible,
- la via de retorno del capacitor de entrada va directa al plano de GND,
- la red de realimentacion se rutea lejos del nodo conmutado.

---

## 4. Pendiente para alcanzar el nivel Excelente

El descriptor Excelente de la rubrica pide **optimizacion para cumplimiento IPC/NTC**. Falta
documentar en esta wiki:

- clase IPC objetivo (IPC-2221 / IPC-2152 para ancho de traza frente a corriente y
  temperatura),
- calculo de ancho de traza para los 8 A continuos del riel de motores,
- separaciones (creepage y clearance) en la zona de 25 V,
- dimensiones finales medidas de la placa de potencia y conteo de componentes.
