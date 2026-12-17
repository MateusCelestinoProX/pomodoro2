# Graph Report - pomodoro2  (2026-12-17)

## Corpus Check
- 7 files · ~558,130 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 132 nodes · 292 edges · 8 communities
- Extraction: 96% EXTRACTED · 4% INFERRED · 0% AMBIGUOUS · INFERRED: 13 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `24a41ee7`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- 🌟 Destaques & Funcionalidades
- setMode
- package.json
- webgl-backgrounds.js
- serve.js
- applyChromaTheme
- initBackgroundSystem
- app.js

## God Nodes (most connected - your core abstractions)
1. `setupEventListeners()` - 17 edges
2. `Renderer` - 15 edges
3. `renderFullAnalytics()` - 13 edges
4. `applyChromaTheme()` - 12 edges
5. `setMode()` - 12 edges
6. `showToast()` - 12 edges
7. `initTimer()` - 11 edges
8. `triggerBreakSession()` - 10 edges
9. `initBackgroundSystem()` - 9 edges
10. `selectBackgroundCategory()` - 9 edges

## Surprising Connections (you probably didn't know these)
- `setupEventListeners()` --indirect_call--> `togglePlayPause()`  [INFERRED]
  app.js → app.js  _Bridges community 1 → community 10_
- `initTimer()` --calls--> `initBackgroundSystem()`  [EXTRACTED]
  app.js → app.js  _Bridges community 7 → community 10_
- `setMode()` --calls--> `applyModeChromaAccent()`  [EXTRACTED]
  app.js → app.js  _Bridges community 6 → community 1_
- `setChromaPreset()` --calls--> `showToast()`  [EXTRACTED]
  app.js → app.js  _Bridges community 6 → community 7_
- `initTimer()` --calls--> `initChromaSystem()`  [EXTRACTED]
  app.js → app.js  _Bridges community 6 → community 10_

## Import Cycles
- None detected.

## Communities (8 total, 0 thin omitted)

### Community 0 - "🌟 Destaques & Funcionalidades"
Cohesion: 0.13
Nodes (14): 1. 🩸 Design System & Central Cromática, 2. 🌀 Fundos Dinâmicos & WebGL OGL Shaders, 3. ☕ Botão Break & Métricas Reais, 4. 📊 Dashboard Fullscreen de Vidro Claro, 5. ☁️ Sincronização Supabase Cloud & Local, 6. 📱 Otimização Mobile Web, 🚀 Como Executar Localmente, 🌟 Destaques & Funcionalidades (+6 more)

### Community 1 - "setMode"
Cohesion: 0.19
Nodes (18): AudioSynthesizer, broadcastActiveSession(), getModeLabel(), handlePhaseCompletion(), pauseTimer(), recordSessionHistory(), resetCurrentTimer(), setMode() (+10 more)

### Community 3 - "package.json"
Cohesion: 0.29
Nodes (6): description, main, name, scripts, start, version

### Community 4 - "webgl-backgrounds.js"
Cohesion: 0.17
Nodes (21): buildStrandsPalette(), hexToRgb(), hexToRgbArr(), hexToVec4Arr(), initAcidSquares(), initBalatro(), initDarkVeil(), initDither() (+13 more)

### Community 5 - "serve.js"
Cohesion: 0.22
Nodes (10): DATA_DIR, fs, HISTORY_FILE, http, MIME_TYPES, path, readJsonFile(), server (+2 more)

### Community 6 - "applyChromaTheme"
Cohesion: 0.23
Nodes (15): applyChromaTheme(), applyModeChromaAccent(), darkenHex(), hexToRgb(), initChromaSystem(), loadStoredChromaSettings(), renderChromaPresetsGrid(), resetChromaToDefault() (+7 more)

### Community 7 - "initBackgroundSystem"
Cohesion: 0.44
Nodes (10): applyBackground(), applyBackgroundEffects(), getCategoryDisplayName(), getCategoryPool(), initBackgroundSystem(), renderBgGallery(), restartDynamicBgTimer(), saveBgSettings() (+2 more)

### Community 10 - "app.js"
Cohesion: 0.16
Nodes (26): AppState, calculateKPIs(), CHROMA_PRESETS, closeAllModals(), initCloudSync(), initTimer(), loadStoredHistory(), loadStoredSettings() (+18 more)

## Knowledge Gaps
- **28 isolated node(s):** `SUPABASE_CONFIG`, `VAST_WALLPAPERS_DB`, `CHROMA_PRESETS`, `AppState`, `soundEngine` (+23 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 34 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `AudioSynthesizer` connect `setMode` to `app.js`?**
  _High betweenness centrality (0.011) - this node is a cross-community bridge._
- **Are the 5 inferred relationships involving `setupEventListeners()` (e.g. with `resetCurrentTimer()` and `saveSettingsFromUI()`) actually correct?**
  _`setupEventListeners()` has 5 INFERRED edges - model-reasoned connections that need verification._
- **What connects `SUPABASE_CONFIG`, `VAST_WALLPAPERS_DB`, `CHROMA_PRESETS` to the rest of the system?**
  _28 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `🌟 Destaques & Funcionalidades` be split into smaller, more focused modules?**
  _Cohesion score 0.13333333333333333 - nodes in this community are weakly interconnected._