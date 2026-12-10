# Motor DC con reductor sinfín JGY-370 (12 V)

<p align="center">
  <img src="img/jgy370.png" alt="Motor JGY-370 con reductor sinfín" width="320">
</p>

Documentación técnica y guía de uso del motorreductor **JGY-370**: motor DC de 12 V
acoplado a una caja reductora de **tornillo sinfín (worm gear)** con salida a 90° y
**autobloqueo**. Ideal para proyectos de mecatrónica donde se necesita torque a baja
velocidad y que el eje se mantenga fijo sin consumir energía.

---

## Contenido

1. [Descripción](#descripción)
2. [Especificaciones](#especificaciones)
3. [Conversión de unidades y potencia](#conversión-de-unidades-y-potencia)
4. [Aplicaciones](#aplicaciones)

---

## Descripción

El JGY-370 combina:

- **Motor DC con escobillas tipo 370** (cuerpo cilíndrico, dos terminales).
- **Reductor de tornillo sinfín + corona** en carcasa metálica.
- **Eje de salida perpendicular** al eje del motor (90°), con cara plana (eje en "D")
  para fijar acoples o ruedas.
- **Orificios roscados** en la carcasa para montaje.

---

## Especificaciones

| Parámetro | Valor | Fuente |
|---|---|---|
| Modelo | JGY-370 | Anuncio |
| Tipo | Motorreductor DC, sinfín-corona | Anuncio |
| Tensión nominal | 12 V DC | Anuncio |
| Velocidad sin carga | 500 rpm | Anuncio |
| Torque | 3.7 lb·cm | Anuncio |
| Autobloqueo | Sí | Anuncio |
| Eje de salida | Tipo "D", a 90° del motor | Foto |
| Carcasa del reductor | Metálica | Foto |

---

## Conversión de unidades y potencia

**Torque**

| Unidad | Valor |
|---|---|
| lb·cm | 3.7 |
| kgf·cm | ≈ 1.68 |
| N·m | ≈ 0.165 |

Cálculo: `3.7 lb·cm × 0.4536 kg/lb = 1.68 kgf·cm` → `1.68 × 0.0981 = 0.165 N·m`

**Potencia mecánica teórica** (`P = T · ω`, con `ω = rpm × 2π / 60`):

| Velocidad | ω (rad/s) | P teórica |
|---|---|---|
| 500 rpm | 52.4 | ≈ 8.6 W |

> El torque nominal y la velocidad sin carga **no ocurren al mismo tiempo**: en un
> motor DC la velocidad baja a medida que aumenta la carga. La potencia real útil es
> menor, sobre todo porque los reductores sinfín tienen **baja eficiencia**
> (típicamente 40–70 %).

**Fuerza en una rueda** (útil para carritos/robots):

```
F = T / r
Ejemplo: rueda de 65 mm de diámetro (r = 0.0325 m)
F = 0.165 N·m / 0.0325 m ≈ 5.1 N  (≈ 0.52 kgf por motor)
```

---

## Aplicaciones

- Portones y puertas automatizadas a escala.
- Elevadores / ascensores de maqueta.
- Brazos robóticos y mecanismos que deben **mantener posición**.
- Carritos y robots de baja velocidad.
- Persianas, cortinas y tapas motorizadas.
- Dispensadores y mecanismos de alimentación.