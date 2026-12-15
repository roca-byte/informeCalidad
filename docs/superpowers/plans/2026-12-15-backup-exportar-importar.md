# Exportar / Importar datos Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Dos botones, "Exportar datos" e "Importar datos", que permiten mover todo el estado de un dispositivo (desvíos, configuración, auditoría y nombre) a otro mediante un archivo `.json`.

**Architecture:** Todo el cambio vive en `index.html` (dos botones) y `app.js` (armar/leer el `.json` y reemplazar `localStorage`). Reutiliza el patrón de descarga que ya usa el PDF (`<a download>` + `URL.createObjectURL`) y el patrón de "botón disfrazado de label con input oculto" que ya usa "Elegir logo". Importar reusa `resetForm()`, `render()`, `pintarCfg()` y `Aud.pintarTodo()`, que ya saben repintar todo desde `items`/`cfg`/`Aud.datos`.

**Tech Stack:** HTML + CSS + JavaScript puro (sin frameworks). Verificación manual con Playwright, reutilizando `tools/servidor.js` y `tools/ejemplo.js` (el repo no tiene framework de tests ni build).

**Spec:** `docs/superpowers/specs/2026-12-15-backup-exportar-importar-design.md`

## Global Constraints

- Sin frameworks ni dependencias nuevas.
- Interfaz en español; mismo estilo de confirmación (`confirm()`) que ya usa `#nuevo`.
- Importar siempre **reemplaza** entero: nunca mezcla desvíos ni auditoría existentes con los importados.
- Las 4 claves de `localStorage` que ya existen son la fuente de la verdad: `KEY='informe_planta_v1'` (items), `CKEY='informe_config'` (cfg), `AKEY='informe_auditoria_v1'` (Aud.datos, definida en `auditoria.js`), `NKEY='informe_nombre'` (nombre).
- Formato del backup: `{version:1, fecha, items, cfg, auditoria, nombre}`, `auditoria` es `null` si el dispositivo no tenía datos de auditoría.
- Nombre del archivo descargado: `` `informe-backup-${$('fecha').value}.json` `` (mismo campo de fecha que ya usa el nombre del PDF).
- Subir la versión `V` en `sw.js` al terminar (no hace falta tocar `FILES`: no se agregan archivos nuevos).
- Los scripts de verificación (Playwright) son material de prueba, no se commitean al repo.

## Review Focus

- Un archivo que no es JSON válido, o que es JSON pero no tiene la forma esperada (sin `items` array, por ejemplo): error claro en `#msg`, no toca nada de lo que ya había.
- Un backup con `auditoria: null` (viene de un dispositivo sin modo auditoría) importado sobre un dispositivo que sí tenía datos de auditoría cargados: tiene que quedar vacío (`Aud.vacio()`), no mezclado con lo viejo.
- Cancelar el `confirm()` de importar: no cambia nada, ni en pantalla ni en `localStorage`.
- Importar con un desvío abierto para editar (`editIdx!==null`, formulario con datos de ese desvío en pantalla): el formulario tiene que resetearse, para no quedar apuntando a un índice que ya no existe en los items importados.
- El checkbox "Modo auditoría interna" y los campos que dependen de él (código, revisión, sectores, la lista de verificación) tienen que reflejar el `cfg` importado, no el que había antes.

---

## Task 1: Exportar datos

**Files:**
- Modify: `index.html`
- Modify: `app.js`
- Test: script de Playwright (no se commitea)

**Interfaces:**
- Consume (ya existen en `app.js`/`auditoria.js`): `KEY`, `CKEY`, `NKEY`, `AKEY` (global, de `auditoria.js`), `$(id)`, `items` (array), `cfg` (objeto), `Aud.datos`.
- Produce: `function backupActual()` en `app.js`, que devuelve `{version:1, fecha:$('fecha').value, items, cfg, auditoria:Aud.datos, nombre:$('nombre').value}`; wireado a `$('exportar').onclick`.

- [ ] **Step 1: Escribir el script de prueba (falla porque `#exportar` no existe)**

Guardar como `/tmp/claude-0/s/480007732616/scratchpad/test-exportar.js`:

```js
const { chromium } = require('playwright');
const { servidor } = require('/home/user/informeCalidad/tools/servidor');
const Ejemplo = require('/home/user/informeCalidad/tools/ejemplo');
const fs = require('fs');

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

  const fecha = await page.$eval('#fecha', e => e.value);
  const [download] = await Promise.all([
    page.waitForEvent('download'),
    page.click('#exportar')
  ]);
  assert(download.suggestedFilename() === `informe-backup-${fecha}.json`, 'nombre de archivo inesperado: ' + download.suggestedFilename());
  const ruta = await download.path();
  const backup = JSON.parse(fs.readFileSync(ruta, 'utf8'));

  const esperado = await page.evaluate(() => ({
    items: JSON.parse(localStorage.getItem('informe_planta_v1')),
    cfg: JSON.parse(localStorage.getItem('informe_config')),
    auditoria: JSON.parse(localStorage.getItem('informe_auditoria_v1')),
    nombre: localStorage.getItem('informe_nombre')
  }));
  assert(backup.version === 1, 'falta version:1');
  assert(backup.fecha === fecha, 'fecha no coincide con #fecha');
  assert(JSON.stringify(backup.items) === JSON.stringify(esperado.items), 'items no coincide con localStorage');
  assert(JSON.stringify(backup.cfg) === JSON.stringify(esperado.cfg), 'cfg no coincide con localStorage');
  assert(JSON.stringify(backup.auditoria) === JSON.stringify(esperado.auditoria), 'auditoria no coincide con localStorage');
  assert(backup.nombre === esperado.nombre, 'nombre no coincide con localStorage');

  await browser.close(); srv.close();
  console.log('OK');
})().catch(e => { console.error('FAIL', e.message); process.exit(1); });
```

- [ ] **Step 2: Correr el script y verificar que falla**

Run: `cd /home/user/informeCalidad && NODE_PATH=/opt/node-tools/node_modules node /tmp/claude-0/s/480007732616/scratchpad/test-exportar.js`
Expected: FAIL (timeout esperando el evento `download`, o click a `#exportar` no encuentra el elemento).

- [ ] **Step 3: Implementar**

En `index.html`, agregar antes del `<div class="row"><button class="ghost danger" id="nuevo">...` (línea ~101) un botón nuevo en su propio `row`:

```html
<div class="row"><button class="ghost" id="exportar">⬇️ Exportar datos</button></div>
```

En `app.js`, después del bloque de `$('pdf').onclick=async()=>{...}` (línea ~109 en adelante), agregar:

```js
function backupActual(){return {version:1,fecha:$('fecha').value,items,cfg,auditoria:Aud.datos,nombre:$('nombre').value}}
$('exportar').onclick=()=>{
  const a=document.createElement('a');
  a.href=URL.createObjectURL(new Blob([JSON.stringify(backupActual(),null,2)],{type:'application/json'}));
  a.download=`informe-backup-${$('fecha').value}.json`;
  document.body.appendChild(a);a.click();a.remove();
  setTimeout(()=>URL.revokeObjectURL(a.href),4000);
};
```

- [ ] **Step 4: Correr el script y verificar que pasa**

Run: `cd /home/user/informeCalidad && NODE_PATH=/opt/node-tools/node_modules node /tmp/claude-0/s/480007732616/scratchpad/test-exportar.js`
Expected: `OK` impreso, código de salida 0.

- [ ] **Step 5: Commit**

```bash
git add index.html app.js
git commit -m "Agregar exportar datos a un archivo .json"
```

---

## Task 2: Importar datos

**Files:**
- Modify: `index.html`
- Modify: `app.js`
- Modify: `sw.js`

**Interfaces:**
- Consume: el formato de Task 1 (`{version, fecha, items, cfg, auditoria, nombre}`); `resetForm()`, `render()`, `pintarCfg()`, `saveCfg()`, `persist()`, `Aud.vacio()`, `Aud.guardar()`, `Aud.pintarTodo()` (ya existentes).
- Produce: `function backupValido(o)` en `app.js` (valida la forma mínima: `o.version===1`, `Array.isArray(o.items)`, `o.cfg` es objeto); wireado al `change` de `$('importar')`.

- [ ] **Step 1: Escribir el script de prueba (falla porque `#importar` no existe)**

Guardar como `/tmp/claude-0/s/480007732616/scratchpad/test-importar.js`:

```js
const { chromium } = require('playwright');
const { servidor } = require('/home/user/informeCalidad/tools/servidor');
const Ejemplo = require('/home/user/informeCalidad/tools/ejemplo');
const fs = require('fs');
const path = require('path');
const os = require('os');

const assert = (cond, msg) => { if (!cond) throw new Error(msg) };
const archivoTemp = (obj) => { const p = path.join(os.tmpdir(), 'backup-' + Date.now() + Math.random() + '.json');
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

  // Caso 1: archivo que no es JSON -> error, no toca nada
  const itemsAntes = await page.$eval('#lista', e => e.innerHTML);
  await page.setInputFiles('#importar', archivoTemp('esto no es json'));
  await page.waitForTimeout(300);
  assert((await page.$eval('#msg', e => e.textContent)).length > 0, 'no avisó error con un archivo no-JSON');
  assert(await page.$eval('#lista', e => e.innerHTML) === itemsAntes, 'un archivo no-JSON modificó la lista');

  // Caso 2: JSON válido pero sin la forma esperada -> error, no toca nada
  await page.setInputFiles('#importar', archivoTemp({ hola: 'mundo' }));
  await page.waitForTimeout(300);
  assert((await page.$eval('#msg', e => e.textContent)).length > 0, 'no avisó error con JSON de forma inválida');
  assert(await page.$eval('#lista', e => e.innerHTML) === itemsAntes, 'un JSON con forma inválida modificó la lista');

  // Backup válido SIN auditoría (simula un dispositivo sin modo auditoría activado)
  const backupSinAud = { version: 1, fecha: '2026-01-05', nombre: 'Otra Persona',
    cfg: { empresa: 'Otra Empresa', depto: 'OTRO DEPARTAMENTO' },
    auditoria: null,
    items: [{ sector: 'Depósito', desc: 'Desvío importado de prueba', acc: 'Acción importada', fotos: [] }] };
  const archivoValido = archivoTemp(backupSinAud);

  // Caso 3: cancelar el confirm -> no cambia nada
  page.once('dialog', d => d.dismiss());
  await page.setInputFiles('#importar', archivoValido);
  await page.waitForTimeout(300);
  assert(await page.$eval('#empresa', e => e.value) !== 'Otra Empresa', 'canceló el confirm pero igual importó');
  assert(await page.$eval('#lista', e => e.innerHTML) === itemsAntes, 'canceló el confirm pero igual cambió la lista');

  // Caso 4: dejar un desvío en edición abierto justo antes de confirmar el import
  await page.click('#lista .card:first-child button[data-a="e"]');
  await page.waitForTimeout(200);
  const editando = await page.$eval('#ftitle', e => e.textContent);
  assert(editando.includes('Editar'), 'no se pudo abrir un desvío para editar antes de importar');

  // Caso 5: confirmar -> reemplaza todo, incluido el modo auditoría (se apaga) y resetea el formulario
  page.once('dialog', d => d.accept());
  await page.setInputFiles('#importar', archivoValido);
  await page.waitForTimeout(400);
  assert(await page.$eval('#empresa', e => e.value) === 'Otra Empresa', 'no importó el nombre de la empresa');
  assert(await page.$eval('#depto', e => e.value) === 'OTRO DEPARTAMENTO', 'no importó el departamento');
  assert(await page.$eval('#nombre', e => e.value) === 'Otra Persona', 'no importó el nombre');
  assert((await page.$eval('#lista', e => e.innerHTML)).includes('Desvío importado de prueba'), 'no importó el desvío');
  assert(await page.$eval('#auditoria', e => e.checked) === false, 'el modo auditoría debería quedar apagado (el backup no lo traía)');
  assert(await page.$eval('#ftitle', e => e.textContent) === 'Nuevo desvío', 'no reseteó el formulario de edición al importar');
  const vuelto = await page.evaluate(() => JSON.parse(localStorage.getItem('informe_auditoria_v1')));
  assert(vuelto.conclusion === '' && Object.keys(vuelto.matriz).length === 0, 'quedaron datos viejos de auditoría tras importar un backup sin auditoría');

  await browser.close(); srv.close();
  console.log('OK');
})().catch(e => { console.error('FAIL', e.message); process.exit(1); });
```

- [ ] **Step 2: Correr el script y verificar que falla**

Run: `cd /home/user/informeCalidad && NODE_PATH=/opt/node-tools/node_modules node /tmp/claude-0/s/480007732616/scratchpad/test-importar.js`
Expected: FAIL (timeout/error en `page.setInputFiles('#importar', ...)`: el elemento no existe).

- [ ] **Step 3: Implementar**

En `index.html`, editar la línea agregada en la Task 1 para sumar, dentro del mismo `row`, el label-botón con el input oculto (mismo patrón que "Elegir logo"), quedando:

```html
<div class="row"><button class="ghost" id="exportar">⬇️ Exportar datos</button><label class="btn" style="margin:0">⬆️ Importar datos<input type="file" id="importar" accept="application/json,.json" hidden></label></div>
```

En `app.js`, después del handler de `$('exportar').onclick` de la Task 1, agregar:

```js
function backupValido(o){return o&&typeof o==='object'&&o.version===1&&Array.isArray(o.items)&&o.cfg&&typeof o.cfg==='object'}
$('importar').addEventListener('change',e=>{
  const f=e.target.files[0];e.target.value='';if(!f)return;
  const r=new FileReader();
  r.onload=()=>{
    let datos;try{datos=JSON.parse(r.result)}catch(err){msg('Ese archivo no es un backup válido de esta app.');return}
    if(!backupValido(datos)){msg('Ese archivo no es un backup válido de esta app.');return}
    if(!confirm(`Esto va a reemplazar todos los desvíos y la configuración de este dispositivo por los del archivo "${f.name}". ¿Continuar?`))return;
    items=datos.items;persist();
    cfg=datos.cfg;saveCfg();$('empresa').value=cfg.empresa||'';$('depto').value=cfg.depto||'';pintarCfg();
    try{localStorage.setItem(NKEY,datos.nombre||'')}catch(err){}
    $('nombre').value=datos.nombre||'';
    Aud.sector='';Aud.datos=datos.auditoria||Aud.vacio();Aud.guardar();Aud.pintarTodo();
    resetForm();render();msg('Datos importados.');
  };
  r.readAsText(f);
});
```

Subir la versión `V` de `sw.js` (de `'informe-planta-v27'` a `'informe-planta-v28'`; no hace falta tocar `FILES`).

- [ ] **Step 4: Correr el script y verificar que pasa**

Run: `cd /home/user/informeCalidad && NODE_PATH=/opt/node-tools/node_modules node /tmp/claude-0/s/480007732616/scratchpad/test-importar.js`
Expected: `OK` impreso, código de salida 0.

- [ ] **Step 5: Correr también el script de la Task 1, para confirmar que nada se rompió**

Run: `cd /home/user/informeCalidad && NODE_PATH=/opt/node-tools/node_modules node /tmp/claude-0/s/480007732616/scratchpad/test-exportar.js`
Expected: `OK` impreso, código de salida 0.

- [ ] **Step 6: Commit**

```bash
git add index.html app.js sw.js
git commit -m "Agregar importar datos desde un archivo .json (reemplaza todo)"
```

---

## Qué queda fuera de este plan

Actualizar `docs/GUIA.md` con los dos botones nuevos (regenerar capturas/GIF con `node tools/demo.js`) se deja para después de que el usuario confirme que el comportamiento es el que quiere — mismo orden que se siguió con "carga rápida": primero la función, después la guía, en una pasada aparte.
