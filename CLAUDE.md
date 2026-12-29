# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Proyecto

Clon de Asteroids en canvas HTML5 puro: sin dependencias, sin bundler, sin tests, sin linter. Todo el código está en `game.js` (~420 líneas), cargado por `index.html` (canvas fijo de 800x600). El README y los comentarios del código están en español.

## Ejecutar

Abrir `index.html` en el navegador, o `npx serve .` y visitar `http://localhost:3000`. No hay paso de build.

## Arquitectura (`game.js`)

- **Bucle**: `loop(ts)` con `requestAnimationFrame` llama a `update(dt)` y `draw()`; `dt` está en segundos.
- **Máquina de estados** (`state`): `'playing' | 'dead' | 'gameover'`. `update()` se ramifica según el estado; en `dead` solo corre un temporizador (`deadTimer`) y luego `ship.reset()`; en `gameover` Espacio reinicia con `initGame()`.
- **Entidades** como clases con `update(dt)`/`draw()` y bandera `dead`: `Ship`, `Bullet`, `Asteroid`, `PowerUp`, `Particle`. Las listas (`bullets`, `asteroids`, `powerUps`, `particles`) se filtran por `dead` en cada frame; las colisiones usan distancia circular (`dist`) y las divisiones de asteroides se acumulan en `newAsteroids` para añadirlas después del bucle.
- **Mundo toroidal**: las posiciones se envuelven con `wrap(v, max)`.
- **Tamaños de asteroide** (1=pequeño, 2=mediano, 3=grande): `RADII`, `SPEEDS` y `POINTS` son arreglos indexados por tamaño (índice 0 sin uso).
- **Input**: `keys` (estado sostenido) y `justPressed` (flanco); consumir un pulso único con `pressed(code)`, que lo limpia al leerlo.
- La colisión nave-asteroide usa `a.radius * 0.82` y se omite mientras `ship.invincible > 0`.

## Notas

Hay dos power-ups, ambos instancias de `PowerUp` según `type`: `'triple'` (Disparo Triple, uno garantizado por nivel, vía `tripleCountdown`) y `'shield'` (Escudo Temporal, 5% por asteroide destruido y máximo uno por nivel, vía `shieldSpawned`). La estrella fugaz se eliminó del código (commit `13e713f`), aunque el README todavía la menciona.
