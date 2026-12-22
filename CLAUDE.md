# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Proyecto

Sistema de Mapeo de Almacén WMS para la Corporación Hacia un Valle Solidario (CHVS). Visualiza zonas del almacén (cuartos fríos y pisos) con códigos de barras generados dinámicamente y permite impresión por zona.

## Cómo ejecutar

No hay build ni servidor de desarrollo — son páginas HTML estáticas. Abrirlas directamente en el navegador:

```
start index.html
```

**Importante:** `app.js` usa `fetch('data/manifest.json')`, por lo que `index.html` requiere un servidor HTTP local para funcionar correctamente (CORS bloquea `fetch` desde `file://`). Usar:

```
npx serve .
# o
python -m http.server 8080
```

`barcoder.html`, `tarjetas-codigos.html` y `tarjetas-usuarios.html` no hacen fetch y funcionan directamente desde `file://`.

No hay tests, linter ni `package.json`. Verificar cambios abriendo la página en el navegador (y la vista previa de impresión para cambios en `@media print`).

`AGENTS.md` es una versión antigua de este archivo (de cuando todo vivía en `index.html` con solo G–J); no reflejarla como verdad.

## Arquitectura: cuatro páginas independientes

Se enlazan entre sí con botones `<a href>` en el header de cada página.

### `index.html` — Mapa visual del almacén
Página principal. Carga datos vía `fetch` y renderiza el mapa.

- **`styles.css`** — CSS puro. Define las dimensiones fijas de cada grid (140×95px por celda), el panel colapsable, y un bloque `@media print` extenso con impresión general e individual.
- **`app.js`** — Vanilla JS. Funciones clave:
  - `inicializarAplicacion()` — lee `data/manifest.json`, carga todos los archivos JSON listados en paralelo (`Promise.all`), aplana los arrays y popula el textarea.
  - `generarMapa()` — parsea el textarea, crea un `<div>` con SVG (JsBarcode CODE128) por cada ítem y lo coloca en el grid con `gridColumn`/`gridRow`.
  - `abrirModal(codigo, zona, nivel, columna)` / `cerrarModal()` — zoom del código de barras en modal para escanear con celular.
  - `imprimirCuarto(idCuarto)` — para zonas pequeñas (G, H, I, J): añade `body.impresion-individual` y `.imprimir-activo` al cuarto, llama `window.print()`. Para zonas grandes (K, L, M, N, Panadería, Aseo): llama `crearSegmentosImpresionSiAplica()` primero.
  - `crearSegmentosImpresionSiAplica(idCuarto)` — para grids grandes, recorta en páginas de 4×4 celdas clonando el cuarto original en un `#contenedor-impresion-temporal`.
  - `togglePanel()` — colapsa/expande el panel izquierdo.

### `barcoder.html` — Catálogo de inventario
Muestra todos los códigos agrupados por categoría (INVASEO, INVBIOSEGU, INVCARNES, etc.) con colores únicos por categoría. No tiene lógica de carga; los datos están hardcodeados en el array `items` del HTML. Usa Google Fonts (Bebas Neue, IBM Plex).

Cada ítem: `{d: descripción, u: unidad, t: categoría, c: código interno, b?: código de barras}`. `b` solo existe cuando el código de barras del WMS difiere del interno (EAN); el SVG codifica `b || c`. La fuente es la exportación de productos del WMS (`Productos.xlsx`: columnas Código, Código de barras, Descripción, Categoría, Unidad de manejo). Ese Excel trae la Ñ dañada (`Ã?`), hay que corregirla al regenerar.

### `tarjetas-codigos.html` — Tarjetas imprimibles
Genera hojas carta horizontal con tarjetas de 4 columnas × 2 filas (8 por hoja), optimizadas para impresión física. Usa Tailwind CDN + JsBarcode. Los códigos están hardcodeados en `CODIGOS_BASE` y `CODIGOS_NUEVOS` (se combinan y deduplican).

Para cambiar la distribución hay que mover juntos: `grid-template-rows`/`grid-template-columns` de `.card-sheet`, `porHoja` en `renderHojas()`, y los tamaños de `.tarjeta h2`, `.tarjeta svg` (`max-height`), `.tarjeta-logo` y `height` de JsBarcode. En `@media print` la hoja tiene altura fija (`calc(8.5in - 16mm - 2px)`) y se anula el padding de `<main>`; sin eso la última fila se desborda a la página siguiente. Verificar con `chrome --headless=new --print-to-pdf=salida.pdf file:///.../tarjetas-codigos.html` y revisar que el número de páginas sea `ceil(códigos / porHoja)`.

### `tarjetas-usuarios.html` — Tarjetas de usuario
Tarjetas imprimibles (9 por hoja) con código de barras de usuario y contraseña. Los datos están hardcodeados en el array `USUARIOS` del `<script>` inline; `renderHojas()` las pagina. CSS propio (sin Tailwind). La fuente original de usuarios es `data/CODIGO DE LOS USUARIOS.xlsx`.

## Datos: `data/`

`data/manifest.json` lista todos los archivos JSON a cargar. Para añadir una nueva zona, crear el archivo JSON y agregarlo al manifest.

- `data/base.json` — zonas pequeñas: G, H, I, J, Panadería (FP) y Aseo (EP).
- `data/ubicacion_piso_{k,l,m,n}_parte_N.json` — las zonas de piso, partidas en varios archivos.
- `datos-muestra.json` (raíz) — no lo referencia ningún código; es un remanente.

Cada ítem:
```json
{ "zona": "CONGELACION_G", "codigo": "G0601", "x": 2, "y": 6, "bloque": 1 }
```

Zonas existentes: `CONGELACION_G/H`, `REFRIGERACION_I/J`, `UBICACION_PISO_K/L/M/N`, `PANADERIA_FP`, `ASEO_EP`.

## Lógica de coordenadas (crítica)

La conversión de `(x, y, bloque)` → posición CSS Grid en `generarMapa()`:

```
gridColumn = x + (bloque - 1)
```

`gridRow` varía según zona (en `app.js`):
- G, H, I, L: `7 - y` (6 niveles, y=6 queda arriba)
- J: `6 - y` (5 niveles)
- K: `3 - y` (2 niveles)
- M: `8 - y` (7 niveles)
- N: `6 - y` (5 niveles)
- Panadería, Aseo: `y` directo (y=1 arriba)
- Cualquier otra zona: `4 - y` (fallback)

Las dimensiones de cada grid están en `styles.css` (clases `.grid-frio-*`). Si se añade una nueva zona, hay que tocar: su clase CSS, el contenedor en `index.html`, y **dos** `if/else` en `generarMapa()` (cálculo de `gridRow` y el que hace `appendChild` al grid correcto). Una zona sin caso en el segundo `if/else` se descarta en silencio.

## Clases CSS clave para impresión

- `.cuarto-impresion` — cada zona; `break-after: page` en impresión general.
- `body.impresion-individual` — activa el modo un-solo-cuarto; oculta el resto.
- `.imprimir-activo` — el cuarto seleccionado ocupa `100vw × 100vh` con grids `1fr`.
- `.imprimir-segmentado` — segmentos paginados de zonas grandes (K, L, M, N, etc.).
- `.logo-cuarto-print` — logo CHVS posicionado en absoluto (esquina variable según la zona).
- `@page cuarto-i-page` — el cuarto I usa orientación portrait en impresión individual.

## Librerías externas (CDN)

- **Tailwind CSS** — `index.html`, `tarjetas-codigos.html`.
- **JsBarcode 3.11.5** — generación de códigos CODE128 en `<svg>`. En `barcoder.html` viene de cdnjs; en las demás de jsDelivr.
- **Google Fonts** — solo en `barcoder.html`.
