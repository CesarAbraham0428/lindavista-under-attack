# Combate y vida

## Salud del jugador

`PlayerHealth` inicializa la salud al máximo al activar el personaje: 10 para Marco y 12 para César, más las mejoras compradas (hasta 5). `PlayerActions` conecta sus eventos con las animaciones. La vida actual no se guarda entre escenas. Un impacto válido:

1. Resta salud hasta un mínimo de cero.
2. Notifica al HUD con el evento `HealthChanged`.
3. Reproduce `TakeDamage` si el jugador sigue con vida.
4. Al llegar a cero, activa `Defeat` y detiene el movimiento.

Después de recibir daño, el jugador no acepta otra aplicación de daño durante **0,75 segundos**. La fila del HUD parpadea al recibir daño.

### Derrota de la partida

La partida termina si la salud del personaje llega a cero o si un enemigo que avanza hacia la entrada alcanza la posición inicial del jugador activo. Al activarse la derrota, se bloquean el movimiento, el apuntado, el disparo, el cambio de arma y las acciones de los enemigos. La pantalla usa carteles de madera del menú con el título **¡PERDISTE!** y el mensaje **¡Inténtalo otra vez!**, sin estadísticas ni saldo. Ofrece **REINTENTAR** (recarga la escena actual), **TIENDA** y **MENÚ** (abre `MainMenu`). El diseño se ajusta al tamaño y área segura de la pantalla; los botones admiten mouse, toque y navegación de teclado.

`PlayerHealthHUD` genera en Play Mode un Canvas con la vida y el contador numérico del personaje seleccionado, sin nombre.

## Armas del jugador

El disparo se procesa con un barrido de física 2D. El primer collider válido consume el proyectil (el francotirador puede atravesar varios enemigos); si pertenece a un objeto con `EnemyHealth`, recibe el daño correspondiente. El proyectil excluye a los jugadores. Cada personaje tiene tres armas con munición finita; los valores están en [Estado de los sistemas](estado-sistemas-juego.md#armas) y los controles en [Controles](controles.md). Las monedas y los triggers de decoración no bloquean los disparos. Los impactos en muros no crean marcas.

## Enemigos

Los impactos que descuentan vida muestran un número discreto sobre el enemigo, compatible con las seis armas de ambos personajes y el jefe. El efecto usa un pool acotado y se desvanece sin interceptar controles. Consulta [Números de daño](dano-flotante.md) para la integración, los ajustes y las pruebas.

`BasicEnemy` busca cada 0,25 segundos al jugador activo más cercano que no esté derrotado. Puede acercarse, detenerse a rango y atacar con un tiempo de preparación. Ajustes de los prefabs:

| Prefab | Estilo | Vida | Daño y cadencia |
| --- | --- | ---: | --- |
| `Enemy1_Base` | Melee | 10 | 1 de daño; velocidad 1,5; intervalo entre ataques 1,4 s. |
| `Enemy2_Base` | Pistola | 15 | 1 de daño; alcance 10; intervalo 1,5 s. |
| `Enemy3_Base` | Melee con escudo | 30 | 2 de daño; seis impactos frontales dentro de 1,5 s rompen el escudo por 1,5 s (los niveles 2 y 3 lo ajustan). |
| `Enemy4_Base` | SMG | 50 | 1 de daño por disparo; hasta tres disparos separados por 0,16 s; intervalo 2 s; alcance 13. |

Al agotarse la salud, el enemigo desactiva el collider, activa `Defeat`, emite una única muerte y desaparece después de 1,2 segundos. `EnemyLootDrop` crea una moneda y, con cierta probabilidad, suministros. El escudo también se abre durante la animación de golpe pesado.

Los disparos enemigos aplican el daño al instante y muestran un trazo visual. La protección del jugador de 0,75 s puede bloquear los impactos posteriores de una misma ráfaga.

### Oleadas y presentación del nivel

`LevelOneEnemySpawner`, colocado en `Escenario/Escenario_Tramo_5/E5_Enemigos`, muestra en el tramo 5 los primeros enemigos del nivel elegido y crea el resto de forma gradual. Los iniciales aparecen con su animación, pero con la IA de movimiento detenida. `CameraFollow2D` centra la cámara en ellos y después hace un paneo hacia la entrada; al comenzar el paneo, el spawner empieza a liberarlos. El jugador no puede moverse, apuntar, disparar ni cambiar armas hasta que termina la presentación.

Los conteos, editables en el componente del spawner, son: Nivel 1 (índice 0), seis `Enemy1` y cuatro `Enemy2`; Nivel 2, once `Enemy2` y tres `Enemy3`; Nivel 3, diez `Enemy3` y ocho `Enemy4`; Nivel 4, ocho `Enemy1`, seis `Enemy2`, cinco `Enemy3` y cinco `Enemy4`, más el jefe. El spawner limita cada uno de los niveles 1–3 a sus dos tipos de enemigo. La salida de refuerzos se describe en [Escenas y flujo](escenas-y-flujo.md).

La presentación empieza en X=93 con tres enemigos separados por 3 unidades; la cámara ajusta temporalmente el zoom para encuadrarlos y vuelve al tamaño normal durante el paneo. Al activarse, cada `BasicEnemy` avanza hacia la posición inicial del jugador activo (X=-6,72 en la escena actual) y conserva su comportamiento de ataque hasta que llega o termina la partida.

Durante ese avance solo puede atacar a jugadores que siguen delante, en dirección a la entrada. Cuando rebasa al jugador, continúa hacia la entrada sin girarse ni iniciar ataques contra él. La misma comprobación se repite después de la preparación del ataque y antes de cada disparo de una ráfaga, para cancelar el daño y los efectos si el jugador quedó detrás. Los enemigos sin objetivo de entrada conservan su persecución normal. `EnemyApproachChecks.RunRuntime()` verifica los cuatro tipos de enemigo, ambos sentidos de avance y el cruce durante ataques pendientes con un inventario temporal.

Los prefabs reutilizables están en `Assets/_Project/Prefabs/Enemy1_Base.prefab` a `Enemy4_Base.prefab`; mantienen el sprite, el controlador de animación, salud y estilo de ataque de cada enemigo. Los sprites estáticos de muestra bajo `Enemigos` se ocultan para que la composición seleccionada no se duplique.

## Alcance actual

- `Gameplay` tiene composiciones para cuatro niveles y desbloqueo secuencial al guardar una victoria.
- La oleada del nivel 1 tiene 10 enemigos y 70 monedas en total. Tras eliminarla se permite recoger el dinero antes de finalizar.
- El cargador, la munición, las mejoras, el monedero, la tienda y el guardado están conectados. Consulta [Progresión](progresion-nivel-1.md).

## Audio de las armas

`Resources/WeaponAudioLibrary.asset` contiene los seis clips preparados de `Audio/SFX/Weapons/Prepared`: disparo y recarga de pistola, rifle de asalto y RPG. Los originales descargados se conservan con sus fuentes en `Audio/SFX/Weapons/SOURCES.txt`.

El disparo de pistola y el de rifle se recortaron a una única detonación. El RPG conserva un único lanzamiento. Las colas del sonido pueden superponerse cuando se dispara seguido; cada nuevo ataque del audio corresponde a un proyectil que `CombatProjectile.TrySpawn` consiguió emitir. Pulsar disparo durante el tiempo de espera, sin munición o durante una recarga no produce audio de disparo.

`PlayerWeaponController` añade `PlayerWeaponAudio` al personaje y reproduce el sonido después de confirmar cada disparo. Hay dos fuentes independientes: una usa `PlayOneShot` para los disparos y otra reproduce la recarga. La recarga comienza una sola vez, dura lo que indica `WeaponDefinition.ReloadDuration` y se detiene al completarse, cambiar de arma, recibir daño, bloquear las acciones o desactivar el controlador. Intentar recargar un cargador lleno no reproduce sonido.

Las tres recargas se prepararon a 1,20 s conservando el tono. El parámetro `ReloadSpeed` en los controladores de Marco y César ajusta la animación al tiempo real de recarga, con inicio inmediato y salida al terminar el clip. Los efectos respetan el volumen general del menú. Los clips se importan como PCM con precarga y `DecompressOnLoad` para responder sin esperar una descarga o decodificación durante el disparo.
