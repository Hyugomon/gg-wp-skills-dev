# GGWP-SKILLS-DEV — Antigravity Game Studio (2D / 2.5D / 3D)

Kit abierto de reglas, skills, servidores MCP y pipelines operativos para construir videojuegos **2D, 2.5D y 3D** con calidad de estudio desde **Antigravity**, usando **Nano Banana 3** y herramientas **100% locales y open-source a \$0** (sin conectores de pago de terceros).

> **Único requisito obligatorio: Antigravity.** Funciona en cualquier PC, laptop o Mac (incluso sin GPU dedicada) y escala automáticamente si además cuentas con Blender, ComfyUI o una GPU con VRAM disponible.

---

## Por qué existe este repositorio

Cuando le pides a un agente *"hazme un juego 3D de aventuras"* sin dirección visual ni herramientas conectadas, suele caer en sus valores por defecto: cajas grises (`BoxGeometry`), interfaces genéricas (*AI slop*), código escrito a ciegas sin verificar la pantalla y sprites planos difíciles de animar.

**GGWP-SKILLS-DEV** resuelve esos cuatro bloqueos integrando:
1. **Antigravity + Nano Banana 3** como motor creativo de moodboards, capas RGBA nativas, `SVG_LAYERING`, mapas de profundidad/normales y turnarounds ortográficos.
2. **Stack 100% local, open-source (\$0) y adaptable a tu equipo:** desde **0 GB VRAM** (Three.js/PixiJS/Phaser + kits CC0 + `earshot` CPU-only + Blender) hasta generación local 3D/audio en **ComfyUI** si tienes GPU dedicada (**TRELLIS.2**, **Hunyuan3D**, **UniRig**, **Stable Audio 3**, **ACE-Step 1.5**).
3. **Skills anti-slop y QA visual/auditivo autónomo** para que el agente entreviste antes de programar, critique capturas reales del juego y nunca entregue primitivas crudas.

---

## Arquitectura Global en 5 Capas

```mermaid
flowchart TD
    IN["Idea del usuario + 1 a 3 referencias"] --> C1["Capa 1: Direccion Creativa (game-brief-interviewer + Moodboard Nano Banana 3)"]
    C1 -->|"Congela ART_BIBLE.md + GAME_DESIGN_BRIEF.md"| C2["Capa 2: Fabrica de Assets (100% Antigravity + Local)"]

    subgraph C2["Capa 2: Produccion Multi-Modal adaptable a tu equipo"]
        NB["Nano Banana 3 (Capas RGBA / SVG_LAYERING / Depth + Normals / Turnarounds)"]
        L3D["3D Modular (Kits CC0 / Blender o ComfyUI Local si tienes GPU)"]
        AUD["Audio Local (earshot CPU-only o Stable Audio 3 / ACE-Step 1.5)"]
    end

    C2 --> C3["Capa 3: Refinado DCC y Rigging (Blender MCP / Nano Banana Texture / Godot Skeleton2D / Rive)"]
    C3 -->|"Exporta .glb Draco + Atlas PNG + Normals + WAV"| C4["Capa 4: Motor y Codigo Especializado (Three.js r187 / Godot 4.7 / PixiJS / Phaser 4)"]
    C4 --> C5["Capa 5: QA Visual y Auditivo Autonomo (Subagente browser / Chrome DevTools / Blender Viewport / CLAP)"]
    C5 -->|"Si score < 8/10 o errores en consola"| C4
    C5 -->|"Aprobado con capturas"| OUT["Juego Pulido Listo para Jugar"]
```

---

## Inicio Rápido

1. **Único requisito obligatorio — abre este repositorio en Antigravity** (o copia [`GEMINI.md`](./GEMINI.md) y [`docs/`](./docs) en la raíz de tu proyecto de videojuegos). Antigravity leerá `GEMINI.md` automáticamente y detectará el nivel de tu máquina.
2. *(Opcional recomendado)* Copia [`docs/01-requisitos-y-checklist.md`](./docs/01-requisitos-y-checklist.md) como `LOCAL_STATUS.md` en la raíz del repo. Ese archivo está en `.gitignore` para que puedas marcar tus propios `✅` y `⬜` y anotar rutas locales sin subir datos personales a Git.
3. **Ejecuta la Fase 1 (funciona en cualquier PC/Mac desde 0 GB VRAM):** instala los skills open-source de [`docs/02-skills-catalogo.md`](./docs/02-skills-catalogo.md) en `~/.agents/skills/`.
4. **Ejecuta la Fase 2 *(Opcional según tu equipo)*:** instala Blender 5.1+ y/o conecta ComfyUI local usando [`templates/mcp_config.example.json`](./templates/mcp_config.example.json) y [`docs/03-mcps-y-herramientas-locales.md`](./docs/03-mcps-y-herramientas-locales.md).
5. **Dirige al agente en 60 segundos:** usa la plantilla *Brief de Director en 5 Bloques* de [`docs/05-como-trabajamos-y-formacion.md`](./docs/05-como-trabajamos-y-formacion.md).

---

## Índice de Documentación

| Archivo | Qué contiene | Cuándo consultarlo |
| :--- | :--- | :--- |
| [`GEMINI.md`](./GEMINI.md) | Reglas obligatorias de sesión, política cero conectores de pago y mapa bajo demanda. | Se carga automáticamente al abrir el workspace en Antigravity. |
| [`docs/01-requisitos-y-checklist.md`](./docs/01-requisitos-y-checklist.md) | Perfiles de hardware y checklist completo de runtimes, apps, ComfyUI, MCPs y skills. | Al preparar tu PC o crear tu `LOCAL_STATUS.md` privado. |
| [`docs/02-skills-catalogo.md`](./docs/02-skills-catalogo.md) | Catálogo verificado de skills open-source (Three.js, Blender, Godot, PixiJS, RPG Pixel Art `nb3-pixel-character-craft`, UI, audio) + nuestros **4 skills propios**. | Al instalar o elegir qué skills activar según el juego. |
| [`docs/03-mcps-y-herramientas-locales.md`](./docs/03-mcps-y-herramientas-locales.md) | Servidores MCP y modelos locales open-source (`TRELLIS.2`, `Hunyuan3D`, `UniRig`, `earshot`, `Stable Audio 3`, `ACE-Step 1.5`). | Al configurar `~/.gemini/config/mcp_config.json` o tu ComfyUI local. |
| [`docs/04-pipelines-nanobanana3-y-flujos.md`](./docs/04-pipelines-nanobanana3-y-flujos.md) | Capacidades de **Nano Banana 3** (capas RGBA, `SVG_LAYERING`, depth/normals) y los **8 flujos de producción** (incluyendo RPG 2D Pixel Art Zero-Mixel, *The Cursed Abbey* a \$0, Roblox Studio MCP, novela-a-juego y Web 3D estilo `XENOGUARD`). | Al empezar la producción técnica de un juego 2D, 2.5D o 3D. |
| [`docs/05-como-trabajamos-y-formacion.md`](./docs/05-como-trabajamos-y-formacion.md) | Protocolo anti-slop, **Router de Estilo Gráfico → Skills**, plantilla *Brief en 5 Bloques*, diccionario visual y hoja de ruta en 3 fases. | Para dirigir al agente según el estilo gráfico deseado. |
| [`docs/06-auditoria-ecosistema-y-ranking.md`](./docs/06-auditoria-ecosistema-y-ranking.md) | **Auditoría verificada de 11 fuentes de X y 56 repos GitHub**, ranking por Tiers (`S/A/B/C/Excluidos`), 8 comparativas cara a cara, **10 Blueprints de stack por género** y reglas anti-Context-Storm. | Al elegir qué skills/MCPs combinar según el tipo de videojuego. |
| [`templates/mcp_config.example.json`](./templates/mcp_config.example.json) | Plantilla lista de MCPs locales (`blender`, `comfyui`, `godot`). | Al enlazar Antigravity con tus herramientas locales. |

---

## Licencia

Distribuido bajo licencia **MIT**. Consulta [`LICENSE`](./LICENSE).
