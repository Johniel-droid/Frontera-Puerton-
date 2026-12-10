# Hardware · PCB

Diseño electrónico del portón automatizado basado en ESP32-S3.

## Estructura

- `kicad/` — proyecto KiCad (esquemático y PCB).
- `bom/` — lista de componentes (Bill of Materials) exportada desde KiCad.
- `datasheets/` — hojas de datos y esquemáticos de los componentes principales
  (ver [`datasheets/README.md`](datasheets/README.md)).
- `3d/` — modelo 3D de la placa en STEP (`porton.step`).
- `production/` — archivos de fabricación (BOM, posiciones, netlist y Gerbers).

## Documentación técnica clave

| Documento | Componente |
| --- | --- |
| [`C2913197(000).pdf`](<datasheets/C2913197(000).pdf>) | Hoja de datos del módulo **ESP32-S3-WROOM-1** (Espressif). |
| [`ESP32-S3-Echematic.pdf`](datasheets/ESP32-S3-Echematic.pdf) | Esquemático de referencia de la **dev-board ESP32-S3** (KiCad). |
| [`C780769 (BUCK, 3.8V TO 32V, 2A).pdf`](<datasheets/C780769 (BUCK, 3.8V TO 32V, 2A).pdf>) | Regulador *buck* **AP63200** (Diodes Inc.). |
| [`drv8871 (Puente H).pdf`](<datasheets/drv8871 (Puente H).pdf>) | Driver de motor **DRV8871** (Texas Instruments). |

## Componentes principales

- **MCU:** ESP32-S3-WROOM-1
- **Driver de motor (puente H):** DRV8871
- **Regulador buck:** C780769 (3.8 V–32 V, 2 A)
- **Otros:** ver `bom/BOM_porton.csv`

## Cómo abrir el proyecto

1. Instalar [KiCad 10.0+](https://www.kicad.org/).
2. Abrir `kicad/porton.kicad_pro`.

## Generar el BOM

```bash
kicad-cli sch export bom -o bom/BOM_porton.csv kicad/porton.kicad_sch
```

## Notas

Los respaldos automáticos de KiCad (`*-backups/`) no se versionan en el
repositorio. Se conservan fuera de él para no llenar el historial de archivos
duplicados.

## Licencia

(Definir licencia)
