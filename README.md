# Celeste 3DS

> A native C++17 engine port of *Celeste* for the **Nintendo 3DS** family (**Old 3DS / Old 2DS** & **New 3DS / New 2DS XL**), by **alberdura**.

[English](#english) · [Español](#español)

---

> **LEGAL NOTICE / AVISO LEGAL**
>
> **EN:** This repository contains **zero** copyrighted game assets, maps, textures, audio, or source files from *Celeste*. You **must own a legal PC copy of Celeste** (Steam, itch.io, or Epic Games Store) and provide your own `Content/` folder on your SD card.
>
> **ES:** Este repositorio **no incluye** ningún archivo original, mapa, gráfico, audio ni texto de *Celeste*. Necesitas tu **propia copia legal de Celeste de PC** (Steam, itch.io o Epic Games Store) y aportar tu carpeta `Content/` en la tarjeta SD.

---

## Screenshots / Capturas

| Main Menu / Menú Principal | Chapter 1 / Capítulo 1 |
| :---: | :---: |
| ![Main Menu](screenshots/01_menu.png) | ![Gameplay](screenshots/02_gameplay.png) |
| **Chapter 2 / Capítulo 2** | **Chapter 4 / Capítulo 4** |
| ![Old Site](screenshots/03_old_site.png) | ![Mechanics](screenshots/04_mechanics.png) |

---

## English

> I don't recommend anyone to experience Celeste for the first time through this port. It's more of a way for people who already love the game to enjoy it on a different platform. Celeste is one of my favourite games, and the 3DS is my favourite console. I simply wanted to bring the two together.

### Highlights
- **Complete Story + B-Sides + Epilogue:** Prologue + Chapters 1–8 (A-Side & B-Side remixes) + playable **Epilogue**, remappable controls, Assist Mode, 3 Save Slots, and live **English / Español** support.
- **Custom & Community Maps:** Play local `.c3map` and `.bin` custom levels directly from `sdmc:/3ds/celeste3ds/custom_maps/`, or browse and download community maps straight to your 3DS from the **[Community Maps Catalog](https://alberdura.github.io/Celeste3DS-CommunityMaps/)**.
- **Sharp Hybrid Rendering & 3D:** Pixel-exact **320×180 (60 FPS)** gameplay scaled cleanly to **400×240** (`GPU_NEAREST`), layered **stereoscopic 3D** mode (0% overhead in 2D), **3D HOME Menu banner**, vintage postcard UI, Polaroid minimap, and PC `.celeste` save import.
- **On-Console Asset Compiler:** No PC conversion scripts needed — copy `Content/` and the 3DS compiles everything natively with file-by-file **Safe Resume** and **smart partial cache updates**.

### Installation (3 Steps)
1. **Download and install** `v1.6` in either format from **[Releases](https://github.com/alberdura/Celeste3DS-releases/releases)**:
   - **`.3dsx` (Homebrew Launcher):** Copy `Celeste3DS.3dsx` to `sdmc:/3ds/celeste3ds/Celeste3DS.3dsx`.
   - **`.cia` (HOME Menu):** Install `Celeste3DS.cia` with **FBI** (or scan the FBI QR code on the release page).
2. **Copy your PC `Content/` folder** from your legal copy of *Celeste* onto your SD card at:
   ```text
   sdmc:/3ds/celeste3ds/Content/
   ```
3. **Launch Celeste 3DS** on your console:
   - On first boot, the built-in installer automatically compiles dialogs, maps, sprites, and audio into `sdmc:/3ds/celeste3ds/cache/`.
   - This takes **~20–35 minutes on Old 3DS** (faster on New 3DS). If interrupted or powered off, simply reopen the app and it resumes safely from the last completed file.
   - Every boot after that starts **instantly**.

*(Tip: Make sure `sdmc:/3ds/dspfirm.cdc` exists on your SD card for NDSP sound and music, and keep ~250 MB free alongside `Content/`.)*

> **Updating from v1.5.x or older:** Because `v1.6` includes updated UI/overworld graphics (`kGfxCacheVer = 8`), **place your PC `Content/` folder temporarily in `sdmc:/3ds/celeste3ds/Content/`** for a quick partial cache update (**~30 seconds**).
> **Do NOT delete `cache/` or your save files!** All 68 audio files are skipped automatically, and you can safely delete `Content/` again once it finishes.

### Custom & Community Maps
- Select **Custom Maps** in the main menu to play custom levels in an isolated session (your story progress and save slots are never modified).
- **Web Map Editor (online, no install):** [https://alberdura.github.io/Celeste3DS-MapEditor/](https://alberdura.github.io/Celeste3DS-MapEditor/) — design levels right in your browser (using your own legal `Content/` folder), export `.c3map` / `.bin`, or publish `.zip` submissions directly to the community.
- **Community Maps Catalog:** [https://alberdura.github.io/Celeste3DS-CommunityMaps/](https://alberdura.github.io/Celeste3DS-CommunityMaps/) — switch to the **Community** tab right inside the 3DS menu to browse and download maps straight to your console.
- **Local SD Maps:** Place `.c3map` or `.bin` files in `sdmc:/3ds/celeste3ds/custom_maps/` (press `L/R` to select chapter theme `1–8`, `.bin` maps are compiled and cached automatically).

### Controls
| Nintendo 3DS | Action |
|---|---|
| D-Pad / Circle Pad | Move / Aim Dash |
| **A** | Jump / Confirm |
| **B** | Dash / Back |
| **Y** or **L / R** | Grab / Climb |
| **START** | Pause / Menu |
| **Touch Screen** | Live Minimap, `[ PAUSE ]` & `[ DEBUG ]` |
| **L + R + START** | Quick Exit to Homebrew Launcher |

---

## Español

> No recomiendo a nadie jugar a Celeste por primera vez a través de este port. Es más bien una forma de que quienes ya aman el juego puedan disfrutarlo en una plataforma diferente. Celeste es uno de mis juegos favoritos y la 3DS es mi consola favorita; simplemente quería unir ambas cosas.

### Características
- **Historia completa + Caras B + Epílogo:** Prólogo + Capítulos 1–8 (Caras A y B) + **Epílogo** jugable, controles remapeables, Modo Asistencia, 3 ranuras de guardado e interfaz/diálogos **bilingües (Español / English)**.
- **Mapas Custom y Comunidad:** Juega niveles personalizados `.c3map` y `.bin` desde `sdmc:/3ds/celeste3ds/custom_maps/`, o explora y descarga mapas directamente en tu 3DS desde el **[Catálogo de Comunidad](https://alberdura.github.io/Celeste3DS-CommunityMaps/)**.
- **Renderizado Híbrido Nítido y 3D:** Juego exacto a **320×180 (60 FPS)** escalado con `GPU_NEAREST` a **400×240**, modo **3D estereoscópico** por capas (0 % de impacto en 2D), **banner 3D** en el menú HOME, interfaz estilo postal vintage, minimapa Polaroid e importación de partidas `.celeste` de PC.
- **Compilador Nativo en 3DS:** Sin scripts externos de PC — tu 3DS compila los recursos con **reanudación segura** archivo por archivo y **actualizaciones parciales inteligentes**.

### Instalación en 3 Pasos
1. **Descarga e instala** la versión `v1.6` en el formato que prefieras desde **[Releases](https://github.com/alberdura/Celeste3DS-releases/releases)**:
   - **`.3dsx` (Homebrew Launcher):** Copia `Celeste3DS.3dsx` en `sdmc:/3ds/celeste3ds/Celeste3DS.3dsx`.
   - **`.cia` (Menú HOME):** Instala `Celeste3DS.cia` con **FBI** (o escanea el código QR en la página de la release).
2. **Copia la carpeta `Content/`** de tu copia original de *Celeste* en PC dentro de tu tarjeta SD:
   ```text
   sdmc:/3ds/celeste3ds/Content/
   ```
3. **Abre Celeste 3DS** en tu consola:
   - En el primer arranque, la propia 3DS compilará automáticamente los diálogos, mapas, gráficos y audio en `sdmc:/3ds/celeste3ds/cache/`.
   - El proceso tarda unos **20–35 minutos en Old 3DS** (menos en New 3DS). Si se apaga o se interrumpe a mitad, al volver a abrirlo continuará desde el último archivo completado.
   - A partir de ahí, el juego arrancará **al instante**.

*(Nota: Asegúrate de tener `sdmc:/3ds/dspfirm.cdc` en la SD para escuchar música y efectos vía NDSP, y unos ~250 MB libres adicionales para la caché).*

> **Al actualizar desde v1.5.x o anterior:** Como la `v1.6` incluye gráficos de interfaz y mapa actualizados (`kGfxCacheVer = 8`), **vuelve a poner temporalmente tu carpeta `Content/` de PC en `sdmc:/3ds/celeste3ds/Content/`** para una actualización parcial rápida (**~30 segundos**).
> **¡NO borres `cache/` ni tus partidas!** Los 68 archivos de audio se omiten por completo y puedes volver a borrar `Content/` al terminar.

### Mapas Custom y Comunidad
- Selecciona **Mapas Custom** en el menú principal para jugar niveles personalizados en una sesión aislada (tus partidas oficiales nunca se modifican).
- **Editor Web de Mapas (online, sin instalar nada):** [https://alberdura.github.io/Celeste3DS-MapEditor/](https://alberdura.github.io/Celeste3DS-MapEditor/) — diseña niveles desde tu navegador (cargando tu carpeta legal `Content/`), exporta en `.c3map` / `.bin` o publica paquetes `.zip` directamente en la comunidad.
- **Catálogo de Mapas Comunitarios:** [https://alberdura.github.io/Celeste3DS-CommunityMaps/](https://alberdura.github.io/Celeste3DS-CommunityMaps/) — cambia a la pestaña **Comunidad** dentro del menú de la 3DS para explorar y descargar mapas directamente a tu consola.
- **Mapas locales en SD:** Copia archivos `.c3map` o `.bin` en `sdmc:/3ds/celeste3ds/custom_maps/` (pulsa `L/R` para elegir tema de capítulo `1–8`; los `.bin` se compilan y cachean automáticamente).

### Controles
| Nintendo 3DS | Acción |
|---|---|
| Cruceta / Botón Deslizante | Moverse / Apuntar Dash |
| **A** | Saltar / Aceptar |
| **B** | Dash / Volver |
| **Y** o **L / R** | Agarrarse / Escalar |
| **START** | Pausa / Menú |
| **Pantalla Táctil** | Mapa de sala, `[ PAUSA ]` y `[ DEBUG ]` |
| **L + R + START** | Salir rápido al Homebrew Launcher |

---

## Credits / Créditos
- **Celeste 3DS** port by **alberdura**
- Original *Celeste* by **Maddy Makes Games & Extremely OK Games (EXOK)**
- 3D HOME Menu Banner model by **javier.minguez**
- Special Thanks: **gold7690**, **AccountantNo7370**, and **x79pj**
- Built with `devkitARM`, `libctru`, `citro2d`, `citro3d`, `stb_vorbis`
