# Graph Report - pomodoro-xxx-minimal  (2026-09-12)

## Corpus Check
- 4 files · ~555,296 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 101 nodes · 232 edges · 12 communities (10 shown, 2 thin omitted)
- Extraction: 94% EXTRACTED · 6% INFERRED · 0% AMBIGUOUS · INFERRED: 13 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- renderFullAnalytics
- setMode
- setupEventListeners
- package.json
- Renderer
- serve.js
- webgl-backgrounds.js
- initBackgroundSystem
- resize
- app.js
- initStrands
- initBalatro

## God Nodes (most connected - your core abstractions)
1. `setupEventListeners()` - 17 edges
2. `Renderer` - 15 edges
3. `renderFullAnalytics()` - 13 edges
4. `setMode()` - 11 edges
5. `initTimer()` - 10 edges
6. `triggerBreakSession()` - 10 edges
7. `initBackgroundSystem()` - 9 edges
8. `selectBackgroundCategory()` - 9 edges
9. `handlePhaseCompletion()` - 9 edges
10. `showToast()` - 9 edges

## Surprising Connections (you probably didn't know these)
- `setupEventListeners()` --indirect_call--> `togglePlayPause()`  [INFERRED]
  app.js → app.js  _Bridges community 1 → community 2_
- `setupEventListeners()` --indirect_call--> `resetCurrentTimer()`  [INFERRED]
  app.js → app.js  _Bridges community 10 → community 2_
- `initStrands()` --indirect_call--> `resize()`  [INFERRED]
  assets/js/webgl-backgrounds.js → assets/js/webgl-backgrounds.js  _Bridges community 11 → community 9_
- `initTimer()` --calls--> `initBackgroundSystem()`  [EXTRACTED]
  app.js → app.js  _Bridges community 7 → community 10_
- `initTimer()` --calls--> `initCloudSync()`  [EXTRACTED]
  app.js → app.js  _Bridges community 10 → community 0_

## Import Cycles
- None detected.

## Communities (12 total, 2 thin omitted)

### Community 0 - "renderFullAnalytics"
Cohesion: 0.25
Nodes (9): calculateKPIs(), initCloudSync(), pullCloudHistory(), renderFocusBreakRatio(), renderFullAnalytics(), renderHeatmapGrid(), renderProductiveHoursGrid(), renderTaskBreakdown() (+1 more)

### Community 1 - "setMode"
Cohesion: 0.27
Nodes (13): AudioSynthesizer, broadcastActiveSession(), handlePhaseCompletion(), pauseTimer(), setMode(), skipPhase(), startTimer(), stopTimer() (+5 more)

### Community 2 - "setupEventListeners"
Cohesion: 0.36
Nodes (8): closeAllModals(), openModal(), renderCronogramaTimeline(), renderResumoCards(), renderSvgTrendChart(), saveSettingsFromUI(), setDockActive(), setupEventListeners()

### Community 3 - "package.json"
Cohesion: 0.29
Nodes (6): description, main, name, scripts, start, version

### Community 4 - "Renderer"
Cohesion: 0.39
Nodes (7): hexToRgbArr(), initAcidSquares(), initLightTunnel(), initMoltenMetal(), initTopography(), initWebThreads(), Renderer

### Community 5 - "serve.js"
Cohesion: 0.22
Nodes (10): DATA_DIR, fs, HISTORY_FILE, http, MIME_TYPES, path, readJsonFile(), server (+2 more)

### Community 6 - "webgl-backgrounds.js"
Cohesion: 0.48
Nodes (6): hexToRgb(), initFerrofluid(), initSideRays(), initSoftAurora(), originToFlip(), prepFerroColors()

### Community 7 - "initBackgroundSystem"
Cohesion: 0.44
Nodes (10): applyBackground(), applyBackgroundEffects(), getCategoryDisplayName(), getCategoryPool(), initBackgroundSystem(), renderBgGallery(), restartDynamicBgTimer(), saveBgSettings() (+2 more)

### Community 9 - "resize"
Cohesion: 0.40
Nodes (4): initDarkVeil(), initDither(), resize(), initPlasmaWave()

### Community 10 - "app.js"
Cohesion: 0.22
Nodes (13): AppState, getModeLabel(), initTimer(), loadStoredHistory(), loadStoredSettings(), recordSessionHistory(), resetCurrentTimer(), soundEngine (+5 more)

## Knowledge Gaps
- **16 isolated node(s):** `SUPABASE_CONFIG`, `VAST_WALLPAPERS_DB`, `AppState`, `soundEngine`, `name` (+11 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 21 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **2 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Renderer` connect `Renderer` to `resize`, `initStrands`, `initBalatro`, `webgl-backgrounds.js`?**
  _High betweenness centrality (0.015) - this node is a cross-community bridge._
- **Why does `AudioSynthesizer` connect `setMode` to `app.js`?**
  _High betweenness centrality (0.014) - this node is a cross-community bridge._
- **Why does `setupEventListeners()` connect `setupEventListeners` to `renderFullAnalytics`, `setMode`, `app.js`, `initBackgroundSystem`?**
  _High betweenness centrality (0.011) - this node is a cross-community bridge._
- **Are the 5 inferred relationships involving `setupEventListeners()` (e.g. with `resetCurrentTimer()` and `saveSettingsFromUI()`) actually correct?**
  _`setupEventListeners()` has 5 INFERRED edges - model-reasoned connections that need verification._
- **What connects `SUPABASE_CONFIG`, `VAST_WALLPAPERS_DB`, `AppState` to the rest of the system?**
  _16 weakly-connected nodes found - possible documentation gaps or missing edges._