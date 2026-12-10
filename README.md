# FRONTERA · Portón automático

Proyecto educativo que usa un portón automatizado como caso práctico para
aprender programación de microcontroladores, máquinas de estados, control de
motores y comunicación Wi-Fi.

El sistema permite observar cómo interactúan el microcontrolador, los sensores,
los actuadores y la comunicación inalámbrica: el ESP32 gobierna el motor a partir
de botones físicos, finales de carrera y una fotocelda, y además recibe comandos
y sensores simulados por MQTT.

> El estudiante tendrá la sensación de que está aplicando inmediatamente lo que aprende.

## Participantes

Grupo **Frontera** — Estudiantes de Mecatrónica, ITLA.

| Nombre | Matrícula |
| --- | --- |
| Johniel David Peña Bencosme | 2024-0725 |
| Alexander Herrera | 2021-2416 |
| Emilio Jacobo Soto Matos | 2024-1047 |
| Franklyn Esteban Mendez Abreu | 2023-1741 |

## Estructura del repositorio

```
.
├── documentacion/
│   ├── manuales/            Manual de uso y manual de ejemplo (PDF)
│   └── proyecto/            Documento IEEE-830 y descripción del proyecto
├── hardware/
│   ├── pcb/                 Diseño electrónico (KiCad, BOM, datasheets)
│   │   ├── datasheets/      Hojas de datos y esquemáticos de referencia
│   │   ├── 3d/              Modelo 3D de la placa (STEP)
│   │   └── production/      Archivos de fabricación (Gerbers, posiciones, BOM)
│   └── mecanica/            Modelos CAD y componentes mecánicos
│       ├── maletin/         Modelo del maletín (FreeCAD)
│       ├── piezas/          Piezas y ensamblajes del portón (SolidWorks)
│       └── motor-jgy370/    Ficha técnica del motorreductor JGY-370
├── software/
│   ├── porton-esp32/        Firmware ESP-IDF (C)
│   └── simulacion/          Simulador interactivo de la puerta (HTML)
└── README.md
```

## Documentación

| Documento | Contenido |
| --- | --- |
| [Manual de uso](documentacion/manuales/manual-de-uso.pdf) | Instalación, conexionado, operación, máquina de estados y solución de problemas. |
| [Manual de ejemplo](documentacion/manuales/manual-de-ejemplo.pdf) | Práctica guiada paso a paso usando comandos y sensores simulados por MQTT. |
| [Manual del código](documentacion/manuales/manual-de-codigo.pdf) | Explicación del firmware: estructura, MQTT, máquina de estados y funciones. |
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

### Simulador

[`software/simulacion/simulacion_puerta_garage.html`](software/simulacion/simulacion_puerta_garage.html)
es un simulador interactivo que no necesita instalación: ábralo en el navegador para
probar los botones, los comandos MQTT, la fotocelda, los estados y el monitor serie.

## Hardware

- **MCU:** ESP32-S3-WROOM-1
- **Driver de motor:** DRV8871 (puente H)
- **Regulador:** C780769 (buck 3.8–32 V, 2 A)
- **Motor:** JGY-370 12 V con reductor sinfín y autobloqueo (ver [hardware/mecanica/motor-jgy370](hardware/mecanica/motor-jgy370))
- **Diseño:** KiCad, en [hardware/pcb](hardware/pcb)

### Esquemáticos y hojas de datos

Estos documentos son la referencia del diseño electrónico (están en
[`hardware/pcb/datasheets`](hardware/pcb/datasheets)):

| Documento | Componente |
| --- | --- |
| [Hoja de datos ESP32-S3-WROOM-1](<hardware/pcb/datasheets/C2913197(000).pdf>) | Módulo del microcontrolador (Flash 16 MB, PSRAM 16 MB). |
| [Esquemático dev-board ESP32-S3](hardware/pcb/datasheets/ESP32-S3-Echematic.pdf) | Circuito de referencia del módulo (KiCad). |
| [Hoja de datos AP63200 / C780769](<hardware/pcb/datasheets/C780769 (BUCK, 3.8V TO 32V, 2A).pdf>) | Regulador *buck* 3.8–32 V, 2 A. |
| [Hoja de datos DRV8871](<hardware/pcb/datasheets/drv8871 (Puente H).pdf>) | Puente H para el motor. |

## Seguridad

Un portón automático puede causar lesiones graves. La fotocelda y los finales de
carrera son parte de la seguridad del sistema: no se desactivan para acelerar las
pruebas. El broker público `test.mosquitto.org` no tiene autenticación ni cifrado;
para uso real utilice un broker privado con TLS y credenciales.

## Licencia

Pendiente de definir.
