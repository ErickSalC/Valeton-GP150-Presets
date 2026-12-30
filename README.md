# 🎸 Valeton GP-150 Preset Generator · Generador de presets

Create `.prst` files in your browser, nothing to install.
Crea archivos `.prst` desde el navegador, sin instalar nada.


**▶ Abrir la herramienta:** https://ericksalc.github.io/Valeton-GP150-Presets/

## 🎬 Video tutorial

[![Tutorial Valeton GP-150](https://img.youtube.com/vi/57c7LfGURbM/hqdefault.jpg)](https://www.youtube.com/watch?v=57c7LfGURbM)

Español · English

**▶ Open the tool / Abrir la herramienta:** https://ericksalc.github.io/Valeton-GP150-Presets/

[English](#english) · [Español](#español)

---

## English

Unofficial tool to create `.prst` files from your browser. The interface is available in English and Spanish (**EN / ES** button).

### Quick start
1. Describe your tone and press **Build AI prompt**, or choose the models yourself.
2. Load the AI's JSON with **Paste from clipboard**, check the values and press **Download preset (.prst)**.
3. Back up your presets and import the file with Valeton Suite.

### Features
- AI prompt built from your request, optionally including SnapTones or the current preset.
- JSON loading from the clipboard or the text box, with validation: if there is an error, nothing is loaded.
- A button to copy the error and ask the AI to fix it.
- Opening `.prst` files and JSON export as a backup.
- Editing of models, parameters, footswitches, chain order and NAM Mode.
- Estimated DSP counter.
- English and Spanish interface, with light or dark theme.

### Detailed guide
**Option A: with an AI**
1. Type the tone you want and press **Build AI prompt**.
2. Paste the prompt into the AI and copy the JSON it returns.
3. Press **Paste from clipboard**, or paste it into the box and press **Load JSON from box**.
4. Check the values and press **Download preset (.prst)**.

If you prefer a text file, use [PROMPT.en.txt](PROMPT.en.txt).

**Option B: by hand**
1. Enter name, BPM, volume and slot.
2. Choose a model in each module you need. Leave the rest as **None**.
3. Adjust the parameters and check that DSP stays at or below 100%.
4. Press **Download preset (.prst)**.

**Option C: edit an existing preset**
1. Press **Open .prst**.
2. Make your changes and download the file.

### Import into the pedal
1. Back up your presets.
2. Connect the GP-150 and open Valeton Suite.
3. Choose a free slot and import the `.prst` file.
4. Compare the values and adjust by ear before using it live.

### Limitations
- The expression pedal and knob assignments of an opened preset are kept, but cannot be edited.
- FS C (GP-180) and GP-180 compatibility have not been tested.
- DSP is an estimate: it does not include SnapTone and some values are inferred.
- The file format comes from community reverse engineering. Other firmware versions may behave differently.

### Common problems
| Problem | Solution |
|---|---|
| A parameter does not exist | That model has no such control. Remove it from the JSON. |
| "model not found" | Write the name exactly as it appears in the list. In JSON, "None" is written `"Ninguno"`. |
| DSP is over 100% | Set unused modules to **None**. Switched-off modules with a model still use DSP. |
| Website changes do not show | Reload with Ctrl + F5. |

---

## Español

Herramienta no oficial para crear archivos `.prst` desde el navegador. La interfaz está en español e inglés (botón **EN / ES**).

### Inicio rápido
1. Describe tu tono y pulsa **Armar prompt para IA**, o elige los modelos tú mismo.
2. Carga el JSON de la IA con **Pegar desde portapapeles**, revisa los valores y pulsa **Descargar preset (.prst)**.
3. Respalda tus presets e importa el archivo con Valeton Suite.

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

Si prefieres un archivo de texto, usa [PROMPT.es.txt](PROMPT.es.txt).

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

## Créditos y licencia / Credits and license
- [Valeton-GP180-Rev-Eng](https://github.com/majabojarska/Valeton-GP180-Rev-Eng): formato y catálogo / file format and catalog.
- [VLTN Tone Studio](https://github.com/grzmol/VLTN-Tone-Studio): base del catálogo GP-150 / GP-150 catalog source.

Licencia **GPL-3.0** (ver [LICENSE](LICENSE)). Software sin garantía / No warranty.

Proyecto no oficial, sin relación con Valeton. Las marcas pertenecen a sus propietarios.
Unofficial project, not affiliated with Valeton. Trademarks belong to their owners.
