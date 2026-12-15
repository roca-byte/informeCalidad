# Exportar / Importar datos — diseño corto

**Intención y por qué:** poder mover el trabajo entre dispositivos (celular ↔ PC)
sin depender de que ambos compartan el mismo `localStorage`. Hoy no hay forma de
sacar los datos de la app ni de meterlos en otro dispositivo.

**Goals:**
- Un botón que descargue TODO el estado del dispositivo en un `.json`.
- Un botón que, dado ese `.json`, deje el dispositivo igual al que lo generó.

**No-goals / anti-goals:**
- No hay merge/combinación de datos entre dispositivo e importado: importar
  siempre reemplaza entero. Mezclar desvíos de dos dispositivos es ambiguo
  (orden, duplicados) y no lo pidió el usuario.
- No es un backup automático ni programado; es una acción manual, como
  "Generar PDF" o "Empezar informe nuevo".
- No valida versiones futuras del formato más allá de rechazar lo que no
  reconoce con un mensaje claro (no hay migraciones todavía: es la v1 del
  formato).

**Constraints (de AGENTS.md):**
- Sin frameworks ni dependencias nuevas.
- Interfaz y comentarios en español, rutas relativas.
- Subir `V` en `sw.js` y mantener `FILES` al día.
- No hardcodear nada que ya esté en `brand.js`.

**Approaches considerados:**
1. **Exportar/importar las 4 claves de localStorage juntas en un .json con
   marca de versión** (elegido). Simple, cubre exactamente lo que hay guardado
   hoy, no requiere tocar la forma de los datos.
2. Exportar solo `items` (los desvíos), dejando config/auditoría afuera.
   Descartado: si el usuario arma la auditoría en el celular y sigue en la PC,
   perdería la lista de verificación y la config de empresa — no resuelve el
   caso de uso que pidió.
3. Sincronización automática entre dispositivos (nube). Descartado: pide
   backend, cuentas, hosting — va totalmente en contra del alcance "sin
   frameworks, sin paso de build, 100% localStorage" de AGENTS.md.

## Qué exporta

Un objeto con marca de versión y las 4 claves que ya existen en el código
(`KEY='informe_planta_v1'`, `CKEY='informe_config'`, `AKEY='informe_auditoria_v1'`,
`NKEY='informe_nombre'`):

```json
{
  "version": 1,
  "fecha": "2026-12-15",
  "items": [ /* array de desvíos, igual a localStorage[KEY] */ ],
  "cfg": { /* objeto igual a localStorage[CKEY] */ },
  "auditoria": { /* objeto igual a localStorage[AKEY], o null si no hay */ },
  "nombre": "Roca Maximiliano"
}
```

Nombre de archivo de descarga: `informe-backup-<fecha-de-hoy-YYYY-MM-DD>.json`.

## Importar

1. Input de archivo oculto, acepta `.json`.
2. Al elegir un archivo: leerlo, `JSON.parse`. Si falla el parseo, o el objeto
   no tiene `version===1` y las claves `items` (array) y `cfg` (objeto), se
   muestra un error en `#msg` ("Ese archivo no es un backup válido de esta
   app.") y no se toca nada.
3. Si es válido: `confirm('Esto va a reemplazar todos los desvíos y la
   configuración de este dispositivo por los del archivo "<nombre>". ¿Continuar?')`
   — mismo estilo que el confirm de "Empezar informe nuevo".
4. Si confirma: sobrescribe `items`, `cfg`, `Aud.datos` (o `Aud.vacio()` si el
   backup no traía auditoría) y el nombre; persiste las 4 claves en
   localStorage; repinta todo (`render()`, `pintarCfg()`, campos `#empresa`/
   `#depto`/`#nombre`, `Aud.pintarTodo()`); mensaje de éxito en `#msg`.
5. Si cancela el confirm: no se toca nada (el `<input type=file>` ya leyó el
   archivo pero no se aplicó).

## Dónde van los botones

Junto a "Empezar informe nuevo" (`index.html`, cerca de la línea 101), porque
es una acción del mismo calibre: fuerte, con confirmación, fuera del flujo
normal de carga. Dos botones: "⬇️ Exportar datos" y "⬆️ Importar datos" (este
último un `<label>` estilado como botón con un `<input type=file hidden>`,
igual patrón que el de "Elegir logo").
