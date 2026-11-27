# Estado de vida, tienda, armas y daño

Este resumen describe el código y los valores de los prefabs y recursos actuales. Las conclusiones de balance son una lectura de esos valores, no una afirmación de que todas las dificultades se hayan validado jugando.

## Vida

| Personaje | Vida base | Máxima con mejoras |
| --- | ---: | ---: |
| Marco | 10 | 15 |
| César | 12 | 17 |

`PlayerHealth` reinicia la vida cuando se activa la instancia; la vida actual no se guarda entre partidas. Después de un impacto válido, el personaje ignora daño durante 0,75 segundos. Las pastillas recuperan 1 punto.

Los enemigos aplican daño con ataques cuerpo a cuerpo o con disparos. Al llegar a cero, el juego termina y bloquea las acciones. También hay derrota si un enemigo de la oleada alcanza la entrada, aunque al jugador todavía le quede vida.

## Tienda y progresión

Un perfil nuevo tiene 0 monedas, las tres armas de cada personaje y solo el nivel 1 desbloqueado. Marco y César comparten saldo y niveles completados; las mejoras, la munición y las pastillas son de cada personaje.

La tienda abre desde el menú principal y desde las pantallas de resultado. Cada compra guarda inmediatamente.

| Compra | Costo en monedas | Límite |
| --- | --- | --- |
| Vida +1 | 30, 60, 90, 120, 150 | 5 mejoras |
| Velocidad | 40, 80 | Marco: 2 mejoras (40 y 80); César: 1 (40) |
| Pastilla | 15 | 10 por personaje |
| Munición (ranuras 1 / 2 / 3) | 10 / 20 / 35 por +12 / +30 / +2 | Según la capacidad indicada en [Controles](controles.md) |
| Daño de arma +1 | Ver tabla de armas | Según el arma |

El progreso se guarda en `progression-v1.json`, con respaldo `.bak` y escritura temporal antes de reemplazar el archivo principal. Si los datos principal y de respaldo no son recuperables, se preservan y el perfil bloquea nuevas transacciones. La selección de personaje, nivel y volumen usa `PlayerPrefs`. Para la versión web consulta [Versión web](web.md).

## Armas

| Personaje | Arma | Daño base | Intervalo mínimo | Cargador / recarga | Costos de mejora |
| --- | --- | ---: | ---: | --- | --- |
| Marco | Pistola | 2 | 0,40 s | 12 / 1,20 s | 25, 60 |
| Marco | Metralleta | 1 | 0,12 s | 30 / 1,20 s | 40, 90, 150, 220, 300 |
| Marco | Lanzacohetes | 10 | 1,00 s | 2 / 1,20 s | 60, 120, 200, 300, 450 |
| César | Escopeta | 4 | 0,85 s | 6 / 2,00 s | 25, 60 |
| César | Francotirador | 8 | 1,10 s | 5 / 2,20 s | 40, 90, 150, 220, 300 |
| César | Lanzagranadas | 10 | 1,20 s | 4 / 2,00 s | 60, 120, 200, 300, 450 |

Cada mejora suma 1 de daño. El francotirador atraviesa 2 objetivos y gana uno cada dos mejoras, hasta 4. El lanzacohetes causa daño de área. La munición es finita.

## Daño de enemigos

| Prefab | Vida | Daño por impacto | Ataque configurado | Moneda |
| --- | ---: | ---: | --- | ---: |
| `Enemy1_Base` | 10 | 1 | Melee; velocidad 1,5; intervalo 1,4 s; preparación 0,25 s | 5 |
| `Enemy2_Base` | 15 | 1 | Pistola; alcance 10; intervalo 1,5 s; preparación 0,30 s | 10 |
| `Enemy3_Base` | 30 | 2 | Escudo frontal; melee; intervalo 2 s; preparación 0,45 s | 15 |
| `Enemy4_Base` | 50 | 1 | SMG; alcance 13; hasta 3 tiros cada 0,16 s; intervalo 2 s | 20 |

El escudo bloquea los disparos frontales mientras está cerrado. En el prefab se rompe tras 6 impactos frontales dentro de 1,5 s y queda abierto 1,5 s; los niveles [2](nivel-2.md) y [3](nivel-3.md) usan sus propios valores. Los disparos por detrás sí dañan. Los disparos enemigos aplican el daño al instante y muestran un trazo.

Además de la moneda, los enemigos pueden soltar munición (40 %) y una pastilla (15 %). El jefe del nivel 4 se describe en [Nivel 4](Level4.md).

## Daño ambiental y puntos para balancear

Los grupos `Daño_Nivel_2`, `Daño_Nivel_3` y `Daño_Nivel_4` son solo visuales: `SelectedLevelEnvironment` los activa según la variante y no causan daño.

La protección de 0,75 s supera los 0,32 s que dura una ráfaga enemiga de SMG, así que en condiciones normales cada ráfaga causa como máximo un impacto.

Consulta [Combate y vida](combate-y-vida.md) y [Progresión](progresion-nivel-1.md) para la descripción operativa.
