# Juegos VR
- `index.html`: menú para elegir juego.
- `zombies/index.html`, `patos/index.html` y `retro/index.html`: cada juego completo en un solo archivo.
- `fuente.zip`: código por módulos y recursos. Para regenerar un juego: descomprime `fuente.zip`, entra en `fuente/zombies` (o `patos`, `retro`), ejecuta `python3 build.py` y copia `out/index.html`.

**GitHub Pages:** sube todo el contenido de esta carpeta a la raíz del repositorio y activa Pages en Settings. Hace falta internet para cargar three.js.

**Teléfono y tableta:** joysticks y botones en pantalla, y puntería moviendo el equipo. El giroscopio solo funciona con HTTPS (GitHub Pages sí lo tiene); en iPhone y iPad hay que aceptar el permiso de movimiento.
