# 06 — Auditoría del Ecosistema, Ranking Maestro y Stacks por Tipo de Videojuego

Esta guía consolida la **auditoría verificada en vivo** (diciembre 2026) de **11 publicaciones y artículos de X**, sus enlaces resueltos y **56 repositorios únicos de GitHub + 2 MCPs externos**, deduplicados, contrastados contra la política **\$0 local/open-source + Antigravity + Nano Banana 3** y organizados por **ranking (Tiers S / A / B / C / Excluidos)**, **comparativas cara a cara** y **blueprints completos según tipo de videojuego y flujo**.

> [!IMPORTANT]
> **Por qué nunca basta un solo repositorio:** construir un juego completo con un agente de IA requiere acoplar **5 capas**: **(1) Skills de arquitectura/motor** + **(2) Skills anti-slop de UI/arte** + **(3) MCPs de puente en vivo** (Blender, Godot, Roblox, Chrome DevTools) + **(4) Herramientas/pipelines de assets** (Nano Banana 3, Material Maker, `nb3-pixel-character-craft`, `earshot`) + **(5) Runtime/librerías del motor y QA automatizado**. Instalar un único paquete o instalar todo sin filtro suele romper el contexto del agente (*Context Storm*).

---

## 1. Resumen Ejecutivo y Hallazgos Críticos

Al auditar cada enlace de X y consultar directamente la API/README de cada repositorio en GitHub, se identificaron **duplicados relevantes** y **5 trampas prácticas** que habrían roto configuraciones si se copiaban a ciegas:

- **Deduplicación real:** de 62 menciones iniciales en los 11 enlaces de X, existen **56 repositorios únicos en GitHub + 2 MCPs externos** (Roblox Studio Built-in MCP y Magnific MCP):
  - `gamedev-skills/awesome-gamedev-agent-skills` aparece **3 veces** (`@Csccbt5`, `@0xzouzou`, `@0xKense1`) y ya formaba parte de `GGWP-SKILLS-DEV`.
  - `cayden970207/nb3-pixel-character-craft` aparece **2 veces** (`@Cayden970207`, `@iskunzhenbai`) y ya formaba parte de `GGWP-SKILLS-DEV`.
  - `majidmanzarpour/threejs-game-skills`, `Unity-Technologies/skills`, `phaserjs/phaser`, `pixijs/pixijs` y `ahujasid/mcp-for-blender` *(antes `blender-mcp`)* ya estaban en `GGWP-SKILLS-DEV` y quedan aquí actualizados.
- **Trampa 1 — `openai/skills` está oficialmente DEPRECADO:** su README advierte que el catálogo actual de skills/plugins vive en [`openai/plugins`](https://github.com/openai/plugins), cuya subcarpeta [`plugins/game-studio`](https://github.com/openai/plugins/tree/main/plugins/game-studio) (licencia **MIT**) trae **9 skills modulares** agnósticos de agente (`game-studio`, `web-game-foundations`, `phaser-2d-game`, `three-webgl-game`, `react-three-fiber-game`, `sprite-pipeline`, `web-3d-asset-pipeline`, `game-ui-frontend`, `game-playtest`).
- **Trampa 2 — `dimforge/rapier.js` está ARCHIVADO:** el repositorio antiguo está marcado como archivado y redirige oficialmente al monorepo activo [`dimforge/rapier/tree/master/typescript`](https://github.com/dimforge/rapier/tree/master/typescript).
- **Trampa 3 — `ahujasid/blender-mcp` cambió de nombre a `ahujasid/mcp-for-blender`:** mantiene compatibilidad hacia atrás (`uvx blender-mcp`), pero los nuevos setups usan `uvx mcp-for-blender setup` (que detecta automáticamente **Antigravity**), añade soporte gratis para **Poly Pizza** y vistas multi-ángulo/wireframe/X-ray. Sus opciones **Premium** (Meshy, Tripo, Hyper3D Rodin, World Labs) quedan prohibidas por política **\$0**.
- **Trampa 4 — 9 de 10 enlaces del hilo de `@Liyana_Coder` estaban truncados (`404`):** al publicarlos en X se cortaron las URLs (ej. `/JoltPhy`, `/TokisanGames/T`, `/RodZill4/mater`), y el `#7` apuntaba al perfil del autor en lugar del repo. Además, esos 10 repos son **librerías C++, middleware y herramientas DCC**, no Agent Skills. Todos fueron rescatados y verificados con HTTP 200.
- **Trampa 5 — Repositorios mixtos (parte de pago + parte open-source \$0 aprovechable):**
  - [`scenario-labs/skills`](https://github.com/scenario-labs/skills): sus skills cloud requieren **Scenario MCP de pago** (**EXCLUIDO**), **PERO** su carpeta de **Expert Tools** (`skills/dcc/*` y `skills/game-engines/*`) está bajo licencia **MIT**, funciona **100% en local** sin Scenario MCP y cubre **Blender (15), Godot (14), Unity (14), Unreal (10) y Roblox Studio (14)** además de Maya/ZBrush/3ds Max/After Effects.
  - [`aldegad/sprite-gen`](https://github.com/aldegad/sprite-gen): su generación en la nube usa `codex`/`grok`/`openai` con credenciales de pago/suscripción (**evitar si vas 100% NB3 \$0**), **PERO** sus utilidades locales Python (grupos **C/D/E**: `cutout`, `slice-sheet`, `curation` con **Breathe**, `recolor`, `shadow`, `background-tile`, `export-aseprite`, `inspect-motion`) son **Apache-2.0 CPU-only** y potencian sprites generados con **Nano Banana 3**.
  - [`@techhalla` / Magnific MCP](https://x.com/techhalla/status/2131116094442143988): aunque el enlace promocional apunta a **Magnific (pago, EXCLUIDO)**, las **9 técnicas de prompts** del flujo *The Cursed Abbey* usan **Nano Banana 3 + Depth Anything 3 + código de motor**, por lo que son **100% replicables a \$0** dentro de Antigravity (ver [Sección 6](#6-las-9-técnicas-de-nano-banana-3-rescatadas-de-techhalla-a-0-sin-magnific-mcp)).

---

## 2. Bitácora Trazable de las 11 Publicaciones y Artículos de X

| # | Fuente en X | Autor y Formato | Qué aporta exactamente | Repos / Herramientas clave | Estado y Veredicto GGWP |
| :---: | :--- | :--- | :--- | :--- | :--- |
| **1** | [Post 1](https://x.com/Csccbt5/status/2131216080182120936) | `@Csccbt5` *(10 dic 2026)* · Post corto | Reseña `awesome-gamedev-agent-skills` (79 skills, 12 motores) para indie devs y Game Jams. | `awesome-gamedev-agent-skills` | **Duplicado** (#2, #4) · Ya integrado en GGWP. |
| **2** | [Post 2](https://x.com/0xzouzou/status/2128365070958874757) | `@0xzouzou` *(3 dic 2026)* · Ranking visual | Top 10 repos de GameDev Agent Skills ordenados por estrellas. | `awesome-gamedev-agent-skills`, `aldegad/sprite-gen`, `threejs-game-skills`, `Unity-Technologies/skills`, `novel-to-game`, `Game-Dev-Agentic-Skills`, `GodotPrompter`, `unreal-engine-skills`, `roblox-game-skill`, `game-ui-design-workflow` | **Muy útil (8 nuevos)** · Integra Godot, UE5, UI Spec-Kit, Novela-a-Juego y post-procesado 2D. |
| **3** | [Post 3](https://x.com/hervenivon/status/2130320372989919610) | `@hervenivon` *(8 dic 2026)* · Post + video | Presenta "GameDev OS" (`scenario-labs/skills`): 9 roles / 173 skills. | `scenario-labs/skills` | **Aprovechamiento parcial \$0** · Excluir Scenario Cloud MCP; usar solo *Expert Tools* locales MIT. |
| **4** | [Post 4](https://x.com/0xKense1/status/2124248203629306061) | `@0xKense1` *(21 nov 2026)* · Stack + video | Stack completo de 14 repos para desarrollar juegos Roblox profesionales con agentes IA. | `roblox-game-boilerplate`, `Chrrxs/robloxstudio-mcp`, `awesome-gamedev-agent-skills`, `roblox-dev-skill`, `roblox-brain`, `rojo`, `rokit`, `wally`, `luau-lsp`, `selene`, `StyLua`, `ProfileStore`, `blink`, `Fusion` | **Nuevo pilar Roblox** · Aporta el stack completo MCP + CLI + Luau + persistencia. |
| **5** | [Artículo 5](https://x.com/0xKense1/status/2116639754598903932) | `@0xKense1` *(31 oct 2026)* · **Artículo X (13 pasos)** | Curso completo *"10 asientos de estudio"* usando **Roblox Studio Built-in MCP**, reglas `CLAUDE.md`, dimensiones en *studs*, `generate_mesh`, R15 `Prompt-to-Avatar`, `Playtest Agent`, costos reales (\$11.36 / 69 min) y DevEx. | Roblox Studio Built-in MCP (41 tools en 0.749) + referencia a `0xKense1` Blender+Unity | **Alto valor operativo** · Define el **Flujo G (Roblox)** y reglas anti-deriva de sesión. |
| **6** | [Post 6](https://x.com/Liyana_Coder/status/2130342998986850728) | `@Liyana_Coder` *(8 dic 2026)* · Hilo visual (3 capturas) | 10 librerías/herramientas AAA open-source (física, terreno, texturas, VFX, navegación, optimización). **9/10 links rotos en X**, todos rescatados. | `JoltPhysics`, `Terrain3D`, `material-maker`, `Effekseer`, `godot_voxel`, `recastnavigation`, `ozz-animation`, `The-Forge`, `meshoptimizer`, `FastNoise2` | **Aporte DCC/Middleware** · `Material Maker`, `Effekseer`, `Terrain3D` y `meshoptimizer` elevan el stack \$0. |
| **7** | [Post 7](https://x.com/m4lkxx/status/2132148668354441530) | `@m4lkxx` *(13 dic 2026)* · Lista + video 4 juegos | 20 repos para 3D/2D web y nativo con regla *"empieza con 3, no con 20"*. Cita a `#8`. | `openai/codex`, `openai/plugins` (`game-studio`), `openai/skills` *(DEPRECADO)*, `three.js`, `react-three-fiber`, `drei`, `playcanvas/engine`, `Babylon.js`, `godot`, `phaser`, `pixijs`, `dimforge/rapier.js` *(ARCHIVADO)*, `postprocessing`, `uikit`, `mcp-for-blender`, `colyseus`, `Tone.js`, `ZzFX`, `playwright`, `zustand` | **Completa capa Web/Multiplayer** · Aporta `colyseus`, `rapier` (migrado), `postprocessing`, `uikit`, `ZzFX` y `openai/plugins`. |
| **8** | [Artículo 8](https://x.com/0xg4tsby/status/2131856636486504915) | `@0xg4tsby` *(12 dic 2026)* · **Artículo X (16 min)** | Ingeniería avanzada de agentes (GPT-6.3 Astra, Opus 5.5, Fable 5.2, Gemini 4 Neon): Conductor vs Worker, `git worktrees`, contratos de 4 líneas, *Render Self-QA*, guardrails de seguridad y repo C++ 3D. | `petergpt/cpp-3d-styles` (630 estilos 3D C++ + `code-to-video-cpp`) | **Alto valor metodológico** · Mejora el protocolo multi-agente y QA de GGWP. |
| **9** | [Artículo 9](https://x.com/Cayden970207/status/2131992017899303320) | `@Cayden970207` *(13 dic 2026)* · **Artículo X (13 min)** | Manual oficial profundo de `nb3-pixel-character-craft` v1.2: `build_mannequin_library.py`, `stabilize_strip.py --lock-head` (baja *pixel boiling* de 28.38% a 2.96%), Modo B manual y croma neón. | `cayden970207/nb3-pixel-character-craft` | **Duplicado enriquecido** · Refuerza el **Flujo F** (Nivel 0, 0 GB VRAM). |
| **10** | [Hilo 10](https://x.com/techhalla/status/2131116094442143988) | `@techhalla` *(10 dic 2026)* · Hilo + 9 tarjetas | 9 trucos con Nano Banana 3 para construir un ARPG 2.5D claymation (*The Cursed Abbey*) vía Magnific MCP (referido comercial). | Magnific MCP *(EXCLUIDO)* + **9 prompts y técnicas NB3 + Depth Anything 3** *(RESCATABLES \$0)* | **Oro puro adaptado a \$0** · Se excluye Magnific MCP y se incorporan las 9 técnicas en el **Flujo C**. |
| **11** | [Post 11](https://x.com/iskunzhenbai/status/2132318513683726723) | `@iskunzhenbai` *(13 dic 2026)* · Post + demo | Demo de uso en 1 frase y tabla visual 4 tallas × 3 estilos de `nb3-pixel-character-craft`. | `cayden970207/nb3-pixel-character-craft` | **Duplicado** (#9) · Confirma ergonomía y flujo real de producción. |

---

## 3. Taxonomía y Ranking Maestro (Tiers S / A / B / C / Excluidos)

Para evaluar objetivamente cada pieza del ecosistema, aplicamos **5 criterios ponderados**:
1. **Verificación real en motor/headers:** ejemplos comprobados en motores vigentes (Godot 4.7/4.8, UE 5.8, Studio 0.749, Three.js r186+).
2. **Alineación \$0 + Antigravity:** funciona sin conectores de pago de terceros y es instalable o ejecutable desde Antigravity (`npx skills`, `agy`, `uvx`, `git clone`, Node/Python).
3. **Economía de contexto (Anti-Context-Storm):** diseño modular (*progressive disclosure*), bajo riesgo de saturar el prompt con 100+ skills simultáneos.
4. **Mantenimiento activo:** commits recientes y repos no archivados ni deprecados.
5. **Valor diferencial:** resuelve una carencia real (anti-slop, pixel grid, QA visual, multiplayer, física) sin duplicar algo superior.

### A. Ranking de Agent Skills y Colecciones de Prompts (16 repositorios)

| Tier | Repositorio | ⭐ (Dic 2026) | Licencia | Último push | Rol / Alcance | Estado en GGWP / Regla de Uso |
| :---: | :--- | :---: | :---: | :---: | :--- | :--- |
| **S** | [`gamedev-skills/awesome-gamedev-agent-skills`](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) | 15,166 | Apache-2.0 | 2026-12-13 | Router + 79 skills multi-motor (12 motores) | **Ya integrado** · Base transversal obligatoria. |
| **S** | [`majidmanzarpour/threejs-game-skills`](https://github.com/majidmanzarpour/threejs-game-skills) | 3,763 | MIT | 2026-12-10 | 10 skills Web 3D + Playwright QA (`-a antigravity`) | **Ya integrado** · Estándar Web 3D Three.js. |
| **S** | [`jame581/GodotPrompter`](https://github.com/jame581/GodotPrompter) | 1,046 | MIT | 2026-12-11 | 59 skills GDScript + C# verificados hasta **Godot 4.8-stable** (`agy plugin install`) | **Nuevo recomendado** · Nº 1 para proyectos Godot 4.x. |
| **S** | [`cayden970207/nb3-pixel-character-craft`](https://github.com/cayden970207/nb3-pixel-character-craft) | 398 | CC0-1.0 + MIT | 2026-12-13 | Pixel Art RPG 2D puro "Zero Mixel" (12 starters + CC0 2-Bone IK + v1.2 `--lock-head`) | **Ya integrado** · Nº 1 para Pixel Art RPG 2D a 0 GB VRAM. |
| **S** | [`TabooHarmony/roblox-brain`](https://github.com/TabooHarmony/roblox-brain) | 276 | MIT | 2026-12-02 | 23 skills compactos v3 para Roblox (benchmark 52% → 79% en 85 casos) | **Nuevo recomendado** · Par obligatorio para Roblox Studio. |
| **S** | [`MSayib/roblox-dev-skill`](https://github.com/MSayib/roblox-dev-skill) | 160 | MIT | 2026-12-06 | 20 guías `--!strict` verificadas en Studio `0.749` + soporte `antigravity-ide` | **Nuevo recomendado** · Nº 1 técnico para Roblox Studio + MCP. |
| **A** | [`scenario-labs/skills`](https://github.com/scenario-labs/skills) *(**solo Expert Tools MIT**)* | 5,075 | MIT | 2026-12-13 | Subconjunto local: Blender (15), Godot (14), Unity (14), Unreal (10), Roblox (14) | **Nuevo (Uso parcial \$0)** · Instalar SOLO carpetas `skills/dcc/*` o `skills/game-engines/*`; **prohibido** Scenario MCP de pago. |
| **A** | [`aldegad/sprite-gen`](https://github.com/aldegad/sprite-gen) *(**solo utilidades locales C/D/E**)* | 4,680 | Apache-2.0 | 2026-12-05 | CLI Python: `cutout`, `slice-sheet`, `curation`+`Breathe`, `recolor`, `shadow`, `export-aseprite` | **Nuevo (Uso parcial \$0)** · Usar sus utilidades locales sobre PNGs de Nano Banana 3; evitar `gen`/`video` pagos. |
| **A** | [`openai/plugins`](https://github.com/openai/plugins) (`plugins/game-studio`) | 8,746 | MIT *(game-studio)* | 2026-12-14 | 9 skills web 2D/3D + scripts Python de normalización de strips | **Nuevo recomendado** · Reemplaza a `openai/skills`; útil en Phaser/R3F/Three.js. |
| **A** | [`zenstory-ai/novel-to-game`](https://github.com/zenstory-ai/novel-to-game) | 1,394 | MIT | 2026-11-27 | 5 skills: `SOURCE_BIBLE`, diseño, build con herramientas locales y *blind-playtest* | **Nuevo recomendado** · Nº 1 para novelas visuales, FMV y RPG narrativos. |
| **A** | [`Unity-Technologies/skills`](https://github.com/Unity-Technologies/skills) | 1,387 | NOASSERTION | 2026-12-10 | Colección oficial de Unity (sprite editor, atlas, 2D pixel perfect) | **Ya integrado** · Opcional para proyectos Unity 6. |
| **A** | [`thedivergentai/Game-Dev-Agentic-Skills`](https://github.com/thedivergentai/Game-Dev-Agentic-Skills) | 1,064 | LGPL-3.0 | 2026-10-16 | 184 skills: Godot 4.7+ (99 skills, `godot-agent-vision`) y Bevy 0.20+ | **Nuevo (Uso selectivo)** · **PROHIBIDO `--all`** (Context Storm); instalar solo `skills/godot-master` o `skills/bevy-master`. |
| **A** | [`guiguiyan930-source/game-ui-design-workflow`](https://github.com/guiguiyan930-source/game-ui-design-workflow) | 535 | MIT | 2026-08-05 | 8 skills Spec-Kit en 7 pasos (`spec.md` → contratos → split PNG → 9-slice, Atlas, Godot/Unity JSON) | **Nuevo recomendado** · Ideal para UI raster/nativa RPG (complementa `taste-skill`). |
| **A** | [`quodsoler/unreal-engine-skills`](https://github.com/quodsoler/unreal-engine-skills) | 509 | MIT | 2026-09-28 | 31 skills C++ compilados contra headers de **Unreal Engine 5.8** | **Nuevo recomendado** · Nº 1 para Unreal Engine 5.8 C++. |
| **B** | [`petergpt/cpp-3d-styles`](https://github.com/petergpt/cpp-3d-styles) | 1,413 | MIT | 2026-12-12 | 630 estilos de animación 3D en C++ + skill `code-to-video-cpp` | **Nuevo nicho** · Excelente para tráilers, cinemáticas y referencia visual/shaders. |
| **C** | [`brockmartin/roblox-game-skill`](https://github.com/brockmartin/roblox-game-skill) | 608 | NONE | 2026-03-04 | 1 skill monolítico con 7 templates de género Roblox | **Opcional referencia** · Sin licencia explícita ni updates desde Mar 2026; superado por `roblox-dev-skill` + `roblox-brain` v3. |
| **DEL** | [`openai/skills`](https://github.com/openai/skills) | 29,613 | NONE | 2026-10-28 | Antiguo catálogo Codex | **DEPRECADO** · Sustituido oficialmente por `openai/plugins`. No instalar. |

> [!TIP]
> **Repos ya verificados en GGWP que mantienen su Tier S/A:** [`CloudAI-X/threejs-skills`](https://github.com/CloudAI-X/threejs-skills) (WebGPU/TSL), [`el4cteo/blender-skills`](https://github.com/el4cteo/blender-skills), [`roble3/cc-blender-skill`](https://github.com/roble3/cc-blender-skill), [`pixijs/pixijs-skills`](https://github.com/pixijs/pixijs-skills), [`phaserjs/phaser`](https://github.com/phaserjs/phaser), [`leonxlnx/taste-skill`](https://github.com/leonxlnx/taste-skill), [`pbakaus/impeccable`](https://github.com/pbakaus/impeccable), [`leonxlnx/earshot`](https://github.com/leonxlnx/earshot) y [`mckruz/comfyui-expert`](https://github.com/mckruz/comfyui-expert) (detalle completo en [02-skills-catalogo.md](./02-skills-catalogo.md)).

### B. Ranking de Servidores MCP y Plantillas de Proyecto (5 repos + 2 MCPs externos)

| Tier | Herramienta / Repo | ⭐ | Licencia | Último push | Qué aporta y Regla GGWP |
| :---: | :--- | :---: | :---: | :---: | :--- |
| **S** | [`ahujasid/mcp-for-blender`](https://github.com/ahujasid/mcp-for-blender) *(antes `blender-mcp`)* | 38,874 | GPL-3.0 | 2026-12-14 | **Actualizado:** `uvx mcp-for-blender setup` detecta Antigravity; Poly Haven + Sketchfab + **Poly Pizza** gratis + vistas multi-ángulo/wireframe/X-ray. **No habilitar** opciones Premium (Meshy/Tripo/Rodin/World Labs). |
| **S** | **Roblox Studio Built-in MCP** *(Oficial Roblox)* | — | Gratis (Studio) | 2026-12 | **Nuevo:** 41 tools en Studio `0.749` + 18 skills `rbx-*` + Quick Connect para **Antigravity**. |
| **A** | [`Chrrxs/robloxstudio-mcp`](https://github.com/Chrrxs/robloxstudio-mcp) | 428 | MIT | 2026-12-13 | **Nuevo:** `agy mcp add robloxstudio -- npx -y @chrrxs/robloxstudio-mcp@latest --auto-install-plugin`. Añade `multiplayer_playtest`, `breakpoints`, `capture_micro_profiler`, `capture_video` (FFmpeg 8+), `--compact`, y modo `inspector`. |
| **A** | [`frrazer/roblox-game-boilerplate`](https://github.com/frrazer/roblox-game-boilerplate) | 124 | Unlicense | 2026-11-10 | **Nuevo:** plantilla Roblox lista para agentes (Rojo + Wally + networking tipado + ProfileStore + `--!strict` + `AGENTS.md`). |
| **REF** | [`openai/codex`](https://github.com/openai/codex) | 138,370 | Apache-2.0 | 2026-12-14 | Agente CLI alternativo a Antigravity/Claude Code; no es una dependencia para instalar dentro de Antigravity. |
| **EXCL** | **Magnific MCP** *(Freepik/Magnific)* | — | Comercial (SaaS) | 2026-12 | **EXCLUIDO** por política **\$0**. Reemplazar con Nano Banana 3 nativo + Depth Anything 3 local. |

### C. Ranking de Toolchain Roblox Profesional (9 repos del hilo de `@0xKense1`)

| Tier | Repositorio | ⭐ | Licencia | Último push | Rol en la cadena Roblox |
| :---: | :--- | :---: | :---: | :---: | :--- |
| **S** | [`rojo-rbx/rojo`](https://github.com/rojo-rbx/rojo) | 1,966 | MPL-2.0 | 2026-12-09 | Sincroniza archivos `.luau` del disco con Studio (permite editar con Antigravity + Git). |
| **S** | [`JohnnyMorganz/luau-lsp`](https://github.com/JohnnyMorganz/luau-lsp) | 587 | MIT | 2026-12-13 | Verificación estática `--!strict` antes de abrir Studio. |
| **S** | [`MadStudioRoblox/ProfileStore`](https://github.com/MadStudioRoblox/ProfileStore) | 380 | Apache-2.0 | 2025-07-31 | Persistencia segura con *session locking* (evita duplicación de ítems). |
| **A** | [`Kampfkarren/selene`](https://github.com/Kampfkarren/selene) | 860 | MPL-2.0 | 2026-11-30 | Linter en Rust para detectar bugs comunes en Luau. |
| **A** | [`rojo-rbx/rokit`](https://github.com/rojo-rbx/rokit) | 547 | MIT | 2026-09-27 | Gestor de versiones deterministas de herramientas CLI Roblox. |
| **A** | [`UpliftGames/wally`](https://github.com/UpliftGames/wally) | 530 | MPL-2.0 | 2026-10-12 | Gestor de paquetes Luau (tipo Cargo/npm). |
| **A** | [`1Axen/blink`](https://github.com/1Axen/blink) | 208 | MIT | 2026-12-11 | Compilador IDL de buffers para networking cliente-servidor ultrarrápido y tipado. |
| **B** | [`JohnnyMorganz/StyLua`](https://github.com/JohnnyMorganz/StyLua) | 2,375 | MPL-2.0 | 2026-12-13 | Formateador consistente para repos Luau. |
| **B** | [`dphfox/Fusion`](https://github.com/dphfox/Fusion) | 836 | MIT | 2026-02-02 | Librería UI reactiva en Luau para menús, tiendas y HUDs Roblox. |

### D. Ranking de Motores Web, Librerías, Middleware AAA y Herramientas DCC (26 repos de `@m4lkxx` y `@Liyana_Coder`)

| Tier | Repositorio | ⭐ | Licencia | Último push | Categoría y Cuándo usarlo en GGWP |
| :---: | :--- | :---: | :---: | :---: | :--- |
| **S** | [`godotengine/godot`](https://github.com/godotengine/godot) | 122,099 | MIT | 2026-12-11 | Motor nativo 2D/3D indie recomendado (PC, móvil, web). |
| **S** | [`mrdoob/three.js`](https://github.com/mrdoob/three.js) | 121,117 | MIT | 2026-12-14 | Estándar Web 3D imperativo (`r187`, WebGL/WebGPU). |
| **S** | [`microsoft/playwright`](https://github.com/microsoft/playwright) | 102,471 | Apache-2.0 | 2026-12-13 | Automatización de playtest, consola y capturas en navegador (complementa al subagente `browser`). |
| **S** | [`pixijs/pixijs`](https://github.com/pixijs/pixijs) | 49,113 | MIT | 2026-12-13 | Renderizador 2D/2.5D WebGL/WebGPU de máxima velocidad. |
| **S** | [`phaserjs/phaser`](https://github.com/phaserjs/phaser) | 41,043 | MIT | 2026-12-10 | Framework HTML5 2D arcade/RPG/pixel (incluye skills oficiales). |
| **S** | [`jrouwe/JoltPhysics`](https://github.com/jrouwe/JoltPhysics) | 13,119 | MIT | 2026-12-13 | Física rígida C++ AAA (integrada de serie en Godot 4.x; base para motores C++). |
| **S** | [`zeux/meshoptimizer`](https://github.com/zeux/meshoptimizer) | 9,496 | MIT | 2026-12-13 | Compresión/LOD de mallas C++ (y códec `meshopt` en `gltf-transform`). |
| **S** | [`colyseus/colyseus`](https://github.com/colyseus/colyseus) | 7,655 | MIT | 2026-12-12 | Servidor Node.js multijugador por salas para juegos Web 2D/3D. |
| **S** | [`RodZill4/material-maker`](https://github.com/RodZill4/material-maker) | 6,491 | MIT | 2026-12-05 | Texturas PBR procedurales por nodos y pintado 3D a \$0 (alternativa a Substance). |
| **S** | [`TokisanGames/Terrain3D`](https://github.com/TokisanGames/Terrain3D) | 5,276 | MIT | 2026-12-12 | Terrenos extensos GDExtension C++ para Godot 4 (hasta 65.5×65.5 km, 10 LODs). |
| **S** | [`pmndrs/postprocessing`](https://github.com/pmndrs/postprocessing) | 3,072 | Zlib | 2026-12-12 | Bloom selectivo, niebla volumétrica y postprocesado cinematográfico para Three.js. |
| **S** | [`dimforge/rapier` (`typescript`)](https://github.com/dimforge/rapier/tree/master/typescript) | — | Apache-2.0 | Activo | Física 2D/3D Rust/WASM para navegador *(usar en lugar del repo archivado `dimforge/rapier.js`)*. |
| **A** | [`pmndrs/zustand`](https://github.com/pmndrs/zustand) | 59,195 | MIT | 2026-12-07 | Store de estado ligero sin re-renders costosos en juegos React/Web. |
| **A** | [`pmndrs/react-three-fiber`](https://github.com/pmndrs/react-three-fiber) | 34,357 | MIT | 2026-12-08 | Three.js declarativo para apps/juegos alojados en React. |
| **A** | [`Tonejs/Tone.js`](https://github.com/Tonejs/Tone.js) | 15,054 | MIT | 2026-12-13 | Música adaptativa y síntesis Web Audio en código (\$0, 0 GB VRAM). |
| **A** | [`pmndrs/drei`](https://github.com/pmndrs/drei) | 10,273 | MIT | 2026-12-08 | Controles, skyboxes, cámaras y utilidades esenciales para R3F. |
| **A** | [`recastnavigation/recastnavigation`](https://github.com/recastnavigation/recastnavigation) | 8,701 | Zlib | 2026-02-27 | NavMesh y evasión de multitudes (integrado en Godot/Unreal o motores propios C++). |
| **A** | [`Zylann/godot_voxel`](https://github.com/Zylann/godot_voxel) | 4,344 | MIT | 2026-12-11 | Terreno voxel destructible, cuevas y streaming en Godot. |
| **A** | [`pmndrs/uikit`](https://github.com/pmndrs/uikit) | 3,280 | NOASSERTION | 2026-12-11 | HUDs e interfaces diegéticas dentro del espacio 3D de Three.js/R3F. |
| **A** | [`effekseer/Effekseer`](https://github.com/effekseer/Effekseer) | 2,594 | MIT | 2026-10-30 | Editor dedicado de VFX/partículas (exporta spritesheets 2D o runtime Godot/Unity/UE/WebGL). |
| **A** | [`KilledByAPixel/ZzFX`](https://github.com/KilledByAPixel/ZzFX) | 833 | MIT | 2026-11-03 | Micro-motor SFX de 1 KB en JS (ideal prototipos rápidos/arcade junto a `earshot`). |
| **B** | [`BabylonJS/Babylon.js`](https://github.com/BabylonJS/Babylon.js) | 26,667 | Apache-2.0 | 2026-12-11 | Alternativa Web 3D todo-en-uno frente a Three.js cuando se busca motor integrado. |
| **B** | [`playcanvas/engine`](https://github.com/playcanvas/engine) | 17,495 | MIT | 2026-12-14 | Alternativa WebGPU/WebGL2 enfocada en peso mínimo y FPS en navegador. |
| **B** | [`guillaumeblanc/ozz-animation`](https://github.com/guillaumeblanc/ozz-animation) | 3,348 | NOASSERTION | 2026-08-01 | Animación esquelética C++ SIMD para motores propios (Godot/Unity/UE ya incluyen el suyo). |
| **B** | [`Auburn/FastNoise2`](https://github.com/Auburn/FastNoise2) | 1,680 | MIT | 2026-11-10 | Grafos SIMD de ruido procedural para mapas/terrenos en C++ o bindings. |
| **C** | [`ConfettiFX/The-Forge`](https://github.com/ConfettiFX/The-Forge) | 5,905 | Apache-2.0 | 2026-08-27 | Framework gráfico multiplataforma C++ AAA solo si construyes un motor propio desde cero. |
| **ARCH** | [`dimforge/rapier.js`](https://github.com/dimforge/rapier.js) | 703 | Apache-2.0 | 2026-07-12 | **ARCHIVADO** · Migró oficialmente a `dimforge/rapier/tree/master/typescript`. |

---

## 4. Comparativas Cara a Cara ("Cuál es Mejor y Cuál No")

### 1. Sprites 2D y Pixel Art
| Opción | Qué resuelve mejor | Cuál elegir y por qué |
| :--- | :--- | :--- |
| **`cayden970207/nb3-pixel-character-craft`** *(Ganador Pixel Art)* | Personajes RPG 2D (`32/48/64/128 px`, `iso8` y `topdown4`) con maniquíes CC0 2-Bone IK, 14 acciones NPC, `stabilize_strip.py --lock-head` y cero *mixels*. | **Elígelo siempre** para pixel art RPG estricto en **Nivel 0 (0 GB VRAM)** con Nano Banana 3 (API o Modo B manual). |
| **`aldegad/sprite-gen`** *(Ganador post-proceso local)* | Grupos C/D/E: extracción chroma (`cutout`), `curation` con animación `Breathe`, `recolor`, sombras proyectadas y `export-aseprite`. | **Úsalo solo como CLI local de limpieza/recolor/Breathe** sobre sprites hechos con NB3. Evita sus comandos pagos `gen`/`video` si trabajas 100% \$0. |
| **`openai/plugins/plugins/game-studio` (`sprite-pipeline`)** | Scripts Python (`build_sprite_edit_canvas.py`, `normalize_sprite_strip.py`) para sprites no-pixel-art en web. | Útil como complemento ligero para normalizar tiras de sprites HD en Phaser/Three.js. |
| **Técnicas `@techhalla` adaptadas a NB3** | ARPG/2.5D estilo claymation, pintado a mano o cutout (*The Cursed Abbey*): puppet rigs 1:1 por piezas y equipamiento wearable. | **Elígelas** cuando NO sea pixel art sino ilustración o stop-motion por piezas animadas por código/Skeleton2D. |

### 2. Godot 4.7 / 4.8+
| Opción | Fortalezas | Veredicto |
| :--- | :--- | :--- |
| **`jame581/GodotPrompter`** *(Ganador principal)* | 59 skills verificados hasta **Godot 4.8-stable**, cubre GDScript **y C#**, addons populares (LimboAI, Beehave, Popochiu, Dialogue Manager, Phantom Camera) e instala directo con `agy plugin install`. | **Primera elección** para cualquier proyecto nuevo en Godot 4.x. |
| **`thedivergentai/Game-Dev-Agentic-Skills` (`godot-master`)** | 99 skills Godot 4.7+, 27 blueprints por género y `godot-agent-vision` (capturas WebP + rúbrica). | **Excelente complemento**, instalando **únicamente** `skills/godot-master` o un Domain Skill puntual. **Nunca `--all`**. |
| **`scenario-labs/skills` (`Expert tools: Godot`)** | 14 skills MIT destilados de tutoriales/charlas y probados en Godot 4.7.2 (coyote time, jump buffer, arquitectura). | Buen refuerzo por especialidad (p. ej. `scenario-godot-2d`) sin instalar Scenario MCP. |
| **`gamedev-skills/awesome-gamedev-agent-skills`** | Router rápido multi-motor cuando el proyecto mezcla web + Godot o necesita diseño general (`game-feel`, `level-design`). | Mantener como base transversal, no como única fuente de Godot profundo. |

### 3. Roblox Studio Skills
| Opción | Fortalezas | Veredicto |
| :--- | :--- | :--- |
| **`MSayib/roblox-dev-skill`** *(Ganador técnico)* | 20 guías verificadas bajo `--!strict` en Studio `0.749`, soporte explícito `antigravity-ide`, mapa de 41 tools MCP + 18 `rbx-*` skills y búsqueda offline `~/RobloxDocs`. | **Base obligatoria** para escribir Luau seguro y operar el MCP sin alucinar APIs viejas. |
| **`TabooHarmony/roblox-brain` v3** *(Par indispensable)* | 23 skills compactos con benchmark medido (52% → 79% éxito), instala en Roblox Assistant y aporta la regla `AGENTS.md` (85/85 activación). | **Combínalo con `roblox-dev-skill`** para UI, monetización, analytics y crecimiento en Roblox. |
| **`scenario-labs/skills` (`Expert tools: Roblox`)** | 14 skills MIT locales validados en Studio 0.743. | Opcional como refuerzo si no usas los dos anteriores. |
| **`brockmartin/roblox-game-skill`** | 7 templates de género (Simulator, Tycoon, Obby, RPG, Horror, BR). | **No prioritario:** sin licencia explícita y sin updates desde mar 2026; consultar solo como inspiración de mecánicas. |

### 4. Servidores MCP de Roblox Studio
| MCP | Cuándo usarlo | Limitación |
| :--- | :--- | :--- |
| **Roblox Studio Built-in MCP** *(Oficial)* | **Uso diario y creación inicial:** 41 tools nativas (`Quick Connect` para Antigravity), acceso a `generate_procedural_model`, `generate_mesh`, `Prompt-to-Avatar` (R15) y `subagent` (`playtest`). | En playtest automatizado actual, las acciones complejas o multijugador siguen requiriendo revisión manual. |
| **`Chrrxs/robloxstudio-mcp`** *(Complemento de debugging/MP)* | **Cuando necesites depurar a fondo:** `multiplayer_playtest`, `breakpoints` sin pausar, `capture_micro_profiler`, `capture_video` (FFmpeg 8+), flags `--compact`/`--defer-tools` y modo `inspector` de solo lectura. | Requiere instalar su plugin local (`--auto-install-plugin`) y Open Cloud key solo para monetización/settings. |

### 5. Web 3D y Motores Web
| Stack / Skill | Cuándo gana | Cuándo NO usarlo |
| :--- | :--- | :--- |
| **`threejs-game-skills` + `CloudAI-X/threejs-skills`** *(Ganador Web 3D)* | Prototipos rápidos, Tower Defense (*XENOGUARD*), FPS, dioramas y juegos con WebGPU/TSL + HTML/CSS HUD + QA en `browser`/Playwright. | Cuando el usuario exige UI declarativa compleja en React (usa `react-three-fiber` + `drei` + `zustand`). |
| **`openai/plugins` (`plugins/game-studio`)** | Flujo estructurado web 2D (Phaser) o 3D (Three.js/R3F) + pipeline `gltf-transform` con `meshopt`/KTX2. | No sustituye la profundidad TSL de `CloudAI-X` ni los shaders/VFX AAA de `majidmanzarpour`. |
| **`PlayCanvas` / `Babylon.js`** | Solo cuando el requisito explícito sea tamaño mínimo WebGPU (`PlayCanvas`) o motor todo-en-uno integrado (`Babylon.js`). | Por defecto en GGWP gana **Three.js** por madurez de skills y velocidad de iteración del agente. |

### 6. UI de Videojuegos y HUDs
| Herramienta / Skill | Mejor uso | Por qué combinar |
| :--- | :--- | :--- |
| **`leonxlnx/taste-skill` + `pbakaus/impeccable`** | **Juegos Web** (menús, lobbies, tarjetas, launchers HTML/CSS/SVG + `SVG_LAYERING` de NB3). | Impone tipografía, espaciado y verificación visual anti-slop en navegador. |
| **`guiguiyan930-source/game-ui-design-workflow`** | **Juegos RPG/móvil/nativos (Godot, Unity, Cocos):** flujo Spec-Kit de 7 pasos que genera contratos YAML, corta spritesheets UI y exporta **9-slice + Atlas JSON**. | Evita que pantallas de inventario, tienda y batalla pierdan coherencia visual entre pantallas. |
| **Patrón HUD Vacío `#FF00FF` + Código** *(`@techhalla`)* | Orbes de vida/maná, marcos barrocos, medidores líquidos o diegéticos. | NB3 esculpe el marco estilizado y el motor anima el líquido, burbujas y pulsos en tiempo real. |

### 7. Blender y 3D DCC
| Pieza | Ganador / Elección recomendada | Detalle clave |
| :--- | :--- | :--- |
| **MCP de Blender** | **`ahujasid/mcp-for-blender`** *(principal)* + Blender Lab Official MCP *(alternativa en 5.1+)* | `uvx mcp-for-blender setup` configura Antigravity al instante y suma Poly Pizza + vistas wireframe/X-ray gratis. Apagar siempre su tier Premium. |
| **Skills de Blender** | **`el4cteo/blender-skills`** + **`roble3/cc-blender-skill`** + **`scenario-labs` (`Blender Expert`, 15 skills MIT)** | `el4cteo` domina rigging/baking/export `.glb`; `roble3` aporta `look-calibration`; `scenario-blender-expert` añade scripts `bx_review.py`/`bx_audit.py` probados contra Blender 5.2 sin usar Scenario Cloud. |

### 8. Unreal Engine 5.8 C++
| Pieza | Elección recomendada | Por qué |
| :--- | :--- | :--- |
| **`quodsoler/unreal-engine-skills`** *(Ganador)* | 31 skills C++ verificados contra headers de **UE 5.8** con tablas de APIs deprecadas (GAS, Enhanced Input, Mass Entity, StateTree, Nanite/Substrate, Niagara). | Evita el fallo clásico de los agentes en UE5: mezclar macros y APIs obsoletas de UE4/UE5.1 que no compilan. |
| **Complementos** | `scenario-labs/skills` (`Expert tools: Unreal`, 10 skills MIT) + `awesome-gamedev-agent-skills` | `scenario-unreal-expert` aporta flujos prácticos de retargeting FBX, IK Rig y cinemáticas en local. |

---

## 5. 10 Blueprints de Stack Completo por Tipo de Videojuego y Flujo

```mermaid
flowchart TD
    Q["¿Qué videojuego vas a crear?"] --> P2D["RPG 2D Pixel Art (Witchbrook/Stardew)"]
    Q --> ARPG["2D / 2.5D Capas, Claymation o HD-2D"]
    Q --> VN["Novela Visual / RPG Narrativo / FMV"]
    Q --> W3D["Web 3D / Tower Defense / FPS / Diorama"]
    Q --> WMP["Web 2D o 3D Multijugador"]
    Q --> GOD["Indie Multiplataforma 2D/3D (Godot)"]
    Q --> RBLX["Juego Comercial en Roblox Studio"]
    Q --> UNI["Proyecto Unity 6.3 LTS"]
    Q --> UE5["Proyecto Unreal Engine 5.8 C++"]
    Q --> CPP["Bevy (Rust), Motor C++ o Tráiler 3D"]

    P2D --> S1["BP 1: Flujo F + nb3-pixel-character-craft + Godot/Phaser + earshot"]
    ARPG --> S2["BP 2: Flujo C + NB3 (Cursed Abbey $0) + Depth Anything 3 + sprite-gen local + Godot/PixiJS"]
    VN --> S3["BP 3: Flujo H + novel-to-game + game-ui-design-workflow + NB3 + earshot"]
    W3D --> S4["BP 4: Flujo A + threejs-game-skills + CloudAI-X + rapier + postprocessing + taste-skill"]
    WMP --> S5["BP 5: Flujo A/C + Colyseus + rapier/Phaser/Three.js + playwright"]
    GOD --> S6["BP 6: Flujo B/C/D + GodotPrompter + godot-master + Terrain3D + Material Maker"]
    RBLX --> S7["BP 7: Flujo G + Studio MCP / Chrrxs + roblox-dev-skill + roblox-brain v3 + Rojo/ProfileStore"]
    UNI --> S8["BP 8: Flujo B/D + Unity-Technologies/skills + scenario-unity-expert + unity-mcp + game-ui-design"]
    UE5 --> S9["BP 9: quodsoler/unreal-engine-skills + scenario-unreal-expert + Material Maker + Blender"]
    CPP --> S10["BP 10: bevy-master / cpp-3d-styles + JoltPhysics + meshoptimizer + Recast"]
```

### Blueprint 1 — RPG 2D Pixel Art Puro (*Witchbrook*, *Stardew Valley*, *Sea of Stars*, *Octopath*)
- **Flujo `docs/04`:** **Flujo F (Zero-Mixel)** · **Nivel mínimo:** **Nivel 0 (0 GB VRAM)**.
- **Skills exactos:** `cayden970207/nb3-pixel-character-craft` + `gamedev-skills/awesome-gamedev-agent-skills` + (`jame581/GodotPrompter` o `phaserjs/phaser`) + `leonxlnx/earshot` + (`guiguiyan930-source/game-ui-design-workflow` si es nativo).
- **MCPs y herramientas:** Subagente `image-generator` (NB3 API o Modo B web), `Python + Pillow + NumPy`, `diivi/aseprite-mcp` *(opcional)*, `aldegad/sprite-gen` **solo** `recolor` / `export-aseprite`.
- **Comandos clave:** `git clone https://github.com/cayden970207/nb3-pixel-character-craft.git ~/.gemini/config/skills/nb3-pixel-character-craft`.
- **Trampas a evitar:** Nunca usar 3D-a-pixel ni mezclar resoluciones (*mixels*); activar `--lock-head` **solo** en `chibi_32`/`cozy_48` con sombreros; mantener `propScope` sin muebles pegados al NPC.

### Blueprint 2 — ARPG / Metroidvania 2D o 2.5D por Capas / Stop-Motion (*Hollow Knight*, *The Cursed Abbey*, *HD-2D*)
- **Flujo `docs/04`:** **Flujo C (Capas RGBA + Depth/Normals + Puppet Rig)** · **Nivel mínimo:** **Nivel 0** (o Nivel 1/2A si usas Depth Anything 3 / Effekseer).
- **Skills exactos:** `awesome-gamedev-agent-skills` + `pixijs/pixijs-skills` (o `GodotPrompter`) + `nanobanana-layered-rig-pipeline` + `guiguiyan930-source/game-ui-design-workflow` + `earshot`.
- **MCPs y herramientas:** Nano Banana 3 (capas, `8:1` outpaint, mapas semánticos, `#000000` VFX, `#FF00FF` puppet cutout/HUD vacío), **Depth Anything 3** (local/ComfyUI), **Effekseer** (partículas 2D/3D), **`aldegad/sprite-gen` CLI local** (`cutout`, `curation`+`Breathe`, `shadow`, `background-tile`).
- **Trampas a evitar:** NO pagar Magnific MCP ni generar fuego/glow sobre magenta (usar `#000000` puro con blend aditivo).

### Blueprint 3 — Novela Visual, RPG Narrativo por Turnos o Cine Interactivo (FMV)
- **Flujo `docs/04`:** **Flujo H (Novel-to-Game)** + **Flujo C** · **Nivel mínimo:** **Nivel 0**.
- **Skills exactos:** `zenstory-ai/novel-to-game` + `guiguiyan930-source/game-ui-design-workflow` + `leonxlnx/taste-skill` + `pbakaus/impeccable` + `earshot`.
- **MCPs y herramientas:** `image-generator` (NB3 retratos y fondos por capas + `SVG_LAYERING`), `Popochiu`/`Dialogue Manager` (si exportas a Godot vía `GodotPrompter`), `browser` + `playwright` para el *blind-playtest* obligatorio.
- **Trampas a evitar:** Empezar a programar antes de congelar `SOURCE_BIBLE.md` y descartar mecánicas que rompan el conflicto narrativo.

### Blueprint 4 — Web 3D Singleplayer / Showcase (*XENOGUARD*, Dioramas, FPS, Racer)
- **Flujo `docs/04`:** **Flujo A** (+ **Flujo B** si pintas mallas en Blender) · **Nivel mínimo:** **Nivel 0** (con kits CC0) o **Nivel 1** (con Blender).
- **Skills exactos:** `majidmanzarpour/threejs-game-skills` + `CloudAI-X/threejs-skills` + `taste-skill` + `impeccable` + `earshot` (+ `openai/plugins/plugins/game-studio` `web-3d-asset-pipeline` como apoyo `.glb`).
- **MCPs y herramientas:** `ahujasid/mcp-for-blender` (Poly Haven + Poly Pizza + Sketchfab gratis), `Chrome DevTools` + `browser` + `microsoft/playwright`, librerías JS: `three.js`, `dimforge/rapier/tree/master/typescript`, `pmndrs/postprocessing`, `pmndrs/uikit` *(o HUD HTML/CSS)*, `KilledByAPixel/ZzFX` + `Tone.js`, `gltf-transform` CLI (`meshopt`/`draco`/`ktx2`). Si usas React UI pesada: añade `react-three-fiber` + `drei` + `zustand`.
- **Trampas a evitar:** Usar `dimforge/rapier.js` archivado; entregar `BoxGeometry` sin texturas; olvidar probar FPS y consola en `browser`.

### Blueprint 5 — Juego Web 2D o 3D Multijugador en Tiempo Real
- **Flujo `docs/04`:** **Flujo A** (3D) o **Flujo C** (2D) · **Nivel mínimo:** **Nivel 0**.
- **Skills exactos:** `awesome-gamedev-agent-skills` + (`threejs-game-skills` o `phaserjs/phaser` / `pixijs/pixijs-skills`) + `taste-skill` + `earshot`.
- **MCPs y herramientas:** `colyseus/colyseus` (servidor autoritativo Node.js por salas), `dimforge/rapier` (`typescript`), `Tone.js` + `ZzFX`, `microsoft/playwright` (pruebas con 2 pestañas/clientes simultáneos en `browser`).
- **Trampas a evitar:** Confiar estado, puntuación o colisiones al cliente; no probar reconexión o desincronización con al menos 2 clientes en Playwright.

### Blueprint 6 — Juego Indie Multiplataforma 2D/3D (Godot 4.7 / 4.8+)
- **Flujo `docs/04`:** **Flujo B** (3D pintado con NB3), **Flujo C** (2D `Skeleton2D`) o **Flujo D** (3D-a-2D *Hades*) · **Nivel mínimo:** **Nivel 1**.
- **Skills exactos:** `jame581/GodotPrompter` + `thedivergentai/Game-Dev-Agentic-Skills/skills/godot-master` *(NUNCA `--all`)* + `guiguiyan930-source/game-ui-design-workflow` + (`scenario-godot-2d` o `scenario-godot-3d-world` opcional) + `earshot`.
- **MCPs y herramientas:** `hi-godot/godot-ai` (o `Coding-Solo/godot-mcp`), `ahujasid/mcp-for-blender`, `RodZill4/material-maker` (texturas PBR \$0), `TokisanGames/Terrain3D` (mundos abiertos), `Zylann/godot_voxel` (destructible), `effekseer/Effekseer`, física nativa **Jolt Physics** ya integrada en Godot 4.x.
- **Comandos clave:** `agy plugin install https://github.com/jame581/GodotPrompter` y `npx skills add thedivergentai/Game-Dev-Agentic-Skills/skills/godot-master`.
- **Trampas a evitar:** Instalar `--all` en `Game-Dev-Agentic-Skills` (provoca Context Storm con 184 skills).

### Blueprint 7 — Juego Comercial en Roblox Studio
- **Flujo `docs/04`:** **Flujo G (Roblox Studio MCP + Rojo/Luau)** · **Nivel mínimo:** **Nivel 0/1** (PC/Mac con Roblox Studio gratis).
- **Skills exactos:** `MSayib/roblox-dev-skill` + `TabooHarmony/roblox-brain` (v3) + regla explícita en `AGENTS.md`/`CLAUDE.md` (+ `awesome-gamedev-agent-skills` opcional).
- **MCPs y herramientas:** **Roblox Studio Built-in MCP** (Quick Connect Antigravity) + `Chrrxs/robloxstudio-mcp` (cuando necesites multiplayer, breakpoints o MicroProfiler). Base de proyecto: `frrazer/roblox-game-boilerplate` (`rojo`, `rokit`, `wally`, `luau-lsp`, `selene`, `StyLua`, `ProfileStore`, `blink`, `Fusion`).
- **Trampas a evitar:** Pedir escenarios procedurales sin medidas en *studs*; olvidar validación servidor en `RemoteEvent` / `ProcessReceipt`; dar por bueno un playtest con "0 errores" sin probar ruta de fallo (compra sin fondos + rejoin).

### Blueprint 8 — Proyecto Unity 6.3 LTS (Móvil / PC 3D o 2D)
- **Flujo `docs/04`:** **Flujo B / D / F** · **Nivel mínimo:** **Nivel 1**.
- **Skills exactos:** `Unity-Technologies/skills` + `scenario-labs/skills` (**solo** `Expert tools: Unity`, 14 skills MIT locales) + `guiguiyan930-source/game-ui-design-workflow` + `awesome-gamedev-agent-skills`.
- **MCPs y herramientas:** `CoplayDev/unity-mcp` (o `IvanMurzak/Unity-MCP`), `ahujasid/mcp-for-blender`, `RodZill4/material-maker`, `effekseer/Effekseer`, `Kovname/nano-banana-render`.
- **Trampas a evitar:** Activar Scenario Cloud MCP dentro de `scenario-labs/skills`; olvidar `2d-pixel-perfect` o `manage-sprite-atlas` en 2D.

### Blueprint 9 — Proyecto Unreal Engine 5.8 C++
- **Flujo `docs/04`:** **Flujo B** + **Blender MCP** · **Nivel mínimo:** **Nivel 1/2**.
- **Skills exactos:** `quodsoler/unreal-engine-skills` (31 skills UE 5.8 C++) + `scenario-labs/skills` (**solo** `Expert tools: Unreal`, 10 skills MIT locales) + `awesome-gamedev-agent-skills`.
- **MCPs y herramientas:** `ahujasid/mcp-for-blender` + `el4cteo/blender-skills` (rigging/FBX limpio), `RodZill4/material-maker`, `effekseer/Effekseer` (complemento ligero a Niagara).
- **Trampas a evitar:** Generar código C++ sin cargar `ue-project-context` primero (provoca firmas obsoletas de UE4/UE5.0 que rompen compilación en 5.8).

### Blueprint 10 — Bevy (Rust), Motor Propio C++ o Cinemáticas / Tráilers 3D en Código
- **Flujo `docs/04`:** Arquitectura modular + *Render Self-QA* · **Nivel mínimo:** **Nivel 1**.
- **Skills exactos:** `thedivergentai/Game-Dev-Agentic-Skills/skills/bevy-master` *(para Bevy 0.20+)* o `petergpt/cpp-3d-styles` (`skills/code-to-video-cpp` para renders/cinemáticas/shaders C++).
- **Librerías AAA (\$0):** `jrouwe/JoltPhysics`, `recastnavigation/recastnavigation`, `zeux/meshoptimizer`, `guillaumeblanc/ozz-animation`, `Auburn/FastNoise2`, `ConfettiFX/The-Forge` (solo motor propio completo).
- **Trampas a evitar:** Usar `The-Forge` o `ozz-animation` para un juego indie normal (sobreingeniería enorme frente a Godot 4.8 o Three.js).

---

## 6. Las 9 Técnicas de Nano Banana 3 Rescatadas de `@techhalla` a \$0 (Sin Magnific MCP)

El hilo de `@techhalla` (*The Cursed Abbey*, ARPG 2.5D claymation) promocionaba Magnific MCP como pasarela de pago, pero **toda su ingeniería visual descansa en capacidades nativas de Nano Banana 3, Depth Anything 3 y lógica de motor**, ejecutables al **100% gratis (\$0)** en Antigravity:

| # | Técnica Original (`@techhalla`) | Equivalente \$0 en Antigravity (`Flujo C`) | Regla Crítica de Prompt / Código |
| :---: | :--- | :--- | :--- |
| **1** | `design_auto_layers` (8 capas + fondo limpio) | **NB3 Layer Decomposition** nativo (`image-generator` / `gemini-nano-banana-3` con capas RGBA) | Extrae entre 3 y 8 planos separados + placa base limpia sin personajes ni props interactivos. |
| **2** | `images_depth_map` (Depth Anything 3) | **Depth Map nativo de NB3** o **Depth Anything 3 local / ComfyUI** | Mapa en escala de grises alineado `1:1` al nivel panorámico para niebla por distancia y oclusión. |
| **3** | Paralaje automático por capas + profundidad | **Cálculo de mediana de profundidad por capa PNG** en código del motor (PixiJS / Godot / Three.js) | Calcula la profundidad mediana de los píxeles de cada capa para derivar su factor de scroll (`FAR ×0.86`, `PLAY ×1.00`, `FG ×1.28`) sin mascarado manual. |
| **4** | Nivel panorámico `8:1` en `4K` zona por zona | **NB3 `aspect_ratio="8:1"`, `image_size="4K"`** (`~11264×1408` / ~3.5 pantallas) + **Script Pillow** de pegado | **Truco clave:** pega el último cuarto de la Zona N en el lado izquierdo de un lienzo negro (`#000000`) y ordénale a NB3 mantener intacto ese cuarto izquierdo y rellenar solo el área negra (si pasas solo referencia sin lienzo negro, redibuja todo y rompe el empalme). |
| **5** | Mapa semántico de jugabilidad `1:1` | **NB3 `imageConfig` `1:1` alineado sobre el fondo** con paleta plana sin gradientes | `#00FF00` suelo caminable · `#0000FF` agua/foso · `#FF0000` sólido/muros · `#FFFF00` primer plano · `#FFFFFF` fuego/luz · `#00FFFF` humo · `#404040` fondo lejano · `#000000` cielo. El motor lee el PNG como matriz de colisión. |
| **6** | Fuego vivo / VFX sin halos | **NB3 `1:1` sobre negro puro `#000000`** (8 variaciones del recorte) | Para llamas, chispas y magia usa **siempre `#000000` (blend aditivo)**, nunca magenta `#FF00FF`, evitando bordes rosas al brillar. |
| **7** | 1 imagen → Puppet rig 2D por piezas | **NB3 edición `1:1` pieza por pieza** + limpieza Pillow | Pide siempre: `"aligned 1:1, same size, framing and scale"`, `"complete where the arms hid it"` y bordes redondeados en juntas sobre `#FF00FF` plano; anima por huesos en código o `Skeleton2D`. |
| **8** | Loot equipable alineado + grids de iconos | **NB3 edit sobre la hoja de piezas del rig** + **Grid `4×4` sin líneas** | Fija en el prompt *"keep position, size, angle and outline of every piece and joint ends exact"* para intercambiar cascos/armas/botas en caliente; genera 16 iconos en grid `4×4` sin líneas ni texto sobre `#FF00FF`. |
| **9** | Orbes HUD esculpidos con líquido vivo | **NB3 restyle + vaciado de esfera a `#FF00FF`** + **Shader/Canvas de fluido** | Paso 1: reestiliza el diseño del HUD (clay/gótico/metal). Paso 2: ordena vaciar la esfera interior a `#FF00FF` puro conservando remaches y marco. Paso 3: el código dibuja olas al recibir daño, burbujas y pulso de baja vida. |

---

## 7. Ingeniería de Agentes Anti-Context-Storm (Lecciones de `@0xg4tsby`, `@0xKense1` y `roblox-brain`)

Los análisis empíricos de los artículos de `@0xg4tsby`, `@0xKense1` y el benchmark de `TabooHarmony/roblox-brain` demuestran que la calidad final depende tanto de **cómo se gestiona el contexto del agente** como de los modelos usados:

1. **Regla Anti-Context-Storm ("Empieza con 3, nunca con 20 ni `--all`"):**
   - Cargar 100+ skills a la vez (`--all` en `Game-Dev-Agentic-Skills` o `scenario-labs/skills`) inunda el índice de herramientas/descripciones, dispara el consumo de tokens y empeora las decisiones del agente.
   - Instala **solo** el router/pack del motor activo + 1 skill de UI/anti-slop + 1 de audio/assets.
2. **Activación Explícita en `GEMINI.md` / `AGENTS.md` (52% → 79% éxito; 100% carga real):**
   - El benchmark de `roblox-brain` probó que incluso con skills instalados, el agente los ignora en **~20% de los turnos** si compiten con otras herramientas. Incluir un bloque breve exigiendo *"antes de editar o planificar, lee el `SKILL.md` aplicable y declara qué skills cargaste"* elevó la activación a **85/85 casos**.
3. **1 Mecánica + 1 Playtest por Turno (Disciplina `CLAUDE.md` / `STATE.md`):**
   - Nunca pedir *"crea todo el juego en un turno"*. Implementar **1 mecánica**, correr playtest, leer **solo errores** (jamás volcar logs por frame al contexto) y congelar el estado en `DESIGN.md` / `STATE.md` para poder hacer `/compact` o reiniciar sesión sin perder reglas ni números de balance.
4. **Orquestación Conductor vs Worker y `git worktrees` con Contrato de 4 Líneas:**
   - Para sistemas paralelos (ej. mundo 3D, combate, UI y audio en paralelo), aislar cada subagente en ramas/worktrees o carpetas disjuntas usando un contrato explícito:
     - `OWNS`: archivos exclusivos que puede tocar.
     - `MUST NOT TOUCH`: archivos congelados.
     - `DONE MEANS`: prueba observable que demuestra que funciona.
     - `HANDS BACK TO`: reporte corto de cambios y verificación.
5. **QA con Rutas de Fallo y *Render Self-QA* (`@BaseplateDevs` + `@0xg4tsby`):**
   - *"Cero errores en consola"* NO basta: si una tienda cobra dinero sin entregar el ítem o no persiste al reiniciar, la consola sigue limpia. Todo loop de QA debe probar **un caso de fallo** (comprar sin saldo, colisión límite, recargar/rejoin) y, en animaciones/cutscenes, revisar frames espaciados + sincronía de audio (*Render Self-QA*).
6. **Guardrails de Seguridad Local (`127.0.0.1` y Higiene de Procesos):**
   - Al levantar servidores de prueba (`Vite`, `viewer/`, servidores multiplayer), vincular siempre a **`127.0.0.1`** (nunca `0.0.0.0`), verificar el **PID exacto** antes de cerrar procesos y validar que los assets descargados/generados no incluyan scripts ocultos ni licencias incompatibles.
