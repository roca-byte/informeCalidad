# Carga rápida de hallazgos desde la lista de verificación — Diseño

## Por qué

Hoy marcar un punto NC en la lista de verificación y cargar el hallazgo (descripción, foto,
acción correctiva) son dos pasos separados que repiten sector y punto: tocás NC en la matriz
(`auditoria.js`, `pintarMatriz`) y por otro lado elegís de nuevo sector y punto en el formulario
"Nuevo desvío" (`app.js`). El objetivo es que un solo toque te lleve directo a escribirlo, y
después vuelvas a la lista sin perder el lugar.

## Qué entra

- Tocar **NC** sobre un punto (marca nueva, no al destocarla) prellena `#sector`, `#tipo`='NC'
  y `#pto` con ese punto, muestra el bloque de tipo/punto, hace scroll suave hasta el
  formulario "Nuevo desvío" y pone el foco en "Descripción".
- Si había contenido sin guardar (descripción, acción o fotos) de otro punto o sector en el
  formulario, se confirma antes de pisarlo (mismo patrón de `confirm()` que ya usa la app).
- Al tocar "Agregar desvío" cuando el desvío se originó en esta acción rápida, la pantalla
  vuelve a deslizarse suave hasta la lista de verificación del mismo sector, lista para seguir
  marcando.
- Editar un desvío ya cargado (tocándolo en "Desvíos de la recorrida") sigue funcionando igual
  que hoy, sin cambios.

## Qué NO entra (no-goals)

- Nada de mini-formulario dentro de la lista (opción descartada: duplicar fotos/frases por
  punto es mucho más código y riesgo para una app que se mantiene simple a propósito).
- No se toca el formulario en sí (campos, fotos, frases) ni el PDF.
- Marcar C, N/A o NV no abre nada — solo NC, porque es el único estado que normalmente
  necesita un hallazgo con texto.
- Destocar una marca NC (tocarla de nuevo para borrarla) no reabre el formulario.

## Restricciones

- Sin frameworks ni dependencias nuevas (HTML + CSS + JS puro, como el resto de la app).
- Mismo estilo de código ya existente: `confirm()` para confirmaciones destructivas,
  `scrollTo`/`scrollIntoView` con `behavior:'smooth'` para desplazamientos.
- Subir la versión `V` en `sw.js` al terminar (no hace falta tocar `FILES`: no se agregan
  archivos nuevos servidos por la PWA).
- El repositorio no tiene framework de tests ni build; la verificación es manual/Playwright,
  igual que ya se usa para las capturas de `docs/GUIA.md` (`tools/demo.js`,
  `tools/servidor.js`, `tools/ejemplo.js`).

## Dónde toca

- `auditoria.js`: el handler de click de `#matriz` (para detectar la marca NC nueva) y dos
  funciones nuevas en `Aud`: `cargarRapido(sector, n)` y `volverALaLista()`.
- `app.js`: el handler de `#guardar` (para saber si tiene que volver a scrollear al terminar).
- No hace falta tocar `index.html` ni `checklist.js`.
