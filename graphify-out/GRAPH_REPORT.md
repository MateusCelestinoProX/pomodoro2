# Graph Report - pomodoro-xxx-minimal  (2026-09-12)

## Corpus Check
- 6 files · ~557,400 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 117 nodes · 278 edges · 11 communities (10 shown, 1 thin omitted)
- Extraction: 95% EXTRACTED · 5% INFERRED · 0% AMBIGUOUS · INFERRED: 13 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- renderFullAnalytics
- setMode
- setupEventListeners
- package.json
- webgl-backgrounds.js
- serve.js
- applyChromaTheme
- initBackgroundSystem
- initCloudSync
- recordSessionHistory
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
  app.js → app.js  _Bridges community 1 → community 2_
- `setupEventListeners()` --indirect_call--> `resetCurrentTimer()`  [INFERRED]
  app.js → app.js  _Bridges community 10 → community 2_
- `initTimer()` --calls--> `initBackgroundSystem()`  [EXTRACTED]
  app.js → app.js  _Bridges community 7 → community 10_
- `setMode()` --calls--> `applyModeChromaAccent()`  [EXTRACTED]
  app.js → app.js  _Bridges community 6 → community 1_
- `setChromaPreset()` --calls--> `showToast()`  [EXTRACTED]
  app.js → app.js  _Bridges community 6 → community 7_

## Import Cycles
- None detected.

## Communities (11 total, 1 thin omitted)

### Community 0 - "renderFullAnalytics"
Cohesion: 0.25
Nodes (8): calculateKPIs(), renderFocusBreakRatio(), renderFullAnalytics(), renderHeatmapGrid(), renderProductiveHoursGrid(), renderResumoCards(), renderSvgTrendChart(), renderTaskBreakdown()

### Community 1 - "setMode"
Cohesion: 0.27
Nodes (13): AudioSynthesizer, broadcastActiveSession(), handlePhaseCompletion(), pauseTimer(), setMode(), skipPhase(), startTimer(), stopTimer() (+5 more)

### Community 2 - "setupEventListeners"
Cohesion: 0.53
Nodes (6): closeAllModals(), openModal(), renderCronogramaTimeline(), saveSettingsFromUI(), setDockActive(), setupEventListeners()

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

### Community 8 - "initCloudSync"
Cohesion: 0.67
Nodes (3): initCloudSync(), pullCloudHistory(), updateSyncIndicator()

### Community 10 - "app.js"
Cohesion: 0.23
Nodes (12): AppState, CHROMA_PRESETS, getModeLabel(), initTimer(), loadStoredHistory(), loadStoredSettings(), resetCurrentTimer(), soundEngine (+4 more)

## Knowledge Gaps
- **17 isolated node(s):** `SUPABASE_CONFIG`, `VAST_WALLPAPERS_DB`, `CHROMA_PRESETS`, `AppState`, `soundEngine` (+12 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 22 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **1 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `AudioSynthesizer` connect `setMode` to `app.js`?**
  _High betweenness centrality (0.014) - this node is a cross-community bridge._
- **Why does `setupEventListeners()` connect `setupEventListeners` to `renderFullAnalytics`, `setMode`, `initBackgroundSystem`, `initCloudSync`, `app.js`?**
  _High betweenness centrality (0.008) - this node is a cross-community bridge._
- **Are the 5 inferred relationships involving `setupEventListeners()` (e.g. with `resetCurrentTimer()` and `saveSettingsFromUI()`) actually correct?**
  _`setupEventListeners()` has 5 INFERRED edges - model-reasoned connections that need verification._
- **What connects `SUPABASE_CONFIG`, `VAST_WALLPAPERS_DB`, `CHROMA_PRESETS` to the rest of the system?**
  _17 weakly-connected nodes found - possible documentation gaps or missing edges._