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
- Selección de modelos y parámetros de cada módulo, con sus rangos.
- Importación de JSON con validación: si hay un error, no se carga nada.
- Exportación de JSON para guardar tus tonos como respaldo.
- Contador estimado de DSP.
- Botón para copiar el catálogo y pasárselo a una IA.

### Guía detallada
**Opción A: a mano**
1. Escribe nombre, BPM, volumen y slot.
2. Elige un modelo en cada módulo que necesites. Deja el resto en **Ninguno**.
3. Ajusta los parámetros y revisa que el DSP no pase de 100%.
4. Pulsa **Descargar preset (.prst)**.

**Opción B: con ayuda de una IA**
1. Abre [PROMPT.es.txt](PROMPT.es.txt) y copia todo el texto.
2. Reemplaza la línea `PEDIDO: [...]` con el tono que buscas.
3. Pega el JSON recibido en la herramienta y pulsa **Validar y cargar**.
4. Revisa los valores y descarga.

### Importar en la pedalera
1. Haz un respaldo de tus presets.
2. Conecta la GP-150 y abre Valeton Suite.
3. Elige un slot libre e importa el archivo `.prst`.
4. Compara los valores y ajusta de oído antes de usarlo en vivo.

### Limitaciones
- Al abrir un `.prst`, el pedal de expresión y las perillas se conservan, pero no se editan.
- Se editan los footswitches A y B, el orden de la cadena y NAM Mode.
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
A browser tool that builds `.prst` presets for the Valeton GP-150. Pick the models by hand or paste an AI-generated JSON, then import the file with Valeton Suite. **The web interface is in Spanish.**

### Features
- Models and parameters for every module, with their ranges.
- Validated JSON import: nothing is loaded if there is an error.
- JSON export to back up your tones.
- Estimated DSP counter.
- Catalog copy button for AI assistants.

### Usage
1. Choose your models and leave unused modules as **Ninguno** (None). Or copy [PROMPT.en.txt](PROMPT.en.txt) into an AI, add your request, paste the JSON and press **Validar y cargar** (Validate and load).
2. Check the values and the DSP total.
3. Press **Descargar preset (.prst)** (Download).
4. Back up your presets, then import the file into a free slot with Valeton Suite.

### Limitations
- Opened `.prst` files keep their expression pedal and knob assignments, which are not editable.
- Footswitches A and B, chain order and NAM Mode are editable.
- DSP is an estimate: SnapTone is not included and some values are inferred.
- The file format comes from community reverse engineering. Other firmware versions may behave differently.

---

## Créditos y licencia / Credits and license
- [Valeton-GP180-Rev-Eng](https://github.com/majabojarska/Valeton-GP180-Rev-Eng): formato y catálogo / file format and catalog.
- [VLTN Tone Studio](https://github.com/grzmol/VLTN-Tone-Studio): base del catálogo GP-150 / GP-150 catalog source.

Licencia **GPL-3.0** (ver [LICENSE](LICENSE)). Software sin garantía / No warranty.

Proyecto no oficial, sin relación con Valeton. Las marcas pertenecen a sus propietarios.
Unofficial project, not affiliated with Valeton. Trademarks belong to their owners.
