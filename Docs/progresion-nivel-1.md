# Progresión y nivel 1

## Flujo implementado

Un perfil nuevo empieza con 0 monedas, las tres armas de cada personaje y únicamente el nivel 1 desbloqueado. Marco y César comparten saldo y niveles completados; las mejoras, la munición y las pastillas son de cada personaje. La vida y el cargador se reinician en cada partida.

1. Los impactos aplican daño real a `EnemyHealth` y `PlayerHealth`.
2. Una muerte enemiga emite un único evento y crea una moneda física. Matar no acredita dinero automáticamente.
3. Pasar sobre la moneda guarda su valor en el monedero antes de eliminarla. Los contactos repetidos no duplican la recompensa.
4. El HUD muestra vida, saldo, arma, daño y munición.
5. Después de eliminar la oleada completa, el jugador puede seguir caminando para recoger monedas. **FINALIZAR NIVEL** guarda la victoria y desbloquea el nivel siguiente.
6. La pantalla de resultado permite repetir/reintentar, abrir la tienda o volver al menú. **Tienda** en el menú principal abre la misma tienda.

Las monedas ya recogidas y las mejoras se conservan al morir. Las monedas que siguen en el suelo se pierden al abandonar o reiniciar la escena. Finalizar el nivel también deja atrás cualquier moneda pendiente.

## Balance editable

Los valores de vida, armas, enemigos y tienda están en [Estado de los sistemas](estado-sistemas-juego.md). La oleada del nivel 1 tiene 6 enemigos tipo 1 y 4 tipo 2, con 70 monedas en total.

La pistola de Marco se configura en `Assets/_Project/Resources/PistolDefinition.asset` y las armas de César en sus tres assets `Cesar*Definition.asset`; la metralleta y el lanzacohetes de Marco se definen en `WeaponDefinition.At`. Los precios de la tienda están en `ShopBalance`. Cada prefab enemigo tiene `EnemyLootDrop` y su recompensa. El prefab de moneda es `Assets/_Project/Resources/CoinPickup.prefab`. El sprite está guardado en `Assets/_Project/Art/UI/Progression/coin.png`.

## Responsabilidades

- `PlayerHealth`: vida, protección tras daño y evento de muerte; `PlayerActions`: entrada y animaciones.
- `PlayerWeaponController` y `WeaponDefinition`: daño, cadencia, disparos, cargador y recarga.
- `EnemyHealth`: daño, escudo y muerte; `EnemyLootDrop`: recompensa física.
- `CoinPickup`: contacto con jugadores vivos y cobro único.
- `ProgressionRepository`: validación y transacciones; `ProgressionService`: perfil compartido y eventos.
- `ProgressionHUD` y `PistolUpgradeShop`: información y compras.
- `LevelOneEnemySpawner` y `GameFlowController`: enemigos pendientes/vivos, recogida final, victoria y derrota.

## Guardado

El perfil se guarda en `Application.persistentDataPath/progression-v1.json`, con esquema versión 2: saldo, niveles completados y, por personaje, mejoras, munición y pastillas. Las recogidas, compras y finalizaciones escriben de inmediato un archivo temporal y después reemplazan el principal; los consumos de munición se agrupan. El respaldo `.bak` permite recuperar un principal inválido. Si ambos archivos son inválidos, se conservan y se bloquean las transacciones, mostrando el error. Una operación fallida no altera el saldo ni consume la moneda. La [versión web](web.md) escribe siempre en el hilo principal.

`PlayerPrefs` sigue guardando selección de personaje/nivel y volumen, pero no el monedero.

## Comprobaciones en el Editor

- `Tools > Lindavista > Configure pistol progression`: vuelve a conectar componentes, recursos, prefabs y escenas; ejecutar fuera de Play Mode.
- `Tools > Lindavista > Verify progression storage`: 20 comprobaciones contra archivos temporales aislados.
- `ProgressionChecks.RunRuntime()`: comprobaciones de combate en Play Mode.
- `ProgressionChecks.BeginSceneChecks()` y después `CompleteSceneChecks()`: contactos físicos, recarga, oleada, victoria y compra en la interfaz. Esperar a que termine la presentación y se liberen todos los enemigos. `EndSceneChecks()` restaura el perfil real; salir de Play Mode también lo restaura.

Las comprobaciones usan un monedero temporal y no modifican el guardado real. Reiniciar Play Mode después de comprobar el flujo restaura los actores de la escena.
