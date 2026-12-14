# Carga rápida de hallazgos desde la lista de verificación Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Al tocar NC en un punto de la lista de verificación, abrir el formulario "Nuevo desvío" ya prellenado con sector/tipo/punto y, al guardarlo, volver automáticamente a la lista para seguir marcando.

**Architecture:** Todo el cambio vive en dos archivos ya existentes (`auditoria.js`, `app.js`); no hay backend ni build. El flujo usa el mismo formulario global de siempre (no uno nuevo por punto) y se apoya en `scrollIntoView({behavior:'smooth'})` para los dos saltos de pantalla (ida y vuelta).

**Tech Stack:** HTML + CSS + JavaScript puro (sin frameworks). Verificación manual con Playwright, reutilizando `tools/servidor.js` y `tools/ejemplo.js` (el repo no tiene framework de tests ni build).

**Spec:** `docs/superpowers/specs/2026-12-14-carga-rapida-checklist-design.md`

## Global Constraints

- Sin frameworks ni dependencias nuevas.
- No tocar `index.html` ni `checklist.js`.
- Mismo estilo ya usado en la app: `confirm()` para confirmaciones, `scrollIntoView({behavior:'smooth'})` para desplazamientos.
- Solo **NC** dispara el prellenado; C, N/A y NV no tocan el formulario.
- Destocar una marca NC (tocarla de nuevo) no reabre el formulario.
- Subir la versión `V` en `sw.js` al terminar (no hace falta tocar `FILES`).
- Los scripts de verificación (Playwright) son material de prueba, no se commitean al repo.

## Review Focus

- Tocar NC una segunda vez sobre un punto ya marcado NC (para destocarlo) no debe reabrir ni prellenar el formulario.
- Tocar C, N/A o NV sobre un punto no debe tocar el formulario para nada.
- Editar un desvío ya cargado desde "Desvíos de la recorrida" (botón "Editar") no debe disparar el scroll-back a la lista al guardar (solo debe hacerlo un guardado que vino de la carga rápida).
- Guardar con la descripción vacía (el usuario toca NC y de inmediato "Agregar desvío" sin escribir nada): la validación existente (`sector`, `desc` o `fotos`) ya deja pasar esto porque el sector queda prellenado; el comportamiento no cambia a propósito, pero queda fijado con un test para que sea una decisión visible y no un efecto colateral silencioso.
- Un borrador sin guardar para el **mismo** sector y punto (el usuario ya estaba completando ese punto y vuelve a tocar su botón NC) no debe disparar la confirmación de "¿reemplazar?": no hay nada que reemplazar.

---

## Task 1: `Aud.cargarRapido` — prellenado hacia adelante

**Files:**
- Modify: `auditoria.js`

**Interfaces:**
- Consumes (de `app.js`, ya cargado cuando esto se ejecuta): `$(id)`, `fotos` (array), `editIdx` (number|null), `resetForm()`.
- Consumes (de `auditoria.js`, ya existentes): `this.pintarGuia()`.
- Produces: `Aud.rapido` (boolean, arranca en `false`), `Aud.cargarRapido(sector: string, n: string)`.

- [ ] **Step 1: Escribir el script de prueba (falla porque `cargarRapido` todavía no existe)**

Guardar como `/tmp/claude-0/s/480007732616/scratchpad/test-cargar-rapido.js`:

```js
const { chromium } = require('playwright');
const { servidor } = require('/home/user/informeCalidad/tools/servidor');
const Ejemplo = require('/home/user/informeCalidad/tools/ejemplo');

const assert = (cond, msg) => { if (!cond) throw new Error(msg) };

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
  await page.click('#secChips button[data-s="Envasado"]');

  // Caso 1: tocar NC en un punto sin marcar (8: 'C' por defecto en Envasado) prellena y scrollea
  const scrollAntes = await page.evaluate(() => scrollY);
  await page.click('#matriz button[data-n="8"][data-e="NC"]');
  await page.waitForTimeout(400);
  assert(await page.$eval('#sector', e => e.value) === 'Envasado', 'sector no se prellenó');
  assert(await page.$eval('#tipo', e => e.value) === 'NC', 'tipo no se prellenó');
  assert(await page.$eval('#pto', e => e.value) === '8', 'punto no se prellenó');
  assert(await page.evaluate(() => document.activeElement.id) === 'desc', 'el foco no quedó en Descripción');
  assert(await page.evaluate(() => scrollY) > scrollAntes + 100, 'no hizo scroll hacia el formulario');

  // Caso 2: con un borrador sin guardar, tocar NC en OTRO punto pide confirmar; si se cancela no pisa nada
  await page.fill('#desc', 'Borrador de prueba');
  page.once('dialog', d => d.dismiss());
  await page.click('#matriz button[data-n="4"][data-e="NC"]');
  await page.waitForTimeout(200);
  assert(await page.$eval('#pto', e => e.value) === '8', 'canceló la confirmación pero igual pisó el borrador');
  assert(await page.$eval('#desc', e => e.value) === 'Borrador de prueba', 'canceló pero perdió el texto');

  // Si se acepta (con OTRO punto todavía sin marcar, el 9), sí pisa el borrador
  page.once('dialog', d => d.accept());
  await page.click('#matriz button[data-n="9"][data-e="NC"]');
  await page.waitForTimeout(200);
  assert(await page.$eval('#pto', e => e.value) === '9', 'no cargó el nuevo punto tras aceptar');
  assert(await page.$eval('#desc', e => e.value) === '', 'no vació el borrador viejo tras aceptar');

  // Caso 3: un borrador sin guardar para el MISMO sector y punto (el 9, recién cargado) no pide
  // confirmar. Se registra un listener que marca si apareció CUALQUIER diálogo, porque un
  // confirm() no atendido Playwright lo cancela solo: si solo mirara que el texto no cambió, un
  // bug que preguntara de más pasaría igual (cancelar y no preguntar devuelven el mismo estado).
  let huboDialogo = false;
  const marcarDialogo = d => { huboDialogo = true; d.dismiss(); };
  page.on('dialog', marcarDialogo);
  await page.fill('#desc', 'Sigo completando el punto 9');
  await page.click('#matriz button[data-n="9"][data-e="NC"]');   // ya está NC: esto lo destoca, no reabre
  await page.click('#matriz button[data-n="9"][data-e="NC"]');   // lo vuelve a marcar NC: mismo punto, no debe preguntar
  await page.waitForTimeout(200);
  page.off('dialog', marcarDialogo);
  assert(!huboDialogo, 'pidió confirmar para el mismo sector y punto, no debería');
  assert(await page.$eval('#desc', e => e.value) === 'Sigo completando el punto 9', 'perdió el borrador del mismo punto');

  // Caso 4: marcar C, N/A o NV no toca el formulario
  await page.fill('#desc', 'No debe tocarse');
  await page.click('#matriz button[data-n="2"][data-e="C"]');
  await page.click('#matriz button[data-n="2"][data-e="NA"]');
  await page.click('#matriz button[data-n="2"][data-e="NV"]');
  await page.waitForTimeout(200);
  assert(await page.$eval('#desc', e => e.value) === 'No debe tocarse', 'C/N/A/NV tocó el formulario');

  // Caso 5: destocar una marca NC (tocarla de nuevo) no reabre el formulario
  await page.fill('#sector', '');   // limpio para detectar un reprellenado espurio
  await page.click('#matriz button[data-n="4"][data-e="NC"]');   // la destoca (ya estaba NC)
  await page.waitForTimeout(200);
  assert(await page.$eval('#sector', e => e.value) === '', 'destocar una marca NC reabrió el formulario');

  // Caso 6: guardar sin escribir descripción igual se guarda (el sector prellenado ya alcanza
  // para pasar la validación existente de app.js). Es un efecto colateral aceptado, no un bug:
  // queda fijado acá para que sea una decisión visible, no silenciosa. Se limpia la descripción
  // que quedó de los casos anteriores para que este caso arranque sin borrador (si no, el
  // confirm() de "reemplazar borrador" se interpondría y el caso dejaría de ser representativo).
  await page.fill('#desc', '');
  const nAntes = await page.$eval('#n', e => e.textContent);
  await page.click('#matriz button[data-n="1"][data-e="NC"]');
  await page.waitForTimeout(400);
  await page.click('#guardar');
  await page.waitForTimeout(200);
  assert(await page.$eval('#n', e => e.textContent) === String(+nAntes + 1), 'guardar con descripción vacía no debería bloquearse (comportamiento esperado, no un bug)');

  await browser.close(); srv.close();
  console.log('OK');
})().catch(e => { console.error('FAIL', e.message); process.exit(1); });
```

- [ ] **Step 2: Correr el script y verificar que falla**

Run: `cd /home/user/informeCalidad && NODE_PATH=/opt/node-tools/node_modules node /tmp/claude-0/s/480007732616/scratchpad/test-cargar-rapido.js`
Expected: FAIL (assert "sector no se prellenó" o similar — `cargarRapido` todavía no existe).

- [ ] **Step 3: Implementar en `auditoria.js`**

Agregar `rapido:false,` a las propiedades del objeto `Aud` (junto a `datos:null, puntos:{}, sector:'',`).

Agregar el método `cargarRapido(sector, n)`: si hay contenido sin guardar (`$('desc').value.trim()`, `$('acc').value.trim()` o `fotos.length`) y no es el mismo sector+punto que ya está puesto (y no se está editando, `editIdx===null`), pedir confirmación con `confirm()`; si cancela, salir sin hacer nada. Si sigue: `resetForm()`, poner `$('sector').value=sector`, `$('tipo').value='NC'`, `$('pto').value=n`, llamar a `this.pintarGuia()`, poner `this.rapido=true`, hacer `scrollIntoView({behavior:'smooth',block:'start'})` sobre la sección que contiene `#ftitle`, y enfocar `#desc` (con un pequeño `setTimeout` de ~300 ms para no pelear con el scroll suave).

En `enlazar()`, en el handler de click de `#matriz`: antes de aplicar la marca, guardar si es una marca nueva (`est[n]!==v`); después de `this.guardar();this.pintarMatriz();this.pintarChips();`, si la marca era nueva y `v==='NC'`, llamar a `this.cargarRapido(s,n)`.

- [ ] **Step 4: Correr el script y verificar que pasa**

Run: `cd /home/user/informeCalidad && NODE_PATH=/opt/node-tools/node_modules node /tmp/claude-0/s/480007732616/scratchpad/test-cargar-rapido.js`
Expected: `OK` impreso, código de salida 0.

- [ ] **Step 5: Commit**

```bash
git add auditoria.js
git commit -m "Prellenar el formulario de desvío al marcar NC en la lista"
```

---

## Task 2: Volver a la lista al guardar

**Files:**
- Modify: `auditoria.js`
- Modify: `app.js`
- Modify: `sw.js`

**Interfaces:**
- Consumes: `Aud.rapido` (de la Task 1).
- Produces: `Aud.volverALaLista()`.

- [ ] **Step 1: Escribir el script de prueba (falla porque todavía no vuelve a la lista)**

Guardar como `/tmp/claude-0/s/480007732616/scratchpad/test-volver-lista.js`:

```js
const { chromium } = require('playwright');
const { servidor } = require('/home/user/informeCalidad/tools/servidor');
const Ejemplo = require('/home/user/informeCalidad/tools/ejemplo');

const assert = (cond, msg) => { if (!cond) throw new Error(msg) };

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
  await page.click('#secChips button[data-s="Envasado"]');

  // Caso 1: guardar un hallazgo cargado por carga rápida vuelve a la lista
  await page.click('#matriz button[data-n="8"][data-e="NC"]');
  await page.waitForTimeout(400);
  const scrollFormulario = await page.evaluate(() => scrollY);
  await page.fill('#desc', 'Prueba automática de carga rápida.');
  await page.click('#guardar');
  await page.waitForTimeout(400);
  assert(await page.evaluate(() => scrollY) < scrollFormulario - 100, 'no volvió a la lista al guardar');
  assert((await page.$eval('#lista', e => e.innerHTML)).includes('Punto N° 8'), 'no se guardó el hallazgo');
  assert(await page.evaluate(() => Aud.rapido) === false, 'Aud.rapido no se reseteó tras guardar');

  // Caso 2: editar un desvío ya cargado NO dispara el scroll-back (editar ya hace scrollTo(top:0);
  // si guardar la edición volviera a la lista, scrollY saltaría al offset de #matriz, que no es 0)
  await page.click('#lista .card:last-child button[data-a="e"]');
  await page.waitForTimeout(400);   // deja terminar el scrollTo(top:0) propio de "Editar"
  const scrollTrasEditar = await page.evaluate(() => scrollY);
  await page.fill('#desc', 'Editado por la prueba automática.');
  await page.click('#guardar');
  await page.waitForTimeout(400);
  const scrollTrasGuardarEdicion = await page.evaluate(() => scrollY);
  assert(Math.abs(scrollTrasGuardarEdicion - scrollTrasEditar) < 50, 'guardar una edición disparó un scroll que no le corresponde (¿Aud.rapido quedó true?)');

  await browser.close(); srv.close();
  console.log('OK');
})().catch(e => { console.error('FAIL', e.message); process.exit(1); });
```

- [ ] **Step 2: Correr el script y verificar que falla**

Run: `cd /home/user/informeCalidad && NODE_PATH=/opt/node-tools/node_modules node /tmp/claude-0/s/480007732616/scratchpad/test-volver-lista.js`
Expected: FAIL (assert "no volvió a la lista al guardar").

- [ ] **Step 3: Implementar**

En `auditoria.js`, agregar el método `volverALaLista()` a `Aud`: hacer `scrollIntoView({behavior:'smooth',block:'start'})` sobre la sección que contiene `#matriz`.

En `app.js`, en `$('guardar').onclick`, justo después de `Aud.alGuardarDesvio(it);persist();`, leer `const rapido=Aud.rapido;Aud.rapido=false;` antes de `resetForm();render();msg('Desvío guardado.');`, y al final, si `rapido` era `true`, llamar a `Aud.volverALaLista()`.

Subir la versión `V` de `'informe-planta-v26'` a `'informe-planta-v27'` en `sw.js` (no hace falta tocar `FILES`: no se agregan archivos nuevos).

- [ ] **Step 4: Correr el script y verificar que pasa**

Run: `cd /home/user/informeCalidad && NODE_PATH=/opt/node-tools/node_modules node /tmp/claude-0/s/480007732616/scratchpad/test-volver-lista.js`
Expected: `OK` impreso, código de salida 0.

- [ ] **Step 5: Correr también el script de la Task 1, para confirmar que nada se rompió**

Run: `cd /home/user/informeCalidad && NODE_PATH=/opt/node-tools/node_modules node /tmp/claude-0/s/480007732616/scratchpad/test-cargar-rapido.js`
Expected: `OK` impreso, código de salida 0.

- [ ] **Step 6: Commit**

```bash
git add auditoria.js app.js sw.js
git commit -m "Volver a la lista de verificación al guardar un hallazgo de carga rápida"
```
