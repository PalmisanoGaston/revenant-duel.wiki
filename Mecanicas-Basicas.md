Sistema de Habilidades
Prácticamente todas las cosas que pueden realizar los personajes se componen de habilidades que tienen distintas variantes, siendo saltos, ataques o la propia lógica de muerte del personaje. Las habilidades están inspiradas en los sistemas de movimientos de juegos de pelea (principalmente los juegos en 2D). En estos juegos, la gran mayoría de acciones que puede realizar un personaje se puede definir en 3 estados de fotogramas: inicio, activos y recuperación.

Fotogramas de inicio: Indican el inicio del movimiento.

Fotogramas activos: Es el momento en donde se aplica el efecto (como el golpe, impulso, etc.).

Fotogramas de recuperación: Es el tiempo restante antes de que el personaje pueda volver a hacer otra acción.

Sistema de Movimiento
Tanto los personajes Jefe como Héroe pueden moverse horizontalmente y saltar. Además, son capaces de utilizar un dash (impulso hacia adelante) y un backdash (impulso hacia atrás) como forma de movimiento horizontal y defensa. Durante los frames activos de estas habilidades, se le aplica un estado de invulnerabilidad al personaje.

Sistema de Ataques
Los ataques utilizan el mismo sistema de movimientos (inicio, activos y recuperación), pero tienen una lógica adicional para poder detectar si realmente afectaron al rival o si fallaron. Para esto se implementó un sistema de hitbox.

La hitbox es una colisión que no afecta la física del mundo, pero es capaz de detectar qué miembros entraron en su área.

Si la hitbox detecta a un personaje (fuera del atacante), aplica el daño.

Dentro del movimiento, se crea una hitbox momentánea dentro de los frames activos.



Mecánicas de Personaje
Héroe
El héroe, mucho más débil que el jefe, posee la habilidad de mejorar durante el juego. Una vez que muere, el juego se pausa y se envía a un menú donde el jugador es capaz de mejorar su poder.

Actualmente, puede incrementar el nivel de vida que tiene.

Los niveles de vida son 3 y no se puede pasar del valor máximo.

El jugador tiene un número fijo de vidas que puede perder antes de morir de manera definitiva.

Cada derrota le permite mejorar un punto dentro de esta tienda.



Jefe
El jefe empieza con la delantera, teniendo un ataque con mucho más rango y siendo capaz de matar al héroe inicialmente. Su desventaja es su velocidad.

El jefe no tiene la capacidad de elegir qué quiere mejorar.

Cuando su vida baja a cierto límite, activa el "Modo Bestia".

El Modo Bestia ocurre cuando el jefe baja a la mitad de vida.

En este modo su velocidad y distancia de salto se duplican, llevándolo a un nivel de agilidad similar al héroe.



Controles Actuales (para la versión local)
Héroe:
Moverse: A y D

Salto: Espacio

Dash: Shift Izquierdo

Backdash: Control Izquierdo

Ataque: J

Jefe:
Moverse: Flecha izquierda y Flecha derecha

Salto: Flecha arriba

Dash: Shift Derecho

Backdash: Control Derecho

Ataque: M