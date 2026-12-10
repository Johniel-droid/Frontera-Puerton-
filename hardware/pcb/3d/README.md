# Modelo 3D de la placa

[`porton.step`](porton.step) es el diseño tridimensional de la placa del portón,
exportado desde KiCad en formato **STEP AP214** (`ISO-10303-21`). Incluye la PCB
con los componentes y se puede abrir en cualquier programa CAD.

## Cómo abrirlo

- **KiCad:** visor 3D del proyecto (`hardware/pcb/kicad/porton.kicad_pcb` → *Ver → Visor 3D*).
- **FreeCAD:** *Archivo → Abrir* y seleccionar `porton.step`.
- **SolidWorks / Fusion 360 / Inventor:** importar como pieza STEP.

## Para qué sirve

- Comprobar el ensamble y las alturas de los componentes.
- Encajar la placa con la carcasa o el maletín.
- Compartir el diseño con quien no tiene KiCad.

> Si se modifica el PCB, se regenera desde KiCad con
> *Archivo → Exportar → STEP*. El archivo de este repositorio se exportó el
> 2026-12-10 con KiCad 9.
