# Sistema de Habilidades

Prácticamente todas las acciones que pueden realizar los personajes se componen de habilidades que tienen distintas variantes, como saltos, ataques o la propia lógica de muerte del personaje.

Las habilidades están inspiradas en los sistemas de movimiento de juegos de pelea (principalmente los juegos en 2D). En estos juegos, la gran mayoría de las acciones que puede hacer un personaje se pueden definir en 3 estados de fotogramas:

- **Fotogramas de inicio:** Indican el inicio del movimiento.
- **Fotogramas activos:** Es el momento en donde se aplica el efecto.
- **Fotogramas de recuperación:** El tiempo restante antes de poder volver a hacer otra acción.

---

# Sistema de Movimiento

Ambos personajes, jefe como héroe, pueden moverse horizontalmente y saltar. Además, son capaces de utilizar un **dash** (impulso hacia adelante) y **backdash** (impulso hacia atrás) como forma de movimiento horizontal y defensa, ya que durante los fotogramas activos de estos movimientos se aplica un estado de **invulnerabilidad** al personaje.

---

# Sistema de Ataques

Los ataques utilizan el mismo sistema de movimientos, pero tienen lógica adicional para detectar si realmente afectaron al rival o si fallaron.

Para esto se implementó un sistema de **hitbox**. La *hitbox* es una colisión que no afecta la física del mundo, pero es capaz de detectar qué miembros entraron en su área. Si la hitbox detecta a un personaje (fuera del atacante), aplica el daño.

Dentro del movimiento, se crea una hitbox momentánea durante los fotogramas activos.

![Referencia de un ataque durante sus fotogramas activos](https://github.com/user-attachments/assets/8141a779-f8b4-426a-8274-c0c19cc0f3cc)

---

# Mecánicas de Personaje

### Héroe

El héroe, mucho más débil que el jefe, posee la habilidad de mejorar durante el juego. Una vez que muere, el juego se detiene y se envía a un menú donde el jugador es capaz de mejorar su poder.

Actualmente, este puede incrementar el **nivel de vida** que tiene. Hay **3 niveles de vida** y no se puede superar el valor máximo.

El jugador tiene un **número fijo de vidas** que puede perder antes de morir de manera definitiva. Cada derrota le permite mejorar un punto dentro de esta tienda.

![Menú básico de mejoras, donde el héroe incrementa su vida y luego vuelve a la pelea](https://github.com/user-attachments/assets/39fa9c60-4555-4cfb-90fc-d58e354c2a5b)

---

### Jefe

El jefe empieza con la delantera, teniendo un **ataque con mucho más rango** y siendo capaz de matar al héroe inicialmente. Su desventaja es su **velocidad**.

El jefe no tiene la capacidad de elegir qué quiere mejorar, pero cuando su vida pasa cierto límite activa el **"Modo bestia"**.

El *Modo bestia* ocurre cuando el jefe baja a **la mitad de vida**. En este modo, su **velocidad** y **distancia de salto** se duplican, llevándolo a un nivel de agilidad similar al del héroe.

![Se puede saber si el jefe está en el "Modo bestia" si cambia a un color rojo](https://github.com/user-attachments/assets/f5f6eeb6-bf13-4ff7-ae3f-af970fd518c1)

---

# Controles (Versión Local)

## Héroe
- **Moverse:** A y D  
- **Salto:** Espacio  
- **Dash:** Shift izquierdo  
- **Backdash:** Control izquierdo  
- **Ataque:** J  

## Jefe
- **Moverse:** Flecha izquierda y flecha derecha  
- **Salto:** Flecha para arriba  
- **Dash:** Shift derecho  
- **Backdash:** Control derecho  
- **Ataque:** M  
