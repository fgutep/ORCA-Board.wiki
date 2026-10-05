# Parte 1: Arquitectura y esquematico

**Entrega 1 del problema especial. Cierre de la semana 4, entregada el lunes 31 de agosto.**
Presentada en [[la presentacion de semana 4|Presentaciones]].

Esta entrega cierra la arquitectura general del sistema y la lista de materiales, y produce
el primer trazado del esquematico junto con su revision de restricciones de diseno
(Design Constraints Check, DCC).

## Que se pedia

El alcance definido en la propuesta para esta entrega es:

1. **Lista de materiales preliminar** con los niveles de potencia definidos por subsistema
   (drivers de motor, servos, IMU, monitoreo de bateria) y con las hojas de datos de los
   componentes candidatos recopiladas y revisadas.
2. **Diagrama de bloques** que muestre la interconexion entre microcontrolador, etapas de
   potencia, sensores e interfaces de comunicacion.
3. **Esquematico borrador** derivado del diagrama de bloques, que sirva de base para las
   iteraciones siguientes y que cierre decisiones antes abiertas (modelo exacto del driver
   de motor, del sensor de orientacion, etc.).
4. **Revision de alta frecuencia y aislamiento**, enfocada en integridad de senal en I2C,
   SPI y CAN, y en la separacion entre la etapa de potencia y la de control.
5. **Modularidad y tamano de board**: que elementos quedan facilmente reemplazables ante
   falla o iteracion futura, y estimado del tamano fisico de la tarjeta.

## Paginas de esta parte

Una pagina por criterio de la rubrica:

| Criterio de rubrica | Peso | Pagina |
|---|---|---|
| BOM y seleccion de componentes | 25 | [[BOM y seleccion de componentes]] |
| Diagrama de bloques y arquitectura | 25 | [[Diagrama de bloques y arquitectura]] |
| Esquematico borrador | 30 | [[Esquematico borrador]] |
| Modularidad y definicion de board | 20 | [[Modularidad y definición de board]] |

El detalle de los descriptores de nivel esta en [[Rubricas de evaluacion]].

## Rubrica propuesta, Entrega 1

Escala de 4 niveles sobre 100 puntos. Los pesos reflejan que el riesgo del proyecto se
concentra en las fases tempranas.

| Criterio | Peso | Insuficiente (0 a 59) | Aceptable (60 a 74) | Bueno (75 a 89) | Excelente (90 a 100) |
|---|---|---|---|---|---|
| BOM y seleccion de componentes | 25 | Lista incompleta, sin justificacion de potencia | BOM completa pero sin criterios claros | BOM justificada con niveles de potencia | BOM con alternativas, disponibilidad y margenes verificados |
| Diagrama de bloques y arquitectura | 25 | Ausente o inconsistente con la propuesta | Bloques principales presentes | Bloques mas interfaces (I2C, SPI, CAN) definidos | Arquitectura trazable a requerimientos, con riesgos identificados |
| Esquematico borrador | 30 | Incompleto o con errores de conexion graves | Cubre subsistemas principales | Cubre subsistemas principales y aislamiento de potencia | Completo, con revision de alta frecuencia y aislamiento de potencia |
| Modularidad y definicion de board | 20 | No considerada | Mencionada sin criterio | Elementos reemplazables identificados, tamano estimado | Estrategia de modularidad clara mas restricciones mecanicas |

> Nota de la propuesta: la rubrica es una propuesta del equipo, pensada como punto de
> partida. Criterios, pesos y descriptores estan sujetos a ajuste una vez se validen
> formalmente.

## Resultado de la entrega

Lo que efectivamente se cerro en esta fase:

- **MCU**: ESP32-S3 (modulo WROOM-1-N4), por soporte oficial de micro-ROS, Wi-Fi y BLE
  nativos y periferico PCNT con 4 unidades para encoders en cuadratura por hardware.
- **Drivers de motor**: DRV8874, puente H completo con sensado de corriente integrado
  (pin IPROPI), rango 4.5 a 37 V.
- **Etapa de potencia**: dos topologias distintas, TPS54331D (buck fijo a 5 V para logica)
  y LM5175 (buck-boost variable 7.2 a 25 V para motores).
- **Servos**: PCA9685, 16 canales por I2C.
- **Monitoreo de bateria**: INA226, rango 0 a 36 V, ADC de 16 bits.
- **Bus CAN**: TWAI interno del ESP32-S3 mas transceptor SN65HVD230.
- **Decision de particion**: el sistema se parte en dos placas (potencia y logica). Ver
  [[Modularidad y definición de board]].

## Pendientes que se arrastraron a la Parte 2

- **Sensor de orientacion: resuelto.** La Revision A monta el footprint de la breakout
  **Adafruit BNO08x**, es decir **BNO085**. La mencion a BNO055 en la BOM de semana 6 y en
  la nota TODO del esquematico quedo desactualizada. Ver
  [[BOM y seleccion de componentes]].
- **Numero final de canales de motor: abierto.** La propuesta describe **4x DRV8874**; la
  Revision A monta **2x DRV8874** (U5 y U6).
