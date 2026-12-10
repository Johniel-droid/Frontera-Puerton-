# Hojas de datos y esquemáticos

Documentación técnica de los componentes que definen el diseño del PCB. Son la
referencia para revisar conexiones, pines, límites eléctricos y cálculos antes de
fabricar la placa.

## Documentos

| Archivo | Documento | Por qué es clave |
| --- | --- | --- |
| [`C2913197(000).pdf`](<C2913197(000).pdf>) | **ESP32-S3-WROOM-1 / WROOM-1U** — hoja de datos (Espressif, 37 pág.) | Módulo del microcontrolador (Flash 16 MB, PSRAM 16 MB). Define el pinout, las tensiones, el consumo y las recomendaciones de diseño del módulo. |
| [`ESP32-S3-Echematic.pdf`](ESP32-S3-Echematic.pdf) | **Esquemático de la dev-board ESP32-S3** (KiCad, 1 pág.) | Circuito de referencia del módulo: regulador LD1117S33, desacoplos, LEDs, botones de reset/boot y resistencias de pull-up. Sirve de base para la etapa del MCU. |
| [`C780769 (BUCK, 3.8V TO 32V, 2A).pdf`](<C780769 (BUCK, 3.8V TO 32V, 2A).pdf>) | **AP63200 / AP63201 / AP63203 / AP63205** — regulador *buck* (Diodes Inc., 18 pág.) | Fuente conmutada de 3.8 V a 32 V de entrada y 2 A de salida. Define la etapa de alimentación, los componentes externos y el rendimiento. |
| [`drv8871 (Puente H).pdf`](<drv8871 (Puente H).pdf>) | **DRV8871** — driver de motor DC (Texas Instruments, 27 pág.) | Puente H de 6.5 V a 45 V y 3.6 A con protección. Define el manejo del motor, el límite de corriente y las entradas de control. |

## Cómo se relacionan con el proyecto

```
Alimentación           Control                    Actuador
3.8–32 V ──[ AP63200 buck ]── 3V3 ──[ ESP32-S3 ]── PWM/GPIO ──[ DRV8871 ]── Motor JGY-370
                                       │
                                (esquemático dev-board)
```

- El **buck AP63200** (C780769) entrega la alimentación regulada.
- El **ESP32-S3-WROOM-1** (C2913197) ejecuta la lógica y la máquina de estados; su
  esquemático de referencia es `ESP32-S3-Echematic.pdf`.
- El **DRV8871** maneja el motorreductor
  [`JGY-370`](../../mecanica/motor-jgy370) en ambos sentidos.

> Los nombres de archivo incluyen el código de proveedor (C780769, C2913197) para
> poder localizar el componente exacto en tiendas como LCSC.
