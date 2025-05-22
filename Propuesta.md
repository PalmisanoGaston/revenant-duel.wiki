
# Propuesta del proyecto: Revenant Duel

## Tabla de Contenidos
1. [Introducción](#introducción)  
   1.1 [Objetivo](#objetivo)  
   1.2 [Alcance](#alcance)  
       - [Alcance ideal](#alcance)  
2. [Descripción de la propuesta](#descripción-de-la-propuesta)  
   - [Apartado de investigación y desarrollo](#apartado-de-investigación-y-desarrollo)  
   - [Apartado de diseño del juego (game design)](#apartado-de-diseño-del-juego-game-design)  
     - [Jugabilidad y mecánicas](#jugabilidad-y-mecánicas)  
     - [Combate](#combate)  
     - [Narrativa (ideal)](#narrativa-ideal)  
3. [Aportes](#aportes)


---

# Introducción

## Objetivo
El objetivo del proyecto es desarrollar un videojuego en red 2D de combate asimétrico 1 vs 1, donde un jugador sea el jefe y otro el héroe. Las mecánicas del mismo están altamente inspiradas en el videojuego “The Dark Queen of Mortholme”, pero con un enfoque competitivo asimétrico entre dos jugadores: uno asume el rol de un héroe débil que progresa con cada muerte (mejorando sus estadísticas, comprando objetos, habilidades, etc., y el otro controla a un poderoso jefe desde el inicio. El juego será programado en Java con la integración y uso del framework LibGDX en su versión 1.13.10. 

## Alcance
El alcance involucra la creación del juego con las tecnologías mencionadas, mínimamente la versión multijugador (en red) e idealmente una versión single player con implementación de IA básica. En términos de contenido y funcionalidades, el alcance se define de la siguiente manera:

**Alcance mínimo:**
- Videojuego estrictamente online y por partidas privadas (no incluye matchmaking).
- Jugador 1: rol de jefe (boss), extremadamente fuerte desde el inicio, con habilidades definitivas ya desbloqueadas.
- Jugador 2: rol de héroe, débil inicialmente pero que mejora tras cada muerte usando puntos obtenidos en base al daño infligido al jefe.
- Sistema de turnos o runs limitados: el héroe cuenta con una cantidad fija de intentos (por ejemplo, 10) para vencer al jefe.
- Al morir, el héroe accede a un menú de mejoras para mejorar atributos, habilidades u objetos.
- Juego en 2D (aún sin definición del estilo gráfico: pixel art o ilustrado).

**Alcance ideal:**
- Modo single-player, con posibilidad de jugar como héroe o como jefe enfrentando a una IA adaptativa.
- Incorporación de un lore profundo o historia narrativa que justifique el enfrentamiento entre el héroe y el jefe, con ambientación oscura, desarrollo de personajes y mundo.

---

# Descripción de la propuesta

## Apartado de investigación y desarrollo

Para el desarrollo del juego se acordaron los siguientes temas de investigación:

**Tecnologías y áreas a explorar:**
- Framework LibGDX para desarrollo en 2D con Java.
- Software Tiled para la creación de mapas.
- Box2D para ciertas aplicaciones en física.
- Assets para su utilización en el proyecto.
- Redes multijugador para partidas privadas (exploración de KryoNet, TCP/UDP personalizados o Peer-to-Peer).
- Estudio de mecánicas de combate asimétrico y progresión por muerte (referencia: Dark Souls, Hades, The Dark Queen of Mortholme).
- Análisis de arte 2D para definir el estilo visual (pixel art oscuro vs ilustración detallada).
- Diseño de un sistema de mejora y personalización del héroe.
- Implementación de IA básica para el modo single-player.
- Desarrollo narrativo para un lore inmersivo.

**Etapas de desarrollo:**
- Prototipo básico en red local.
- Implementación de sistema de combate.
- Menú de progresión y balance inicial.
- Desarrollo visual e interfaz.
- Pruebas entre jugadores y pulido.

Se abordará primero realizando la respectiva investigación de cada uno de los puntos previamente mencionados, luego se dará comienzo a la etapa de diseño, dónde se harán posibles bocetos de los niveles y de los personajes y enemigos que se encontrarán dentro del juego, finalizada la etapa de diseño, se dará comienzo a la etapa de programación y luego de esta etapa se dará comienzo a la etapa de testeo, dónde se probará todo el juego y se pulirá el mismo.

---

## Apartado de diseño del juego (game design)

### Jugabilidad y mecánicas
- Asimetría total: El jefe está completo desde el inicio, el héroe mejora con cada intento.
- Sistema de runs limitadas: El héroe tiene X intentos para vencer al jefe.
- Progresión del héroe: Mejora de atributos (vida, daño, velocidad), desbloqueo de habilidades (dash, contraataque, magia), adquisición de objetos pasivos (amuletos, armas).
- Estilo visual: 2D con ambientación gótica, mundo decadente y personajes oscuros.
- Menú post-muerte: Interfaz clara para gestionar la evolución del héroe.

### Combate
- El jefe tiene habilidades con cooldowns, ataques de zona, y transformación de fases.
- El héroe debe aprender patrones, esquivar, bloquear y encontrar ventanas de ataque.
- Todo ocurre en una arena cerrada (1 vs 1 en tiempo real).

### Narrativa (ideal)
- El jefe es un ser ancestral que ha vencido a generaciones de héroes.
- El héroe es parte de un ciclo maldito: cada muerte lo fortalece, pero corrompe su alma.
- Cada run desbloquea fragmentos de historia, revelando secretos del mundo y del origen del jefe.

**En la tienda el jugador podrá comprar distintos objetos y habilidades ya sea:**

**Objetos:**

**Armas:**
- Espadas
- Lanzas
- Arcos
- Escudos
- Hachas
- Ballestas

**Armaduras**
- *Ligera* (protege al jugador aunque no tanto, pero le permite moverse a una velocidad más estándar a la que él tendría sin esta).
- *Mediana* (protege al jugador y le permite buena movilidad, aunque no sobresale ni en la movilidad ni en la protección).
- *Pesada* (otorga bastante protección al jugador, aunque no le permite moverse con tanta facilidad).

**Habilidades:**
- Robo de vida
- Resistencia
- Más vida
- Escudo temporal
- Vida extra
- Inmunidad temporal
- Dash

**Controles:**
- **Movimiento:** (W,A,D) El jugador se moverá con las teclas WAD en las direcciones arriba, izquierda y derecha.
- **Cambio de Armas:** Se usarán las teclas numéricas (1,2,3,etc) para cambiar entre las distintas armas que tenga el héroe. En caso del Boss siempre tiene la misma arma.
- **Interacción:** Los jugadores van a interactuar y confirmar utilizando la tecla E. Se interactuará con tiendas, al elegir una mejora, etc.
- **Ataque:** Ambos jugadores atacarán al hacer click izquierdo y la dirección de este se basa en la posición del mouse.
- **Dash:** El jugador podrá desplazarse de manera rápida apretando la tecla Shift.
- **Habilidades:** QERTY (se van desbloqueando ya sea por el cambio de fase del Boss o porque el jugador va comprándolas y asignándolas a dichos espacios). El jugador podrá comprar un dash que irá a la tecla Shift.

**Mecánicas de juego:**
- **Ataque:** El jugador usará el arma equipada para atacar. Cada arma tendrá su velocidad de daño y un modo de ataque (distancia, velocidad, etc).
- **Experiencia:** El héroe irá consiguiendo puntos en base a la cantidad de daño que le haya hecho al boss. Esos puntos serán utilizados tanto para mejorar al jugador como para comprar cosas en la tienda.
- **Multijugador:** Los jugadores tendrán un modo cooperativo donde pelean varios rounds 1 vs 1.
- **Movimiento:** El héroe se podrá mover hacia arriba (saltar), izquierda o derecha. El boss solo se podrá mover hacia la izquierda o la derecha.

---

### Captura de Pantalla del juego *The Dark Queen of Mortholme*
![image](https://github.com/user-attachments/assets/5729ec87-d2b7-4dcd-be99-753a1a742ca1)

### Captura de Pantalla del juego *The Dark Queen of Mortholme* (segunda fase)
![image](https://github.com/user-attachments/assets/2d5b459a-13fd-4045-b574-fab9a98720b8)

**A continuación, se deja un vídeo de referencia:**  
Video de *The Dark Queen of Mortholme*: https://www.youtube.com/watch?v=rqnMW2b4tjQ (22 minutos)

---

# Aportes

El proyecto busca crear algo único a partir de los géneros **roguelike** y **soulslike** mediante varias características clave:

- **Multijugador en red** que permite a ambos jugadores experimentar ser un Boss Final como ser un héroe débil con el potencial de volverse imparable.
- **Curva de dificultad invertida:** el héroe empieza mal, pero tiene el potencial de volverse imparable si aprende.
- **Progresión basada en la derrota:** fomenta la perseverancia, la estrategia a la hora de mejorar al personaje y el aprendizaje en base al error.
- **Alternancia de roles:** los jugadores pueden experimentar ser tanto el villano como el héroe.
- **Sistema de Tienda:** permite al jugador que maneje al héroe comprar nuevos objetos, habilidades y aumentar sus atributos de manera estratégica, para poder obtener la victoria.
