# 04 — Pipelines con Nano Banana 3 y Flujos de Producción

Este documento define **cómo se conectan todas las piezas** dentro de Antigravity para producir juegos 2D, 2.5D y 3D con acabado profesional, usando **Nano Banana 3** (`gemini-nano-banana-3` / subagente `image-generator`) y herramientas 100% locales/open-source.

---

## 1. Qué Hace Único a Nano Banana 3 para Videojuegos

A diferencia de generadores planos convencionales, **Nano Banana 3** ofrece cinco capacidades nativas críticas para videojuegos:

1. **Transparencia RGBA real (`TRANSPARENT`)**: En `generateContent` (`imageConfig.background = "TRANSPARENT"`) o Interactions API (`response_format.background = "transparent"`), devuelve PNG de 4 canales sin halos verdes ni recorte destructivo.
2. **Descomposición nativa en capas (*Layer Decomposition*)**: Separa una escena o personaje en **3 a 6 capas RGBA alineadas por píxel** (ej. fondo, plano medio, cuerpo base, armadura/capa, arma, VFX) listas para rigging o paralaje.
3. **SVG por capas (`SVG_LAYERING`)**: Con `imageConfig.task = "SVG_LAYERING"`, devuelve un archivo vectorial `image/svg+xml` con grupos y nodos `<text>` editables + preview PNG (ideal para HUDs, botones, iconos escalables y Rive).
4. **Mapas densos de percepción (*Depth* + *Surface Normals*)**: Genera mapas de profundidad métrica y normales 3D en espacio de cámara alineados píxel a píxel con el arte, habilitando iluminación dinámica 2D y shaders 2.5D.
5. **Consistencia multi-turno y alta resolución**: Soporta `1K`, `2K`, `4K` y `8K`, `thinking_config` (`thinking_level`) y anclaje por imágenes de referencia para mantener proporciones y paleta entre vistas o frames.

```python
from google import genai
from google.genai import types

client = genai.Client()

response = client.models.generate_content(
    model="gemini-nano-banana-3",
    contents=(
        "Stylized dark-fantasy knight character, isolated parts for 2D rigging, "
        "neutral front A-pose, flat diffuse lighting, clean separation for head, torso, "
        "cape, left arm, right arm, sword, legs."
    ),
    config=types.GenerateContentConfig(
        image_config=types.ImageConfig(
            aspect_ratio="1:1",
            image_size="2K",
            background="TRANSPARENT",
        ),
        thinking_config=types.ThinkingConfig(thinking_level="MEDIUM"),
    ),
)

for idx, part in enumerate(response.candidates[0].content.parts):
    if part.inline_data:
        with open(f"layer_{idx}.png", "wb") as f:
            f.write(part.inline_data.data)
```

---

## 2. Mapa Maestro de Flujos (De Idea a Juego Verificado)

```mermaid
flowchart LR
    NB["Nano Banana 3 (Concepto / Capas RGBA / SVG / Depth+Normals / Turnarounds)"] --> R1["Flujo A: Web 3D Estilo XENOGUARD+"]
    NB --> R2["Flujo B: Malla 3D Gris + Pintado Nano Banana 3"]
    NB --> R3["Flujo C: 2D / 2.5D Capas + Rigging"]
    NB --> R4["Flujo D: Hibrido 3D-a-2D (Hades / HD-2D)"]
    NB --> R5["Flujo F: RPG 2D Pixel Art Zero-Mixel (nb3-pixel-character-craft)"]
    NB --> R6["Flujo G: Roblox Studio (Studio MCP + Rojo/Luau)"]
    NB --> R7["Flujo H: Novela / Guion a Juego (novel-to-game)"]

    R1 --> C3D["3D: Kits CC0 / Blender o ComfyUI Local (si hay GPU)"]
    R2 --> BLP["Blender MCP: UV Unwrap + Proyeccion Nano Banana + Bake"]
    C3D --> BL["Blender MCP: Limpieza + LODs + .glb Draco"]
    BLP --> BL
    BL --> ENG3D["Three.js r187 / Godot 3D / Unity"]

    R3 --> PIL["Python + Pillow: Pivotes + Padding + Atlas"]
    PIL --> RIG2D["Godot Skeleton2D / Rive + Normal Shaders"]
    R4 -->|"Render Blender 8 dirs + Normals"| RIG2D
    RIG2D --> ENG2D["Godot 2D / PixiJS / Phaser 4"]
    R5 --> PXS["extract_nb3_strip + assemble_sheet (Auto-Mirror + Gait QC)"]
    PXS --> ENG2D
    R6 --> RBLX["Rojo + luau-lsp + ProfileStore + Playtest MCP"]
    R7 --> NOV["SOURCE_BIBLE + GAME_DESIGN + Blind-Playtest QA"]

    AUD["Flujo E: Audio Local (earshot + Stable Audio 3 + ACE-Step 1.5)"] --> ENG3D
    AUD --> ENG2D
    AUD --> NOV

    ENG3D --> QA["QA Visual en browser / Viewport (< 8/10 repite)"]
    ENG2D --> QA
    RBLX --> QA
    NOV --> QA
```

---

## 3. Flujo A — Juego 3D Web Estilo `XENOGUARD` Mejorado ("El Punto Dulce")

### Por qué funciona la referencia (`XENOGUARD`, Tower Defense 3D en navegador)
- **Motor:** Three.js puro en navegador.
- **Arte:** Generación de imágenes integrada para retratos, fondos y piezas de UI, combinada con iluminación bloom y UI HTML/CSS nítida encima del canvas 3D.
- **Método:** **Cero one-shot.** Iteración conversacional por hitos, revisando capturas del propio juego dentro del flujo para corregir defectos visuales.

### Cómo lo replicamos y superamos (sin cubos ni conectores de pago)
1. **Brief y Moodboard (`game-brief-interviewer`):** Definimos cámara, referentes y generamos moodboard con Nano Banana 3 → congelamos `ART_BIBLE.md`.
2. **Loop jugable primero (`threejs-game-director`):** Vite + TypeScript + Three.js (`r187`), controles responsivos, lógica de oleadas/física y placeholders temporales solo para probar el ritmo.
3. **Reemplazo de cubos por `.glb` reales (`anti-slop-3d-gate`):**
   - *Ruta universal (0 GB VRAM / cualquier PC o Mac):* toma modelos base CC0 (Quaternius, Poly Haven, Sketchfab) o mallas limpias en **Blender MCP**, proyecta encima texturas generadas con **Nano Banana 3** (`Kovname/nano-banana-render`, sin VRAM local) y añade animaciones humanoides gratis de **Mixamo**.
   - *Ruta con GPU dedicada (opcional, 6–16+ GB VRAM):* **Nano Banana 3** genera turnarounds ortográficos (frente/lado/espalda, fondo `TRANSPARENT`, luz plana neutra) → **ComfyUI local** los convierte a malla 3D texturizada con **TRELLIS.2** o **Hunyuan3D** → **UniRig** añade esqueleto y pesos.
   - En ambas rutas, **Blender MCP** limpia geometría, optimiza polígonos y exporta `.glb` comprimido con Draco (`gltf-transform`).
4. **Iluminación, Shaders y VFX (`threejs-aaa-graphics-builder` + `threejs-aaa-vfx-builder`):** HDRI/IBL de Poly Haven, rim lighting, bloom selectivo, fisuras emisivas, partículas suaves y contact shadows.
5. **HUD Web Ultra Nítido (`taste-skill` + `impeccable` + Nano Banana `SVG_LAYERING`):** Menús, tarjetas, barras y mapa galáctico en HTML/CSS/SVG sobre el canvas WebGL.
6. **Audio Local (`earshot` + ComfyUI):** SFX de disparos, impactos y UI en `earshot` (verificados con CLAP) + música/ambientes en `ACE-Step 1.5` / `Stable Audio 3`.
7. **QA Visual Autónomo (`game-visual-qa-loop`):** El subagente `browser` abre `localhost`, hace clic en Menú, Mapa y Combate, toma capturas y valida 0 errores de consola hasta aprobar la rúbrica (`>= 8/10`).

---

## 4. Flujo B — Malla 3D sin Color → Capa de Colores con Nano Banana 3

Este flujo resuelve exactamente cómo usar **Nano Banana 3 para "pintar" encima de una malla 3D gris**:

1. **Malla base sin color:** Modela o bloquea la geometría en **Blender** (o genera solo la forma base con `Hunyuan3D-DiT` / `TRELLIS.2` en ComfyUI).
2. **UV Unwrap + Vistas guía:** En Blender realiza un *UV Unwrap* limpio y exporta el wireframe UV o capturas ortográficas multi-vista (clay + depth + normals).
3. **Generación de textura con Nano Banana 3:**
   - **Vía Add-on en Blender:** [`Kovname/nano-banana-render`](https://github.com/Kovname/nano-banana-render) o [`SergioDeIscarValera/Texture-Generator`](https://github.com/SergioDeIscarValera/Texture-Generator) envían las vistas/UVs a Nano Banana 3 para pintar la capa de color/albedo y detalles estilizados respetando cada isla o contorno.
   - **Vía ComfyUI:** Nodos de Nano Banana toman el render clay + depth/normal como referencia espacial y devuelven la textura alineada.
4. **Proyección y Baking en Blender:** Se proyecta la imagen sobre la malla, se hornea (*bake*) al mapa UV final (`Albedo`, `Roughness`, `Normal`) conectado a `Principled BSDF` y se exporta en `.glb`.
5. **Variante rápida 2.5D desde imagen (`xikhar/playbanana3`):** Si partes de una sola ilustración de Nano Banana 3 junto con sus mapas de profundidad, normales, segmentación y capas, `playbanana3` reconstruye directamente una escena 3D orbitable exportable a `.glb`.

---

## 5. Flujo C — Juego 2D / 2.5D HD-2D por Capas + Rigging

1. **Arte por capas en Nano Banana 3:** Genera escenarios y personajes con `background="TRANSPARENT"` y descomposición en 3–6 capas (cielo, fondo lejano, plano jugable, personaje por piezas, primer plano). Extrae también **depth map** y **normal map** para iluminación en tiempo real, más `SVG_LAYERING` para el HUD.
2. **Normalización determinista (Python + Pillow / CLI local):** `nanobanana-layered-rig-pipeline` recorta bordes vacíos, alinea pivotes de articulación, agrega padding de seguridad y empaqueta sprite atlases sin sangrado. Opcionalmente, puedes aplicar utilidades locales **C/D/E** de `aldegad/sprite-gen` (`cutout`, `curation` con animación `Breathe`, `recolor`, `shadow`, `background-tile`, `export-aseprite`).
3. **Rigging y Animación 2D:** Importa las piezas en **Godot `Skeleton2D` + IK** (o **Rive** para elementos vectoriales/UI reactivos) para animar respiración, ataque, retroceso y telas con física suave.
4. **Render e iluminación:** En **Godot 2D** o **PixiJS / Phaser**, aplica el normal map al shader del sprite y coloca las capas de fondo en planos Z para efecto paralaje **HD-2D**.

### Patrón Avanzado *The Cursed Abbey* con Nano Banana 3 a \$0 (Sin Magnific MCP)

Las técnicas de producción del flujo de `@techhalla` funcionan al **100% gratis (`$0`)** usando capacidades nativas de Nano Banana 3 + **Depth Anything 3 local** (resumen completo en [`06-auditoria-ecosistema-y-ranking.md`](./06-auditoria-ecosistema-y-ranking.md)):

- **Outpainting panorámico `8:1 4K` sin costuras:** pega el último cuarto de la zona anterior en el lado izquierdo de un lienzo negro (`#000000`) y pide a NB3 mantener intacto ese cuarto izquierdo rellenando solo el área negra (si pasas solo referencia sin lienzo negro, redibuja toda la zona y rompe el empalme).
- **Paralaje automático por mediana de profundidad:** combina la descomposición en 3–8 capas + mapa de profundidad de NB3 / **Depth Anything 3** y calcula en código la profundidad mediana de cada capa (`FAR ×0.86`, `PLAY ×1.00`, `FG ×1.28`) sin enmascarado manual.
- **Mapa semántico de colisión `1:1`:** genera sobre el fondo un mapa plano sin degradados (`#00FF00` suelo caminable, `#0000FF` agua/foso, `#FF0000` sólido, `#FFFF00` primer plano, `#FFFFFF` fuego/luz, `#00FFFF` humo) para que el motor lea directamente zonas pisables y obstáculos.
- **Fuego/VFX sobre negro puro `#000000`:** usa negro puro en llamas, chispas y magia (fusión aditiva sin halos magenta).
- **Puppet rig `1:1`, loot equipable y HUD vacío `#FF00FF`:** para piezas articuladas usa `"aligned 1:1, same size, framing and scale"` + `"complete where the arms hid it"`; para equipamiento intercambia piezas manteniendo las juntas fijas; para orbes HUD ordena vaciar el cristal a `#FF00FF` puro y anima el fluido por shader/código.

---

## 6. Flujo D — Híbrido 3D-a-2D (Estilo *Hades* / *Dead Cells*)

1. Crea y riggea el personaje en 3D con el **Flujo A o B** (en ComfyUI + UniRig + Blender).
2. Ejecuta un script de Blender vía **Blender MCP** que rota la cámara ortográfica en **8 direcciones** y renderiza automáticamente el spritesheet de color + el spritesheet de **mapas de normales**.
3. Resultado: juego 2D ultrarrápido con anatomía 100% consistente al girar e iluminación dinámica realista.

---

## 7. Flujo E — Audio y "Game Feel" 100% Local

1. **SFX universales en cualquier equipo (`earshot` — CPU-only, 0 GB VRAM):** Para disparos, golpes, monedas, pasos o clicks de HUD, el agente genera SFX procedurales en código sin necesitar GPU y los evalúa automáticamente con **CLAP** para garantizar que suenan bien.
2. **SFX complejos y ambientes *(opcional con GPU)* (`Stable Audio 3 Small-SFX`):** Disparado en ComfyUI local vía `artokun/comfyui-mcp` para explosiones, hechizos o atmósferas estéreo.
3. **Música / OST *(opcional, 4–8 GB VRAM)* (`ACE-Step 1.5`):** Loops musicales por bioma o fase de jefe en ComfyUI.
4. **Mastering automático:** Cadena en `MW-ComfyUI_AudioTools` + `ffmpeg` para normalizar volumen (LUFS), recortar silencios y exportar `.ogg`/`.wav` listos para el motor.

---

## 8. Flujo F — RPG 2D Pixel Art Puro ("Zero Mixel" estilo *Witchbrook* / *Stardew Valley* / *Sea of Stars* / *Octopath*)

- **Skill obligatorio:** [`cayden970207/nb3-pixel-character-craft`](https://github.com/cayden970207/nb3-pixel-character-craft) (funciona en **Nivel 0 — 0 GB VRAM**, soporta **Modo A** automático con API de Nano Banana 3 o **Modo B** manual sin API vía web Gemini/Flow).
- **Por qué no usar 3D-a-pixel ni prompt suelto:** evita *mixels* (píxeles de distinto tamaño), bordes borrosos, inversión de brazos/piernas al caminar y muebles pegados al sprite.

### Las 4 Tallas Canónicas y Presupuesto Facial (Nunca Escalar un Mismo Esqueleto)

| Arquetipo | Lienzo / Altura real | Proporción | Referentes | Presupuesto facial y modo |
| :--- | :--- | :--- | :--- | :--- |
| **`chibi_32`** | `32×32` (24 px) | ~1.8 cabezas | *Pokémon GBA/DS*, *Minish Cap* | Ojos `1×2` px, **sin boca** · `2×4` single-shot |
| **`cozy_48`** | `48×48` (36 px) | ~2.2 cabezas | *Stardew Valley*, *Eastward* | Ojos `1×2` px, **sin boca** · `2×4` single-shot |
| **`studio_64`** *(insignia)* | `64×64` (55–59 px sobre maniquí 56 px) | ~2.7 cabezas | *Witchbrook*, *Sea of Stars*, *Chrono Trigger* | **Ojos joya `2×3` con brillo blanco 1 px** · `2×4` single-shot |
| **`heroic_128`** | `128×128` (89 px) | ~3.7 cabezas | *Fire Emblem*, *Octopath HD*, *Castlevania* | Armaduras, capas, cejas y ojos completos · modo dividido `h0 + h1` |

### Los 4 Pasos de Producción (Con Pilot Gate Anti-Desperdicio)

1. **Paso 1 — `ref1` Restyle (`1:1`, `1K`):** Elige el starter más cercano en `<SKILL_DIR>/starters/<arch>/<style>_nb3_card.png` (`512×512` sobre fondo croma `#FF00FF`) y usa **Template A** para cambiar peinado, ropa, accesorios y paleta manteniendo contorno exterior cerrado `1px` carbón y el presupuesto facial exacto.
   > **Regla croma-key para neón/cyberpunk:** si el personaje tiene luces de neón, sustituye el magenta por **cian eléctrico (`#00F0FF`) + ámbar (`#FF8C24`)** para evitar sangrado contra el fondo `#FF00FF`.
2. **Paso 2 — Pilot Gate (solo 1 dirección primero):** Pasa `Image 1 = ref1` y `Image 2 = ref2_<cycle>_<DIR>_2x4.png` (`SE` para `iso8` o `S` para `topdown4`; `4:3 2K`, **Template B0**; en `heroic_128` usar `h0 + h1` a `16:9 2K`). Los maniquíes CC0 2-Bone IK usan **4 tonos por extremidad** (plata claro = derecha, gris oscuro = izquierda) para que NB3 nunca cruce brazos ni piernas. Extrae con:
   ```bash
   uv run --with pillow --with numpy python3 <SKILL_DIR>/tools/extract_nb3_strip.py \
     --input pixel_chars/<char>/raw/<char>_<DIR>_2x4.jpg \
     --archetype <arch> \
     --output pixel_chars/<char>/strips/<char>_<DIR>_2x4.png
   ```
   *(Mapeo sobre cuadrícula virtual `>= 10×` con búsqueda de fase `10×10`, mediana `3×3` y limpieza `#FF00FF`).* Inspecciona visualmente esta primera tira antes de lanzar el resto.
3. **Paso 3 — Batch Canónico + Regla `Back-View Zero-Eyes`:** Genera únicamente las direcciones canónicas (`S, SE, E, NE, N` en `iso8` = 5 llamadas `2×4`; `S, E, N` en `topdown4` = 3 llamadas `2×4`). Para `N` y `NE`, exige **solo vista trasera** (nuca/pelo/capa, cero ojos o rostro).
4. **Paso 4 — Ensamblado, Auto-Mirror y Gait Physics QC:**
   ```bash
   uv run --with pillow --with numpy python3 <SKILL_DIR>/tools/assemble_sheet.py \
     --perspective <topdown4|iso8> \
     --archetype <arch> \
     --input-dir pixel_chars/<char>/strips \
     --prefix <char> \
     --output pixel_chars/<char>/out/<char>_walk.png \
     --emit-meta
   ```
   - `assemble_sheet.py` espeja automáticamente `NW/W/SW` desde `NE/E/SE` (`iso8`, ahorra 37.5%) o `W` desde `E` (`topdown4`), y reporta métricas reales (`floatingFootRows`, `maxBobSpanPx`, `maxNeckShearPx`, `maxHatTipWobblePx`, `maxHeadPixelBoilPct`).
   - **Regla `--lock-head` (v1.2 `tools/stabilize_strip.py`):** mantenerlo **apagado** en `studio_64` y `heroic_128` para conservar movimiento orgánico de columna; activarlo **solo** en `chibi_32` o `cozy_48` con sombreros grandes si hay *pixel boiling* (reduce el hervido de 28.38% a 2.96% y el jitter superior a `0.0px`). Siguiendo el mismo patrón de `SKILL.md` también puedes definir acciones personalizadas.

### Pueblos Vivos (`14 acciones cotidianas CC0`) y Regla `propScope`
- El skill incluye 14 bucles de 4 frames (`uni_chat`, `uni_argue`, `uni_happy`, `uni_bow_greet`, `uni_wave_beckon`, `uni_toast_tea`, `uni_eat_bowl`, `uni_snack`, `uni_sleep_bed`, `uni_nap_desk`, etc.) que cuestan **1–2 llamadas** por personaje.
- **`propScope: none` vs `propScope: handheld`:** Las acciones puras prohíben estrictamente dibujar sillas, bancos o mesas; las de comida/bebida solo dibujan una taza o cuenco pequeño en mano. Así los NPCs se sientan detrás de mesas, tocan instrumentos o caminan tras pilares con **oclusión 2.5D Y-sorted** limpia.

### Visor Local e Importación a Motor
- Prueba tu hoja al instante con `/viewer/` (`python3 -m http.server 8899`) incluyendo brújula de 8 direcciones y prueba WASD en pasto pixel art.
- Consulta `references/engine-import-guide.md` en el repo del skill para cortes exactos, FPS recomendados y anclaje al suelo (`foot_y`) en **Godot 4, Unity, Phaser 3 y RPG Maker** (añade una sombra ovalada sutil bajo los pies para mayor peso visual).

---

## 9. Flujo G — Juego en Roblox Studio con Agentes IA

1. **Base de proyecto y skills:** parte de [`frrazer/roblox-game-boilerplate`](https://github.com/frrazer/roblox-game-boilerplate) (`rojo`, `rokit`, `wally`, `luau-lsp`, `selene`, `StyLua`, `ProfileStore`, `blink`) e instala **`MSayib/roblox-dev-skill` + `TabooHarmony/roblox-brain` (v3)** con activación explícita en `AGENTS.md`/`CLAUDE.md`.
2. **Conexión MCP en vivo:** activa **Roblox Studio Built-in MCP** (*Quick Connect → Antigravity*, 41 tools en Studio `0.749`) y añade [`Chrrxs/robloxstudio-mcp`](https://github.com/Chrrxs/robloxstudio-mcp) cuando necesites `multiplayer_playtest`, `breakpoints` o `capture_micro_profiler`.
3. **Reglas de prompting y construcción:**
   - Exige **dimensiones exactas en *studs*** en cada descripción de escenario (`generate_procedural_model` necesita referencias claras respecto a un personaje de ~5 *studs*).
   - Pide **1 mecánica por turno**, valida tipos con `luau-lsp --!strict` y corre `selene` antes de abrir Studio; toda economía y `ProcessReceipt` corre exclusivamente en servidor.
   - Usa **R15** (`Prompt-to-Avatar`) para avatares compatibles con el tramo superior de monetización y realiza QA con `Playtest Agent` **más** una prueba de ruta de fallo (compra sin fondos + rejoin para verificar persistencia en `ProfileStore`).

---

## 10. Flujo H — Novela o Guion a Juego Jugable (`novel-to-game`)

1. **Extracción canónica (`SOURCE_BIBLE.md`):** [`zenstory-ai/novel-to-game`](https://github.com/zenstory-ai/novel-to-game) lee la obra o guion completo y separa hechos verificados por capítulo de inventos nuevos.
2. **Diseño validado:** compara direcciones jugables, descarta adaptaciones que rompan el conflicto central y congela `CONCEPT.md` + `GAME_DESIGN.md`.
3. **Producción de arte y motor:** combina retratos/escenarios/SVG de **Nano Banana 3** + `guiguiyan930-source/game-ui-design-workflow` + `earshot` en **Web (Phaser/Three.js)** o **Godot (`GodotPrompter` + Popochiu/Dialogue Manager)**.
4. **Blind-Playtest QA:** ejecuta una sesión aislada sin leer el código fuente desde la pantalla de título (`qa/playtest-report.md` + `qa/verification.json`) para detectar bloqueos de progresión o diálogos confusos.

---

## 11. Qué Motor Elegir Según el Proyecto

| Objetivo | Motor Recomendado | Por qué |
| :--- | :--- | :--- |
| **RPG 2D Pixel Art puro (Top-Down 4-dir o Isométrico 8-dir estilo *Witchbrook* / *Stardew* / *Sea of Stars*)** | **Godot 4.8+** o **Phaser 3/4 / PixiJS** + `cayden970207/nb3-pixel-character-craft` | Nivel 0 (0 GB VRAM), Y-sorting 2.5D limpio, escalado entero sin *mixels* y anclaje exacto `foot_y`. |
| **Prototipo o juego 3D rápido en navegador, dioramas, Tower Defense, cartas 3D** | **Three.js (`r187`) + `.glb` locales + `rapier` + HUD HTML/CSS** | Máxima velocidad de iteración en Antigravity, UI web nítida y QA en vivo con `browser` + Chrome DevTools + Playwright. |
| **Juego 2D / 2.5D en navegador con capas RGBA y rigging ligero** | **PixiJS** (o **Phaser 4.2** para arcade) + **Colyseus** *(si hay multijugador)* | WebGL/WebGPU rápido, soporta Rive, shaders de normales y salas multijugador Node.js. |
| **Juego indie completo multiplataforma (PC / Steam / Móvil / Web)** | **Godot 4.8+ + `GodotPrompter` + `hi-godot/godot-ai`** | Gratis, ligero, escenas `.tscn` en texto plano legibles por IA, `Skeleton2D`, Jolt Physics integrado y exportación completa. |
| **Juego comercial en Roblox / publicación social rápida** | **Roblox Studio + Built-in MCP + `MSayib/roblox-dev-skill` + `roblox-brain` v3** | Distribución inmediata, Rojo + Luau `--!strict`, `ProfileStore` y playtest en vivo sin servidor propio. |
| **Novela visual, juego narrativo, FMV o RPG por turnos desde texto** | **Web / Godot (`novel-to-game` + `game-ui-design-workflow`)** | Garantiza fidelidad de historia (`SOURCE_BIBLE`), UI coherente y blind-playtest automático. |
| **Proyecto comercial grande 3D/móvil orientado a ecosistema Unity** | **Unity 6.3 + `CoplayDev/unity-mcp` + `Unity-Technologies/skills`** | Estándar de industria móvil/consola cuando necesites sus paquetes específicos. |
| **Proyecto AAA / C++ de alto rendimiento o ECS en Rust** | **Unreal Engine 5.8 (`quodsoler/unreal-engine-skills`)** o **Bevy 0.20+ (`bevy-master`)** | APIs verificadas contra headers recientes para evitar código obsoleto que no compila. |
