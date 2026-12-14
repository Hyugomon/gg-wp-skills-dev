---
description: "Reglas e índice del stack de videojuegos 2D/2.5D/3D (Antigravity + Nano Banana 3 + herramientas locales/open-source)."
---

# Contexto de Workspace — GGWP-SKILLS-DEV (Antigravity Game Studio)

> **Alcance:** Estas instrucciones aplican al diseñar, crear, mejorar o prototipar videojuegos 2D/2.5D/3D, shaders, rigging o assets multimedia dentro de este proyecto (o en cualquier proyecto donde copies este `GEMINI.md`).

## Principios Obligatorios de Trabajo (Para Cada Nueva Sesión)

1. **Nunca empezar programando "cubos horribles" ni adivinar en abstracto:**
   - Si el pedido es breve o abierto, primero haz **4–5 preguntas concretas** (cámara, ritmo, referencias) o solicita 1–3 capturas de referencia.
   - Antes de producir assets finales o código complejo, genera un moodboard rápido con **Nano Banana 3** si aporta claridad y congela `ART_BIBLE.md` + `GAME_DESIGN_BRIEF.md`.
2. **100% Antigravity + Nano Banana 3 + Local / Open-Source (CERO conectores de pago de terceros):**
   - **Único requisito obligatorio:** **Antigravity**. Todo lo demás (Blender, ComfyUI, GPU dedicada, Godot/Unity) es modular y opcional según el equipo del usuario.
   - **Prohibido** proponer, instalar o depender de conectores de pago de terceros (como Meshy, ElevenLabs MCP, Hyper3D Rodin, Scenario cloud, GDAI de pago o Spine comercial).
   - Todo se resuelve con **Nano Banana 3** (integrado en Antigravity vía `image-generator` / Gemini) y nuestro stack local/open-source a **\$0**.
3. **Iteración modular por hitos (nunca one-shot monolítico):**
   - Construye por fases verificables: `Loop jugable base` → `Dirección de arte, iluminación y shaders` → `Assets reales (capas RGBA / .glb riggeados)` → `HUD pulido` → `Audio local` → `QA visual`.
4. **Bucle de QA visual obligatorio (prohibido entregar a ciegas):**
   - Abre siempre el juego web con el subagente `browser` (o inspecciona renders de viewport en Blender/Godot), captura **Menú, Gameplay, Combate/VFX y HUD**, corrige errores de consola, recortes o estética pobre, y solo entonces entrega el resultado.

## Adaptación Automática al Hardware del Usuario

Si existe el archivo privado `LOCAL_STATUS.md` en la raíz del proyecto (ignorado por Git), consúltalo primero para conocer qué herramientas, modelos, MCPs y skills ya están marcados como `✅` vs `⬜` en esta máquina.

Si `LOCAL_STATUS.md` **no existe**, detecta primero qué tiene el equipo del usuario (SO, GPU/VRAM si hay, Node, Python, Blender, ComfyUI, Godot) y adapta la ruta automáticamente sin exigir GPU potente:
- **Nivel 0 (Solo Antigravity — 0 GB VRAM / cualquier laptop o Mac):** Nano Banana 3 + Three.js/PixiJS/Phaser + `earshot` (CPU-only) + kits CC0 (Poly Haven / Kenney / Quaternius) + QA en `browser`.
  - *Disparador RPG 2D Pixel Art:* si piden un RPG 2D pixel art (estilo *Witchbrook* / *Stardew Valley* / *Sea of Stars* / *Octopath* / *Pokémon* en `iso8` o `topdown4`), seguir el **Flujo F** (`docs/04-pipelines-nanobanana3-y-flujos.md`) con `cayden970207/nb3-pixel-character-craft` (Nivel 0, 0 GB VRAM).
- **Nivel 1 (+ Blender / Godot — PC/Mac estándar):** agrega Blender 5.1+ (`Kovname/nano-banana-render` funciona sin VRAM local + Mixamo) y/o Godot 4.7+.
- **Nivel 2 (+ IA Local en ComfyUI — opcional según VRAM):** `6–8 GB VRAM` (`ACE-Step 1.5`, `Hunyuan3D-mini`, `Stable Audio 3 Small`) · `12–16+ GB VRAM` (`TRELLIS.2`, `Hunyuan3D 2.1/2.5`, `UniRig`).

## Mapa de Documentación (Leer Bajo Demanda)

Consulta solo los archivos relevantes según la tarea de la sesión:

- [README.md](./README.md) — Índice general, arquitectura de 5 capas y arranque rápido.
- [docs/01-requisitos-y-checklist.md](./docs/01-requisitos-y-checklist.md) — Requisitos de hardware/software y checklist reutilizable para preparar el entorno.
- [docs/02-skills-catalogo.md](./docs/02-skills-catalogo.md) — Para qué sirve cada skill open-source, comandos de instalación y nuestros 4 skills propios.
- [docs/03-mcps-y-herramientas-locales.md](./docs/03-mcps-y-herramientas-locales.md) — MCPs y herramientas locales/open-source a \$0.
- [docs/04-pipelines-nanobanana3-y-flujos.md](./docs/04-pipelines-nanobanana3-y-flujos.md) — Flujos completos con Nano Banana 3 (capas RGBA, SVG, depth/normals, texturizado sobre malla 3D, 3D local, audio y caso `XENOGUARD`).
- [docs/05-como-trabajamos-y-formacion.md](./docs/05-como-trabajamos-y-formacion.md) — Protocolo anti-slop, plantilla *Brief en 5 Bloques*, diccionario visual/game-feel y hoja de ruta en 3 fases.
- [templates/mcp_config.example.json](./templates/mcp_config.example.json) — Plantilla lista de `~/.gemini/config/mcp_config.json`.
