# Versión web (WebGL)

El juego está publicado en itch.io. Esta página describe lo que el proyecto hace distinto al compilar para Web.

## Guardado de progreso

En el reproductor Web el código C# corre en un solo hilo (los hilos de WebGL están desactivados en el proyecto). Una tarea en segundo plano puede no ejecutarse, y esperarla con `Wait()` al descargar la escena puede congelar el juego.

`ProgressionRepository` separa ambos casos con `#if UNITY_WEBGL && !UNITY_EDITOR`:

| Comportamiento | Android, escritorio y Editor | Web |
| --- | --- | --- |
| Guardado agrupado de munición | Se escribe en otro hilo (`Task.Run`) | Se escribe de inmediato en el hilo principal |
| Bloqueo del archivo (`lock`) | Sí | No se compila |
| Espera y reintento de la escritura en segundo plano | Sí | No se compila |

El formato del perfil (`progression-v1.json` y su respaldo `.bak`) y la frecuencia del guardado agrupado son los mismos. En Web, el costo de cada escritura cae en el cuadro en que ocurre.

La condición incluye `!UNITY_EDITOR`, así que Play Mode usa la ruta con hilos aunque la plataforma activa sea WebGL. La ruta Web solo se puede probar en una build.

## Ajustes del proyecto

- El batching estático y el dinámico están desactivados para WebGL en `ProjectSettings/ProjectSettings.asset`.

## Prueba recomendada antes de publicar

En la build, jugar disparando de forma continua, comprar en la tienda, completar un nivel, volver al menú y recargar la página. El juego no debe congelarse al cambiar de escena y se deben conservar monedas, compras y niveles desbloqueados.
