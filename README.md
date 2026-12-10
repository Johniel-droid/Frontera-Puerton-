# FRONTERA · Portón automático

Proyecto educativo que usa un portón automatizado como caso práctico para
aprender programación de microcontroladores, máquinas de estados, control de
motores y comunicación Wi-Fi.

El sistema permite observar cómo interactúan el microcontrolador, los sensores,
los actuadores y la comunicación inalámbrica: el ESP32 gobierna el motor a partir
de botones físicos, finales de carrera y una fotocelda, y además recibe comandos
y sensores simulados por MQTT.

> El estudiante tendrá la sensación de que está aplicando inmediatamente lo que aprende.

## Estructura del repositorio

```
.
├── documentacion/
│   ├── manuales/            Manual de uso y manual de ejemplo (PDF)
│   └── proyecto/            Documento IEEE-830 y descripción del proyecto
├── hardware/
│   ├── pcb/                 Diseño electrónico (KiCad, BOM, datasheets)
│   │   └── production/      Archivos de fabricación (Gerbers, posiciones, BOM)
│   └── mecanica/            Modelos CAD y componentes mecánicos
│       ├── maletin/         Modelo del maletín (FreeCAD)
│       ├── piezas/          Piezas del portón (SolidWorks)
│       └── motor-jgy370/    Ficha técnica del motorreductor JGY-370
├── software/
│   └── porton-esp32/        Firmware ESP-IDF (C)
└── README.md
```

## Documentación

| Documento | Contenido |
| --- | --- |
| [Manual de uso](documentacion/manuales/manual-de-uso.pdf) | Instalación, conexionado, operación, máquina de estados y solución de problemas. |
| [Manual de ejemplo](documentacion/manuales/manual-de-ejemplo.pdf) | Práctica guiada paso a paso usando comandos y sensores simulados por MQTT. |
| [Documento IEEE-830](documentacion/proyecto/) | Definición del producto y alcance del proyecto. |

## Software

Firmware escrito en C sobre ESP-IDF v5.5.4 para ESP32. Implementa una máquina de
estados de 7 estados (Inicio, Abierto, Cerrado, Abriendo, Cerrando, Stop y Error)
y publica su estado por MQTT.

```
cd software/porton-esp32
idf.py set-target esp32
idf.py build
idf.py -p COM10 flash monitor
```

Antes de compilar, configure el Wi-Fi en `software/porton-esp32/main/main.c`.
Esta copia del repositorio usa marcadores (`TU_RED_WIFI` / `TU_CONTRASENA`) para
no publicar credenciales reales.

## Hardware

- **MCU:** ESP32-S3-WROOM-1
- **Driver de motor:** DRV8871 (puente H)
- **Regulador:** C780769 (buck 3.8–32 V, 2 A)
- **Motor:** JGY-370 12 V con reductor sinfín y autobloqueo (ver [hardware/mecanica/motor-jgy370](hardware/mecanica/motor-jgy370))
- **Diseño:** KiCad, en [hardware/pcb](hardware/pcb)
## Seguridad

Un portón automático puede causar lesiones graves. La fotocelda y los finales de
carrera son parte de la seguridad del sistema: no se desactivan para acelerar las
pruebas. El broker público `test.mosquitto.org` no tiene autenticación ni cifrado;
para uso real utilice un broker privado con TLS y credenciales.

## Licencia

Pendiente de definir.
