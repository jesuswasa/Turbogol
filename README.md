# TURBOGOL ONLINE

Prototipo web móvil de fútbol con coches, modo contra bots, controles táctiles y salas multijugador mediante WebSocket.

## Jugar en Android con mando PS5 (DualSense)

1. Empareja el DualSense con Android: mantén pulsados **PS + Create** hasta que la luz parpadee y selecciónalo en Ajustes > Bluetooth.
2. Abre el juego en un navegador Android compatible con la API Gamepad (por ejemplo, una versión reciente de Chrome).
3. Pulsa un botón del mando para que el navegador lo detecte. El indicador de la pantalla mostrará el mando conectado.

Controles (mapeo estándar de Gamepad API):
- Stick izquierdo: girar y avanzar/retroceder.
- R2: acelerar.
- L2: frenar / marcha atrás.
- ✕ (Cross): saltar.
- □ (Square): turbo.
- Options / Start: pausar y reanudar.

La compatibilidad depende del navegador, de Android y de cómo expongan el mando. Si no lo detecta, prueba Chrome actualizado y vuelve a conectar el mando antes de recargar la página. Los controles táctiles siguen disponibles.

## Servidor multijugador

Requiere Node.js 18 o posterior.

```bash
npm install
npm start
```

El servidor escucha en el puerto `8080`. Para jugar entre móviles a través de internet, despliega el servidor en un alojamiento que admita WebSocket y HTTPS/WSS, y escribe su dirección `wss://...` en el juego. `ws://localhost:8080` solo funciona en el mismo dispositivo donde corre el servidor.

## Estructura

- `public/index.html`: juego y cliente web.
- `server.js`: servidor WebSocket de salas.
