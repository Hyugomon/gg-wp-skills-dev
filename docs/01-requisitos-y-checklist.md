# 01 — Requisitos y Checklist de Instalación

> [!TIP]
> Si quieres llevar un registro personal de qué tienes instalado (`✅`) y qué te falta (`⬜`) con las rutas exactas de tu computadora, copia este archivo como **`LOCAL_STATUS.md`** en la raíz del repositorio. `LOCAL_STATUS.md` está incluido en `.gitignore` para que nunca expongas rutas o datos locales en GitHub.

---

## 1. Requisito Único Obligatorio y Niveles Adaptativos por Hardware

> [!IMPORTANT]
> **El único requisito obligatorio es Antigravity.** Todo el resto del stack es modular y se adapta automáticamente a la computadora que tengas (desde un portátil sin GPU dedicada hasta una estación de trabajo con GPU de 16+ GB VRAM).

| Nivel | Equipo Necesario | Qué puedes hacer a costo \$0 |
| :--- | :--- | :--- |
| **Nivel 0 — Solo Antigravity** *(Base Universal)* | Cualquier PC, laptop o Mac (**0 GB VRAM**, 8–16 GB RAM, GPU integrada). | Juegos 2D/2.5D (PixiJS, Phaser) y 3D en navegador (Three.js) con **Nano Banana 3** (capas RGBA, SVG, depth/normals), kits 3D CC0 (Poly Haven / Kenney / Quaternius), **`earshot`** (SFX CPU-only) y QA visual en `browser`. |
| **Nivel 1 — + Blender / Godot** *(PC/Mac estándar)* | PC o Mac sin GPU potente (**0–4 GB VRAM**). | Todo lo anterior + modelado/rigging en **Blender** (`Kovname/nano-banana-render` no requiere VRAM local), animaciones gratis de **Mixamo** y/o motor nativo **Godot 4.7+**. |
| **Nivel 2A — IA Local Ligera** | GPU NVIDIA **6–8 GB VRAM** + 16–32 GB RAM. | Todo lo anterior + música local con **ACE-Step 1.5** (4–8 GB VRAM), variantes ligeras de **Hunyuan3D-mini** y SFX en **Stable Audio 3 Small**. |
| **Nivel 2B — Fábrica 3D + Audio Local Completa** | GPU NVIDIA **12–16+ GB VRAM** + 32 GB RAM. | Generación local completa de mallas 3D PBR (**TRELLIS.2**, **Hunyuan3D 2.1/2.5**), auto-rigging 3D (**UniRig**) y audio local completo en **ComfyUI**. |

---

## 2. Runtimes y Aplicaciones Base

- [ ] *(Recomendado base)* **Node.js / npm / npx** (para `npx skills`, juegos Web Three.js/PixiJS/Phaser y servidores MCP en Node).
- [ ] *(Recomendado base)* **Python 3.10+ + Pillow** (`pip install pillow` para spritesheets, contact sheets, centrado de pivotes y SDK `google-genai`).
- [ ] *(Opcional según MCPs)* **uv / uvx** (para ejecutar servidores MCP en Python de forma aislada).
- [ ] *(Opcional multimedia)* **FFmpeg** (conversión y normalización de audio `.wav`/`.ogg` y video/WebP).
- [ ] *(Recomendado)* **Git** (control de versiones y clonado de repos).
- [ ] *(Opcional 3D Web)* **`gltf-transform` CLI** (`npm i -g @gltf-transform/cli` — compresión Draco de `.glb`).
- [ ] *(Opcional Nivel 1+)* **Blender 5.1+ / 5.3** (retopología, UVs, Rigify, baking PBR, texturizado con Nano Banana 3 y exportación `.glb`).
- [ ] *(Opcional Nivel 2A/2B)* **ComfyUI** (instalación local en `<ruta-a-tu-comfyui>` si cuentas con GPU dedicada para 3D/audio local).
- [ ] *(Opcional motor nativo)* **Godot 4.7+** o **Unity 6**.
- [ ] *(Opcional pixel art)* **Aseprite**.

---

## 3. Capacidades Nativas, Plugins y MCPs en Antigravity

- [ ] *(Obligatorio — ya incluido)* **Subagente `image-generator`** (nativo en Antigravity con **Nano Banana**).
- [ ] *(Obligatorio — ya incluido)* **Subagente `browser`** (nativo en Antigravity para QA visual y playtesting en vivo).
- [ ] *(Opcional UI)* MCPs de interfaz como `StitchMCP` o `pencil`.
- [ ] *(Opcional SDK)* **Plugin oficial `Gemini API`** (`antigravity-plugins-official/plugin/gemini-api`) para scripts avanzados con **Nano Banana 3** (`TRANSPARENT`, `SVG_LAYERING`, depth/normals) y **Genie 4**.
- [ ] *(Opcional WebGL)* **Plugin oficial `Chrome DevTools`** (`antigravity-plugins-official/plugin/chrome-devtools-plugin`) para perfilado de FPS y consola WebGL/Canvas.
- [ ] *(Opcional Nivel 1+)* **MCP Blender:** [`ahujasid/mcp-for-blender`](https://github.com/ahujasid/mcp-for-blender) *(antes `blender-mcp`, ejecutar `uvx mcp-for-blender setup` — sin habilitar Premium)* o [Blender Lab Official MCP](https://www.blender.org/lab/mcp-server/).
- [ ] *(Opcional Nivel 2A/2B)* **MCP ComfyUI:** [`artokun/comfyui-mcp`](https://github.com/artokun/comfyui-mcp) apuntando a tu instancia local (`127.0.0.1:8188`).
- [ ] *(Opcional motor nativo)* **MCP Godot:** [`hi-godot/godot-ai`](https://github.com/hi-godot/godot-ai) (o **MCP Unity:** `CoplayDev/unity-mcp`).
- [ ] *(Opcional Roblox)* **Roblox Studio Built-in MCP** (Quick Connect → Antigravity) y/o [`Chrrxs/robloxstudio-mcp`](https://github.com/Chrrxs/robloxstudio-mcp).
- [ ] *(Opcional pixel art)* **MCP Aseprite:** [`diivi/aseprite-mcp`](https://github.com/diivi/aseprite-mcp).

---

## 4. Nodos Locales en ComfyUI y Add-ons de Blender *(Opcionales según Nivel)*

- [ ] *(Nivel 2B — 12–16+ GB VRAM)* **Image-to-3D Local:** [`microsoft/TRELLIS.2`](https://github.com/microsoft/TRELLIS.2) y/o [`Tencent-Hunyuan/Hunyuan3D-2`](https://github.com/Tencent-Hunyuan/Hunyuan3D-2) (wrappers FP16 / Kijai; `Hunyuan3D-mini` como opción ligera para 6–8 GB VRAM).
- [ ] *(Nivel 2B — 12–16+ GB VRAM)* **Auto-Rigging 3D Local:** [`VAST-AI-Research/UniRig`](https://github.com/VAST-AI-Research/UniRig).
- [ ] *(Nivel 2A/2B — 4–16 GB VRAM)* **Audio Local en ComfyUI:** `MixLabPro/comfyui-sound-lab` + **Stable Audio 3 (`Small-SFX` / `Small-Music`)** + **ACE-Step 1.5** (4–8 GB VRAM) + `MW-ComfyUI_AudioTools`.
- [ ] *(Nivel 1 — 0 GB VRAM local)* **Texturizado de Mallas 3D con Nano Banana 3 en Blender:** [`Kovname/nano-banana-render`](https://github.com/Kovname/nano-banana-render) (BYOK) y/o [`SergioDeIscarValera/Texture-Generator`](https://github.com/SergioDeIscarValera/Texture-Generator); utilidad [`xikhar/playbanana3`](https://github.com/xikhar/playbanana3) para escenas 3D desde mapas de Nano Banana 3.
- [ ] *(Nivel 1 — 0 GB VRAM, \$0 standalone)* **Materiales PBR, VFX y Terrenos:** [`RodZill4/material-maker`](https://github.com/RodZill4/material-maker) (texturas procedurales por nodos), [`effekseer/Effekseer`](https://github.com/effekseer/Effekseer) (partículas 2D/3D) y, en Godot 4, [`TokisanGames/Terrain3D`](https://github.com/TokisanGames/Terrain3D) / [`Zylann/godot_voxel`](https://github.com/Zylann/godot_voxel).

---

## 5. Skills en `~/.agents/skills/`

### Open-Source Verificados
- [ ] `gamedev-skills/awesome-gamedev-agent-skills` (núcleo multi-motor + router)
- [ ] `majidmanzarpour/threejs-game-skills` + `CloudAI-X/threejs-skills` + *(opcional)* `openai/plugins` (`plugins/game-studio`) (Web 3D/2D y WebGPU/TSL)
- [ ] `el4cteo/blender-skills` + `roble3/cc-blender-skill` *(+ opcional `scenario-blender-expert` local MIT)* (Blender 5.x, rigging y look-calibration)
- [ ] `pixijs/pixijs-skills` y `phaserjs/phaser` (motores 2D web)
- [ ] `cayden970207/nb3-pixel-character-craft` (RPG 2D Pixel Art puro "Zero Mixel" con Nano Banana 3 — Nivel 0, 0 GB VRAM) *(+ opcional CLI local C/D/E de `aldegad/sprite-gen`)*
- [ ] `leonxlnx/taste-skill`, `pbakaus/impeccable` y *(opcional UI nativa)* `guiguiyan930-source/game-ui-design-workflow` (dirección visual, anti-slop y 9-slice/Atlas)
- [ ] `leonxlnx/earshot` (SFX en código CPU-only + puntuación auditiva CLAP)
- [ ] `mckruz/comfyui-expert` (workflows API y depuración de ComfyUI)
- [ ] *(Opcional Narrativa / VN / FMV)* `zenstory-ai/novel-to-game`
- [ ] *(Opcional Godot 4.7/4.8+)* `jame581/GodotPrompter` + `thedivergentai/Game-Dev-Agentic-Skills/skills/godot-master` *(NUNCA `--all`)*
- [ ] *(Opcional Roblox)* `MSayib/roblox-dev-skill` + `TabooHarmony/roblox-brain` (v3)
- [ ] *(Opcional Unity / UE5 / Bevy)* `unity-technologies/skills` · `quodsoler/unreal-engine-skills` · `Game-Dev-Agentic-Skills/skills/bevy-master` *(+ solo Expert Tools MIT locales de `scenario-labs/skills` según motor, sin Scenario Cloud MCP)*

### Skills Propios del Estudio (`Antigravity Game Studio Pack`)
- [ ] `game-brief-interviewer`
- [ ] `anti-slop-3d-gate`
- [ ] `nanobanana-layered-rig-pipeline`
- [ ] `game-visual-qa-loop`
