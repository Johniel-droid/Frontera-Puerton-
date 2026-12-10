# Mecánica

Modelos y componentes mecánicos del proyecto FRONTERA.

## Contenido

| Carpeta | Descripción |
|---|---|
| [`maletin/`](maletin/) | Modelo del maletín de demostración (FreeCAD, `.FCStd`). |
| [`piezas/`](piezas/) | Piezas del portón y ensamblajes: piezas en STEP, pieza redonda en SolidWorks (`.SLDPRT`) y los ensamblajes `porton.SLDASM` y `porton-3d-placa.SLDASM`. |
| [`motor-jgy370/`](motor-jgy370/) | Ficha técnica y guía del motorreductor DC JGY-370 12 V con reductor sinfín (autobloqueo). |

## Piezas

| Archivo | Pieza |
| --- | --- |
| [`piezas/base.STEP`](piezas/base.STEP) | Base del portón. |
| [`piezas/puerta.STEP`](piezas/puerta.STEP) | Puerta. |
| [`piezas/varilla.STEP`](piezas/varilla.STEP) | Varilla. |
| [`piezas/Herradura.STEP`](piezas/Herradura.STEP) | Herradura. |
| [`piezas/cilindro solid.STEP`](<piezas/cilindro solid.STEP>) | Cilindro. |
| [`piezas/circuito.STEP`](piezas/circuito.STEP) | Placa del circuito en 3D (la misma que en [`../pcb/3d`](../pcb/3d)). |
| [`piezas/pieza redonda solid.SLDPRT`](<piezas/pieza redonda solid.SLDPRT>) | Pieza redonda (solo en formato SolidWorks). |

Los STEP se abren en cualquier programa CAD (FreeCAD, SolidWorks, Fusion 360,
Inventor) sin necesidad de SolidWorks.

## Ensamble completo

[`piezas/porton-3d-placa.SLDASM`](piezas/porton-3d-placa.SLDASM) reúne el modelo
mecánico del portón con la placa en 3D. Para abrirlo se necesita SolidWorks; si
pide localizar componentes, apunte a esta misma carpeta `piezas/`. El modelo 3D
suelto de la placa también está en [`../pcb/3d/porton.step`](../pcb/3d/porton.step).
