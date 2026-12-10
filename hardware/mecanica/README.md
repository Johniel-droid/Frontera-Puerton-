# Mecánica

Modelos y componentes mecánicos del proyecto FRONTERA.

## Contenido

| Carpeta | Descripción |
|---|---|
| [`maletin/`](maletin/) | Modelo del maletín de demostración (FreeCAD, `.FCStd`). |
| [`piezas/`](piezas/) | Piezas del portón y ensamblajes en SolidWorks: piezas (`.SLDPRT`), montaje del portón (`porton.SLDASM`) y ensamble completo con la placa 3D (`porton-3d-placa.SLDASM`). |
| [`motor-jgy370/`](motor-jgy370/) | Ficha técnica y guía del motorreductor DC JGY-370 12 V con reductor sinfín (autobloqueo). |

## Ensamble completo

[`piezas/porton-3d-placa.SLDASM`](piezas/porton-3d-placa.SLDASM) reúne el modelo
mecánico del portón con la placa en 3D. Para abrirlo se necesita SolidWorks; si
pide localizar componentes, apunte a esta misma carpeta `piezas/`. El modelo 3D
suelto de la placa también está en [`../pcb/3d/porton.step`](../pcb/3d/porton.step).
