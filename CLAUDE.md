# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Comandos

No hay build, package manager, linter ni tests. Para jugar: abrir `index.html` en el navegador, o servir la carpeta con un servidor estático (`python -m http.server 8000`, `npx serve .`). Para verificar cambios, recargar el navegador; no hay forma automática de probar.

## Arquitectura

Tres archivos sin dependencias, sin módulos ES ni bundler:

- `index.html` carga `style.css` y `game.js` (`<script>` al final del body). Define el `<canvas id="board">` (300×600), el `<canvas id="next-canvas">` y el overlay (`#overlay`, `#overlay-title`, `#overlay-score`, `#restart-btn`) que usa `game.js` por id.
- `game.js` es todo el juego. Las constantes y los ids del DOM van al inicio; el estado es un conjunto de variables globales (`board`, `current`, `next`, `score`, `lines`, `level`, `paused`, `gameOver`, `dropInterval`, `dropAccum`, `animId`).
- `style.css` solo aporta el tema visual.

Puntos del código que requieren leer varias funciones a la vez:

- **Modelo de piezas**: `PIECES` guarda matrices con el índice de color (1–7) que se copia directamente al tablero en `merge()`. `COLORS[índice]` da el color. Rotar es `rotateCW` y `tryRotate` prueba los desplazamientos `[0, -1, 1, -2, 2]`.
- **Colisión**: `collide(shape, ox, oy)` es la única fuente de verdad para movimiento, rotación, soft drop, ghost y spawn. Las filas por encima del tablero (`ny < 0`) no cuentan como colisión.
- **Ciclo de bloqueo**: `lockPiece()` = `merge()` → `clearLines()` → `spawn()`. Lo llaman el loop (por tiempo), `softDrop`, y `hardDrop`. `spawn()` llama a `endGame()` si la nueva pieza ya colisiona.
- **Loop**: `loop(ts)` acumula `dt` y baja la pieza cuando `dropAccum ≥ dropInterval`; después dibuja con `draw()` y reprograma `requestAnimationFrame`. `togglePause()` cancela el rAF al pausar y llama `loop()` directamente al reanudar. Si añades un nuevo punto de entrada al loop, mantén este patrón para no duplicar bucles.
- **Estado de juego y HUD**: `clearLines()` actualiza puntuación, líneas y nivel (`level = floor(lines/10) + 1`) y recalcula `dropInterval`. `updateHUD()` escribe en el DOM; el listener de `keydown` lo llama tras cada tecla.
- **Entrada**: un único listener de `keydown` en `document`. `KeyP` (pausa) se procesa antes del chequeo de `paused`/`gameOver`; el resto se ignora mientras está pausado o terminado.
- **Renderizado**: `draw()` repinta todo el canvas en cada frame (grid, tablero, ghost con alpha 0.2, pieza actual). `drawBlock` se usa tanto para el tablero como para la vista previa.

## Coherencia con el README

El README (en español) documenta reglas, controles y constantes. Si cambias `COLS`, `ROWS` o `BLOCK`, hay que actualizar también `width`/`height` del canvas en `index.html`. Si cambias reglas de puntuación o velocidad, actualiza la sección "Cómo funciona" del README.
