# ATOM: Misión Marte (Backend)

Servidor Node.js + Express del juego ATOM: Misión Marte. El juego (Angular + Three.js) está en el repositorio
ATOM-Mision-Marte-Frontend.

## Qué hace
- `GET /api/health`: responde `{"status":"ok"}`.
- `POST /api/results`: recibe `{ "score": número entero entre 0 y 2000, "mission": 5 }` y lo guarda con fecha en
  `data/results.json` (conserva los últimos 100). Si el cuerpo no es válido responde 400.
- Sirve la carpeta `dist` (el juego compilado) si existe junto a `server.mjs`.

## Requisitos
Node.js y npm.

## Ejecutar
```powershell
npm.cmd install
npm.cmd start
```
Por defecto escucha en http://localhost:3000. Para otro puerto: `$env:PORT=3004; npm.cmd start`.

## Ver el juego completo con el backend
Compila el frontend (`npm.cmd run build` en ATOM-Mision-Marte-Frontend), copia la carpeta `dist` generada junto a
`server.mjs` de este repositorio y ejecuta `npm.cmd start`.
