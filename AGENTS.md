# AGENTS.md

Contexto para agentes de IA (Claude Code, Codex, etc.) que trabajen en este repositorio.

## Qué es
PWA para armar rápido el **Informe de Estado de Planta** (desvíos de calidad) desde el celular durante la recorrida: se cargan sector, fotos, descripción, corrección y acción correctiva de cada desvío, y se genera un PDF con las fotos acomodadas solas.

## Stack y restricciones
- HTML + CSS + JavaScript puro. **Sin frameworks ni paso de build.**
- Mobile-first, funciona offline (service worker con caché). PDF con jsPDF 4.2.1 incluido local (`jspdf.umd.min.js`).
- Datos en `localStorage`: desvíos en `informe_planta_v1`; auditoría en `informe_auditoria_v1`; configuración de la empresa en `informe_config` (`{empresa, depto, logo:{d,w,h}}`, logo en PNG reducido a máx. 800x300 px); fotos reducidas a 1200 px, JPEG.
- Hosting: GitHub Pages (rutas siempre **relativas**). Interfaz y comentarios en español.
- Alcance mínimo (MVP): no agregar funciones no pedidas ni dependencias nuevas sin avisar.

## Archivos
- `index.html`, `style.css`, `app.js`: la app.
- `checklist.js`: lista de verificación de auditoría interna ISO 9001 (global `CHECKLIST`). 32 puntos de auditoría con la numeración del Excel REG-XX (faltan 17-21: son controles de QR/lote y van en controlLinea) + el 38, ejercicio de trazabilidad opcional (`ej:true`: uno por auditoría, no entra en la lista por sector).
- `frases.js`: frases rápidas (global `Frases`, reemplaza a la IA). Botones bajo "Descripción", "Corrección" y "Acción correctiva": típicas del punto elegido (`f`/`k`/`a` en `checklist.js`) + propias guardadas con "⭐ Guardar como frase" en `localStorage` `informe_frases` (`{desc:[], cor:[], acc:[]}`, máx. 40 c/u; en la corrección y la acción cada línea se guarda aparte; las guardadas antes de existir `cor` se completan con `cor:[]` al cargar). Tocar un botón **agrega** el texto (no reemplaza). La copia del punto que guarda cada desvío no incluye `f`/`k`/`a`.
- **Corrección ≠ acción correctiva (ISO 9001 10.2).** Cada desvío guarda `cor` (corrección: qué se hace con lo encontrado, una por línea), `corEst` (`'hecha'` | `'pend'` | `''`) y `acc` (acción correctiva: sobre la causa). Los desvíos viejos no tienen `cor`/`corEst`: tratarlos como vacíos, nunca exigirlos. En `checklist.js`, `k` son correcciones típicas en forma de sustantivo ("Limpieza de…", para que lean bien realizadas o pendientes) y `a` acciones sobre la causa; no mezclar. "Agregar desvío desde archivo" acepta `cor`/`corEst` opcionales en el mismo formato `version:1`.
- `auditoria.js`: **modo auditoría interna** (opcional, `cfg.auditoria`; global `Aud`). Datos en `localStorage` `informe_auditoria_v1`: `{hora, auditados, conclusion, matriz:{sector:{est:{n:'C'|'NC'|'NA'|'NV'}, lote, notifica, motivo}}, traza:{usar, producto, lote, atras, adelante, tiempo, resultado, obs}}`. En `cfg`: `codigo`, `revision`, `sectores` (texto, uno por línea; no van en el repo). Se carga antes que `app.js` pero solo define funciones: `Aud.init()` se llama desde `app.js`. Cada desvío en modo auditoría guarda `tipo` (`NC`/`OBS`/`OM`) y una **copia** del punto en `pto` (`{n,p,c,r}`), así los informes viejos no cambian si se edita la lista. El N° de hallazgo (`NC-AAMMDD-01`) se calcula con `Aud.ids()`, no se guarda. Una NC con punto marca ese punto como NC en la hoja del sector.
  - PDF en modo auditoría (orden): portada con código/rev., hora y auditor → objetivo, alcance, criterios y auditados (ISO 19011 6.5.1) → resultados por sector (% = C/(C+NC), como el Excel) → hallazgos → trazabilidad → resumen por punto → conclusión → firmas (auditor y responsable de calidad) → anexo con la lista por sector (columnas S1…S8, repite cabecera al saltar de página). Pie "Auditoría interna REG-XX Rev. 00 · fecha | nombre | Página N de T". Apagado, el PDF es el reporte diario de siempre.
  - **Trampa ya resuelta:** el sector de la lista se actualiza con `input`, no con `change`; `change` llega al tocar un botón y redibujaba la lista justo antes del toque, que se perdía.
- `brand.js`: nombre de empresa, color de acento y textos fijos del PDF. `logo.png`: logo opcional (no incluido en el repo).
- `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`: PWA.
- `GUIA_MARCA.md`: cómo reemplazar el logo y ajustar colores/textos.

## Formato del informe (respetar)
Replica la plantilla Word de la empresa (branding). El usuario carga empresa, logo y departamento en el panel **⚙️ Configuración** (`cfg` en `app.js`). Orden de prioridad del encabezado: logo de Configuración → `logo.png` → nombre de empresa de Configuración → `BRAND.empresa`. El departamento usa `BRAND.departamento` si está vacío. Los demás textos fijos y colores están en `brand.js`; no hardcodearlos en `app.js`. El logo se agrega con compresión (`'FAST'`): sin ella jsPDF lo guarda sin comprimir y el PDF pesa ~750 KB más.
- **Encabezado en cada página:** logo (o nombre de empresa) arriba a la izquierda + línea gris fina debajo. Se redibuja en cada salto de página (`drawHeader()`).
- **Portada (solo página 1):** etiqueta roja con letras espaciadas ("I N F O R M E  |  C A L I D A D"), título en Times bold 22pt a dos líneas, meta en Courier ("FECHA dd/mm/aaaa", nombre en mayúsculas, departamento), párrafo "Objetivo del relevamiento" fijo.
- **Fuente del cuerpo:** Courier (monoespaciada) en todo el contenido de los desvíos; el título usa Times; la etiqueta roja y el nombre de empresa (fallback sin logo) usan Helvetica.
- **Flujo continuo:** los desvíos NO empiezan cada uno en página nueva; el contenido fluye y el salto de página ocurre solo cuando no entra (`need()`), igual que en Word.
- Cada desvío: `DESVÍOS N°X SECTOR` (mayúsculas) con línea de color de acento debajo; "Descripción:" en cursiva + párrafo; "Registro fotográfico" en cursiva + fotos en grilla de hasta 2 columnas, cada foto escalada a un ancho de celda fijo manteniendo su proporción (alto tope 120mm), no recortada; "Corrección realizada:" / "Corrección pendiente:" / "Corrección:" (según `corEst`) en negrita + viñetas (campo `cor`); después "Acción Correctiva Propuesta:" en negrita + viñetas (una acción por línea en el campo `acc`, sin numerar). Si un campo está vacío, su bloque no sale.
- **Pie de página en cada página:** "Estado de planta · dd/mm/aaaa | NOMBRE | Página N", centrado, chico, gris. Se agrega en una segunda pasada al final (`doc.setPage(p)`) porque recién ahí se conoce el total de páginas.
- No usar los nombres japoneses de las 5S (Seiri, Seiton, etc.) en las acciones.

**Trampa ya resuelta, no reintroducir:** si un salto de página ocurre dentro de `need()` justo antes de imprimir texto, `drawHeader()` cambia la fuente activa (usa Helvetica para el nombre de empresa). `need()` guarda la fuente/tamaño activos con `doc.getFont()` antes de llamar a `drawHeader()` y los restaura después. Si se modifica `need()`, mantener ese guardado/restaurado o el texto que sigue a un salto de página sale con la tipografía equivocada.

## IA
- Se quitó (nov. 2026): la redacción propuesta no servía y casi no se usaba. No volver a agregarla sin que el usuario lo pida. En su lugar: frases rápidas (`frases.js`) y el aviso de dictado por voz del teclado del celular.

## Guía y demo
`docs/GUIA.md` (guía con capturas), `docs/img/` (capturas y `demo.gif`) y `docs/video/` se generan con `node tools/demo.js` y `node tools/video.js` (Playwright + ffmpeg + pdftoppm; ver DESARROLLO.md). Los datos de ejemplo están en `tools/ejemplo.js` y son inventados ("Planta Demo"); no agregarlos a la app. Si cambia algo visible de la app o del PDF, regenerar y revisar que la guía siga diciendo lo que la app hace.

## Reglas de trabajo
- **Nunca** poner claves de API en el repo.
- Al cambiar cualquier archivo, subir la versión de `V` en `sw.js` y mantener `FILES` al día.
- Para probar en local: `python3 -m http.server` y abrir `http://localhost:8000` (el service worker exige localhost o HTTPS).
- No incluir datos personales ni de la empresa en el repo (es público en GitHub Pages).
