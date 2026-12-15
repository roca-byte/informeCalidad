# Agregar desvío desde archivo Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Un botón en `informeCalidad` que lee un `.json` con un solo desvío (sector, descripción, acción y foto) y lo agrega a la lista actual, sin tocar nada más — para que el artefacto "Foto → informeCalidad" pueda alimentar la app directo, sin copiar y pegar.

**Architecture:** Todo el cambio vive en `index.html` (un botón más, mismo patrón de label+input oculto que "Importar datos") y `app.js` (un validador y un handler nuevos). No toca `cfg`, `Aud.datos` ni `nombre`: solo hace `items.push(...)`.

**Tech Stack:** HTML + CSS + JavaScript puro (sin frameworks). Verificación manual con Playwright, reutilizando `tools/servidor.js` y `tools/ejemplo.js`.

**Spec:** `docs/superpowers/specs/2026-12-15-agregar-desvio-archivo-design.md`

## Global Constraints

- Sin frameworks ni dependencias nuevas.
- Interfaz en español.
- Es una operación **aditiva**: nunca pide `confirm()`, nunca toca `cfg`, `Aud.datos` ni `nombre`, nunca reordena ni borra items existentes.
- Formato del archivo: `{formato:'desvio-informeCalidad', version:1, sector, desc, acc, fotos:[{d,w,h}]}` (distinto del formato de backup: sin `items`/`cfg`, para no confundirlos).
- Subir la versión `V` en `sw.js` al terminar (de `'informe-planta-v28'` a `'informe-planta-v29'`; no hace falta tocar `FILES`).
- El script de verificación (Playwright) es material de prueba, no se commitea al repo.

## Review Focus

- Un archivo que no es JSON válido, o al que le falta `sector`/`desc`/`acc`/`fotos`: error claro en `#msg`, no se agrega nada a `items`.
- Una foto con `w`/`h` que no son números (archivo editado a mano): se rechaza entero, no se agrega un desvío con una foto que después rompería el armado del PDF.
- Agregar nunca pide `confirm()` ni toca `cfg`, `Aud.datos` o `nombre` (es aditivo, a diferencia de "Importar datos").
- Agregar sobre una lista que ya tiene desvíos los deja intactos: no se reordenan ni se pisan, el nuevo queda al final.
- El campo `d` de la foto agregada se escapa igual que cualquier otro (ya se corrigió en `render()` para "Importar datos"; hay que confirmar que cubre también esta vía de entrada nueva).

---

## Task 1: Agregar desvío desde archivo

**Files:**
- Modify: `index.html`
- Modify: `app.js`
- Modify: `sw.js`
- Test: script de Playwright (no se commitea)

**Interfaces:**
- Consume: `items` (array), `persist()`, `render()`, `msg()`, `$(id)` (ya existentes en `app.js`).
- Produce: `function desvioValido(o)` en `app.js` (valida `o.formato==='desvio-informeCalidad'`, `o.version===1`, `sector`/`desc`/`acc` strings, `fotos` array donde cada foto tiene `d` string y `w`/`h` números); wireado al `change` de `$('agregarDesvio')`.

- [ ] **Step 1: Escribir el script de prueba (falla porque `#agregarDesvio` no existe)**

Guardar como `/tmp/claude-0/s/480007732616/scratchpad/test-agregar-desvio.js`:

```js
const { chromium } = require('playwright');
const { servidor } = require('/home/user/informeCalidad/tools/servidor');
const Ejemplo = require('/home/user/informeCalidad/tools/ejemplo');
const fs = require('fs');
const path = require('path');
const os = require('os');

const assert = (cond, msg) => { if (!cond) throw new Error(msg) };
const archivoTemp = (obj) => { const p = path.join(os.tmpdir(), 'desvio-' + Date.now() + Math.random() + '.json');
  fs.writeFileSync(p, typeof obj === 'string' ? obj : JSON.stringify(obj)); return p; };

(async () => {
  const srv = servidor().listen(0);
  const url = 'http://127.0.0.1:' + srv.address().port + '/';
  const browser = await chromium.launch({ executablePath: '/opt/pw-browsers/chromium' });
  const page = await browser.newPage();
  await page.goto(url);
  await page.waitForFunction(() => typeof CHECKLIST !== 'undefined');
  await page.evaluate(Ejemplo.cargarEnPagina, Ejemplo.paqueteAuditoria());
  await page.reload();
  await page.waitForSelector('#lista .card');

  const nAntes = +(await page.$eval('#n', e => e.textContent));
  const cardsAntes = await page.$$eval('#lista .card', els => els.length);
  const cfgAntes = await page.evaluate(() => localStorage.getItem('informe_config'));
  const audAntes = await page.evaluate(() => localStorage.getItem('informe_auditoria_v1'));

  // Un confirm() inesperado se auto-cancela (Playwright sin listener); si el handler
  // llegara a llamarlo, lo detectamos igual sobreescribiendo window.confirm.
  await page.evaluate(() => { window.__confirmLlamado = false;
    const original = window.confirm; window.confirm = (...a) => { window.__confirmLlamado = true; return original(...a); }; });

  // Caso 1: archivo que no es JSON -> error, no agrega nada
  await page.setInputFiles('#agregarDesvio', archivoTemp('esto no es json'));
  await page.waitForTimeout(300);
  assert((await page.$eval('#msg', e => e.textContent)).length > 0, 'no avisó error con un archivo no-JSON');
  assert(+(await page.$eval('#n', e => e.textContent)) === nAntes, 'un archivo no-JSON agregó un desvío');

  // Caso 2: forma inválida (falta "acc") -> error, no agrega nada
  await page.setInputFiles('#agregarDesvio', archivoTemp({ formato: 'desvio-informeCalidad', version: 1, sector: 'A', desc: 'd', fotos: [] }));
  await page.waitForTimeout(300);
  assert((await page.$eval('#msg', e => e.textContent)).length > 0, 'no avisó error con forma inválida (sin acc)');
  assert(+(await page.$eval('#n', e => e.textContent)) === nAntes, 'una forma inválida agregó un desvío');

  // Caso 3: foto con w/h no numéricos -> error, no agrega nada
  await page.setInputFiles('#agregarDesvio', archivoTemp({ formato: 'desvio-informeCalidad', version: 1, sector: 'A', desc: 'd', acc: 'a',
    fotos: [{ d: 'data:image/jpeg;base64,xx', w: 'ancho', h: 100 }] }));
  await page.waitForTimeout(300);
  assert(+(await page.$eval('#n', e => e.textContent)) === nAntes, 'una foto con w no numérico agregó un desvío');

  // Caso 4: archivo válido, con foto con payload de inyección en "d" -> se agrega, al final,
  // sin pedir confirm(), sin tocar cfg/auditoria, sin tocar los desvíos existentes, y el
  // payload no se ejecuta (ver fix de escape en render())
  const valido = { formato: 'desvio-informeCalidad', version: 1, sector: 'Depósito', desc: 'Desvío agregado desde archivo', acc: 'Acción sugerida',
    fotos: [{ d: 'x" onerror="window.__xssAgregar=1', w: 900, h: 1200 }] };
  await page.setInputFiles('#agregarDesvio', archivoTemp(valido));
  await page.waitForTimeout(400);

  assert(await page.evaluate(() => window.__confirmLlamado) === false, 'agregar desde archivo pidió confirm(), debería ser aditivo');
  assert(+(await page.$eval('#n', e => e.textContent)) === nAntes + 1, 'no se agregó el desvío válido');
  const cardsNuevas = await page.$$eval('#lista .card', els => els.length);
  assert(cardsNuevas === cardsAntes + 1, 'la lista no creció en exactamente 1 desvío');
  const listaNueva = await page.$eval('#lista', e => e.innerHTML);
  assert(listaNueva.includes('Se observa derrame de producto'), 'un desvío que ya estaba cargado desapareció de la lista');
  assert(listaNueva.includes('Desvío agregado desde archivo'), 'no se ve el desvío agregado en la lista');
  assert(await page.evaluate(() => window.__xssAgregar) === undefined, 'el payload de la foto agregada se ejecutó (falta escapar)');
  assert(await page.evaluate(() => localStorage.getItem('informe_config')) === cfgAntes, 'agregar desde archivo tocó la configuración');
  assert(await page.evaluate(() => localStorage.getItem('informe_auditoria_v1')) === audAntes, 'agregar desde archivo tocó la auditoría');

  await browser.close(); srv.close();
  console.log('OK');
})().catch(e => { console.error('FAIL', e.message); process.exit(1); });
```

- [ ] **Step 2: Correr el script y verificar que falla**

Run: `cd /home/user/informeCalidad && NODE_PATH=/opt/node-tools/node_modules node /tmp/claude-0/s/480007732616/scratchpad/test-agregar-desvio.js`
Expected: FAIL (timeout en `page.setInputFiles('#agregarDesvio', ...)`: el elemento no existe).

- [ ] **Step 3: Implementar**

En `index.html`, agregar una fila nueva después de la fila de "Exportar datos"/"Importar datos" (la de la línea ~101):

```html
<div class="row"><label class="btn" style="margin:0">➕ Agregar desvío desde archivo<input type="file" id="agregarDesvio" accept="application/json,.json" hidden></label></div>
```

En `app.js`, después del handler de `$('importar')` de la función de backup, agregar:

```js
function desvioValido(o){
  return !!(o&&typeof o==='object'&&o.formato==='desvio-informeCalidad'&&o.version===1
    &&typeof o.sector==='string'&&typeof o.desc==='string'&&typeof o.acc==='string'
    &&Array.isArray(o.fotos)&&o.fotos.every(f=>f&&typeof f.d==='string'&&typeof f.w==='number'&&typeof f.h==='number'))
}
$('agregarDesvio').addEventListener('change',e=>{
  const f=e.target.files[0];e.target.value='';if(!f)return;
  const r=new FileReader();
  r.onload=()=>{
    let d;try{d=JSON.parse(r.result)}catch(err){msg('Ese archivo no es un desvío válido.');return}
    if(!desvioValido(d)){msg('Ese archivo no es un desvío válido.');return}
    items.push({sector:d.sector,desc:d.desc,acc:d.acc,fotos:d.fotos});
    persist();render();msg('Desvío agregado.');
  };
  r.readAsText(f);
});
```

Subir la versión `V` de `sw.js` (de `'informe-planta-v28'` a `'informe-planta-v29'`).

- [ ] **Step 4: Correr el script y verificar que pasa**

Run: `cd /home/user/informeCalidad && NODE_PATH=/opt/node-tools/node_modules node /tmp/claude-0/s/480007732616/scratchpad/test-agregar-desvio.js`
Expected: `OK` impreso, código de salida 0.

- [ ] **Step 5: Commit**

```bash
git add index.html app.js sw.js
git commit -m "Agregar desvío desde archivo (aditivo, para el artefacto Foto → informeCalidad)"
```
