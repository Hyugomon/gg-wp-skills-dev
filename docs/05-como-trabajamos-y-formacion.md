# 05 — Cómo Trabajamos, Formación Práctica y Hoja de Ruta

Esta guía resume **las reglas de oro para colaborar con Antigravity** sin que genere diseños mediocres y la **hoja de ruta exacta en 3 fases** para dejar operativo todo el entorno.

---

## 1. Protocolo Anti-Slop (Cómo Evitamos Resultados Mediocres)

En cada sesión de videojuegos seguimos **5 reglas tomadas de `virality-skills`, `taste-skill`, `impeccable` y `threejs-game-director`**:

1. **Elegir con los ojos antes de programar:** Si la descripción inicial es corta, el agente hace 4–5 preguntas concretas o genera un moodboard comparativo en **Nano Banana 3** para fijar un `ART_BIBLE.md` antes de escribir código.
2. **Prohibido usar primitivas crudas en entregas finales:** Cubos, cápsulas o cilindros grises solo sirven 5 minutos para probar colisiones; todo héroe, enemigo o estructura final pasa por `.glb` real (ComfyUI + Blender) o capas RGBA riggeadas.
3. **Una iteración por hito (nunca todo en un prompt gigante):** Construimos en capas pequeñas verificables (Loop → Iluminación/Shaders → Assets reales → HUD → Audio → QA).
4. **Rechazar y reescribir el brief, no rezar por otra semilla:** Si un asset sale fuera de modelo, con extremidades raras o fondo sucio, se corrige el prompt/referencia y se descarta tras 2 intentos fallidos.
5. **QA visual obligatorio antes de entregar:** El agente siempre abre el juego en `browser` (o toma capturas en Blender/Godot), revisa consola, FPS, solapamientos de UI y estética general (`>= 8/10`).

---

## 2. Formación Rápida: Cómo Dirigir al Agente en 60 Segundos

Aunque no sepas modelar en 3D ni dibujar, puedes conseguir resultados de estudio usando esta **Plantilla "Brief de Director en 5 Bloques"** cada vez que arranques un proyecto:

```text
1. Referencia visual: Estética de [Juego A] + iluminación/VFX de [Juego B] (adjunto 1-3 capturas en references/).
2. Loop de 30 segundos: El jugador hace [acción principal cada 5 s], esquiva/responde a [amenaza] y siente recompensa al [payoff].
3. Cámara y dimensión: [2D por capas / 2.5D HD-2D / Isométrico 3D / Tercera persona 3D / FPS].
4. Atmósfera, paleta y "Juice": [3 adjetivos de luz y clima] + paleta [color base, acento, contraste] + [hitstop / sacudida / partículas].
5. Lista de NO quiero: NO cubos sin textura, NO neón púrpura genérico, NO UI saturando la pantalla, NO animaciones rígidas.
```

### Ejemplo Real Listo para Copiar
> *"Quiero un Tower Defense 3D en navegador. **1) Referencia:** estilo chibi sci-fi pulido de XENOGUARD + legibilidad y colores vibrantes de Tunic. **2) Loop:** construir 4 torres en nodos brillantes, activar 1 habilidad orbital con cooldown y defender un núcleo cristalino contra oleadas en camino en S. **3) Cámara:** isométrica 3D elevada con zoom suave. **4) Atmósfera:** cráter volcánico oscuro con fisuras de lava naranja, nebulosa cian de fondo, bloom suave y chispas en cada impacto. **5) NO quiero:** torres hechas con cubos/cilindros simples, menús HTML blancos genéricos ni botones sin jerarquía visual."*

---

## 3. Diccionario Visual y de "Game Feel" (Palabras de Alto Impacto)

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

---

## 4. Bancos Gratuitos de Referencias y Assets CC0

- **Estilo e interfaces (para alimentar al agente como referencia):** Capturas de **Steam / itch.io**, **ArtStation**, **Lospec** (paletas curadas), [Intelfy UI Library](https://intelfy.co/ui-library).
- **Texturas PBR, HDRIs y kits base CC0:** **Poly Haven** (HDRIs y materiales gratis), **Kenney.nl** (prototipado modular 2D/3D CC0), **Quaternius** (personajes/props low-poly CC0), **Sketchfab** (modelos bajo licencia Creative Commons).

---

## 5. Hoja de Ruta de Implementación (3 Fases Adaptables a tu Equipo)

### Fase 1 — Base Universal en Antigravity *(~15 min — funciona en cualquier PC/Mac desde 0 GB VRAM)*
1. Instalar skills open-source verificados en `~/.agents/skills/`:
   - `gamedev-skills/awesome-gamedev-agent-skills`
   - `majidmanzarpour/threejs-game-skills` (`--skill '*' -a antigravity -g -y`)
   - `CloudAI-X/threejs-skills`
   - `leonxlnx/taste-skill`, `pbakaus/impeccable` y `leonxlnx/earshot` (SFX en CPU, 0 GB VRAM)
   - `pixijs/pixijs-skills` y `phaserjs/phaser` (si harás juegos 2D web)
2. Activar en Antigravity los plugins oficiales gratuitos: **Gemini API** y **Chrome DevTools**.
3. Crear e instalar nuestros **4 skills propios** (`game-brief-interviewer`, `anti-slop-3d-gate`, `nanobanana-layered-rig-pipeline`, `game-visual-qa-loop`) en `~/.agents/skills/`.
4. Ir marcando tu checklist en [01-requisitos-y-checklist.md](./01-requisitos-y-checklist.md) (o en tu `LOCAL_STATUS.md` privado).

### Fase 2 — Upgrades Locales 3D y Audio *(Opcional según tu hardware)*
- **Fase 2A — Blender + Texturizado Nano Banana 3 *(funciona en cualquier PC/Mac sin GPU potente)*:**
  1. Instalar **Blender 5.1+ / 5.3** y `gltf-transform` CLI (`npm i -g @gltf-transform/cli`).
  2. Configurar **Blender MCP** (`ahujasid/blender-mcp` o Blender Lab MCP oficial) en `~/.gemini/config/mcp_config.json` e instalar `el4cteo/blender-skills` + `roble3/cc-blender-skill`.
  3. Instalar el add-on **`Kovname/nano-banana-render`** (0 VRAM local) y/o `Texture-Generator` en Blender para proyectar texturas de Nano Banana 3 sobre mallas 3D (o usar assets CC0 de Poly Haven / Quaternius + Mixamo).
- **Fase 2B — ComfyUI 3D + Audio Local *(opcional si tienes GPU NVIDIA de 6–16+ GB VRAM)*:**
  1. Conectar tu **ComfyUI** local (`<ruta-a-tu-comfyui>`) mediante **`artokun/comfyui-mcp`** + skill `mckruz/comfyui-expert`.
  2. Instalar los flujos locales compatibles con tu VRAM: **ACE-Step 1.5** (4–8 GB) / **Stable Audio 3** para audio, y **TRELLIS.2** / **Hunyuan3D** + **UniRig** (12–16+ GB VRAM) para 3D y rigging a \$0.

### Fase 3 — Motor Nativo Desktop / Móvil *(Opcional según meta)*
- **Ruta Indie / AI-First (recomendada):** Instalar **Godot 4.7+** y conectar **`hi-godot/godot-ai`** MCP.
- **Ruta Unity:** Instalar **Unity 6** y conectar **`CoplayDev/unity-mcp`** + `unity-technologies/skills`.
