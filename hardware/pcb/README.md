# Hardware · PCB

Diseño electrónico del portón automatizado basado en ESP32-S3.

## Estructura

- `kicad/` — proyecto KiCad (esquemático y PCB).
- `bom/` — lista de componentes (Bill of Materials) exportada desde KiCad.
- `datasheets/` — hojas de datos de los componentes principales.
- `production/` — archivos de fabricación (BOM, posiciones, netlist y Gerbers).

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
