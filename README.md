Perspectiva del proyecto: FRONTERA será desarrollado como un proyecto con enfoque educativo, utilizando un portón automatizado como ejemplo práctico para aprender y aplicar conceptos de programación, máquinas de estados, control de motores y comunicación Wi-Fi. El sistema permitirá observar de manera práctica cómo interactúan el microcontrolador, sensores, actuadores y comunicación inalámbrica.

El Estudiante tendra el sentir de que esta aplicando inmediatamente lo que aprende.

## Documentación

- [`manuales/manual-de-uso.pdf`](manuales/manual-de-uso.pdf): instalación, conexión, operación y solución de problemas.
- [`manuales/manual-de-ejemplo.pdf`](manuales/manual-de-ejemplo.pdf): práctica guiada paso a paso usando solo MQTT.

## Software

El firmware de ejemplo (ESP-IDF 5.5.4) está en [`software/porton-esp32`](software/porton-esp32):

```
idf.py set-target esp32
idf.py build
idf.py -p COM10 flash monitor
```

Antes de compilar, configure el Wi-Fi en `software/porton-esp32/main/main.c`. La copia
del repositorio usa marcadores (`TU_RED_WIFI` / `TU_CONTRASENA`) para no publicar
credenciales reales.

