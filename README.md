# 🎸 Generador de presets para Valeton GP-150

Crea archivos `.prst` desde el navegador, sin instalar nada.

**▶ Abrir la herramienta:** https://ericksalc.github.io/Valeton-GP150-Presets/

[Español](#español) · [English](#english)

---

## Español

Herramienta no oficial para crear archivos `.prst` desde el navegador.

1. Elige los modelos, o genera un JSON con una IA usando [PROMPT.es.txt](https://github.com/ErickSalC/Valeton-GP150-Presets/blob/main/PROMPT.es.txt) e impórtalo.
2. Revisa los valores y descarga el `.prst`.
3. Respalda tus presets e impórtalo con Valeton Suite.

### Funciones
- Prompt para IA armado con tu pedido, con la opción de incluir SnapTones o el preset actual.
- Carga de JSON desde el portapapeles o desde el cuadro, con validación: si hay un error, no se carga nada.
- Botón para copiar el error y pedirle la corrección a la IA.
- Apertura de archivos `.prst` y exportación de JSON como respaldo.
- Edición de modelos, parámetros, footswitches, orden de la cadena y NAM Mode.
- Contador estimado de DSP.
- Interfaz en español e inglés, con tema claro u oscuro.

### Guía detallada
**Opción A: con ayuda de una IA**
1. Escribe el tono que buscas y pulsa **Armar prompt para IA**.
2. Pega el prompt en la IA y copia el JSON que te devuelva.
3. Pulsa **Pegar desde portapapeles**, o pégalo en el cuadro y pulsa **Cargar JSON del cuadro**.
4. Revisa los valores y pulsa **Descargar preset (.prst)**.

**Opción B: a mano**
1. Escribe nombre, BPM, volumen y slot.
2. Elige un modelo en cada módulo que necesites. Deja el resto en **Ninguno**.
3. Ajusta los parámetros y revisa que el DSP no pase de 100%.
4. Pulsa **Descargar preset (.prst)**.

**Opción C: editar un preset existente**
1. Pulsa **Abrir .prst**.
2. Haz los cambios y descarga el archivo.

### Importar en la pedalera
1. Haz un respaldo de tus presets.
2. Conecta la GP-150 y abre Valeton Suite.
3. Elige un slot libre e importa el archivo `.prst`.
4. Compara los valores y ajusta de oído antes de usarlo en vivo.

### Limitaciones
- El pedal de expresión y las perillas de un preset abierto se conservan, pero no se editan.
- FS C (GP-180) y la compatibilidad con la GP-180 no se han probado.
- El DSP es una estimación: no incluye SnapTone y algunos valores son deducidos.
- El formato del archivo se obtuvo por ingeniería inversa de la comunidad. Otro firmware podría comportarse distinto.

### Problemas frecuentes
| Problema | Solución |
|---|---|
| "No existe el parámetro" | Ese modelo no tiene ese control. Bórralo del JSON. |
| "No existe el modelo" | Escribe el nombre exactamente como aparece en la lista. |
| El DSP pasa de 100% | Pon en **Ninguno** los módulos que no uses. Apagados también consumen. |
| No veo los cambios de la web | Recarga con Ctrl + F5. |

---

## English

### What is it?
An unofficial browser tool that builds `.prst` presets for the Valeton GP-150. The interface is available in Spanish and English (**EN / ES** button).

### Features
- AI prompt built from your request, optionally with SnapTones or the current preset.
- Validated JSON import from the clipboard or the text box: nothing is loaded if there is an error.
- One click to copy the error back to the AI.
- Open existing `.prst` files and export JSON backups.
- Edit models, parameters, footswitches, chain order and NAM Mode.
- Estimated DSP counter.

### Usage
1. Describe your tone and press **Build AI prompt**, or pick the models by hand. You can also use [PROMPT.en.txt](PROMPT.en.txt).
2. Paste the returned JSON with **Paste from clipboard** or **Load JSON from box**.
3. Check the values and the DSP total, then press **Download preset (.prst)**.
4. Back up your presets and import the file into a free slot with Valeton Suite.

### Limitations
- Expression pedal and knob assignments of opened files are kept but not editable.
- FS C (GP-180) and GP-180 compatibility are untested.
- DSP is an estimate: SnapTone is not included and some values are inferred.
- The file format comes from community reverse engineering. Other firmware versions may behave differently.

---

## Créditos y licencia / Credits and license
- [Valeton-GP180-Rev-Eng](https://github.com/majabojarska/Valeton-GP180-Rev-Eng): formato y catálogo / file format and catalog.
- [VLTN Tone Studio](https://github.com/grzmol/VLTN-Tone-Studio): base del catálogo GP-150 / GP-150 catalog source.

Licencia **GPL-3.0** (ver [LICENSE](LICENSE)). Software sin garantía / No warranty.

Proyecto no oficial, sin relación con Valeton. Las marcas pertenecen a sus propietarios.
Unofficial project, not affiliated with Valeton. Trademarks belong to their owners.
