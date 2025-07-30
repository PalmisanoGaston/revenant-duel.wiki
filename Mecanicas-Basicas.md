# Sistema de Habilidades

- **Descripción**: Todas las acciones de los personajes se componen de habilidades con variantes (saltos, ataques, lógica de muerte, etc.).
- **Inspiración**: Sistemas de movimientos de juegos de pelea 2D.
- **Estados de fotogramas**:
  - **Inicio**: Indica el comienzo del movimiento.
  - **Activos**: Momento en que se aplica el efecto.
  - **Recuperación**: Tiempo antes de poder actuar nuevamente.

---

# Sistema de Movimiento

- **Personajes**: Héroe y jefe.
- **Acciones**:
  - Movimiento horizontal.
  - Salto.
  - **Dash** (impulso horizontal) y **Backdash** (impulso hacia atrás).
    - Durante los frames activos, otorgan invulnerabilidad.

---

# Sistema de Ataques

- **Base**: Usa el mismo sistema de movimientos, con lógica adicional para detectar impacto.
- **Hitbox**:
  - Colisión que no afecta la física del mundo.
  - Detecta si un personaje entra en su área.
  - Si impacta, aplica daño al rival.
  - Se crea momentáneamente durante los frames activos.

![Ejemplo de hitbox en frames activos](https://github.com/user-attachments/assets/8141a779-f8b4-426a-8274-c0c19cc0f3cc)

---

# Mecánicas de Personaje

## Héroe
- **Características**:
  - Más débil que el jefe.
  - Puede mejorar tras morir.
- **Mejoras**:
  - Menú post-muerte para aumentar atributos (ej: nivel de vida).
  - **Niveles de vida**: 3 (máximo).
  - Vidas limitadas antes de perder definitivamente.
  - Cada derrota permite mejorar un punto en la tienda.

![Menú de mejoras](https://github.com/user-attachments/assets/39fa9c60-4555-4cfb-90fc-d58e354c2a5b)

## Jefe
- **Ventajas**:
  - Mayor rango de ataque.
  - Puede matar al héroe fácilmente al inicio.
- **Desventaja**: Menor velocidad.
- **Modo Bestia**:
  - Se activa al llegar al 50% de vida.
  - **Efectos**:
    - Velocidad y distancia de salto se duplican.
    - Agilidad similar al héroe.
  - **Indicador**: Cambia a color rojo.

![Jefe en Modo Bestia](https://github.com/user-attachments/assets/f5f6eeb6-bf13-4ff7-ae3f-af970fd518c1)

---

# Controles (Versión Local)

## Héroe
- **Moverse**: `A` (izquierda) / `D` (derecha).
- **Salto**: `Espacio`.
- **Dash**: `Shift izquierdo`.
- **Backdash**: `Control izquierdo`.
- **Ataque**: `J`.

## Jefe
- **Moverse**: `Flecha izquierda` / `Flecha derecha`.
- **Salto**: `Flecha arriba`.
- **Dash**: `Shift derecho`.
- **Backdash**: `Control derecho`.
- **Ataque**: `M`.