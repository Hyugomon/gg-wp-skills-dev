# 01 — Requisitos y Checklist de Instalación

> [!TIP]
> Si quieres llevar un registro personal de qué tienes instalado (`✅`) y qué te falta (`⬜`) con las rutas exactas de tu computadora, copia este archivo como **`LOCAL_STATUS.md`** en la raíz del repositorio. `LOCAL_STATUS.md` está incluido en `.gitignore` para que nunca expongas rutas o datos locales en GitHub.

---

## 1. Perfiles de Hardware Recomendados

| Perfil | Qué puedes hacer | Hardware recomendado |
| :--- | :--- | :--- |
| **Perfil Web 2D / 2.5D / 3D Ligero** | Juegos 2D/2.5D (PixiJS, Phaser, Godot 2D) y 3D en navegador con **Nano Banana 3** + shaders + kits PBR CC0. | Cualquier PC/Mac moderno (8–16 GB RAM, GPU integrada o dedicada). |
| **Perfil Fábrica 3D + Audio Local (`\$0`)** | Todo lo anterior + generación **local** de mallas 3D (**TRELLIS.2**, **Hunyuan3D**), auto-rigging (**UniRig**), música (**ACE-Step 1.5**) y SFX (**Stable Audio 3**) en ComfyUI. | **GPU NVIDIA 12–16 GB VRAM** (ej. RTX 4060 Ti 16 GB, RTX 5060 Ti 16 GB, RTX 3090/4080+) y **32 GB RAM**. |

---

## 2. Runtimes y Aplicaciones Base

- [ ] **Node.js / npm / npx** (para `npx skills`, juegos Web Three.js/PixiJS/Phaser y servidores MCP en Node).
- [ ] **Python 3.10+ + Pillow** (`pip install pillow` para spritesheets, contact sheets, centrado de pivotes y SDK `google-genai`).
- [ ] **uv / uvx** (para ejecutar servidores MCP en Python de forma aislada).
- [ ] **FFmpeg** (conversión y normalización de audio `.wav`/`.ogg` y video/WebP).
- [ ] **Git** (control de versiones y clonado de nodos/repos).
- [ ] **`gltf-transform` CLI** (`npm i -g @gltf-transform/cli` — compresión Draco de `.glb`).
- [ ] **ComfyUI** (instalación local en `<ruta-a-tu-comfyui>` para flujos 3D y audio).
- [ ] **Blender 5.1+ / 5.3** (prioridad alta para 3D: retopología, UVs, Rigify, baking PBR y exportación `.glb`).
- [ ] *(Opcional motor nativo)* **Godot 4.7+** o **Unity 6**.
- [ ] *(Opcional pixel art)* **Aseprite**.

---

## 3. Capacidades Nativas, Plugins y MCPs en Antigravity

- [ ] **Subagente `image-generator`** (nativo en Antigravity con **Nano Banana**).
- [ ] **Subagente `browser`** (nativo en Antigravity para QA visual y playtesting en vivo).
- [ ] *(Opcional UI)* MCPs de interfaz como `StitchMCP` o `pencil`.
- [ ] **Plugin oficial `Gemini API`** (`antigravity-plugins-official/plugin/gemini-api`) para scripts avanzados con **Nano Banana 3** (`TRANSPARENT`, `SVG_LAYERING`, depth/normals) y **Genie 4**.
- [ ] **Plugin oficial `Chrome DevTools`** (`antigravity-plugins-official/plugin/chrome-devtools-plugin`) para perfilado de FPS y consola WebGL/Canvas.
- [ ] **MCP Blender:** [`ahujasid/blender-mcp`](https://github.com/ahujasid/blender-mcp) o [Blender Lab Official MCP](https://www.blender.org/lab/mcp-server/).
- [ ] **MCP ComfyUI:** [`artokun/comfyui-mcp`](https://github.com/artokun/comfyui-mcp) apuntando a tu instancia local (`127.0.0.1:8188`).
- [ ] *(Opcional motor nativo)* **MCP Godot:** [`hi-godot/godot-ai`](https://github.com/hi-godot/godot-ai) (o **MCP Unity:** `CoplayDev/unity-mcp`).
- [ ] *(Opcional pixel art)* **MCP Aseprite:** [`diivi/aseprite-mcp`](https://github.com/diivi/aseprite-mcp).

---

## 4. Nodos Locales en ComfyUI y Add-ons de Blender

- [ ] **Image-to-3D Local (12–16 GB VRAM):** [`microsoft/TRELLIS.2`](https://github.com/microsoft/TRELLIS.2) y/o [`Tencent-Hunyuan/Hunyuan3D-2`](https://github.com/Tencent-Hunyuan/Hunyuan3D-2) (wrappers FP16 / Kijai).
- [ ] **Auto-Rigging 3D Local:** [`VAST-AI-Research/UniRig`](https://github.com/VAST-AI-Research/UniRig).
- [ ] **Audio Local en ComfyUI:** `MixLabPro/comfyui-sound-lab` + **Stable Audio 3 (`Small-SFX` / `Small-Music`)** + **ACE-Step 1.5** + `MW-ComfyUI_AudioTools`.
- [ ] **Texturizado de Mallas 3D con Nano Banana 3 en Blender:** [`Kovname/nano-banana-render`](https://github.com/Kovname/nano-banana-render) (BYOK) y/o [`SergioDeIscarValera/Texture-Generator`](https://github.com/SergioDeIscarValera/Texture-Generator); utilidad [`xikhar/playbanana3`](https://github.com/xikhar/playbanana3) para escenas 3D desde mapas de Nano Banana 3.

---

## 5. Skills en `~/.agents/skills/`

### Open-Source Verificados
- [ ] `gamedev-skills/awesome-gamedev-agent-skills` (núcleo multi-motor + router)
- [ ] `majidmanzarpour/threejs-game-skills` (10 skills Web 3D + QA Playwright)
- [ ] `CloudAI-X/threejs-skills` (Three.js r186+ / WebGPU / TSL)
- [ ] `el4cteo/blender-skills` y `roble3/cc-blender-skill` (Blender 5.x, rigging y look-calibration)
- [ ] `pixijs/pixijs-skills` y `phaserjs/phaser` (motores 2D web)
- [ ] `leonxlnx/taste-skill` y `pbakaus/impeccable` (dirección visual y reglas anti-slop UI/HUD)
- [ ] `leonxlnx/earshot` (SFX en código CPU-only + puntuación auditiva CLAP)
- [ ] `mckruz/comfyui-expert` (workflows API y depuración de ComfyUI)
- [ ] *(Opcional Unity)* `unity-technologies/skills`

### Skills Propios del Estudio (`Antigravity Game Studio Pack`)
- [ ] `game-brief-interviewer`
- [ ] `anti-slop-3d-gate`
- [ ] `nanobanana-layered-rig-pipeline`
- [ ] `game-visual-qa-loop`
