# Simulador de la puerta de garage

Simulador interactivo del sistema (ESP32 + máquina de estados + MQTT) que corre
directamente en el navegador, sin instalar nada.

## Cómo usarlo

1. Abra [`simulacion_puerta_garage.html`](simulacion_puerta_garage.html) con doble clic
   o desde el navegador.
2. Elija la posición inicial de la puerta (cerrada, abierta o a medias).
3. Use los botones **abrir**, **cerrar**, **stop** y **reset**, publique comandos MQTT y
   active la fotocelda para ver los cambios de estado, las salidas y el monitor serie.

> El simulador usa las mismas reglas que el firmware de
> [`../porton-esp32`](../porton-esp32): al arrancar, si no hay ningún final de carrera
> activo, pasa a **Cerrando** para buscar la referencia.
