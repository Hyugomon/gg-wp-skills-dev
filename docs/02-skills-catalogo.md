# 02 — Catálogo de Skills: Open-Source y Propios

Los **Skills** (`SKILL.md`) extienden al agente con procedimientos paso a paso, listas de verificación anti-errores y scripts deterministas. En Antigravity se cargan de forma **progresiva** desde `~/.agents/skills/` (globales) o `.agents/skills/` (del proyecto): el agente solo lee sus descripciones al inicio y carga el manual completo únicamente cuando la tarea lo necesita.

> **Política:** Esta selección excluye conectores de pago de terceros. Todos los skills recomendados funcionan con **Nano Banana 3**, motores open-source y herramientas locales.
>
> **¿Buscas comparativas, ranking por Tiers (S/A/B/C) o qué stack exacto elegir por género?** Consulta [`06-auditoria-ecosistema-y-ranking.md`](./06-auditoria-ecosistema-y-ranking.md).

> [!WARNING]
> **Regla Anti-Context-Storm:** en repositorios grandes (`Game-Dev-Agentic-Skills` con 184 skills o `scenario-labs/skills` con 173), **NUNCA uses `--all`**. Instala únicamente el hub o la familia del motor con el que estás trabajando.

---

## 1. Catálogo de Skills Open-Source Verificados

### A. Núcleo Multi-Motor y Dirección de Arte

| Skill / Repositorio | Popularidad Verificada | Para qué sirve exactamente | Cuándo usarlo / Comando |
| :--- | :--- | :--- | :--- |
| [`gamedev-skills/awesome-gamedev-agent-skills`](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) | **15,166 ⭐** (~31.8K installs/skill) | **79 skills + router automático** que detecta el motor y carga 2–3 guías exactas antes de escribir código. Cubre Godot 4.7.2, Unity 6.3, Unreal 5.8, Three.js r187, Phaser 4.2.1, PixiJS, Roblox, Bevy, etc., además de `create-game-assets`, `game-feel`, `game-ui-ux`, `level-design`, `shader-programming` y `audio-design`. | Base obligatoria para cualquier juego.<br>`npx skills add gamedev-skills/awesome-gamedev-agent-skills` |

### B. Web 3D Nivel Showcase (Adiós cubos en Three.js)

| Skill / Repositorio | Popularidad Verificada | Para qué sirve exactamente | Cuándo usarlo / Comando |
| :--- | :--- | :--- | :--- |
| [`majidmanzarpour/threejs-game-skills`](https://github.com/majidmanzarpour/threejs-game-skills) | **3,763 ⭐** (~6.2K installs/skill) | Paquete de **10 skills con soporte nativo `-a antigravity`**: `threejs-game-director` (orquestador), `threejs-aaa-graphics-builder`, `threejs-aaa-vfx-builder`, `threejs-game-ui-designer`, `threejs-3d-generator`, `threejs-image-generator`, `threejs-audio-generator`, `threejs-debug-profiler` y `threejs-qa-release` (Playwright + bot playtests). | Para construir juegos 3D en navegador estilo *XENOGUARD* o superior.<br>`npx skills add majidmanzarpour/threejs-game-skills --skill '*' -a antigravity -g -y` |
| [`CloudAI-X/threejs-skills`](https://github.com/CloudAI-X/threejs-skills) | **5,213 ⭐** (35K–44K installs/skill) | Evita que el agente mezcle APIs viejas de Three.js. Cubre hasta `r186+`, **WebGPU / TSL (Three.js Shading Language)**, React Three Fiber `9.8+`, Drei, `gltf-transform`, iluminación y shaders modernos. | Siempre que se trabaje con Three.js o WebGPU/TSL.<br>`npx skills add cloudai-x/threejs-skills` |
| [`openai/plugins` (`plugins/game-studio`)](https://github.com/openai/plugins/tree/main/plugins/game-studio) | **8,746 ⭐** *(repo)* · MIT | **9 skills web 2D/3D agnósticos de herramienta** (`game-studio`, `web-game-foundations`, `phaser-2d-game`, `three-webgl-game`, `react-three-fiber-game`, `sprite-pipeline`, `web-3d-asset-pipeline`, `game-ui-frontend`, `game-playtest`) + scripts Python para sprites y guía `gltf-transform` (`meshopt`/KTX2). *(Nota: el antiguo `openai/skills` está oficialmente **DEPRECADO**).* | Apoyo estructurado para juegos Web 2D/3D y pipeline `.glb`.<br>`git clone --depth 1 https://github.com/openai/plugins.git` *(copiar `plugins/game-studio/skills/`)* |

### C. 3D Profesional, Rigging y Exportación en Blender

| Skill / Repositorio | Popularidad Verificada | Para qué sirve exactamente | Cuándo usarlo / Comando |
| :--- | :--- | :--- | :--- |
| [`el4cteo/blender-skills`](https://github.com/el4cteo/blender-skills) | **5,860 ⭐** (2.8K installs en rigging) | Flujos profesionales para Blender 5.3: modelado limpio, UVs, materiales PBR, baking de mapas, `blender-character-rigging`, animación, exportación `.glb`/`.fbx` y QA. | Al crear, limpiar o riggear personajes y escenarios en Blender.<br>`npx skills add el4cteo/blender-skills` |
| [`roble3/cc-blender-skill`](https://github.com/roble3/cc-blender-skill) | **242 ⭐** (6.8K installs en modeling) | **30 skills encadenables** compatibles con Blender Lab MCP oficial y `ahujasid/mcp-for-blender`. Incluye `reference-to-3d`, `wireframe-to-3d`, `look-calibration` y capa de autorrefinado cuando un render falla visualmente. | Ideal para iterar iluminación, materiales y modelado guiado por referencia.<br>`npx skills add roble3/cc-blender-skill` |
| [`scenario-labs/skills`](https://github.com/scenario-labs/skills/tree/main/skills/dcc/blender) *(**Solo Expert Tools Blender — MIT**)* | **5,075 ⭐** *(repo)* · MIT | **15 skills 100% locales para Blender 5.2+** con scripts `bx_review.py`, `bx_audit.py` y `bx_<dominio>.py` (sculpting, retopology, uv-baking, rigging, hard-surface, geometry nodes, grease pencil). **No requieren Scenario MCP.** | **Usar SOLO el grupo local `Expert tools: Blender`** (excluir los skills cloud de pago de Scenario).<br>`npx skills add scenario-labs/skills --skill scenario-blender-expert scenario-blender-animation scenario-blender-blockout scenario-blender-export scenario-blender-geometry-nodes scenario-blender-grease-pencil scenario-blender-hair scenario-blender-hard-surface scenario-blender-lighting-rendering scenario-blender-previs-storyboard scenario-blender-retopology scenario-blender-rigging scenario-blender-sculpting scenario-blender-texturing-shading scenario-blender-uv-baking` |
| [`petergpt/cpp-3d-styles`](https://github.com/petergpt/cpp-3d-styles) | **1,413 ⭐** · MIT | **630 estilos de animación 3D en C++** + 15 cortos de ejemplo y skill `skills/code-to-video-cpp` para adaptar recetas visuales y renderizar cinemáticas/tráilers en código. | *Opcional*, útil para tráilers 3D en código, cinemáticas o inspiración de iluminación/shaders.<br>`git clone --depth 1 https://github.com/petergpt/cpp-3d-styles.git` |

### D. Pixel Art, Post-Procesado de Sprites 2D y Narrativa

| Skill / Repositorio | Popularidad Verificada | Para qué sirve exactamente | Cuándo usarlo / Comando |
| :--- | :--- | :--- | :--- |
| [`cayden970207/nb3-pixel-character-craft`](https://github.com/cayden970207/nb3-pixel-character-craft) | **398 ⭐** (51 forks · CC0-1.0 + MIT · v1.2) | **Producción estable de personajes y NPCs pixel art 2D puros** (estilo *Witchbrook*, *Stardew Valley*, *Sea of Stars*, *Octopath Traveler*, *Pokémon GBA/DS*, *Fire Emblem*) sin *mixels* ni parpadeo 3D-a-pixel.<br>• **Doble rueda:** **12 Style Starters** (4 tallas `chibi_32`, `cozy_48`, `studio_64`, `heroic_128` × 3 estilos: *JP Urban*, *Eastern Xianxia*, *Western Fantasy*, reestilizables a cualquier género como Cyberpunk) + **maniquíes CC0 2-Bone IK V4** (24 hojas, 1,152 frames en `iso8` 8-dir y `topdown4` 4-dir) con **codificación de extremidades en 4 tonos**.<br>• **Single-Shot `2×4`** (`4:3 2K` = 8 frames de una dirección en 1 llamada) + auto-espejado canónico (`NW/W/SW` desde `NE/E/SE`, ahorra 37.5%; `W` desde `E`).<br>• **14 acciones cotidianas CC0 de NPC** (`uni_chat`, `uni_toast_tea`, `uni_eat_bowl`, `uni_sleep_bed`, `uni_nap_desk`, `uni_bow_greet`, etc.) con regla `propScope` (cero sillas/mesas pegadas al sprite para oclusión 2.5D Y-sorted).<br>• Incluye `extract_nb3_strip.py` (cuadrícula virtual `>= 10×`, fase `10×10`, mediana `3×3`, limpieza `#FF00FF`), `stabilize_strip.py` + `assemble_sheet.py` (Gait Physics QC + `--lock-head` que baja el *pixel boiling* de 28.38% a 2.96%), `/viewer/` local con prueba WASD y `references/engine-import-guide.md` (Godot 4, Unity, Phaser 3, RPG Maker). | Funciona en **Nivel 0 (0 GB VRAM)** — soporta Modo A (API NB3) o Modo B (web manual sin API).<br>Global: `git clone https://github.com/cayden970207/nb3-pixel-character-craft.git ~/.gemini/config/skills/nb3-pixel-character-craft`<br>Proyecto: `git clone https://github.com/cayden970207/nb3-pixel-character-craft.git ./.agents/skills/nb3-pixel-character-craft` |
| [`aldegad/sprite-gen`](https://github.com/aldegad/sprite-gen) *(**Solo CLI local C/D/E — Apache-2.0**)* | **4,680 ⭐** · Apache-2.0 | **Usar solo sus herramientas locales en Python (grupos C/D/E):** `cutout` (remoción chroma sin halos), `slice-sheet`, `curation` (incluye animación determinista **Breathe** sobre idles), `recolor` (variantes de paleta por bytes exactos), `shadow`, `background-tile` y `export-aseprite`. **Evitar** sus comandos `gen`/`video` que requieren suscripción/API de terceros si trabajas 100% NB3 \$0. | Post-procesado determinista de sprites o tiles generados con Nano Banana 3.<br>`git clone https://github.com/aldegad/sprite-gen.git` *(instalar en `.venv` Python 3.11+)* |
| [`zenstory-ai/novel-to-game`](https://github.com/zenstory-ai/novel-to-game) | **1,394 ⭐** · MIT | **5 skills narrativos completos:** lectura y extracción de `SOURCE_BIBLE.md` con citas por capítulo, comparación/descarte de mecánicas, `GAME_DESIGN.md`, construcción apoyada en herramientas locales (Three.js, Blender, 2D, Godot/Unity) y **blind-playtest QA** (`qa/playtest-report.md` + `qa/verification.json`). | Para adaptar novelas, guiones o lore propio en **novelas visuales, FMV o RPGs narrativos**.<br>`npx skills add zenstory-ai/novel-to-game -s '*'` |

### E. Motores 2D y Nativos (Godot, Bevy, Roblox, Unreal, Unity)

| Skill / Repositorio | Popularidad Verificada | Para qué sirve exactamente | Cuándo usarlo / Comando |
| :--- | :--- | :--- | :--- |
| [`pixijs/pixijs-skills`](https://github.com/pixijs/pixijs-skills) | **404 ⭐** (7.2K installs en scene-sprite) | Skills oficiales de PixiJS: batching WebGL/WebGPU, sprites, filtros y escenas 2D de alto rendimiento (ideal junto a Rive o normal maps). | Juegos 2D/2.5D de alta densidad en navegador.<br>`npx skills add pixijs/pixijs-skills` |
| [`phaserjs/phaser`](https://github.com/phaserjs/phaser) | **41,043 ⭐** (1.6K–1.8K installs/skill) | Skills oficiales de Phaser (`game-setup-and-config`, `sprites-and-images`, `animations`). | Juegos arcade/plataformas 2D rápidos en navegador.<br>`npx skills add phaserjs/phaser` |
| [`jame581/GodotPrompter`](https://github.com/jame581/GodotPrompter) | **1,046 ⭐** · MIT | **59 skills verificados hasta Godot 4.8-stable** con ejemplos en **GDScript y C#** e integración de addons clave (LimboAI, Beehave, Popochiu, Dialogue Manager, Phantom Camera). | **Base Nº 1 para Godot 4.x.** Soporte nativo `agy`.<br>`agy plugin install https://github.com/jame581/GodotPrompter` |
| [`thedivergentai/Game-Dev-Agentic-Skills`](https://github.com/thedivergentai/Game-Dev-Agentic-Skills) | **1,064 ⭐** · LGPL-3.0 | 184 skills para **Godot 4.7+** (99 skills, 27 blueprints por género, `godot-agent-vision` con rúbrica WebP) y **Bevy 0.20+** (Rust ECS). | **PROHIBIDO usar `--all`.** Instala solo un hub o dominio.<br>`npx skills add thedivergentai/Game-Dev-Agentic-Skills/skills/godot-master` *(o `bevy-master`)* |
| [`MSayib/roblox-dev-skill`](https://github.com/MSayib/roblox-dev-skill) | **160 ⭐** · MIT | **20 guías verificadas bajo `--!strict` en Roblox Studio `0.749`:** Luau moderno, seguridad anti-exploit, mapa de 41 tools MCP + 18 `rbx-*` skills y soporte explícito `antigravity-ide`. | **Base Nº 1 técnica para Roblox Studio.**<br>`irm https://raw.githubusercontent.com/MSayib/roblox-dev-skill/master/install.ps1 \| iex` |
| [`TabooHarmony/roblox-brain`](https://github.com/TabooHarmony/roblox-brain) | **276 ⭐** · MIT | **23 skills compactos (v3)** con benchmark medido (**52% → 79%** en 85 casos), reglas de monetización/UI/analytics y soporte para instalarse también en Roblox Assistant. | **Par obligatorio junto a `roblox-dev-skill`.**<br>`npx skills add TabooHarmony/roblox-brain` |
| [`quodsoler/unreal-engine-skills`](https://github.com/quodsoler/unreal-engine-skills) | **509 ⭐** · MIT | **31 skills C++ compilados contra headers de Unreal Engine 5.8** (GAS, Enhanced Input, Mass Entity, StateTree, Nanite/Substrate, Niagara) con tablas anti-APIs deprecadas. | *Opcional*, si construyes en Unreal Engine 5.8 C++.<br>`npx skills add quodsoler/unreal-engine-skills` |
| [`unity-technologies/skills`](https://github.com/Unity-Technologies/skills) | **1,387 ⭐** (4.8K–8.1K installs/skill) | Colección oficial de Unity (`sprite-editor`, `manage-sprite-atlas`, `2d-pixel-perfect`). | *Opcional*, solo si decides trabajar en Unity 6.<br>`npx skills add unity-technologies/skills` |
| [`scenario-labs/skills`](https://github.com/scenario-labs/skills) *(**Solo Expert Tools MIT por motor**)* | **5,075 ⭐** *(repo)* · MIT | Packs locales sin Scenario MCP: **Godot 4.7** (14 skills), **Unity 6.3** (14), **Unreal 5.8** (10), **Roblox 0.743** (14). | Refuerzo por especialidad instalando únicamente el grupo del motor activo (nunca Scenario Cloud MCP). |

### F. Anti-Slop, Gusto Visual y Audio Verificable ("Ojos y Oídos")

| Skill / Repositorio | Popularidad Verificada | Para qué sirve exactamente | Cuándo usarlo / Comando |
| :--- | :--- | :--- | :--- |
| [`leonxlnx/taste-skill`](https://github.com/leonxlnx/taste-skill) | **128,983 ⭐** (898.7K installs) | Impone dirección de arte, tipografía, espaciado, referencias visuales y **comprobación obligatoria en navegador** para evitar pantallas y menús genéricos. | En menús, HUDs HTML/CSS, pantallas de selección de campaña y launchers.<br>`npx skills add https://github.com/Leonxlnx/taste-skill --skill "design-taste-frontend"` |
| [`pbakaus/impeccable`](https://github.com/pbakaus/impeccable) | **126,165 ⭐** (53K–62K installs) | Vocabulario de dirección visual con **24 comandos** (`bolder`, `quieter`, `polish`, `overdrive`, `critique`, `audit`) y **63 reglas deterministas anti-slop**. | Para auditar y pulir interfaces de juego antes de darlas por terminadas.<br>`npx skills add pbakaus/impeccable` |
| [`guiguiyan930-source/game-ui-design-workflow`](https://github.com/guiguiyan930-source/game-ui-design-workflow) | **535 ⭐** · MIT | Flujo Spec-Kit en **7 pasos / 8 skills** (`spec.md` → contratos YAML → páginas → split de spritesheets → **9-slice, Atlas y JSON** para Godot/Unity/Cocos). | Para interfaces nativas multipantalla (inventarios, tiendas, RPGs) donde no basta HTML/CSS.<br>`git clone --depth 1 https://github.com/guiguiyan930-source/game-ui-design-workflow.git` |
| [`leonxlnx/earshot`](https://github.com/leonxlnx/earshot) | **7,070 ⭐** (11.7K installs) | **Reemplaza conectores de audio de pago para SFX rápidos:** sintetiza efectos en código (CPU-only, 0 GB VRAM) y usa un modelo CLAP para puntuar si el sonido realmente suena como se pidió. | Para disparos, impactos, UI clicks, pasos y explosiones verificadas.<br>`npx skills add leonxlnx/earshot` |

### G. ComfyUI Local y Referencia Arquitectónica (`virality-skills`)

| Skill / Repositorio | Popularidad Verificada | Para qué sirve exactamente | Cuándo usarlo / Comando |
| :--- | :--- | :--- | :--- |
| [`mckruz/comfyui-expert`](https://github.com/mckruz/comfyui-expert) | — (2.5K installs en workflow-builder) | Enseña al agente a armar grafos API de ComfyUI, ajustar prompts locales y diagnosticar nodos rotos. | Al automatizar ComfyUI local (`TRELLIS.2`, `Hunyuan3D`, `Stable Audio 3`).<br>`npx skills add mckruz/comfyui-expert` |
| [`Intelfy-Co/virality-skills`](https://github.com/Intelfy-Co/virality-skills) | **130 ⭐** | Aunque sus scripts apuntan a Roblox (thumbnails + Figma UI), **sus 5 patrones de diseño son la base de nuestros skills propios**: (1) pickers visuales antes de generar, (2) reglas empíricas `what-works.md`, (3) `briefs.json` + `--dry-run`, (4) puerta de rechazo que reescribe el brief tras inspeccionar la salida, y (5) entregables editables por capas. | Útil si haces juegos en Roblox o como referencia de arquitectura anti-slop. |

---

## 2. Arquitectura de Nuestros 4 Skills Propios ("Antigravity Game Studio Pack")

Los skills de la comunidad cubren ~70% de la parte técnica. Para resolver específicamente el problema de *"cuando no me explico bien, el agente decide cosas feas y hace cubos"*, proponemos **4 skills propios** listos para desplegar en `~/.agents/skills/`:

```text
~/.agents/skills/
├── game-brief-interviewer/
│   ├── SKILL.md
│   └── references/art_styles_catalog.md
├── anti-slop-3d-gate/
│   ├── SKILL.md
│   └── references/visual_rubric.md
├── nanobanana-layered-rig-pipeline/
│   ├── SKILL.md
│   └── scripts/normalize_layers.py
└── game-visual-qa-loop/
    ├── SKILL.md
    └── scripts/capture_and_check.mjs
```

### 1. `game-brief-interviewer` (El Director Creativo Visual)
- **Inspirado en:** Los pickers visuales de `virality-skills`.
- **Cuándo se activa:** Siempre que pidas crear un videojuego con una descripción corta o abierta.
- **Qué hace:**
  1. Frena al agente antes de escribir una sola línea de código.
  2. Hace **4–5 preguntas concretas** (cámara, referentes reales, loop principal, ritmo y qué NO quieres).
  3. Usa **Nano Banana 3** para generar un **Moodboard de 3 direcciones visuales** para que elijas una con los ojos.
  4. Congela `ART_BIBLE.md`, `GAME_DESIGN_BRIEF.md` y `ASSET_MANIFEST.json` en la carpeta del proyecto.

### 2. `anti-slop-3d-gate` (Prohibido "Cuadrados Horribles")
- **Cuándo se activa:** Antes y después de construir cualquier escena 3D o 2.5D.
- **Qué hace:**
  1. **Prohíbe** primitivas crudas (`BoxGeometry`, cilindros sin textura, cápsulas desnudas) como personajes, enemigos, torres o arquitectura final.
  2. Enruta cada objeto a su nivel real: **Hero Assets** (`.glb` + rig desde Blender/TRELLIS.2/Hunyuan3D/UniRig), **Mundo** (kits modulares PBR + HDRI/IBL + niebla de profundidad + contact shadows) y **Juice** (shaders TSL/GLSL, rim lighting, partículas, bloom controlado).
  3. Aplica una rúbrica visual sobre capturas reales: si la escena puntúa `< 8/10`, bloquea la entrega y ordena corregir iluminación, materiales o mallas.

### 3. `nanobanana-layered-rig-pipeline` (Fábrica de Capas, Normales y Rigs)
- **Cuándo se activa:** Al producir personajes, props, entornos por capas, UI vectorial o turnarounds para 3D.
- **Qué hace:**
  1. Orquesta **Nano Banana 3** usando `background="TRANSPARENT"`, descomposición en 3–6 capas RGBA, `task="SVG_LAYERING"` para HUDs editables, mapas de **profundidad/normales** y **turnarounds ortográficos** (frente/lado/espalda con luz plana neutra).
  2. Ejecuta scripts locales con **Python + Pillow** para recortar bordes transparentes, centrar pivotes (*center-of-mass*), añadir padding y empaquetar atlas sin sangrado de píxeles.
  3. Prepara los paquetes listos para `Godot Skeleton2D`, `Rive`, `ComfyUI (TRELLIS.2/Hunyuan3D)` o `Blender MCP`.

### 4. `game-visual-qa-loop` (Ojos y Oídos Autónomos)
- **Cuándo se activa:** Al cerrar cada hito jugable o antes de entregar cualquier cambio visual.
- **Qué hace:**
  1. Levanta el servidor local del juego y abre el subagente `browser` (o toma capturas de viewport en Blender/Godot).
  2. Captura **5 momentos obligatorios:** Menú principal, Gameplay en reposo, Combate/Acción con VFX, HUD (desktop/móvil) y Pantalla de victoria/derrota.
  3. Verifica **0 errores de consola**, FPS estables, legibilidad de texto sin solapamientos y coherencia sonora (`earshot` + CLAP). Si falla algo, corrige y re-captura.
