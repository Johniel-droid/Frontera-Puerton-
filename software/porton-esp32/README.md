# Firmware del portón automático (ESP32 + MQTT)

Código de ejemplo del proyecto FRONTERA. Implementa una máquina de estados que
controla el motor de un portón a partir de botones físicos, finales de carrera
y una fotocelda, y que además recibe comandos y sensores simulados por MQTT.

## Contenido

```
porton-esp32/
  CMakeLists.txt          # proyecto ESP-IDF (sample_project)
  main/
    CMakeLists.txt        # registra main.c
    main.c                # Wi-Fi, MQTT y máquina de estados
```

## Configuración rápida

1. Abra `main/main.c` y edite la red Wi-Fi dentro de `app_main()`:

   ```c
   wifi_config_t wifi_config = {
       .sta = {
           .ssid     = "TU_RED_WIFI",
           .password = "TU_CONTRASENA",
       },
   };
   ```

2. El broker se define en `mqtt5_app_start()`:

   ```c
   .broker.address.uri = "mqtt://test.mosquitto.org",
   ```

3. Compile y cargue con ESP-IDF v5.5.4:

   ```
   idf.py set-target esp32
   idf.py build
   idf.py -p COM10 flash monitor
   ```

## Documentación

Los manuales completos están en la carpeta
[`documentacion/manuales`](../../../documentacion/manuales):

- `manual-de-uso.pdf` — instalación, conexión, operación y solución de problemas.
- `manual-de-ejemplo.pdf` — práctica guiada paso a paso usando solo MQTT.
- `manual-de-codigo.pdf` — explicación del firmware: bloques, MQTT y máquina de estados.

Para probar la lógica sin hardware, abra el
[simulador](../../simulacion/simulacion_puerta_garage.html).

## Aviso

La copia de este repositorio usa marcadores en lugar de credenciales reales.
No publique contraseñas de Wi-Fi ni datos de su red. El broker público
`test.mosquitto.org` no tiene autenticación: para uso real use un broker
privado con TLS y credenciales.
