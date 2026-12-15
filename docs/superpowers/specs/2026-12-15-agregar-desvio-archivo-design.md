# Agregar desvío desde archivo — diseño corto

**Intención y por qué:** cerrar el circuito entre el artefacto "Foto → informeCalidad"
(herramienta personal que analiza una foto y sugiere sector/descripción/acción) y la
app: hoy solo se puede copiar y pegar el texto a mano. La idea es que el artefacto
genere un archivo que `informeCalidad` pueda sumar directo a la lista.

**Goals:**
- Un botón en `informeCalidad` que lea un `.json` con un desvío y lo **agregue** a la
  lista actual (no reemplace nada), con su foto ya en el mismo formato que usa la app.
- Que el artefacto de la foto pueda generar ese archivo.

**No-goals / anti-goals:**
- No reemplaza ni toca `items` existentes, `cfg`, auditoría ni nombre: es puramente
  aditivo. Por eso es una función distinta de "Importar datos" (que sí reemplaza
  todo), no una variante de esa.
- Por ahora, un desvío por archivo (no una lista). Si hace falta cargar varios, se
  verá más adelante.
- No incluye el punto de la lista de verificación (`pto`) en esta primera versión:
  el artefacto puede sugerir más de un punto por foto y no hay una regla clara para
  elegir cuál de ellos mandar como el punto único del desvío.

**Constraints (de AGENTS.md):** sin frameworks/dependencias nuevas, interfaz en
español, rutas relativas, subir `V` en `sw.js`.

**Approaches considerados:**
1. **Botón aditivo nuevo, separado de "Importar datos"** (elegido). No interfiere con
   el reemplazo total ya decidido para el backup; la operación es segura (si el
   desvío agregado no sirve, se borra como cualquier otro).
2. Que "Importar datos" detecte si el archivo es un desvío suelto o un backup
   completo y actúe distinto en cada caso. Descartado: mezclar dos comportamientos
   (reemplazar vs. agregar) en un mismo botón es justo la ambigüedad que se evitó al
   diseñar el backup; dos botones con nombres claros es más simple de entender.
3. Pegado directo vía URL (el artefacto arma un link a `informeCalidad` con los
   datos). Descartado en la conversación anterior: la foto en base64 no entra
   razonablemente en una URL.

## Formato del archivo

```json
{"formato":"desvio-informeCalidad","version":1,
 "sector":"string","desc":"string","acc":"string",
 "fotos":[{"d":"data:image/jpeg;base64,...","w":900,"h":1200}]}
```

`formato` y `version` lo distinguen de un backup completo (que no tiene esos campos
y sí tiene `items`/`cfg`), para no confundir un tipo de archivo con el otro.

## Validación e import (lado `informeCalidad`)

Función `desvioValido(o)`: `o.formato==='desvio-informeCalidad'`, `o.version===1`,
`sector`/`desc`/`acc` strings, `fotos` array donde cada foto tiene `d` string y `w`/`h`
números. Si no es válido: mensaje de error en `#msg`, no se toca `items`.

Si es válido: `items.push({sector, desc, acc, fotos})`, `persist()`, `render()`,
mensaje de éxito. Sin `confirm()` (no es destructivo).

Botón: `<label class="btn">` con `<input type="file" hidden>`, mismo patrón que
"Importar datos", en su propia fila, con el texto "➕ Agregar desvío desde archivo".

## Lado del artefacto (fuera de este plan de `informeCalidad`)

Se actualiza por separado, sin pasar por este flujo de plan/TDD del repo (es una
página de Claude Artifacts, no código del repo): agrega un botón "Descargar para
informeCalidad" que reduce la foto analizada igual que `resize()` en `app.js` (máx.
1200 px, JPEG calidad .75) y arma el `.json` de arriba con el resultado del análisis.
