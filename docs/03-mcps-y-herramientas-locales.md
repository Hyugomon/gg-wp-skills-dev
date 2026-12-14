# 03 — Servidores MCP y Herramientas Externas (100% Local / Open-Source)

## 1. Política Estricta: Cero Conectores de Pago de Terceros

En este stack **NO** utilizamos conectores o APIs de terceros de pago para 3D ni audio (quedan excluidos Meshy, ElevenLabs MCP, Hyper3D Rodin, Scenario cloud, GDAI de pago y Spine comercial).

Toda la producción se apoya en dos pilares (siendo **Antigravity el único requisito obligatorio**):
1. **Antigravity + Nano Banana 3** (integrado para dirección visual, capas RGBA, SVG, depth/normals y turnarounds).
2. **Software 100% local y open-source a \$0 adaptado a tu equipo:** desde **0 GB VRAM** en CPU (Three.js/PixiJS/Godot + kits CC0 + `earshot` + Blender) hasta modelos 3D/audio locales en ComfyUI si cuentas con GPU de 6–16+ GB VRAM.

---

## 2. Servidores MCP y Plugins de Antigravity

> **Regla técnica de Antigravity:** Los MCP locales usan transporte **Stdio** (`command` + `args`) en `~/.gemini/config/mcp_config.json`, y los remotos usan **Streamable HTTP** (`url`). Antigravity **no soporta** el transporte legado HTTP+SSE (`/sse`).

| MCP / Plugin | Popularidad / Fuente | Para qué sirve exactamente | Notas de configuración |
| :--- | :--- | :--- | :--- |
| **Plugin `Gemini API`** | Marketplace oficial (`antigravity-plugins-official/plugin/gemini-api`) | Habilita CLI/SDK oficiales para **Nano Banana 3** (`TRANSPARENT`, `SVG_LAYERING`, depth/normals), **Genie 4** y multimedia. | Instalar desde el catálogo de Plugins de Antigravity. |
| **Plugin `Chrome DevTools`** | Marketplace oficial (`antigravity-plugins-official/plugin/chrome-devtools-plugin`) | Inspección de consola, red, memoria y profiling de FPS en juegos WebGL/Canvas. | Instalar desde el catálogo de Plugins de Antigravity. |
| **UI MCPs opcionales (`StitchMCP`, `pencil`)** | Marketplace / Local | Diseño de pantallas UI, sistemas de diseño y canvas vectorial interactivo para HUDs y menús. | Opcional si ya usas diseño UI integrado. |
| **[`ahujasid/blender-mcp`](https://github.com/ahujasid/blender-mcp)** | **38,802 ⭐** | Controla Blender vivo vía Python (`bpy`), toma capturas multi-ángulo de viewport e incluye acceso gratis a **Poly Haven** (HDRIs/PBR CC0) y **Sketchfab**. | **Usar solo Blender local + Poly Haven/Sketchfab** (sin habilitar Hyper3D/Rodin de pago). |
| **[Blender Lab Official MCP](https://www.blender.org/lab/mcp-server/)** | Oficial (Blender Foundation) | Alternativa oficial: `execute_blender_code`, inspección de escena, screenshots de viewport y docs de API. | Requiere **Blender 5.1+** y `uv`. |
| **[`artokun/comfyui-mcp`](https://github.com/artokun/comfyui-mcp)** | **1,010 ⭐** | **38 herramientas MCP + 42 skills** para controlar tu ComfyUI local (`<ruta-a-tu-comfyui>`): armar grafos, cargar checkpoints y disparar colas 3D/audio. | Se ejecuta en local con `uv` apuntando al puerto `8188` de ComfyUI. |
| **[`hi-godot/godot-ai`](https://github.com/hi-godot/godot-ai)** | **4,094 ⭐** | MCP gratuito para **Godot 4.7+**: 46+ tools / 120+ operaciones (nodos, `.tscn`, GDScript, shaders, screenshots e inputs en vivo). | *Opcional*, si decides instalar Godot. *(Alternativa ligera: `Coding-Solo/godot-mcp`, 7,047 ⭐).* |
| **[`CoplayDev/unity-mcp`](https://github.com/CoplayDev/unity-mcp)** | **16,657 ⭐** | Puente con Unity Editor (GameObjects, escenas, scripts C#, tests). | *Opcional*, solo si instalas Unity 6. *(Alternativa: `IvanMurzak/Unity-MCP`, 4,842 ⭐).* |
| **[`diivi/aseprite-mcp`](https://github.com/diivi/aseprite-mcp)** | **1,175 ⭐** | Control programático de capas, frames y exportación de spritesheets en Aseprite. | *Opcional*, solo si haces pixel art clásico. |

---

## 3. Plantilla Lista para `~/.gemini/config/mcp_config.json`

Usa la plantilla [`templates/mcp_config.example.json`](../templates/mcp_config.example.json) y sustituye `<path-to-comfyui-mcp>` por la ruta donde clones `artokun/comfyui-mcp`:

```json
{
  "mcpServers": {
    "blender": {
      "command": "uvx",
      "args": ["blender-mcp"]
    },
    "comfyui": {
      "command": "uv",
      "args": ["run", "--directory", "<path-to-comfyui-mcp>", "comfyui-mcp"]
    },
    "godot": {
      "command": "npx",
      "args": ["-y", "@hi-godot/godot-ai"]
    }
  }
}
```
*(Omite `"godot"` si vas a trabajar exclusivamente en Web Three.js/PixiJS/Phaser).*

---

## 4. Herramientas Externas y Modelos Locales (Qué Hace Cada Uno)

### A. Suite 3D, Retopología, UVs y Texturizado con Nano Banana 3

> [!TIP]
> **¿No tienes GPU dedicada (0 GB VRAM, laptop o Mac)?** No te preocupes: combina modelos base CC0 de **Poly Haven / Quaternius / Kenney / Sketchfab** + **Blender** + **`Kovname/nano-banana-render`** (que proyecta texturas de Nano Banana 3 sin requerir VRAM local) + animaciones gratis de **Mixamo**. Los modelos locales de ComfyUI (`TRELLIS.2`, `Hunyuan3D`) son un extra opcional para quien sí tenga GPU de 6–16+ GB VRAM.

| Herramienta / Repo | VRAM / Costo | Para qué sirve exactamente |
| :--- | :--- | :--- |
| **Blender 5.1+ / 5.3** | CPU/GPU · Gratis | Centro neurálgico 3D: modelado limpio, UV unwrapping, retopología, Rigify, baking de normales/AO, montaje de materiales PBR y exportación `.glb`. |
| [`microsoft/TRELLIS.2`](https://github.com/microsoft/TRELLIS.2) *(13,675 ⭐)* | ~8–12 GB VRAM (FP16/chunking) · Gratis | **Image-to-3D local en ComfyUI.** Usa representación **O-Voxel** (4B params): soporta geometría fina, superficies abiertas y materiales transparentes/PBR. |
| [`Tencent-Hunyuan/Hunyuan3D-2`](https://github.com/Tencent-Hunyuan/Hunyuan3D-2) *(15,815 ⭐)* | ~6–12 GB VRAM (wrappers optimizados) · Gratis | **Image-to-3D + PBR local en ComfyUI.** Genera topología limpia (`Hunyuan3D-DiT`) y mapas multi-vista Albedo, Normal, Roughness y Metallic (`Hunyuan3D-Paint`). |
| [`Kovname/nano-banana-render`](https://github.com/Kovname/nano-banana-render) *(104 ⭐)* | BYOK (Gemini API) / GPL-3.0 | **Add-on de Blender (4.5–5.2):** proyecta texturas AI de **Nano Banana 3** directamente sobre mallas 3D (soporta RGBA nativo, inpainting y hasta 8K). |
| [`SergioDeIscarValera/Texture-Generator`](https://github.com/SergioDeIscarValera/Texture-Generator) | Add-on Blender · Open-Source | Genera texturas directamente a partir de los **UV maps** y grupos de caras definidos en Blender usando Nano Banana. |
| [`xikhar/playbanana3`](https://github.com/xikhar/playbanana3) *(427 ⭐)* | Local · Open-Source | Toma una imagen de **Nano Banana 3** junto con sus mapas nativos (depth, normales, segmentación, capas) y reconstruye una **escena 3D orbitable** exportable a `.glb`. |
| **Poly Haven** (CC0) | \$0 (CC0) | Banco gratuito de texturas PBR 1K–4K, HDRIs para iluminación realista (IBL) y props base listos para Blender/Three.js. |
| **`gltf-transform` CLI** | CPU · Gratis | Optimiza `.glb` (compresión de malla Draco + texturas WebP/KTX2) para que el juego en navegador cargue al instante. |

### B. Auto-Rigging y Animación (3D y 2D)

| Herramienta / Repo | Costo | Para qué sirve exactamente |
| :--- | :--- | :--- |
| [`VAST-AI-Research/UniRig`](https://github.com/VAST-AI-Research/UniRig) *(2,579 ⭐)* | Local (12–16 GB VRAM) · Gratis | **Auto-rigging 3D universal (SIGGRAPH 2025):** predice esqueletos y pesos de skinning para humanoides, criaturas, mechas o props articulados. |
| **Blender Rigify** | Incluido en Blender · Gratis | Sistema modular de esqueletos IK/FK y controladores profesionales dentro de Blender. |
| **Mixamo** | Gratis (cuenta web) | Auto-rigger rápido y biblioteca masiva de animaciones humanoides (idle, correr, atacar, esquivar) exportables en `.fbx`/`.glb`. |
| **Godot `Skeleton2D` + IK** | Gratis | Rigging 2D nativo para mallas y capas RGBA separadas (cabeza, torso, capa, extremidades, arma). |
| **Rive** | Plan gratis + runtimes OSS | Animación vectorial + máquinas de estado reactivas para HUDs, retratos y personajes 2D en web/móvil. |

### C. Audio Local Open-Source (SFX + Música + Mastering)

| Herramienta / Repo | VRAM / Costo | Para qué sirve exactamente |
| :--- | :--- | :--- |
| [`leonxlnx/earshot`](https://github.com/leonxlnx/earshot) *(7,070 ⭐)* | **0 GB VRAM (CPU-only)** · Gratis | Sintetiza efectos de sonido en código y los puntúa con **CLAP** para verificar que suenan fieles al pedido (cero alucinaciones mudas). |
| **Stable Audio 3 (`Small-SFX` / `Small-Music`)** | <16 GB VRAM · Open-weights | Genera efectos estéreo complejos, impactos mágicos y atmósferas desde texto dentro de ComfyUI. |
| **ACE-Step 1.5** | ~4–8 GB VRAM · Open-Source | Genera pistas musicales completas y loops de fondo (OST) en ComfyUI a gran velocidad. |
| **`MixLabPro/comfyui-sound-lab` + `MW-ComfyUI_AudioTools`** | ComfyUI custom nodes · Gratis | Nodos para ejecutar Stable Audio 3 / MusicGen y cadena automática de **mastering** (normalización LUFS, EQ, compresión) antes de exportar `.wav`/`.ogg`. |

### D. Procesamiento 2D y Motores de Juego

| Herramienta | Para qué sirve |
| :--- | :--- |
| **Python + Pillow** | Recorte automático, centrado de pivotes, padding, generación de contact sheets y empaquetado de sprite atlases. |
| **FFmpeg** | Conversión a `.ogg`/`.mp3`/`.webp` y extracción de frames. |
| **Three.js `r187` + Vite + HTML/CSS HUD** | Motor Web 3D ideal cuando se combina con `.glb` locales + WebGPU/TSL + QA visual en `browser`. |
| **PixiJS / Phaser 4.2** | Motores Web 2D/2.5D de altísimo rendimiento con capas RGBA, normal maps y Rive. |
| **Godot 4.7+** | Motor nativo recomendado para PC/Móvil/Web (`.tscn` legibles por IA, `Skeleton2D`, física 2D/3D y shaders). |
