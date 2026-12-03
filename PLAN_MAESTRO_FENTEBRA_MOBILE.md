# PLAN MAESTRO — FentebraOT Mobile (Cliente 100% Nativo en tu App)

> **Proyecto:** Cliente móvil nativo de **FentebraOT (Tibia 15.30)** integrado al 100% en **Fentebra Master App**  
> **Repositorios:**  
> - App Android: `FentebraMasterApp` (rama `test`, limpia desde `1caca4b` + `8524ae6`)  
> - Motor/Cliente: `FentebraOTC` (rama `main`, compilación nativa Android `arm64-v8a` en VPS Linux)  
> **Fecha:** 2026-12-02

---

## 1. Visión y Reglas de Oro

1. **Identidad 100% propia (cero rastro de la UI original):**
   - No se parcha ni se "maquilla" la interfaz vieja de escritorio. Cada módulo visual se rediseña desde cero en **OTUI + Lua declarativo**, con la paleta, tipografía, jerarquía y comodidad táctil de **Fentebra Master App**.
   - Se eliminan por completo las pantallas heredadas de `EnterGame`, `CharacterList` y `Background`: la app gestiona cuentas, personajes, actualizaciones y sesiones, y entrega el personaje listo para entrar directo al mundo.
2. **Fidelidad 100% de datos y protocolo 15.30:**
   - Cero estadísticas inventadas ni datos falsos. Toda información (HP, MP, XP, niveles, skills, porcentajes, atributos, condiciones, buffs, loot, containers, store, cyclopedia, forge, wheel, prey, etc.) proviene directamente del servidor y del motor `ProtocolGame 15.30`.
   - Se respetan y adaptan las interfaces públicas de los **6 módulos Hub** (`game_interface`, `game_mainpanel`, `client_options`, `game_textmessage`, `game_console`, `client_topmenu`) para que ningún módulo se rompa durante la migración progresiva.
3. **Diseño por código (OTUI declarativo) en lugar de imágenes decorativas:**
   - **Sustituidos por código `.otui`:** fondos, tarjetas, ventanas, marcos, botones, pestañas, inputs, scrollbars, barras de progreso, separadores y estados (`$hover`, `$pressed`, `$checked`, `$focus`, `$disabled`).
   - **Conservados únicamente sprites/iconos funcionales:** mapa/criaturas/ítems (`data/things/1530`), iconos de hechizos/condiciones y minimapa.
4. **Ergonomía móvil primero (adiós incomodidad del cliente de PC):**
   - **Mapa protagonista:** 100% pantalla completa borde a borde mientras exploras o cazas; los paneles se abren como cajones/modales deslizados solo cuando los necesitas.
   - **Zonas de pulgar (Thumb Zones):** controles frecuentes en el tercio inferior/lateral alcanzables sin soltar el teléfono; áreas táctiles generosas (sin botones diminutos de 16×16 px).
   - **Densidad adaptativa:** escala lógica fija alrededor de `~640–680 px` de altura en horizontal (configurable en vivo: Compacta / Normal / Grande) para que ninguna ventana se corte ni quede microscópica.
5. **Flujo disciplinado (Aprobación previa por módulo):**
   - Antes de tocar código de cada módulo: **Auditoría** (datos reales, eventos, dependencias, visuales por código) → **Propuesta visual/UX** → **Tu aprobación** → **Implementación** → **Compilación en VPS Linux + Prueba en teléfono**.

---

## 2. Identidad Visual Unificada (Paleta Exacta de tu App)

Todos los componentes OTUI compartirán un único sistema de tokens (`data/styles/mobile/00-fentebra-tokens.otui`):

| Token OTUI | Color Hex | Uso |
|---|---|---|
| `&fmc-void` | `#09090B` | Fondo raíz y lienzo detrás del mapa |
| `&fmc-surface` | `#12131AE6` | Ventanas, cajones y tarjetas principales (translúcido elegante) |
| `&fmc-surface-alt` | `#181A24F0` | Cabeceras, filas alternas, botones secundarios |
| `&fmc-input` | `#0B0C12` | Campos de texto, slots de inventario y búsqueda |
| `&fmc-border` | `#2A2E3F` | Bordes finos de tarjetas, inputs y divisores |
| `&fmc-gold` | `#F59E0B` | Acento principal, botón Store, foco de input, estado activo |
| `&fmc-gold-soft` | `#D4AF37` | Marcos destacados, títulos de ventana, líneas doradas |
| `&fmc-gold-text` | `#FDE68A` | Títulos y etiquetas premium |
| `&fmc-text` | `#F8FAFC` | Texto principal de alta legibilidad |
| `&fmc-text-muted` | `#94A3B8` | Subtítulos, métricas secundarias, placeholders |
| `&fmc-hp` | `#EF4444` | Barra de vida, alertas, postura ofensiva |
| `&fmc-mp` | `#38BDF8` | Barra de mana, información, postura defensiva |
| `&fmc-xp` | `#10B981` | Barra de experiencia, estado online, chase activo, confirmaciones |

---

## 3. Mapa Ergonómico de Pantalla (Diseño Cómodo para Pulgares)

```text
+----------------------------------------------------------------------------------+
| [Tarjeta Hero: Matk · LV 450]                  [Atajos fijados] [+] | [MENÚ][APP]|
| [==== HP 1850/1850 ====]                                                         |
| [==== MP  940/940  ====]                                                         |
| [-- XP 64% · Cap · Soul --]                                                      |
|                                                                       [ ATTACK ] |
|                                                                       [ FOLLOW ] |
|                      MAPA DEL MUNDO 100% PANTALLA COMPLETA            [  LOOK  ] |
|                      (Tocar = caminar/interactuar limpio)             [  USE   ] |
|                                                                                  |
|   (  ^  )                                                                        |
|  ( < o > )    [Barra rápida de Pociones / Spells (opcional)]  [ATK][CHS][MNT][💬]|
|   (  v  )                                                                        |
+----------------------------------------------------------------------------------+
```

- **Cuando abres un panel (`Skills`, `Inventario`, `Battle`, `VIP`, `Mochilas`):**
  - Se desliza un **cajón derecho limpio** (`196–220 px` lógicos) en Obsidiana & Oro con cabecera clara y botón grande **`Cerrar`** para volver al 100% de mapa en 1 toque.
- **Cuando abres una ventana grande (`Store`, `Cyclopedia`, `Forge`, `Wheel`, `Options`, `Prey`, `Market`):**
  - Se abre centrada, redimensionada automáticamente a los márgenes seguros del teléfono (respetando notch/bordes redondeados) con scroll táctil fluido y botones cómodos.
- **Cuando abres `Chat`:**
  - Panel inferior translúcido compacto (máx. 26% de altura) con pestañas táctiles grandes y entrada rápida que no tapa tu personaje.

---

## 4. Arquitectura Técnica (App ↔ Motor ↔ VPS Linux)

```mermaid
flowchart LR
    APP["FentebraMasterApp (rama test)\nLogin + Personajes + Descarga Recursos"]
    LOGIN["HTTPS POST /login.php\nObtiene sessionKey + worldHost:port"]
    GAME["FentebraGameActivity (:game, singleTop)\nSplash Fentebra -> Motor OpenGL ES 3"]
    OTC["FentebraOTC (rama main)\nclient_session headless -> g_game.loginWorld()"]
    UI["Módulos Rediseñados en OTUI/Lua\n(Modo Móvil limpio sin tocar PC)"]

    APP --> LOGIN
    LOGIN --> GAME
    GAME --> OTC
    OTC --> UI
```

### Puntos técnicos clave ya verificados en la auditoría
1. **Conexión directa sin `EnterGame` ni `CharacterList`:**
   - `FentebraMasterApp` autentica contra `https://fentebra-global.com/login.php` (mostrando cualquier error con UI nativa de tu app antes de abrir OpenGL) y pasa `{ account, password, sessionKey, worldName, worldHost, worldPort, characterName }` a `FentebraGameActivity`.
   - Un módulo headless mínimo (`client_session`, **sin `.otui`**) llama directamente a `g_game.loginWorld(...)` al arrancar y conecta el shim para los 6 módulos que consultaban `EnterGame`/`CharacterList` (`client`, `client_options`, `client_topmenu`, `game_interface`, `game_playerdeath`, `updater`).
   - Al desconectarse o salir al panel, se notifica a `FentebraMasterApp` y se libera limpiamente el proceso `:game` (cero pantallas negras en reingresos).
2. **Estabilidad C++ Android 16 (en `FentebraOTC` `main`):**
   - Conservar y commitear los 5 fixes críticos validados: `bitmapfont.cpp` (bounds), `unixplatform.cpp` (`getMacAddresses`), `protocolhttp.cpp` (`stream_truncated`), `resourcemanager.cpp` (case-insensitive en Linux/Android) y `androidwindow.cpp` (`m_onResize` en cambios de ventana/densidad).
3. **Coexistencia limpia PC vs Móvil:**
   - Cargar la capa móvil cuando `g_platform.isMobile()` sea verdadero (estilos en `data/styles/mobile/` y layouts móviles dedicados) para mantener el cliente de PC intacto si lo sigues usando en Windows.

---

## 5. Hoja de Ruta Detallada por Fases

> En **cada módulo** de las Fases 2 a 5 seguiremos estrictamente el ciclo:  
> **1) Auditoría del módulo → 2) Propuesta de diseño móvil en OTUI/Lua → 3) Tu aprobación → 4) Implementación → 5) Prueba en VPS/APK.**

---

### FASE 1 — Cimientos: Integración Limpia + Sistema de Diseño Base + Entrada Directa
**Objetivo:** Abrir el juego desde tu app y caer directo al mapa en pantalla completa con un sistema de componentes OTUI 100% por código, sin `EnterGame` ni `CharacterList`.

1. **Integración limpia en `FentebraMasterApp` (rama `test`):**
   - `FentebraGameActivity` (`singleTop`, proceso `:game`, transición suave `fade`, splash nativo Fentebra, limpieza garantizada al salir).
   - Descarga en streaming de `fentebra_game_data.zip` + soporte de **parche ligero de módulos** (`fentebra_mobile_ui.zip`, ~200 KB) para iterar rápido cada fase sin volver a descargar 524 MB.
   - `AndroidManager` con densidad adaptativa (`Compacta / Normal / Grande` en vivo) y teclado virtual limpio.
2. **Estabilidad C++ en `FentebraOTC` (`main`):**
   - Consolidar los 5 fixes de Android 16 y verificar compilación limpia de `libotclient.so` en el VPS.
3. **Librería Base Declarativa (`data/styles/mobile/`):**
   - `00-fentebra-tokens.otui` (colores, fuentes, espaciados).
   - `10-fentebra-core.otui` (`FmcWindow`, `FmcCard`, `FmcPanel`, `FmcButton`, `FmcGoldButton`, `FmcInput`, `FmcTab`, `FmcProgressBar`, `FmcScrollBar`, `FmcSlot`, `FmcBadge`) — **100% por código, cero PNGs decorativos**.
4. **Entrada directa headless (`client_session`):**
   - Reemplazar `client_entergame`, `client_background` y `client_bottommenu` en modo móvil por conexión directa a `g_game.loginWorld(...)` + aviso limpio de error/desconexión a la app.

**Hito verificable 1:** Tocar `JUGAR` en tu app → splash Fentebra → apareces directamente en el mundo con tu personaje, cero pantallas viejas de login/personajes, salida y reingreso perfectos.

---

### FASE 2 — Núcleo Jugable y Ergonomía Móvil (Los 6 Hubs + Controles)
**Objetivo:** Que caminar, atacar, chatear y abrir cualquier módulo en tu teléfono sea igual de cómodo que un MMORPG móvil moderno.

| # | Módulo | Rediseño cómodo para móvil (100% OTUI/Lua) |
|---|---|---|
| 2.1 | `game_interface` | Mapa 100% pantalla completa, cajón derecho inteligente (oculto si está vacío), área inferior colapsable, preservando `getMapPanel`/`getRightPanel`/etc. para los 39 módulos dependientes. |
| 2.2 | `game_healthinfo` + `game_healthcircle` | Tarjeta Hero arriba izquierda (Nombre, Nivel, barras HP/MP/XP reales, Cap, Soul, iconos de condiciones/buffs) + arco opcional alrededor del personaje. |
| 2.3 | `game_joystick` | D-Pad táctil vectorial de 8 direcciones (ON/OFF persistente), zona muerta cómoda y paso continuo sin lag. |
| 2.4 | `game_shortcuts` | 4 botones táctiles apilados verticalmente a la derecha (**`ATTACK` / `FOLLOW` / `LOOK` / `USE`**) con estado activo visible y ocultamiento automático al abrir cajón derecho. |
| 2.5 | `game_mainpanel` + `client_topmenu` | Barra superior derecha limpia: **`[Atajos fijados] [+] | [MENÚ] [PANEL]`**. El botón **`+`** permite fijar/quitar cualquiera de los 25+ shortcuts reales de PC + Store + Helper + Opciones; **`MENÚ`** abre la cuadrícula completa por categorías con todos los callbacks reales funcionando. |
| 2.6 | `game_console` + `game_textmessage` | Chat colapsable compacto con pestañas táctiles, botón de teclado directo y alertas en pantalla con tipografía legible y fondo oscuro limpio. |

**Hito verificable 2:** Jugar, caminar, atacar, usar objetos, chatear, fijar tus atajos favoritos con `+` y abrir cualquier módulo desde `MENÚ` con total comodidad.

---

### FASE 3 — Supervivencia, Combate Diario y Loot
**Objetivo:** Rediseñar las ventanas que usas el 90% del tiempo mientras cazas.

| # | Módulo | Mejora UX móvil |
|---|---|---|
| 3.1 | `game_inventory` + `game_containers` | Slots más cómodos al tacto (40×40 lógicos), bordes Obsidiana/Oro, soporte claro de equipar/abrir mochilas, indicador de Cap/Soul y botón rápido de cerrar/subir carpeta. |
| 3.2 | `game_battle` | Filas táctiles amplias (altura cómoda para el dedo), filtros rápidos (Monstruos / Jugadores / NPCs / Skulls), barra de HP nítida y selección de objetivo en 1 toque. |
| 3.3 | `game_skills` | Tarjeta limpia con Nivel, Magic, Fist/Club/Sword/Axe/Distance/Shielding/Fishing, barras de progreso reales y stats de ataque/defensa/leeches/crit sin texto amontonado. |
| 3.4 | `game_actionbar` + `game_cooldown` | Barra de hotkeys táctiles para pociones, runas y hechizos (tamaño cómodo de pulgar, cooldown visual claro, modo bloqueo para no arrastrar por error en combate). |
| 3.5 | `game_minimap` | Minimapa compacto en cajón o expandible a pantalla casi completa con botones grandes de piso (`+ / -`), zoom y marcadores. |
| 3.6 | `game_playerdeath` + `game_creatureinformation` + `game_itemtooltip` | Modal de muerte Fentebra (Reconectar / Volver al Panel), barras de vida sobre criaturas limpias y tooltips legibles adaptados al toque. |

**Hito verificable 3:** Cazar cómodamente con mochila, battle, skills, pociones/runas en action bar y minimapa 100% en estilo Fentebra Master.

---

### FASE 4 — Sistemas Principales de Tibia 15.30
**Objetivo:** Rehacer las ventanas grandes de gestión, economía y progresión con diseño de tarjetas y pestañas claras para móvil.

- `game_store` (catálogo en tarjetas Obsidiana & Oro, saldo de Tibia Coins real, confirmación clara de compra).
- `game_helper` (pestañas táctiles claras para healing/attack/profile/runes conservando toda su lógica JSON).
- `client_options` (ajustes organizados en tarjetas táctiles: Gráficos, Controles Móviles, Interfaz/Escala, Audio, Hotkeys).
- `game_spelllist` (buscador cómodo, filtro por vocación/grupo y cooldowns reales).
- `game_questlog` (lista + detalle legibles sin cortes).
- `game_viplist` + `game_party` (estados online/offline esmeralda/gris y botones grandes).
- `game_outfit` (selector de outfits, monturas, colores y addons cómodo en horizontal).
- `game_prey` (tarjetas de slots de Prey con barras de tiempo y bonus reales).
- `game_quickloot` + `game_stash` + `game_market` + `game_playertrade` + `game_offlinetraining`.

---

### FASE 5 — Sistemas Avanzados / End-Game y Utilidades
**Objetivo:** Completar el 100% restante de módulos activos sin dejar una sola ventana con estética vieja.

- **Progresión y Bosses:** `game_cyclopedia` (Character / Bestiary / Bosstiary / Map / Items), `game_exaltationforge`, `game_wheel`, `game_soulpit`, `game_bossdifficulty`, `game_blessing`.
- **Trackers y Analizadores:** `game_analysers`, `game_imbuementtracker`, `game_unjustifiedpoints`.
- **Recompensas y Comunidad:** `game_rewardwall`, `game_taskboard`, `game_highscore`, `game_banners`, `game_customisepodium`.
- **Diálogos y Sistema:** `game_npcmodal`, `game_modaldialog`, `game_textwindow`, `game_tutorial`, `game_bugreport`, `game_ruleviolation`, `game_screenshot`, `client_locales`, `client_terminal`.

---

### FASE 6 — Pulido Final, Rendimiento y Compilación de Producción en VPS Linux
1. **Auditoría de rutas case-sensitive:** script automático que verifica 0 referencias rotas por mayúsculas/minúsculas en `modules/` y `data/`.
2. **Optimización móvil:** FPS estable, uso de RAM controlado, reconexión limpia, rotación y cortes de pantalla (`DisplayCutout`) verificados.
3. **Empaquetado final en VPS Linux:** generación del `fentebra_game_data.zip` limpio + `FentebraMaster.apk` firmado (V1/V2/V3) y pruebas completas en dispositivo real.

---

## 6. Reglas de Verificación en Cada Entrega

Antes de dar por cerrado cualquier módulo rediseñado:
- [ ] **100% datos reales** del protocolo 15.30 (sin valores simulados).
- [ ] **0 imágenes decorativas viejas** en el módulo (solo propiedades `.otui` + sprites funcionales).
- [ ] **Contratos entre módulos intactos** (sin errores Lua en `client.log`).
- [ ] **Ergonomía móvil validada** (botones alcanzables, texto legible, cero recortes).
- [ ] **Rutas en minúsculas/exactas verificadas** para Linux/Android.
- [ ] **Probado en APK compilado en el VPS Linux.**

---

*Cuando revises este plan y estés listo, dime si ajustamos algún detalle o si arrancamos directamente con la auditoría del primer bloque de la **Fase 1**.*
