# App instalable — Intervenciones farmacéuticas HDV

Página mínima que convierte la web app de Apps Script en una app instalable en el celular (ícono, pantalla completa, código de acceso recordado). No guarda datos de pacientes: solo el cascarón y el código de acceso del QF en el teléfono.

## Implementación
1. Desplegar la web app de Apps Script (v0.4.0 o superior) y copiar la dirección que termina en `/exec`.
2. Pegar esa dirección en `config.js` (`URL_APP`).
3. Publicar esta carpeta en una dirección https (GitHub Pages o hdv.gov.co).
4. En Apps Script, Configuración del proyecto, Propiedades del script: `ORIGEN_APP` = origen de la página publicada, sin ruta (ejemplo: `https://usuario.github.io`). Sin esta propiedad la app funciona, pero no recuerda el código fuera del marco.

## Instalación en el celular (una sola vez)
- Android (Chrome): abrir el enlace, menú ⋮, «Instalar app» o «Agregar a pantalla principal».
- iPhone (Safari): abrir el enlace, botón Compartir, «Agregar a inicio».
- Abrir la app e ingresar el código personal de acceso.

## Límites
- Requiere conexión: los registros se guardan en la hoja institucional en el momento.
- Si se cambia el ícono o el manifiesto, subir la versión en `sw.js` (`CACHE`).
