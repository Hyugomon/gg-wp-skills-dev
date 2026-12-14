# 05 — Cómo Trabajamos, Formación Práctica y Hoja de Ruta

Esta guía resume **las reglas de oro para colaborar con Antigravity** sin que genere diseños mediocres y la **hoja de ruta exacta en 3 fases** para dejar operativo todo el entorno.

---

## 1. Protocolo Anti-Slop (Cómo Evitamos Resultados Mediocres)

En cada sesión de videojuegos seguimos **5 reglas tomadas de `virality-skills`, `taste-skill`, `impeccable` y `threejs-game-director`**:

1. **Elegir con los ojos antes de programar:** Si la descripción inicial es corta, el agente hace 4–5 preguntas concretas o genera un moodboard comparativo en **Nano Banana 3** para fijar un `ART_BIBLE.md` antes de escribir código.
2. **Prohibido usar primitivas crudas en entregas finales:** Cubos, cápsulas o cilindros grises solo sirven 5 minutos para probar colisiones; todo héroe, enemigo o estructura final pasa por `.glb` real (ComfyUI + Blender) o capas RGBA riggeadas.
3. **Una iteración por hito (nunca todo en un prompt gigante):** Construimos en capas pequeñas verificables (Loop → Iluminación/Shaders → Assets reales → HUD → Audio → QA).
4. **Rechazar y reescribir el brief, no rezar por otra semilla:** Si un asset sale fuera de modelo, con extremidades raras o fondo sucio, se corrige el prompt/referencia y se descarta tras 2 intentos fallidos.
5. **QA visual obligatorio con ruta de fallo:** El agente siempre abre el juego en `browser` (o toma capturas en Blender/Godot/Studio), revisa consola (solo errores, sin volcar logs por frame), FPS, UI (`>= 8/10`) y **al menos una ruta de fallo** (compra sin fondos, límite de mapa, recarga/rejoin para validar persistencia).
6. **Regla Anti-Context-Storm y Activación Explícita:** Empieza con **3 piezas clave, nunca `--all` en packs de 100+ skills**. Carga únicamente los skills del motor/género activo y declara explícitamente qué `SKILL.md` leíste antes de programar (esto evita el ~20% de omisiones silenciosas).
7. **Aislamiento en paralelo y seguridad local (`127.0.0.1`):** Si divides módulos entre subagentes o `git worktrees`, fija un contrato de 4 líneas (`OWNS / MUST NOT TOUCH / DONE MEANS / HANDS BACK TO`), guarda el estado en `STATE.md` y vincula servidores locales solo a `127.0.0.1`.

---

## 2. Router de Estilo Gráfico → Skills y Flujo Exacto

Si el usuario pide un estilo gráfico específico, carga de inmediato la combinación exacta de skills y flujo sin improvisar:

| Estilo Gráfico Pedido | Skills de GitHub a Cargar | Flujo en `docs/04` | Nivel Mínimo |
| :--- | :--- | :--- | :--- |
| **RPG 2D Pixel Art puro** (*Witchbrook*, *Stardew Valley*, *Sea of Stars*, *Octopath*, *Pokémon GBA*, *Fire Emblem*) | `cayden970207/nb3-pixel-character-craft` + `awesome-gamedev-agent-skills` + (`GodotPrompter` o `phaserjs/phaser`) + `earshot` | **Flujo F** (Zero-Mixel + CC0 2-Bone IK + Y-sort) | **Nivel 0** (0 GB VRAM) |
| **2D / 2.5D Ilustrado por Capas, Stop-Motion / Claymation o HD-2D** (*Hollow Knight*, *The Cursed Abbey*, *Cult of the Lamb*) | `awesome-gamedev-agent-skills` + `pixijs/pixijs-skills` + `nanobanana-layered-rig-pipeline` + `game-ui-design-workflow` + `earshot` *(+ `aldegad/sprite-gen` CLI local)* | **Flujo C** (Capas RGBA + Depth Anything 3 + Puppet Rig + `#000000` VFX) | **Nivel 0** (0 GB VRAM) |
| **Novela Visual, FMV o RPG Narrativo desde Guion** | `zenstory-ai/novel-to-game` + `game-ui-design-workflow` + `taste-skill` + `earshot` | **Flujo H** (`SOURCE_BIBLE` + blind-playtest) | **Nivel 0** (0 GB VRAM) |
| **2D de Acción 8-Dir desde 3D** (*Hades*, *Dead Cells*) | `el4cteo/blender-skills` + `awesome-gamedev-agent-skills` + `scenario-blender-expert` *(local)* | **Flujo D** (Render Blender 8 dirs + Normals) | **Nivel 1** (Blender) |
| **3D Estilizado en Navegador (Singleplayer o Multijugador)** (*XENOGUARD*, *Tunic*, Tower Defense, Dioramas) | `majidmanzarpour/threejs-game-skills` + `CloudAI-X/threejs-skills` + `openai/plugins/game-studio` + `taste-skill` + `impeccable` + `earshot` *(+ `rapier` / `colyseus`)* | **Flujo A** (Three.js + `.glb` + HUD HTML/CSS + Playwright) | **Nivel 0** (CC0/Blender) o **Nivel 2** (ComfyUI 3D) |
| **3D con Mallas Pintadas por Nano Banana 3** | `el4cteo/blender-skills` + `roble3/cc-blender-skill` + `Kovname/nano-banana-render` / `xikhar/playbanana3` + `Material Maker` | **Flujo B** (UV / Multi-View Projection + PBR) | **Nivel 1** (0 VRAM local en NB Render) |
| **Indie 2D/3D Nativo en Godot 4.7 / 4.8+** | `jame581/GodotPrompter` + `Game-Dev-Agentic-Skills/skills/godot-master` *(NO `--all`)* + `game-ui-design-workflow` + `earshot` | **Flujo B / C / D / F** + `Terrain3D` / `Material Maker` | **Nivel 1** (Godot + Blender opcional) |
| **Juego Comercial en Roblox Studio** | `MSayib/roblox-dev-skill` + `TabooHarmony/roblox-brain` (v3) + `awesome-gamedev-agent-skills` | **Flujo G** (Studio MCP / `Chrrxs` + Rojo + Luau `--!strict`) | **Nivel 0/1** (Roblox Studio) |
| **Proyecto Unity 6.3 / Unreal Engine 5.8 / Bevy** | `Unity-Technologies/skills` · `quodsoler/unreal-engine-skills` · `Game-Dev-Agentic-Skills/skills/bevy-master` | **Flujo B / D** + `Expert Tools` MIT locales | **Nivel 1/2** (Motor nativo) |

*(Los **10 Blueprints completos** con comandos, librerías auxiliares y trampas a evitar están detallados en [`06-auditoria-ecosistema-y-ranking.md`](./06-auditoria-ecosistema-y-ranking.md)).*

---

## 3. Formación Rápida: Cómo Dirigir al Agente en 60 Segundos

Aunque no sepas modelar en 3D ni dibujar, puedes conseguir resultados de estudio usando esta **Plantilla "Brief de Director en 5 Bloques"** cada vez que arranques un proyecto:

```text
1. Referencia visual: Estética de [Juego A] + iluminación/VFX de [Juego B] (adjunto 1-3 capturas en references/).
2. Loop de 30 segundos: El jugador hace [acción principal cada 5 s], esquiva/responde a [amenaza] y siente recompensa al [payoff].
3. Cámara y dimensión: [2D por capas / 2.5D HD-2D / Isométrico 3D / Tercera persona 3D / FPS].
4. Atmósfera, paleta y "Juice": [3 adjetivos de luz y clima] + paleta [color base, acento, contraste] + [hitstop / sacudida / partículas].
5. Lista de NO quiero: NO cubos sin textura, NO neón púrpura genérico, NO UI saturando la pantalla, NO animaciones rígidas.
```

### Ejemplo 1 — Tower Defense 3D en Navegador
> *"Quiero un Tower Defense 3D en navegador. **1) Referencia:** estilo chibi sci-fi pulido de XENOGUARD + legibilidad y colores vibrantes de Tunic. **2) Loop:** construir 4 torres en nodos brillantes, activar 1 habilidad orbital con cooldown y defender un núcleo cristalino contra oleadas en camino en S. **3) Cámara:** isométrica 3D elevada con zoom suave. **4) Atmósfera:** cráter volcánico oscuro con fisuras de lava naranja, nebulosa cian de fondo, bloom suave y chispas en cada impacto. **5) NO quiero:** torres hechas con cubos/cilindros simples, menús HTML blancos genéricos ni botones sin jerarquía visual."*

### Ejemplo 2 — RPG 2D Pixel Art (Estilo *Witchbrook* / *Stardew* / *Sea of Stars*)
> *"Quiero un RPG 2D pixel art de una casa de té en un pueblo costero. **1) Referencia:** proporción `studio_64` (56 px, ojos joya `2×3`) estilo Witchbrook y Sea of Stars. **2) Loop:** caminar en isométrico 8-dir, atender clientes sentados en mesas con Y-sorting y servir infusiones. **3) Cámara:** isométrica 2:1 pixel art puro con escalado entero. **4) Atmósfera:** madera cálida, té verde jade, linternas ámbar y sombras ovaladas suaves bajo los pies. **5) NO quiero:** mixels de distinto tamaño, muebles pegados al sprite del NPC, suavizado borroso ni conversión 3D-a-pixel."*

---

## 4. Diccionario Visual y de "Game Feel" (Palabras de Alto Impacto)

Usar estos términos exactos le da instrucciones técnicas precisas al agente en lugar de adjetivos vagos como *"hazlo bonito"*:

| Término | Qué ordena ejecutar al agente |
| :--- | :--- |
| **Stylized PBR / Toon Ramp** | Materiales con rugosidad y metalicidad intencional o sombreado cel-shaded limpio (nunca plástico plano). |
| **Rim Lighting + IBL** | Luz de contorno que separa personajes del fondo + iluminación ambiental realista mediante mapa HDRI. |
| **HD-2D / Depth-Parallax** | Capas 2D colocadas en distintas profundidades Z con desenfoque de cámara, partículas de polvo y mapas normales. |
| **Hitstop & Screen Trauma** | Micro-pausa de 40–80 ms y sacudida direccional al golpear o explotar: da sensación inmediata de peso. |
| **Squash & Stretch + Anticipation** | Deformación elástica y postura previa antes de saltar o disparar para evitar movimiento robótico. |
| **Coyote Time & Input Buffer** | Ventana de gracia al saltar desde un borde o pulsar botones justo antes de que termine una animación. |
| **Diegetic UI** | Indicadores integrados en el mundo (brillo del arma, barra sobre la unidad, anillo de alcance) en vez de ventanas invasivas. |
| **Baked AO + Contact Shadows** | Oclusión ambiental y sombras de contacto bajo los pies para que nada parezca flotando en el aire. |
| **Tri-planar Mapping** | Proyección de texturas sobre terrenos o rocas 3D sin costuras ni estiramientos feos. |
| **Soft Bloom & Emissive Accents** | Brillo contenido solo en cristales, proyectiles y lava, evitando quemar toda la pantalla. |
| **Zero Mixel & Integer Scaling** | Todos los píxeles del juego comparten exactamente el mismo tamaño en pantalla (nunca píxeles rotados o de distinta resolución). |
| **1px Closed Charcoal Outline** | Contorno exterior cerrado de 1 píxel en tono carbón que separa limpio cada sprite sobre cualquier fondo. |
| **2×3 Jewel Eyes vs 1×2 Eyes** | Presupuesto facial según talla: `1×2` sin boca en 32/48 px; ojos joya `2×3` con brillo blanco 1 px en 64 px (`studio_64`). |
| **2.5D Y-Sorted Occlusion (`propScope`)** | Ordenamiento por coordenada Y sin dibujar muebles en el sprite, permitiendo sentarse detrás de mesas o pasar tras pilares. |

---

## 5. Bancos Gratuitos de Referencias y Assets CC0

- **Estilo e interfaces (para alimentar al agente como referencia):** Capturas de **Steam / itch.io**, **ArtStation**, **Lospec** (paletas curadas), [Intelfy UI Library](https://intelfy.co/ui-library).
- **Texturas PBR, HDRIs y kits base CC0:** **Poly Haven** (HDRIs y materiales gratis), **Kenney.nl** (prototipado modular 2D/3D CC0), **Quaternius** (personajes/props low-poly CC0), **Sketchfab** (modelos bajo licencia Creative Commons).

---

## 6. Hoja de Ruta de Implementación (3 Fases Adaptables a tu Equipo)

### Fase 1 — Base Universal en Antigravity *(~15 min — funciona en cualquier PC/Mac desde 0 GB VRAM)*
1. Instalar skills open-source verificados en `~/.agents/skills/` (o `~/.gemini/config/skills/`):
   - `gamedev-skills/awesome-gamedev-agent-skills`
   - `cayden970207/nb3-pixel-character-craft` (RPG 2D Pixel Art puro "Zero Mixel" con Nano Banana 3)
   - `majidmanzarpour/threejs-game-skills` (`--skill '*' -a antigravity -g -y`)
   - `CloudAI-X/threejs-skills`
   - `leonxlnx/taste-skill`, `pbakaus/impeccable` y `leonxlnx/earshot` (SFX en CPU, 0 GB VRAM)
   - `pixijs/pixijs-skills` y `phaserjs/phaser` (si harás juegos 2D web)
   - `zenstory-ai/novel-to-game` y `guiguiyan930-source/game-ui-design-workflow` *(según necesidad narrativa o UI multipantalla; consulta los 10 Blueprints en [`06-auditoria-ecosistema-y-ranking.md`](./06-auditoria-ecosistema-y-ranking.md) para no saturar tu contexto)*
2. Activar en Antigravity los plugins oficiales gratuitos: **Gemini API** y **Chrome DevTools**.
3. Crear e instalar nuestros **4 skills propios** (`game-brief-interviewer`, `anti-slop-3d-gate`, `nanobanana-layered-rig-pipeline`, `game-visual-qa-loop`) en `~/.agents/skills/`.
4. Ir marcando tu checklist en [01-requisitos-y-checklist.md](./01-requisitos-y-checklist.md) (o en tu `LOCAL_STATUS.md` privado).

### Fase 2 — Upgrades Locales 3D y Audio *(Opcional según tu hardware)*
- **Fase 2A — Blender + Texturizado Nano Banana 3 *(funciona en cualquier PC/Mac sin GPU potente)*:**
  1. Instalar **Blender 5.1+ / 5.3** y `gltf-transform` CLI (`npm i -g @gltf-transform/cli`).
  2. Configurar **Blender MCP** (`uvx mcp-for-blender setup` — antiguo `blender-mcp` — o Blender Lab MCP oficial) en `~/.gemini/config/mcp_config.json` e instalar `el4cteo/blender-skills` + `roble3/cc-blender-skill` (+ opcionalmente *Expert tools: Blender* de `scenario-labs/skills` en local).
  3. Instalar el add-on **`Kovname/nano-banana-render`** (0 VRAM local), `Texture-Generator`, **`RodZill4/material-maker`** y **`effekseer/Effekseer`** para proyectar texturas de Nano Banana 3, crear materiales PBR procedurales y VFX a \$0.
- **Fase 2B — ComfyUI 3D + Audio Local *(opcional si tienes GPU NVIDIA de 6–16+ GB VRAM)*:**
  1. Conectar tu **ComfyUI** local (`<ruta-a-tu-comfyui>`) mediante **`artokun/comfyui-mcp`** + skill `mckruz/comfyui-expert`.
  2. Instalar los flujos locales compatibles con tu VRAM: **ACE-Step 1.5** (4–8 GB) / **Stable Audio 3** para audio, y **TRELLIS.2** / **Hunyuan3D** + **UniRig** (12–16+ GB VRAM) para 3D y rigging a \$0.

### Fase 3 — Motor Nativo Desktop / Móvil / Roblox *(Opcional según meta)*
- **Ruta Indie / AI-First (recomendada):** Instalar **Godot 4.8+** y conectar **`hi-godot/godot-ai`** MCP + `jame581/GodotPrompter` (`agy plugin install https://github.com/jame581/GodotPrompter`) + `skills/godot-master` *(sin `--all`)*.
- **Ruta Roblox Studio:** Activar **Roblox Studio Built-in MCP** (*Quick Connect → Antigravity*, o `Chrrxs/robloxstudio-mcp`), instalar `MSayib/roblox-dev-skill` + `TabooHarmony/roblox-brain` y partir de `frrazer/roblox-game-boilerplate`.
- **Ruta Unity / Unreal Engine:** Instalar **Unity 6.3** (`CoplayDev/unity-mcp` + `unity-technologies/skills`) o **Unreal Engine 5.8** (`quodsoler/unreal-engine-skills`).
