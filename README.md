<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>1:1 Full-Scale 900 mm G135 Model Rocket — 3D CAD &amp; Mechanism Demonstrator</title>

  <!-- Tailwind CSS & Engineering Typography -->
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;600;700&display=swap" rel="stylesheet" />

  <!-- Three.js r128 + OrbitControls (CDN) -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/controls/OrbitControls.js"></script>

  <style>
    * {
      box-sizing: border-box;
    }

    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      background: radial-gradient(circle at 50% 42%, #132542 0%, #091324 58%, #040811 100%);
      overflow: hidden;
      user-select: none;
      -webkit-user-select: none;
      touch-action: none;
    }

    .font-mono-tech {
      font-family: 'JetBrains Mono', monospace;
    }

    .cad-vignette {
      background: radial-gradient(circle at center, transparent 56%, rgba(2, 6, 16, 0.58) 100%);
    }

    /* Precision CAD Range Sliders */
    input[type="range"] {
      -webkit-appearance: none;
      appearance: none;
      background: transparent;
      cursor: pointer;
    }
    input[type="range"]::-webkit-slider-runnable-track {
      height: 6px;
      border-radius: 9999px;
      background: rgba(148, 163, 184, 0.24);
      border: 1px solid rgba(56, 189, 248, 0.22);
    }
    input[type="range"]::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      width: 17px;
      height: 17px;
      border-radius: 9999px;
      background: #38bdf8;
      border: 2px solid #09111f;
      box-shadow: 0 0 12px rgba(56, 189, 248, 0.72);
      margin-top: -6.5px;
      transition: transform 0.14s ease;
    }
    input[type="range"]::-webkit-slider-thumb:hover {
      transform: scale(1.16);
    }

    input[type="range"].sim-slider::-webkit-slider-thumb {
      background: #f97316;
      box-shadow: 0 0 12px rgba(249, 115, 22, 0.78);
    }

    /* Slim Dark Engineering Scrollbar */
    .cad-scroll::-webkit-scrollbar {
      width: 5px;
    }
    .cad-scroll::-webkit-scrollbar-track {
      background: transparent;
    }
    .cad-scroll::-webkit-scrollbar-thumb {
      background: rgba(148, 163, 184, 0.28);
      border-radius: 9999px;
    }
    .cad-scroll::-webkit-scrollbar-thumb:hover {
      background: rgba(56, 189, 248, 0.52);
    }

    .overlay-el {
      will-change: transform, opacity;
      transition: opacity 0.15s ease;
    }
  </style>
</head>

<body class="text-slate-100 antialiased">
  <!-- Full-Screen 3D WebGL Viewport -->
  <div id="viewport" class="fixed inset-0 w-full h-full cursor-grab active:cursor-grabbing"></div>
  <div class="fixed inset-0 pointer-events-none cad-vignette z-[4]"></div>

  <!-- Projected 2D Callout Layer + SVG Leader Lines + CG/CP Stability Overlay -->
  <svg id="leader-svg" class="fixed inset-0 w-full h-full pointer-events-none z-10"></svg>
  <div id="labels-layer" class="fixed inset-0 pointer-events-none overflow-hidden z-10"></div>

  <!-- Top-Center Compact Engineering Title Header -->
  <header class="fixed top-3 left-1/2 -translate-x-1/2 z-20 pointer-events-none max-w-[calc(100vw-7.5rem)]">
    <div class="pointer-events-auto flex items-center gap-3 px-3.5 py-2 rounded-2xl bg-slate-950/88 backdrop-blur-md border border-sky-500/30 shadow-2xl">
      <div class="w-8 h-8 rounded-xl bg-sky-500/15 border border-sky-400/35 flex items-center justify-center shrink-0">
        <svg class="w-4 h-4 text-sky-400" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
          <path stroke-linecap="round" stroke-linejoin="round" d="M12 2.5L15 8v8l3 3.5H6L9 16V8l3-5.5z" />
          <path stroke-linecap="round" stroke-linejoin="round" d="M12 9v7" />
        </svg>
      </div>
      <div class="min-w-0">
        <div class="flex items-center gap-2">
          <h1 class="text-xs sm:text-sm font-bold tracking-tight text-white truncate">900 mm G135 High-Power Rocket CAD</h1>
          <span class="hidden sm:inline-block font-mono-tech text-[10px] font-semibold uppercase px-2 py-0.5 rounded-full bg-emerald-500/20 text-emerald-300 border border-emerald-400/35 shrink-0">
            1:1 MM SCALE
          </span>
        </div>
        <p class="font-mono-tech text-[10px] text-slate-400 truncate">
          Ø57.0 OD × 900.0 mm | SPAN Ø197.0 mm | G135 29×252 mm | 1.76 CAL STABLE
        </p>
      </div>
    </div>
  </header>

  <!-- Left Panel Toggle Button -->
  <button id="left-toggle-btn" aria-label="Toggle Left Controls Panel"
    class="fixed top-3 left-3 z-30 p-2.5 rounded-2xl bg-slate-950/88 hover:bg-slate-800 backdrop-blur-md border border-sky-500/35 text-slate-100 shadow-xl transition active:scale-95">
    <svg id="left-toggle-icon" class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
      <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
    </svg>
  </button>

  <!-- Right Panel Toggle Button -->
  <button id="right-toggle-btn" aria-label="Toggle Right Inspector & BOM Panel"
    class="fixed top-3 right-3 z-30 p-2.5 rounded-2xl bg-slate-950/88 hover:bg-slate-800 backdrop-blur-md border border-sky-500/35 text-slate-100 shadow-xl transition active:scale-95">
    <svg id="right-toggle-icon" class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
      <path stroke-linecap="round" stroke-linejoin="round" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2" />
    </svg>
  </button>

  <!-- LEFT COLLAPSIBLE CONTROL PANEL: View Modes, Explode, Flight Sim, Toggles, Presets -->
  <aside id="left-panel"
    class="fixed top-16 left-3 z-20 w-[calc(100vw-1.5rem)] sm:w-[20.5rem] max-h-[calc(100vh-5rem)] flex flex-col rounded-2xl bg-slate-950/88 backdrop-blur-xl border border-slate-700/70 shadow-2xl overflow-hidden transition-all duration-300 origin-top-left">
    <div class="p-3.5 space-y-3 overflow-y-auto cad-scroll">

      <!-- 1. View Mode Selector -->
      <div class="space-y-1.5">
        <div class="flex items-center justify-between">
          <span class="text-[10px] font-semibold uppercase tracking-wider text-sky-400">Section &amp; View Mode</span>
          <span class="font-mono-tech text-[10px] text-slate-400">900.0 mm</span>
        </div>
        <div class="grid grid-cols-3 gap-1 p-1 rounded-xl bg-slate-900/90 border border-slate-700/60">
          <button data-view="cutaway" class="view-btn py-1.5 px-1.5 rounded-lg text-[11px] font-semibold bg-sky-500/25 text-sky-200 border border-sky-400/45 transition">
            Cutaway
          </button>
          <button data-view="solid" class="view-btn py-1.5 px-1.5 rounded-lg text-[11px] font-semibold text-slate-400 hover:text-white border border-transparent transition">
            Solid Ext.
          </button>
          <button data-view="xray" class="view-btn py-1.5 px-1.5 rounded-lg text-[11px] font-semibold text-slate-400 hover:text-white border border-transparent transition">
            X-Ray
          </button>
        </div>
      </div>

      <!-- 2. Exploded Assembly Slider -->
      <div class="p-2.5 rounded-xl bg-slate-900/80 border border-slate-700/60 space-y-1.5">
        <div class="flex items-center justify-between">
          <span class="text-xs font-semibold text-slate-100">Exploded Assembly</span>
          <span id="explode-val" class="font-mono-tech text-xs font-bold text-sky-400">0%</span>
        </div>
        <input id="slider-explode" type="range" min="0" max="100" value="0" class="w-full" />
        <div class="flex justify-between text-[10px] font-mono-tech text-slate-500">
          <span>Assembled</span>
          <span>Nose ↑ | Fins ↗ | Motor ↓</span>
        </div>
      </div>

      <!-- 3. Live Flight & Parachute Mechanism Simulator -->
      <div class="p-3 rounded-xl bg-gradient-to-b from-slate-900/95 to-slate-900/75 border border-orange-500/35 space-y-2.5">
        <div class="flex items-center justify-between gap-2">
          <span class="text-[11px] font-bold uppercase tracking-wider text-orange-400 flex items-center gap-1.5">
            <span id="sim-pulse-dot" class="w-2 h-2 rounded-full bg-slate-500"></span>
            Flight &amp; Ejection Sim
          </span>
          <span id="sim-time-readout" class="font-mono-tech text-[10px] text-slate-300">T +0.00 s</span>
        </div>

        <!-- Live Stage Status Pill -->
        <div id="sim-stage-badge" class="px-2.5 py-1.5 rounded-lg bg-slate-950/90 border border-slate-700/70">
          <div id="sim-stage-title" class="text-[11px] font-bold text-sky-300">Ready on Launch Pad</div>
          <div id="sim-stage-desc" class="text-[10px] text-slate-400 leading-snug mt-0.5">Press Play or scrub timeline to demonstrate burn, delay, baffle &amp; chute deploy.</div>
        </div>

        <!-- Playback Buttons -->
        <div class="flex items-center gap-1.5">
          <button id="sim-play-btn"
            class="flex-1 py-1.5 px-3 rounded-lg bg-gradient-to-r from-orange-500 to-amber-500 hover:from-orange-400 hover:to-amber-400 active:scale-[0.98] text-slate-950 text-xs font-bold flex items-center justify-center gap-1.5 transition shadow-md shadow-orange-500/20">
            <svg id="sim-play-icon" class="w-3.5 h-3.5" fill="currentColor" viewBox="0 0 24 24">
              <path d="M8 5v14l11-7z" />
            </svg>
            <span id="sim-play-text">Play Mechanism</span>
          </button>
          <button id="sim-reset-btn" title="Reset Simulation"
            class="py-1.5 px-2.5 rounded-lg bg-slate-800 hover:bg-slate-700 border border-slate-600/60 text-xs font-semibold text-slate-200 transition">
            Reset
          </button>
        </div>

        <!-- Timeline Scrubber (0%–100%) -->
        <div class="space-y-1">
          <input id="slider-sim" type="range" min="0" max="1000" value="0" class="w-full sim-slider" />
          <div class="grid grid-cols-4 text-[9px] font-mono-tech text-slate-400 text-center">
            <span class="text-amber-300/90">1.Burn</span>
            <span class="text-orange-300/90">2.Delay</span>
            <span class="text-sky-300/90">3.Eject</span>
            <span class="text-emerald-300/90">4.Chute</span>
          </div>
        </div>
      </div>

      <!-- 4. Display Toggles -->
      <div class="space-y-1.5">
        <span class="text-[10px] font-semibold uppercase tracking-wider text-sky-400">Display Layers</span>
        <div class="grid grid-cols-2 gap-1.5">
          <label class="flex items-center justify-between gap-1.5 px-2.5 py-2 rounded-xl bg-slate-900/75 hover:bg-slate-800/80 border border-slate-700/60 cursor-pointer transition">
            <span class="text-[11px] font-medium text-slate-200 leading-tight">CG &amp; CP</span>
            <input id="toggle-cgcp" type="checkbox" checked class="w-4 h-4 accent-sky-500 rounded cursor-pointer" />
          </label>
          <label class="flex items-center justify-between gap-1.5 px-2.5 py-2 rounded-xl bg-slate-900/75 hover:bg-slate-800/80 border border-slate-700/60 cursor-pointer transition">
            <span class="text-[11px] font-medium text-slate-200 leading-tight">Callouts</span>
            <input id="toggle-callouts" type="checkbox" checked class="w-4 h-4 accent-sky-500 rounded cursor-pointer" />
          </label>
          <label class="flex items-center justify-between gap-1.5 px-2.5 py-2 rounded-xl bg-slate-900/75 hover:bg-slate-800/80 border border-slate-700/60 cursor-pointer transition">
            <span class="text-[11px] font-medium text-slate-200 leading-tight">Motor Cut</span>
            <input id="toggle-motor-cut" type="checkbox" checked class="w-4 h-4 accent-sky-500 rounded cursor-pointer" />
          </label>
          <label class="flex items-center justify-between gap-1.5 px-2.5 py-2 rounded-xl bg-slate-900/75 hover:bg-slate-800/80 border border-slate-700/60 cursor-pointer transition">
            <span class="text-[11px] font-medium text-slate-200 leading-tight">Grid/Ruler</span>
            <input id="toggle-grid" type="checkbox" checked class="w-4 h-4 accent-sky-500 rounded cursor-pointer" />
          </label>
        </div>
      </div>

      <!-- 5. Camera Presets -->
      <div class="space-y-1.5">
        <span class="text-[10px] font-semibold uppercase tracking-wider text-sky-400">Camera Presets</span>
        <div class="grid grid-cols-2 gap-1.5">
          <button data-cam="full" class="cam-btn col-span-2 py-1.5 px-2.5 rounded-xl text-xs font-medium bg-sky-500/25 text-sky-200 border border-sky-400/45 transition hover:bg-sky-500/35">
            Full Rocket (3/4 View)
          </button>
          <button data-cam="motor" class="cam-btn py-1.5 px-2 rounded-xl text-[11px] font-medium text-slate-300 hover:text-white bg-slate-900/70 hover:bg-slate-800 border border-slate-700/50 transition">
            Motor &amp; Fin Bay
          </button>
          <button data-cam="recovery" class="cam-btn py-1.5 px-2 rounded-xl text-[11px] font-medium text-slate-300 hover:text-white bg-slate-900/70 hover:bg-slate-800 border border-slate-700/50 transition">
            Recovery &amp; Nose
          </button>
          <button data-cam="top" class="cam-btn py-1.5 px-2 rounded-xl text-[11px] font-medium text-slate-300 hover:text-white bg-slate-900/70 hover:bg-slate-800 border border-slate-700/50 transition">
            Top / Fin Span
          </button>
          <button data-cam="side" class="cam-btn py-1.5 px-2 rounded-xl text-[11px] font-medium text-slate-300 hover:text-white bg-slate-900/70 hover:bg-slate-800 border border-slate-700/50 transition">
            Side Profile
          </button>
        </div>
      </div>

    </div>
  </aside>

  <!-- RIGHT COLLAPSIBLE INSPECTOR, BOM & STL EXPORT PANEL -->
  <aside id="right-panel"
    class="fixed top-16 right-3 z-20 w-[calc(100vw-1.5rem)] sm:w-[22rem] max-h-[calc(100vh-5rem)] flex flex-col rounded-2xl bg-slate-950/90 backdrop-blur-xl border border-slate-700/70 shadow-2xl overflow-hidden transition-all duration-300 origin-top-right">

    <!-- Panel Tabs -->
    <div class="grid grid-cols-2 gap-1 p-2 bg-slate-900/90 border-b border-slate-800 shrink-0">
      <button data-rtab="bom" class="rtab-btn py-1.5 px-2 rounded-xl text-xs font-semibold bg-sky-500/25 text-sky-200 border border-sky-400/45 transition">
        BOM &amp; Inspector
      </button>
      <button data-rtab="stl" class="rtab-btn py-1.5 px-2 rounded-xl text-xs font-semibold text-slate-400 hover:text-white border border-transparent transition">
        Export 3D STL
      </button>
    </div>

    <div class="p-3.5 space-y-3 overflow-y-auto cad-scroll">
      <!-- TAB 1: BILL OF MATERIALS & COMPONENT INSPECTOR -->
      <div id="rtab-bom" class="space-y-3">
        <!-- Stability & Mass Summary Card -->
        <div class="grid grid-cols-3 gap-1.5 p-2 rounded-xl bg-slate-900/85 border border-slate-700/60 text-center">
          <div>
            <div class="text-[9px] uppercase tracking-wider text-slate-400">Loaded Mass</div>
            <div class="font-mono-tech text-xs font-bold text-white">760 g</div>
          </div>
          <div class="border-x border-slate-700/60">
            <div class="text-[9px] uppercase tracking-wider text-slate-400">Stability</div>
            <div class="font-mono-tech text-xs font-bold text-emerald-300">1.76 Cal</div>
          </div>
          <div>
            <div class="text-[9px] uppercase tracking-wider text-slate-400">Fin Span</div>
            <div class="font-mono-tech text-xs font-bold text-sky-300">Ø197 mm</div>
          </div>
        </div>

        <!-- Selected Component Detailed Inspector Card -->
        <div id="inspector-card" class="p-3 rounded-xl bg-slate-900/95 border border-sky-400/50 space-y-2 hidden">
          <div class="flex items-start justify-between gap-2">
            <div class="flex items-center gap-2 min-w-0">
              <span id="insp-swatch" class="w-3 h-3 rounded-full ring-2 ring-white/30 shrink-0"></span>
              <div class="min-w-0">
                <h2 id="insp-name" class="text-xs font-bold text-white truncate">Component</h2>
                <p id="insp-material" class="text-[10px] text-sky-300 font-medium truncate">Material</p>
              </div>
            </div>
            <button id="insp-close-btn" class="p-1 rounded-lg text-slate-400 hover:text-white hover:bg-slate-800 transition" aria-label="Clear selection">
              <svg class="w-3.5 h-3.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
              </svg>
            </button>
          </div>
          <div class="grid grid-cols-2 gap-1.5">
            <div class="p-1.5 rounded-lg bg-slate-950/80 border border-slate-800">
              <div class="text-[9px] uppercase text-slate-400">Station / Span</div>
              <div id="insp-span" class="font-mono-tech text-[11px] font-semibold text-white">—</div>
            </div>
            <div class="p-1.5 rounded-lg bg-slate-950/80 border border-slate-800">
              <div class="text-[9px] uppercase text-slate-400">Est. Mass</div>
              <div id="insp-mass" class="font-mono-tech text-[11px] font-semibold text-emerald-300">—</div>
            </div>
            <div class="col-span-2 p-1.5 rounded-lg bg-slate-950/80 border border-slate-800">
              <div class="text-[9px] uppercase text-slate-400">Precision Dimensions</div>
              <div id="insp-dims" class="font-mono-tech text-[11px] font-semibold text-sky-200">—</div>
            </div>
          </div>
          <p id="insp-role" class="text-[11px] text-slate-300 leading-relaxed"></p>
          <button id="insp-focus-btn"
            class="w-full py-1.5 px-2.5 rounded-lg bg-sky-500/20 hover:bg-sky-500/30 border border-sky-400/45 text-[11px] font-semibold text-sky-200 transition">
            Zoom &amp; Focus Camera
          </button>
        </div>

        <!-- Bill of Materials Clickable List -->
        <div class="space-y-1.5">
          <div class="flex items-center justify-between">
            <span class="text-[10px] font-semibold uppercase tracking-wider text-sky-400">Bill of Materials (Click to Inspect)</span>
            <button id="clear-sel-btn" class="text-[10px] font-semibold text-sky-400 hover:text-sky-300 hidden">Clear</button>
          </div>
          <div id="bom-list" class="space-y-1">
            <!-- Dynamically populated -->
          </div>
        </div>
      </div>

      <!-- TAB 2: 3D-PRINTABLE BINARY STL EXPORTS -->
      <div id="rtab-stl" class="space-y-2.5 hidden">
        <div class="p-2.5 rounded-xl bg-sky-500/10 border border-sky-400/30 text-[11px] text-sky-200 leading-relaxed">
          Exports clean binary STL meshes in exact <span class="font-mono-tech font-semibold">1.0 mm</span> slicer units, automatically oriented flat on <span class="font-mono-tech font-semibold">Z = 0</span> with verified outward normals.
        </div>

        <button data-stl="noseCone"
          class="stl-export-btn w-full py-2.5 px-3 rounded-xl bg-gradient-to-r from-sky-500 to-blue-600 hover:from-sky-400 hover:to-blue-500 active:scale-[0.98] text-white text-xs font-semibold shadow-lg shadow-sky-500/20 flex items-center justify-between transition">
          <span class="flex items-center gap-2 text-left">
            <svg class="w-4 h-4 shrink-0" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
              <path stroke-linecap="round" stroke-linejoin="round" d="M4 16v2a2 2 0 002 2h12a2 2 0 002-2v-2M7 10l5 5m0 0l5-5m-5 5V3" />
            </svg>
            Detachable Nose Cone (1:1 STL)
          </span>
          <span class="font-mono-tech text-[10px] bg-white/15 px-1.5 py-0.5 rounded shrink-0">255 mm</span>
        </button>

        <button data-stl="centeringRings"
          class="stl-export-btn w-full py-2.5 px-3 rounded-xl bg-slate-900 hover:bg-slate-800 border border-slate-700/70 text-xs font-medium text-slate-100 flex items-center justify-between transition">
          <span class="flex items-center gap-2">
            <span class="w-2.5 h-2.5 rounded-full bg-amber-300 shrink-0"></span>
            Centering Rings Set ×3 (1:1 STL)
          </span>
          <span class="font-mono-tech text-[10px] text-slate-400">Ø53.8/31.6</span>
        </button>

        <button data-stl="baffle"
          class="stl-export-btn w-full py-2.5 px-3 rounded-xl bg-slate-900 hover:bg-slate-800 border border-slate-700/70 text-xs font-medium text-slate-100 flex items-center justify-between transition">
          <span class="flex items-center gap-2">
            <span class="w-2.5 h-2.5 rounded-full bg-slate-400 shrink-0"></span>
            Ejection Baffle Kit (1:1 STL)
          </span>
          <span class="font-mono-tech text-[10px] text-slate-400">Support-Free</span>
        </button>

        <button data-stl="cutawayDemo50"
          class="stl-export-btn w-full py-2.5 px-3 rounded-xl bg-slate-900 hover:bg-slate-800 border border-orange-500/40 text-xs font-semibold text-orange-200 flex items-center justify-between transition">
          <span class="flex items-center gap-2">
            <span class="w-2.5 h-2.5 rounded-full bg-orange-400 shrink-0"></span>
            50% Scale Cutaway Demo (STL)
          </span>
          <span class="font-mono-tech text-[10px] text-orange-300">450 mm Flat</span>
        </button>

        <div class="p-2.5 rounded-xl bg-slate-900/75 border border-slate-800 text-[10px] text-slate-400 space-y-1 leading-relaxed">
          <p><strong class="text-slate-200">Nose Cone Tip:</strong> Print upright in PLA+ or PETG (0.20 mm layers, 3 walls, 15% gyroid infill). Anchor M4 stainless eye-bolt through the 647 mm shoulder bulkhead.</p>
          <p><strong class="text-slate-200">Airframe &amp; Fins:</strong> Use spiral-wound Kraft body tube (Ø57 OD / Ø54 ID) and laser/hand-cut 4.0 mm balsa wood fins (TTW tabs epoxied to the Ø31.4 mm phenolic MMT).</p>
        </div>
      </div>
    </div>
  </aside>

  <!-- Bottom-Center Desktop Interaction Hint -->
  <div class="fixed bottom-3 left-1/2 -translate-x-1/2 z-10 hidden lg:flex items-center gap-3 px-3.5 py-1.5 rounded-full bg-slate-950/78 backdrop-blur-md border border-slate-700/50 text-[11px] text-slate-400 pointer-events-none">
    <span><strong class="text-slate-200">Drag</strong> Orbit</span>
    <span class="text-slate-600">•</span>
    <span><strong class="text-slate-200">Scroll</strong> Zoom</span>
    <span class="text-slate-600">•</span>
    <span><strong class="text-slate-200">Right-Drag</strong> Pan</span>
    <span class="text-slate-600">•</span>
    <span><strong class="text-slate-200">Click Any Part</strong> Inspect</span>
  </div>

  <!-- Non-Blocking Toast Notification (No alert/confirm) -->
  <div id="toast-box"
    class="fixed bottom-12 left-1/2 -translate-x-1/2 z-50 px-4 py-2.5 rounded-xl bg-slate-950/95 border border-sky-400/50 text-xs font-medium text-white shadow-2xl opacity-0 pointer-events-none transition-all duration-300 translate-y-2 flex items-center gap-2">
    <span class="w-2 h-2 rounded-full bg-emerald-400 shrink-0"></span>
    <span id="toast-msg">Ready</span>
  </div>

  <script>
    'use strict';

    // =========================================================================
    // 1. EXACT 1:1 FULL-SCALE DIMENSIONS (1 Three.js unit = 1.0 mm)
    //    Vertical Y-Axis: Y = 0.0 mm (Aft End) to Y = 900.0 mm (Nose Tip)
    //    Cutaway Plane: Front -Z half sliced away; +Z back half (θ ∈ [0, π]) kept
    //    Camera starts on -Z side looking at +Z cutaway face!
    // =========================================================================
    const SPEC = {
      totalHeight: 900.0,
      bodyLen: 700.0,
      bodyOD: 57.0,
      bodyR: 28.5,
      bodyID: 54.0,
      bodyIR: 27.0,

      noseL: 200.0,        // Y = 700 to 900 mm
      noseWall: 2.5,
      noseTipR: 1.5,       // 3.0 mm rounded tip diameter
      shoulderLen: 55.0,   // Y = 645 to 700 mm
      shoulderOD: 53.6,
      shoulderR: 26.8,
      bulkheadY: 647.0,

      finThick: 4.0,
      finRootY0: 15.0,
      finRootY1: 140.0,    // 125.0 mm root chord
      finSemiSpan: 70.0,   // r = 28.5 to 98.5 mm (Overall Span = 197.0 mm)
      finTipY0: 27.0,
      finTipY1: 75.0,      // 48.0 mm tip chord, 65.0 mm LE sweep
      finTabIR: 15.7,      // Locks flush onto MMT OD 31.4 mm
      finAnglesDeg: [30, 150, 270],

      mmtLen: 265.0,
      mmtOD: 31.4,
      mmtR: 15.7,
      mmtID: 29.4,
      mmtIR: 14.7,

      crOD: 53.8,
      crR: 26.9,
      crID: 31.6,
      crIR: 15.8,
      crThick: 4.0,
      crYs: [10.0, 140.0, 256.0],

      motorLen: 252.0,
      motorOD: 29.0,
      motorID: 25.0,
      baffleY0: 280.0,
      baffleY1: 335.0,
      baffleOD: 53.7,
      baffleR: 26.85,

      cgY: 308.6,          // 591.4 mm from nose tip (Loaded 760 g)
      cpY: 208.4,          // 691.6 mm from nose tip
      marginMM: 100.2,
      marginCal: 1.76
    };

    // =========================================================================
    // 2. PROCEDURAL CANVAS TEXTURES (No external images — zero CORS issues)
    // =========================================================================
    function createKraftCardboardTexture() {
      const c = document.createElement('canvas');
      c.width = 512;
      c.height = 512;
      const ctx = c.getContext('2d');

      // Base warm spiral-wound Kraft brown
      ctx.fillStyle = '#a8794d';
      ctx.fillRect(0, 0, 512, 512);

      // Subtle paper fiber noise
      for (let i = 0; i < 4500; i++) {
        const x = Math.random() * 512;
        const y = Math.random() * 512;
        const w = 1 + Math.random() * 8;
        ctx.fillStyle = Math.random() > 0.5 ? 'rgba(255,235,205,0.06)' : 'rgba(62,36,15,0.08)';
        ctx.fillRect(x, y, w, 1.5);
      }

      // Diagonal spiral-wound seam lines wrapping seamlessly around tube
      ctx.strokeStyle = 'rgba(54, 30, 12, 0.34)';
      ctx.lineWidth = 2.2;
      for (let k = -512; k <= 1024; k += 128) {
        ctx.beginPath();
        ctx.moveTo(k, 0);
        ctx.lineTo(k + 512, 512);
        ctx.stroke();

        ctx.strokeStyle = 'rgba(245, 215, 175, 0.14)';
        ctx.lineWidth = 1.2;
        ctx.beginPath();
        ctx.moveTo(k + 3, 0);
        ctx.lineTo(k + 515, 512);
        ctx.stroke();

        ctx.strokeStyle = 'rgba(54, 30, 12, 0.34)';
        ctx.lineWidth = 2.2;
      }

      const tex = new THREE.CanvasTexture(c);
      tex.wrapS = THREE.RepeatWrapping;
      tex.wrapT = THREE.RepeatWrapping;
      tex.repeat.set(2, 5);
      return tex;
    }

    function createBalsaWoodTexture() {
      const c = document.createElement('canvas');
      c.width = 512;
      c.height = 512;
      const ctx = c.getContext('2d');

      ctx.fillStyle = '#e6c592';
      ctx.fillRect(0, 0, 512, 512);

      // Soft warm wood grain streaks
      for (let y = 0; y < 512; y += 2) {
        const alpha = 0.04 + Math.random() * 0.08;
        ctx.fillStyle = Math.random() > 0.45 ? `rgba(146, 98, 48, ${alpha})` : `rgba(255, 245, 224, ${alpha})`;
        ctx.fillRect(0, y, 512, 1.5 + Math.random() * 2);
      }
      // Subtle darker grain flecks characteristic of balsa
      for (let i = 0; i < 650; i++) {
        ctx.fillStyle = 'rgba(120, 74, 32, 0.18)';
        ctx.fillRect(Math.random() * 512, Math.random() * 512, 12 + Math.random() * 28, 1.2);
      }

      const tex = new THREE.CanvasTexture(c);
      tex.wrapS = THREE.RepeatWrapping;
      tex.wrapT = THREE.RepeatWrapping;
      tex.repeat.set(2, 2);
      return tex;
    }

    function createHatchTexture(baseHex, lineRgba, angleDeg = 45, spacing = 14) {
      const c = document.createElement('canvas');
      c.width = 256;
      c.height = 256;
      const ctx = c.getContext('2d');
      ctx.fillStyle = baseHex;
      ctx.fillRect(0, 0, 256, 256);

      ctx.save();
      ctx.translate(128, 128);
      ctx.rotate((angleDeg * Math.PI) / 180);
      ctx.strokeStyle = lineRgba;
      ctx.lineWidth = 1.6;
      for (let x = -384; x <= 384; x += spacing) {
        ctx.beginPath();
        ctx.moveTo(x, -384);
        ctx.lineTo(x, 384);
        ctx.stroke();
      }
      ctx.restore();

      const tex = new THREE.CanvasTexture(c);
      tex.wrapS = THREE.RepeatWrapping;
      tex.wrapT = THREE.RepeatWrapping;
      return tex;
    }

    // =========================================================================
    // 3. WATERTIGHT REVOLVED SOLID BUILDER (Y-AXIS REVOLUTION + SOLID CUT CAPS)
    //    Uses x = r*cos(θ), y = y, z = r*sin(θ).
    //    For cutaway: θ ∈ [0, π] keeps +Z back half; flat caps face -Z (normal 0,0,-1).
    // =========================================================================
    function buildRevolvedSolidY(profileRY, isCutaway, radialSegs = 64, includeEndCaps = true) {
      const thetaStart = 0;
      const thetaEnd = isCutaway ? Math.PI : Math.PI * 2;
      const segs = isCutaway ? Math.max(24, Math.floor(radialSegs / 2)) : radialSegs;

      const positions = [];
      const normals = [];
      const uvs = [];
      const nPts = profileRY.length;

      // Perimeter length for smooth UVs along Y
      let yMin = Infinity, yMax = -Infinity;
      for (const [, y] of profileRY) {
        if (y < yMin) yMin = y;
        if (y > yMax) yMax = y;
      }
      const ySpan = Math.max(1, yMax - yMin);

      const pushTri = (ax, ay, az, bx, by, bz, cx, cy, cz, nax, nay, naz, nbx, nby, nbz, ncx, ncy, ncz, ua, va, ub, vb, uc, vc) => {
        positions.push(ax, ay, az, bx, by, bz, cx, cy, cz);
        normals.push(nax, nay, naz, nbx, nby, nbz, ncx, ncy, ncz);
        uvs.push(ua, va, ub, vb, uc, vc);
      };

      // GROUP 0: Revolved surface
      for (let i = 0; i < nPts; i++) {
        const [r0, y0] = profileRY[i];
        const [r1, y1] = profileRY[(i + 1) % nPts];
        const dr = r1 - r0;
        const dy = y1 - y0;
        const segLen = Math.hypot(dr, dy);
        if (segLen < 1e-6) continue;
        if (r0 < 1e-5 && r1 < 1e-5) continue;

        // Outward normal in (r, y) for CCW profile: (dy / len, -dr / len)
        const nr = dy / segLen;
        const ny = -dr / segLen;
        const v0 = (y0 - yMin) / ySpan;
        const v1 = (y1 - yMin) / ySpan;

        for (let s = 0; s < segs; s++) {
          const u0 = s / segs;
          const u1 = (s + 1) / segs;
          const t0 = thetaStart + u0 * (thetaEnd - thetaStart);
          const t1 = thetaStart + u1 * (thetaEnd - thetaStart);
          const c0 = Math.cos(t0), s0 = Math.sin(t0);
          const c1 = Math.cos(t1), s1 = Math.sin(t1);

          const ax = r0 * c0, az = r0 * s0;
          const bx = r1 * c0, bz = r1 * s0;
          const cx = r1 * c1, cz = r1 * s1;
          const dx = r0 * c1, dz = r0 * s1;

          const n0x = nr * c0, n0z = nr * s0;
          const n1x = nr * c1, n1z = nr * s1;

          if (r1 > 1e-5) {
            pushTri(ax, y0, az, bx, y1, bz, cx, y1, cz, n0x, ny, n0z, n0x, ny, n0z, n1x, ny, n1z, u0, v0, u0, v1, u1, v1);
          }
          if (r0 > 1e-5) {
            pushTri(ax, y0, az, cx, y1, cz, dx, y0, dz, n0x, ny, n0z, n1x, ny, n1z, n1x, ny, n1z, u0, v0, u1, v1, u1, v0);
          }
        }
      }

      const bodyVerts = positions.length / 3;

      // GROUP 1: Watertight Flat Cutaway End-Caps on Z = 0 Plane (Normal = 0, 0, -1)
      if (isCutaway && includeEndCaps) {
        // Deduplicate consecutive identical points before triangulating
        const cleanPts = [];
        for (const p of profileRY) {
          const prev = cleanPts[cleanPts.length - 1];
          if (!prev || Math.hypot(p[0] - prev[0], p[1] - prev[1]) > 1e-5) {
            cleanPts.push(p);
          }
        }
        if (cleanPts.length > 2 && Math.hypot(cleanPts[0][0] - cleanPts[cleanPts.length - 1][0], cleanPts[0][1] - cleanPts[cleanPts.length - 1][1]) < 1e-5) {
          cleanPts.pop();
        }

        const contour = cleanPts.map(([r, y]) => new THREE.Vector2(r, y));
        const faces = THREE.ShapeUtils.triangulateShape(contour, []);
        const uvScale = 0.04;

        const addSideCap = (sign) => {
          for (const [ia, ib, ic] of faces) {
            const ax = sign * cleanPts[ia][0], ay = cleanPts[ia][1];
            const bx = sign * cleanPts[ib][0], by = cleanPts[ib][1];
            const cx = sign * cleanPts[ic][0], cy = cleanPts[ic][1];

            // We want outward normal = (0, 0, -1), i.e., crossZ < 0
            const crossZ = (bx - ax) * (cy - ay) - (by - ay) * (cx - ax);
            if (Math.abs(crossZ) < 1e-8) continue;
            if (crossZ < 0) {
              pushTri(ax, ay, 0, bx, by, 0, cx, cy, 0, 0, 0, -1, 0, 0, -1, 0, 0, -1, ax * uvScale, ay * uvScale, bx * uvScale, by * uvScale, cx * uvScale, cy * uvScale);
            } else {
              pushTri(ax, ay, 0, cx, cy, 0, bx, by, 0, 0, 0, -1, 0, 0, -1, 0, 0, -1, ax * uvScale, ay * uvScale, cx * uvScale, cy * uvScale, bx * uvScale, by * uvScale);
            }
          }
        };

        addSideCap(+1);
        addSideCap(-1);
      }

      const capVerts = (positions.length / 3) - bodyVerts;
      const geo = new THREE.BufferGeometry();
      geo.setAttribute('position', new THREE.Float32BufferAttribute(positions, 3));
      geo.setAttribute('normal', new THREE.Float32BufferAttribute(normals, 3));
      geo.setAttribute('uv', new THREE.Float32BufferAttribute(uvs, 2));
      geo.clearGroups();
      geo.addGroup(0, bodyVerts, 0);
      if (capVerts > 0) geo.addGroup(bodyVerts, capVerts, 1);
      geo.computeBoundingSphere();
      return geo;
    }

    /**
     * True Tangent Ogive Nose Cone Profile (CCW in r-y space):
     * - Exposed Ogive: Y = 700.0 to 900.0 mm, Base OD = 57.0 mm (R = 28.5), Wall = 2.5 mm, 3 mm rounded tip
     * - Detachable Slip-Fit Shoulder: Y = 645.0 to 700.0 mm, OD = 53.6 mm (R = 26.8), internal bulkhead at Y = 645..649 mm
     */
    function buildTangentOgiveProfile() {
      const R = SPEC.bodyR;        // 28.5 mm
      const L = SPEC.noseL;        // 200.0 mm
      const wall = SPEC.noseWall;  // 2.5 mm
      const rho = (R * R + L * L) / (2 * R); // 716.0044 mm
      const tipR = SPEC.noseTipR;  // 1.5 mm (3 mm tip diameter)

      const outerPts = [];
      const steps = 38;
      // Tangent ogive from base (dy=0, r=28.5) up to where r approaches tipR
      const yTipCenter = 900.0 - tipR; // 898.5 mm
      for (let i = 0; i <= steps; i++) {
        const dy = (i / steps) * (L - tipR * 1.4);
        const r = Math.sqrt(Math.max(0, rho * rho - dy * dy)) + R - rho;
        if (r >= tipR * 0.96) {
          outerPts.push([r, 700.0 + dy]);
        }
      }
      // Smooth rounded 3 mm spherical tip cap up to (r=0, Y=900.0)
      const capSegs = 6;
      for (let i = 1; i <= capSegs; i++) {
        const ang = (i / capSegs) * (Math.PI / 2);
        const r = Math.max(0, tipR * Math.cos(ang));
        const y = yTipCenter + tipR * Math.sin(ang);
        outerPts.push([r, y]);
      }
      // Ensure exact apex at (0, 900.0)
      outerPts[outerPts.length - 1] = [0.0, 900.0];

      // Inner hollow cavity wall (offset inward by 2.5 mm) running back down to internal bulkhead at Y = 649.0 mm
      const innerPts = [];
      for (let i = outerPts.length - 1; i >= 0; i--) {
        const [ro, yo] = outerPts[i];
        const ri = ro - wall;
        if (ri > 0.25 && yo <= 886.0) {
          innerPts.push([Math.min(ri, SPEC.shoulderR - wall), yo]);
        }
      }
      // Start inner dome cleanly at axis (r=0) inside tip
      const topInnerY = innerPts.length > 0 ? innerPts[0][1] + 2.5 : 885.0;

      // Assemble closed CCW profile:
      // Bottom bulkhead center (0, 645) -> Shoulder OD (26.8, 645) -> Shoulder top (26.8, 700)
      // -> Base step (28.5, 700) -> Outer Ogive up to (0, 900)
      // -> Down axis slightly to hollow nose interior (0, topInnerY) -> Inner Ogive -> Inner Shoulder down to (24.3, 649) -> (0, 649) -> close!
      const profile = [
        [0.0, 645.0],
        [SPEC.shoulderR, 645.0],
        [SPEC.shoulderR, 700.0],
        ...outerPts,
        [0.0, topInnerY],
        ...innerPts,
        [SPEC.shoulderR - wall, 700.0],
        [SPEC.shoulderR - wall, 649.0],
        [0.0, 649.0]
      ];
      return profile;
    }

    /**
     * Generates a closed circular (r, y) cross-section for an O-ring at (rCenter, yCenter).
     */
    function makeORingProfile(rCenter, yCenter, csDia, segs = 22) {
      const pts = [];
      const rt = csDia / 2;
      for (let i = 0; i < segs; i++) {
        const a = (i / segs) * Math.PI * 2;
        pts.push([rCenter + rt * Math.cos(a), yCenter + rt * Math.sin(a)]);
      }
      return pts;
    }

    /**
     * Builds a perforated circular (or 180° cutaway semicircular) baffle disk in XZ plane at yPos.
     * staggered = false => 6 outer perimeter holes (r = 16.5 mm, holeR = 3.5 mm)
     * staggered = true  => 4 inner vent holes (r = 8.5 mm, holeR = 3.6 mm)
     */
    function buildPerforatedBafflePlate(yBottom, thick, outerR, isCutaway, staggered) {
      const shape = new THREE.Shape();
      if (isCutaway) {
        // Semicircle for +Z back half: in ExtrudeGeometry rotated -90° around X,
        // shape (x, y) maps to 3D (x, z_ext, -y). Wait: let's verify!
        // rotateX(-PI/2): (x, y, z) -> (x, z, -y).
        // So to land in 3D z >= 0 (+Z), we need shape y <= 0 (angles π to 2π)!
        shape.absarc(0, 0, outerR, Math.PI, Math.PI * 2, false);
        shape.closePath();
      } else {
        shape.absarc(0, 0, outerR, 0, Math.PI * 2, false);
      }

      const holes = [];
      if (!staggered) {
        // Bottom plate: 6 perimeter holes at 30°, 90°, 150°, 210°, 270°, 330°
        for (let i = 0; i < 6; i++) {
          const deg = 30 + i * 60;
          const rad = (deg * Math.PI) / 180;
          const hx = 16.5 * Math.cos(rad);
          const hz = 16.5 * Math.sin(rad); // 3D +Z
          if (!isCutaway || hz > 4.2) {
            holes.push([hx, -hz, 3.5]); // shapeY = -3D_Z
          }
        }
      } else {
        // Top plate: 4 inner staggered holes at 45°, 135°, 225°, 315°
        for (let i = 0; i < 4; i++) {
          const deg = 45 + i * 90;
          const rad = (deg * Math.PI) / 180;
          const hx = 9.0 * Math.cos(rad);
          const hz = 9.0 * Math.sin(rad);
          if (!isCutaway || hz > 4.2) {
            holes.push([hx, -hz, 3.6]);
          }
        }
      }

      for (const [hx, hy, hr] of holes) {
        const p = new THREE.Path();
        p.absarc(hx, hy, hr, 0, Math.PI * 2, true);
        shape.holes.push(p);
      }

      const geo = new THREE.ExtrudeGeometry(shape, { depth: thick, bevelEnabled: false, curveSegments: 32 });
      geo.rotateX(-Math.PI / 2);
      geo.translate(0, yBottom, 0);
      geo.computeVertexNormals();
      return geo;
    }

    /**
     * Builds a single 4.0 mm Through-The-Wall (TTW) balsa wood fin geometry in the local XY plane
     * (centered along Z ∈ [-2, +2]) spanning from MMT OD (r=15.7) through body wall (r=28.5) to tip (r=98.5).
     */
    function buildTTWFinGeometry() {
      const shape = new THREE.Shape();
      shape.moveTo(SPEC.finTabIR, SPEC.finRootY0);     // (15.7, 15.0) TTW Tab Aft-Inner
      shape.lineTo(SPEC.bodyR, SPEC.finRootY0);        // (28.5, 15.0) Body Wall Aft
      shape.lineTo(SPEC.bodyR + SPEC.finSemiSpan, SPEC.finTipY0); // (98.5, 27.0) Tip Aft
      shape.lineTo(SPEC.bodyR + SPEC.finSemiSpan, SPEC.finTipY1); // (98.5, 75.0) Tip Fore (48 mm tip chord)
      shape.lineTo(SPEC.bodyR, SPEC.finRootY1);        // (28.5, 140.0) Body Wall Fore (65 mm sweep)
      shape.lineTo(SPEC.finTabIR, SPEC.finRootY1);     // (15.7, 140.0) TTW Tab Fore-Inner
      shape.closePath();

      const geo = new THREE.ExtrudeGeometry(shape, {
        depth: SPEC.finThick - 0.8,
        bevelEnabled: true,
        bevelThickness: 0.4,
        bevelSize: 0.35,
        bevelSegments: 2
      });
      // Center thickness cleanly around Z = 0
      geo.translate(0, 0, -(SPEC.finThick - 0.8) / 2);
      geo.computeVertexNormals();
      return geo;
    }

    /**
     * Builds an 8-panel alternating safety-orange & white domed ripstop nylon parachute canopy
     * plus 8 shroud lines converging at local (0, 0, 0).
     */
    function buildUnfurledParachuteGroup() {
      const chuteGroup = new THREE.Group();
      const panels = 8;
      const canopyR = 145.0;      // Realistic 290 mm visual canopy diameter (compact enough for viewport)
      const domeH = 68.0;
      const shroudLen = 185.0;    // Canopy skirt sits at local Y = +185 mm above swivel

      const orangeMat = new THREE.MeshStandardMaterial({
        color: 0xf97316,
        roughness: 0.72,
        metalness: 0.04,
        side: THREE.DoubleSide
      });
      const whiteMat = new THREE.MeshStandardMaterial({
        color: 0xf8fafc,
        roughness: 0.72,
        metalness: 0.04,
        side: THREE.DoubleSide
      });

      const rings = 7;
      for (let p = 0; p < panels; p++) {
        const a0 = (p / panels) * Math.PI * 2;
        const a1 = ((p + 1) / panels) * Math.PI * 2;
        const verts = [];

        for (let r = 0; r < rings; r++) {
          const f0 = r / rings;
          const f1 = (r + 1) / rings;
          // Ellipsoidal dome profile with slight scalloped billow per gore
          const rad0 = canopyR * Math.sin(f0 * Math.PI * 0.5);
          const rad1 = canopyR * Math.sin(f1 * Math.PI * 0.5);
          const y0 = shroudLen + domeH * Math.cos(f0 * Math.PI * 0.5);
          const y1 = shroudLen + domeH * Math.cos(f1 * Math.PI * 0.5);

          const am = (a0 + a1) * 0.5;
          const billow0 = 1 + 0.045 * Math.sin(f0 * Math.PI);
          const billow1 = 1 + 0.045 * Math.sin(f1 * Math.PI);

          // Split each gore into 2 sub-wedges for realistic pillowed canopy curvature
          const pairs = [
            [a0, am, 1, billow0, 1, billow1],
            [am, a1, billow0, 1, billow1, 1]
          ];
          for (const [ta, tb, ba0, bb0, ba1, bb1] of pairs) {
            const p00 = [rad0 * ba0 * Math.cos(ta), y0, rad0 * ba0 * Math.sin(ta)];
            const p01 = [rad0 * bb0 * Math.cos(tb), y0, rad0 * bb0 * Math.sin(tb)];
            const p10 = [rad1 * ba1 * Math.cos(ta), y1, rad1 * ba1 * Math.sin(ta)];
            const p11 = [rad1 * bb1 * Math.cos(tb), y1, rad1 * bb1 * Math.sin(tb)];

            verts.push(...p00, ...p10, ...p11);
            verts.push(...p00, ...p11, ...p01);
          }
        }

        const goreGeo = new THREE.BufferGeometry();
        goreGeo.setAttribute('position', new THREE.Float32BufferAttribute(verts, 3));
        goreGeo.computeVertexNormals();
        const goreMesh = new THREE.Mesh(goreGeo, p % 2 === 0 ? orangeMat : whiteMat);
        goreMesh.castShadow = true;
        goreMesh.userData.bomId = 'recovery';
        chuteGroup.add(goreMesh);
      }

      // 8 Taut Shroud Lines from swivel (0,0,0) to canopy skirt corners
      const lineVerts = [];
      for (let p = 0; p < panels; p++) {
        const a = (p / panels) * Math.PI * 2;
        lineVerts.push(0, 0, 0, canopyR * Math.cos(a), shroudLen, canopyR * Math.sin(a));
      }
      const shroudGeo = new THREE.BufferGeometry();
      shroudGeo.setAttribute('position', new THREE.Float32BufferAttribute(lineVerts, 3));
      const shroudLines = new THREE.LineSegments(
        shroudGeo,
        new THREE.LineBasicMaterial({ color: 0xe2e8f0, transparent: true, opacity: 0.88 })
      );
      chuteGroup.add(shroudLines);

      // Metallic swivel ring at (0, 0, 0)
      const swivel = new THREE.Mesh(
        new THREE.TorusGeometry(3.2, 0.9, 10, 20),
        new THREE.MeshStandardMaterial({ color: 0xdbeafe, metalness: 0.9, roughness: 0.2 })
      );
      chuteGroup.add(swivel);

      return chuteGroup;
    }

    /**
     * Builds a realistic metallic U-bolt or screw-eye hardware anchor.
     */
    function buildHardwareEyeBolt(pointDown = false) {
      const g = new THREE.Group();
      const mat = new THREE.MeshStandardMaterial({ color: 0xe2e8f0, metalness: 0.92, roughness: 0.2 });
      const ring = new THREE.Mesh(new THREE.TorusGeometry(5.5, 1.4, 12, 24), mat);
      ring.position.y = pointDown ? -8.5 : 8.5;
      const stem = new THREE.Mesh(new THREE.CylinderGeometry(1.6, 1.6, 5.0, 12), mat);
      stem.position.y = pointDown ? -2.0 : 2.0;
      g.add(ring, stem);
      return g;
    }

    // =========================================================================
    // 4. COMPLETE BILL OF MATERIALS (BOM) METADATA (Loaded Total = 760 g)
    // =========================================================================
    const BOM_DATA = [
      {
        id: 'bodyTube',
        name: 'Spiral-Wound Airframe Tube',
        material: 'Heavy-Wall Spiral Kraft Cardboard',
        swatch: '#a8794d',
        span: 'Y = 0.0 – 700.0 mm',
        mass: '135 g',
        dims: 'Ø57.0 OD × Ø54.0 ID × 700.0 mm (1.5 mm wall)',
        role: 'Primary structural airframe housing the motor mount, ejection baffle, and parachute recovery bay. Spiral-wound Kraft provides high crush strength without PVC shrapnel hazards.',
        focusY: 360,
        focusDist: 620
      },
      {
        id: 'noseCone',
        name: 'Detachable Tangent Ogive Nose Cone',
        material: '3D-Printed PLA+/PETG + M4 Eye-Bolt',
        swatch: '#f1f5f9',
        span: 'Y = 645.0 – 900.0 mm',
        mass: '95 g',
        dims: '200 mm Ogive (Ø57) + 55 mm Shoulder (Ø53.6, 0.4 clr)',
        role: 'Low-drag Tangent Ogive profile with a 55 mm slip-fit shoulder, internal bulkhead at Y=647 mm, and steel eye-bolt. Detaches cleanly under ejection gas pressure to pull out the parachute.',
        focusY: 775,
        focusDist: 340
      },
      {
        id: 'fins',
        name: '3× Through-The-Wall Balsa Fins',
        material: '4.0 mm Select Balsa Wood (120° Array)',
        swatch: '#e6c592',
        span: 'Y = 15.0 – 140.0 mm',
        mass: '48 g',
        dims: 'Root 125 | Tip 48 | Semi-Span 70 (Ø197 Span) | 65 Sweep',
        role: 'Aerodynamic stabilization fins with TTW root tabs extending inward to r=15.7 mm, mechanically locked between the aft and mid centering rings on the motor mount tube.',
        focusY: 85,
        focusDist: 330
      },
      {
        id: 'mmtAssembly',
        name: 'Motor Mount, Thrust Stop & Retainer',
        material: 'Phenolic MMT + Red Anodized Retainer',
        swatch: '#dc2626',
        span: 'Y = -4.0 – 265.0 mm',
        mass: '58 g',
        dims: 'MMT Ø31.4 OD/Ø29.4 ID × 265 | Thrust Ring Y252–257',
        role: 'Centers the 29 mm aluminum G135 motor, transfers thrust loads into the airframe via the forward thrust ring (Y=252 mm), and secures the motor aft with a screw-on aluminum retainer.',
        focusY: 130,
        focusDist: 340
      },
      {
        id: 'centeringRings',
        name: '3× Plywood Centering Rings',
        material: '4.0 mm Aircraft Birch Plywood',
        swatch: '#d4b483',
        span: 'Y = 10, 140 & 256 mm',
        mass: '24 g',
        dims: 'Ø53.8 OD × Ø31.6 ID × 4.0 mm thick (×3)',
        role: 'Aligns the motor mount tube concentrically inside the Ø54 mm body tube. Aft & mid rings trap the TTW fin tabs; forward ring carries a backup shock-cord eye-bolt.',
        focusY: 135,
        focusDist: 320
      },
      {
        id: 'motorCasing',
        name: 'G135 Aluminum Motor Casing & Circlips',
        material: '6061-T6 Aluminum + DIN 472 Circlips',
        swatch: '#cbd5e1',
        span: 'Y = 0.0 – 252.0 mm',
        mass: '110 g',
        dims: 'Ø29.0 OD × Ø25.0 ID × 252.0 mm (2.0 mm wall)',
        role: 'Reusable aluminum pressure vessel housing the nozzle, 200 mm liner/grain, and forward closure, retained mechanically by internal steel circlips at Y=2.8 mm and Y=248.0 mm.',
        focusY: 126,
        focusDist: 310
      },
      {
        id: 'motorNozzle',
        name: 'De Laval Graphite Nozzle & O-Ring',
        material: 'Isostatic Graphite + Viton O-Ring',
        swatch: '#6b7280',
        span: 'Y = 4.0 – 28.0 mm',
        mass: '34 g',
        dims: '24.0 mm long | Ø24.85 OD | Ø6.0 Throat | Ø16.0 Exit',
        role: 'Converging-diverging nozzle accelerating hot chamber gases to supersonic exit velocity for lift-off thrust, sealed against the Ø25 mm bore by a Viton O-ring.',
        focusY: 16,
        focusDist: 140
      },
      {
        id: 'motorGrain',
        name: '200 mm Liner & Main Propellant Grain',
        material: 'Kraft Liner + Core-Burning Grain (Demo)',
        swatch: '#eab308',
        span: 'Y = 28.0 – 228.0 mm',
        mass: '125 g',
        dims: 'Liner Ø25/Ø21 | Grain Ø21 OD × Ø8.0 Core × 200.0 mm',
        role: 'Thermal casting liner insulating the aluminum wall around the 200 mm core-burning propellant grain (~135 N thrust over 1.05 s burn).',
        focusY: 128,
        focusDist: 280
      },
      {
        id: 'motorClosure',
        name: 'Forward Closure, Delay & Ejection Well',
        material: 'Anodized Aluminum + Delay/Ejection Demo',
        swatch: '#3b82f6',
        span: 'Y = 228.0 – 248.0 mm',
        mass: '37 g',
        dims: '20.0 mm long | 12 mm Delay | 2 mm Wall/Ø2 Hole | 6 mm Well',
        role: 'Houses the slow-burning orange delay grain (coast timer), 2 mm divider barrier with Ø2 mm flash hole, and forward ejection well that pops the parachute at apogee.',
        focusY: 238,
        focusDist: 145
      },
      {
        id: 'baffle',
        name: 'Dual-Plate Ejection Baffle Coupler',
        material: 'Heavy Coupler + Staggered Heat Plates',
        swatch: '#94a3b8',
        span: 'Y = 280.0 – 335.0 mm',
        mass: '36 g',
        dims: 'Ø53.7 OD × 55.0 mm | 2 Staggered Perforated Plates',
        role: 'Forces hot ejection charge gas along a zigzag path through offset holes, cooling the gas and trapping burning particles so no recovery wadding is needed to protect the nylon parachute.',
        focusY: 308,
        focusDist: 190
      },
      {
        id: 'recovery',
        name: 'Parachute Bay & Kevlar Recovery System',
        material: 'Ripstop Nylon Canopy + Kevlar Shock Cord',
        swatch: '#f97316',
        span: 'Y = 335.0 – 645.0 mm',
        mass: '52 g',
        dims: '310 mm Bay | Octagonal Safety-Orange/White Canopy',
        role: 'Stowed parachute bundle linked via braided Kevlar shock cord between the baffle U-bolt (Y=335) and nose eye-bolt (Y=645). Unfurls cleanly upon nose cone separation.',
        focusY: 520,
        focusDist: 360
      },
      {
        id: 'railButtons',
        name: '2× 1010 Launch Rail Buttons',
        material: 'Machined Black Delrin + M3 Screws',
        swatch: '#334155',
        span: 'Y = 60.0 & 460.0 mm',
        mass: '6 g',
        dims: 'Ø9.5 mm 1010 Profile at θ = 90° (between fins)',
        role: 'Low-friction Delrin rail guides keeping the rocket aligned on a standard 1010 aluminum launch rail until it reaches stable aerodynamic airspeed.',
        focusY: 260,
        focusDist: 440
      }
    ];

    const CALLOUT_DEFS = [
      { id: 'c_nose',   bom: 'noseCone',       label: 'Tangent Ogive Nose (200 mm)',     y: 815, x: -34, dx: -82, dy: -10 },
      { id: 'c_shld',   bom: 'noseCone',       label: 'Slip Shoulder (55 mm, Ø53.6)',    y: 672, x: -30, dx: -84, dy: 0   },
      { id: 'c_chute',  bom: 'recovery',       label: 'Parachute Bay (310 mm Clear)',    y: 515, x: -30, dx: -84, dy: 0   },
      { id: 'c_baffle', bom: 'baffle',         label: 'Dual-Plate Baffle (Y280–335)',    y: 308, x: -30, dx: -86, dy: 0   },
      { id: 'c_clos',   bom: 'motorClosure',   label: 'Fwd Closure + Delay/Eject',       y: 238, x: -24, dx: -84, dy: -6  },
      { id: 'c_grain',  bom: 'motorGrain',     label: 'G135 200 mm Core Grain',          y: 128, x: -24, dx: -82, dy: 0   },
      { id: 'c_fin',    bom: 'fins',           label: 'TTW Balsa Fins (Ø197 Span)',      y: 72,  x: 78,  dx: 68,  dy: -16 },
      { id: 'c_noz',    bom: 'motorNozzle',    label: '6 mm Nozzle + Red Retainer',      y: 12,  x: -24, dx: -82, dy: 12  }
    ];

    // =========================================================================
    // 5. THREE.JS SCENE, MATERIALS, ASSEMBLY & SIMULATION STATE
    // =========================================================================
    let scene, camera, renderer, controls;
    let rocketRoot, gridGroup, rulerGroup, cgcpGroup;
    let kraftTex, balsaTex;

    const partGroups = new Map();       // bomId -> THREE.Group
    const partMaterials = new Map();    // bomId -> Array<{mat, origOpacity, origTransparent, isOuterShell}>
    const clickableMeshes = [];

    // Dynamic simulation object refs
    const simObjs = {
      packedChute: null,
      unfurledChute: null,
      shockCordMesh: null,
      delayGrainMesh: null,
      plumeGroup: null,
      coreGlowMesh: null,
      nozzleLight: null,
      ejectFlashMesh: null,
      ejectLight: null,
      smokeParticles: null,
      smokeData: [],
      ejectParticles: null,
      ejectData: []
    };

    const state = {
      viewMode: 'cutaway',     // 'cutaway' | 'solid' | 'xray'
      explodePct: 0,
      motorCutaway: true,
      showCGCP: true,
      showCallouts: true,
      showGrid: true,
      selectedId: null,
      leftOpen: window.innerWidth >= 1024,
      rightOpen: window.innerWidth >= 1180,
      rightTab: 'bom',
      simPlaying: false,
      simProgress: 0,          // 0.0 to 1.0
      simDurationSec: 16.0     // Full 4-stage demo loop takes 16 seconds
    };

    const camAnim = {
      active: false,
      startTime: 0,
      duration: 680,
      startPos: new THREE.Vector3(),
      endPos: new THREE.Vector3(),
      startTarget: new THREE.Vector3(),
      endTarget: new THREE.Vector3()
    };

    /**
     * Generates a clean studio PMREM reflection environment map using Three.js r128 built-in PMREMGenerator.
     */
    function createStudioEnvironment(ren) {
      const envScene = new THREE.Scene();
      envScene.background = new THREE.Color(0x0b1526);

      const panelGeo = new THREE.PlaneGeometry(10, 10);
      const topPanel = new THREE.Mesh(panelGeo, new THREE.MeshBasicMaterial({ color: 0xffffff, side: THREE.DoubleSide }));
      topPanel.position.set(0, 8, 0);
      topPanel.rotation.x = Math.PI / 2;
      envScene.add(topPanel);

      const leftPanel = new THREE.Mesh(panelGeo, new THREE.MeshBasicMaterial({ color: 0xbae6fd, side: THREE.DoubleSide }));
      leftPanel.position.set(-9, 2, -4);
      leftPanel.lookAt(0, 0, 0);
      envScene.add(leftPanel);

      const rightPanel = new THREE.Mesh(panelGeo, new THREE.MeshBasicMaterial({ color: 0xfef3c7, side: THREE.DoubleSide }));
      rightPanel.position.set(9, 3, 4);
      rightPanel.lookAt(0, 0, 0);
      envScene.add(rightPanel);

      const pmrem = new THREE.PMREMGenerator(ren);
      pmrem.compileEquirectangularShader();
      const rt = pmrem.fromScene(envScene, 0.04);
      pmrem.dispose();
      panelGeo.dispose();
      return rt.texture;
    }

    function initThreeScene() {
      const container = document.getElementById('viewport');
      scene = new THREE.Scene();

      camera = new THREE.PerspectiveCamera(36, window.innerWidth / window.innerHeight, 1, 6000);
      camera.position.set(270, 500, -1040);

      renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true, powerPreference: 'high-performance' });
      renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
      renderer.setSize(window.innerWidth, window.innerHeight);
      renderer.toneMapping = THREE.ACESFilmicToneMapping;
      renderer.toneMappingExposure = 1.12;
      renderer.shadowMap.enabled = true;
      renderer.shadowMap.type = THREE.PCFSoftShadowMap;
      container.appendChild(renderer.domElement);

      scene.environment = createStudioEnvironment(renderer);

      // Studio 3-Point Lighting
      scene.add(new THREE.HemisphereLight(0xdbeafe, 0x0b1220, 0.78));

      const keyLight = new THREE.DirectionalLight(0xffffff, 1.55);
      keyLight.position.set(360, 720, -680);
      keyLight.castShadow = true;
      keyLight.shadow.mapSize.set(2048, 2048);
      keyLight.shadow.camera.near = 50;
      keyLight.shadow.camera.far = 2200;
      keyLight.shadow.camera.left = -650;
      keyLight.shadow.camera.right = 650;
      keyLight.shadow.camera.top = 1100;
      keyLight.shadow.camera.bottom = -200;
      keyLight.shadow.bias = -0.0005;
      scene.add(keyLight);

      const fillLight = new THREE.DirectionalLight(0x93c5fd, 0.72);
      fillLight.position.set(-480, 320, -420);
      scene.add(fillLight);

      const rimLight = new THREE.DirectionalLight(0x38bdf8, 0.85);
      rimLight.position.set(-120, 560, 620);
      scene.add(rimLight);

      controls = new THREE.OrbitControls(camera, renderer.domElement);
      controls.enableDamping = true;
      controls.dampingFactor = 0.07;
      controls.minDistance = 75;
      controls.maxDistance = 2600;
      controls.target.set(0, 445, 0);
      controls.addEventListener('start', () => { camAnim.active = false; });

      kraftTex = createKraftCardboardTexture();
      balsaTex = createBalsaWoodTexture();

      rocketRoot = new THREE.Group();
      scene.add(rocketRoot);

      buildGridAndScaleRuler();
      buildRocketAssembly();
      buildFlightEffects();
      buildCGCP3DMarkers();
      buildBOMListUI();
      buildCalloutsDOM();
      setupEventListeners();
      applyPanelStates();
      applyAssemblyTransforms(0);
    }

    // =========================================================================
    // 6. ROCKET ASSEMBLY BUILDER (Rebuilt cleanly when Cutaway/Solid changes)
    // =========================================================================
    function disposeObject3D(obj) {
      obj.traverse(child => {
        if (child.geometry) child.geometry.dispose();
        if (child.material) {
          if (Array.isArray(child.material)) child.material.forEach(m => m.dispose());
          else child.material.dispose();
        }
      });
    }

    function registerMesh(mesh, bomId, isOuterShell = false) {
      mesh.userData.bomId = bomId;
      mesh.castShadow = true;
      mesh.receiveShadow = true;
      clickableMeshes.push(mesh);

      if (!partMaterials.has(bomId)) partMaterials.set(bomId, []);
      const mats = Array.isArray(mesh.material) ? mesh.material : [mesh.material];
      for (const mat of mats) {
        partMaterials.get(bomId).push({
          mat,
          origOpacity: mat.opacity,
          origTransparent: mat.transparent,
          isOuterShell
        });
      }
    }

    function getOrCreatePartGroup(bomId) {
      const g = new THREE.Group();
      g.userData.bomId = bomId;
      rocketRoot.add(g);
      partGroups.set(bomId, g);
      return g;
    }

    function buildRocketAssembly() {
      // Clean disposal of previous assembly meshes
      for (const g of partGroups.values()) {
        rocketRoot.remove(g);
        disposeObject3D(g);
      }
      partGroups.clear();
      partMaterials.clear();
      clickableMeshes.length = 0;

      const isAirframeCut = state.viewMode === 'cutaway';
      const isMotorCut = isAirframeCut && state.motorCutaway;

      // --- 1. AIRFRAME BODY TUBE (Y = 0 to 700, OD 57, ID 54) ---
      {
        const g = getOrCreatePartGroup('bodyTube');
        const profile = [
          [SPEC.bodyIR, 0.0],
          [SPEC.bodyR, 0.0],
          [SPEC.bodyR, SPEC.bodyLen],
          [SPEC.bodyIR, SPEC.bodyLen]
        ];
        const geo = buildRevolvedSolidY(profile, isAirframeCut, 72, true);
        const bodyMat = new THREE.MeshStandardMaterial({
          map: kraftTex,
          color: 0xffffff,
          roughness: 0.84,
          metalness: 0.02
        });
        const capMat = new THREE.MeshStandardMaterial({
          map: createHatchTexture('#9b6c43', 'rgba(42,22,8,0.42)', 45, 12),
          roughness: 0.85,
          metalness: 0.02
        });
        const mesh = new THREE.Mesh(geo, [bodyMat, capMat]);
        g.add(mesh);
        registerMesh(mesh, 'bodyTube', true);
      }

      // --- 2. DETACHABLE TANGENT OGIVE NOSE CONE (Y = 645 to 900) ---
      {
        const g = getOrCreatePartGroup('noseCone');
        const profile = buildTangentOgiveProfile();
        const geo = buildRevolvedSolidY(profile, isAirframeCut, 72, true);
        const outerMat = new THREE.MeshStandardMaterial({
          color: 0xf1f5f9,
          roughness: 0.34,
          metalness: 0.08
        });
        const capMat = new THREE.MeshStandardMaterial({
          map: createHatchTexture('#cbd5e1', 'rgba(15,23,42,0.35)', -45, 12),
          roughness: 0.5,
          metalness: 0.05
        });
        const mesh = new THREE.Mesh(geo, [outerMat, capMat]);
        g.add(mesh);
        registerMesh(mesh, 'noseCone', true);

        // Safety-red aerodynamic accent ring near nose base (Y = 706..718)
        const bandProf = [
          [SPEC.bodyR + 0.06, 706.0],
          [SPEC.bodyR + 0.25, 706.0],
          [SPEC.bodyR + 0.25, 718.0],
          [SPEC.bodyR + 0.06, 718.0]
        ];
        const bandMesh = new THREE.Mesh(
          buildRevolvedSolidY(bandProf, isAirframeCut, 72, false),
          new THREE.MeshStandardMaterial({ color: 0xe11d48, roughness: 0.35, metalness: 0.1 })
        );
        g.add(bandMesh);
        registerMesh(bandMesh, 'noseCone', true);

        // Metallic screw-eye protruding downward from shoulder bulkhead at Y = 645 mm
        const eyeBolt = buildHardwareEyeBolt(true);
        eyeBolt.position.y = 645.0;
        eyeBolt.traverse(c => { if (c.isMesh) registerMesh(c, 'noseCone', false); });
        g.add(eyeBolt);
      }

      // --- 3. 3× THROUGH-THE-WALL (TTW) BALSA WOOD FINS (30°, 150°, 270°) ---
      {
        const g = getOrCreatePartGroup('fins');
        const finGeo = buildTTWFinGeometry();
        g.userData.finMeshes = [];

        SPEC.finAnglesDeg.forEach((deg, idx) => {
          const rad = (deg * Math.PI) / 180;
          const isFrontFin = deg === 270;
          const finMat = new THREE.MeshStandardMaterial({
            map: balsaTex,
            color: 0xffffff,
            roughness: 0.78,
            metalness: 0.02,
            transparent: isFrontFin && isAirframeCut,
            opacity: (isFrontFin && isAirframeCut) ? 0.14 : 1.0,
            depthWrite: !(isFrontFin && isAirframeCut)
          });

          const finPivot = new THREE.Group();
          finPivot.rotation.y = -rad; // Maps local +X to (cos θ, 0, +sin θ)
          finPivot.userData.dirX = Math.cos(rad);
          finPivot.userData.dirZ = Math.sin(rad);
          finPivot.userData.isFrontFin = isFrontFin;

          const mesh = new THREE.Mesh(finGeo.clone(), finMat);
          finPivot.add(mesh);
          registerMesh(mesh, 'fins', isFrontFin);

          // Crisp subtle wireframe edge for the ghosted front 270° fin in cutaway mode
          if (isFrontFin && isAirframeCut) {
            const edgeLine = new THREE.LineSegments(
              new THREE.EdgesGeometry(mesh.geometry, 30),
              new THREE.LineBasicMaterial({ color: 0xfde68a, transparent: true, opacity: 0.25 })
            );
            finPivot.add(edgeLine);
          }

          g.add(finPivot);
          g.userData.finMeshes.push(finPivot);
        });
        finGeo.dispose();
      }

      // --- 4. MOTOR MOUNT TUBE, THRUST STOP & AFT SCREW-ON RETAINER ---
      {
        const g = getOrCreatePartGroup('mmtAssembly');
        // Phenolic MMT: Y = 0 to 265, OD 31.4 (r=15.7), ID 29.4 (r=14.7)
        const mmtProf = [
          [SPEC.mmtIR, 0.0],
          [SPEC.mmtR, 0.0],
          [SPEC.mmtR, SPEC.mmtLen],
          [SPEC.mmtIR, SPEC.mmtLen]
        ];
        const mmtMesh = new THREE.Mesh(
          buildRevolvedSolidY(mmtProf, isAirframeCut, 64, true),
          [
            new THREE.MeshStandardMaterial({ color: 0x6b4423, roughness: 0.72, metalness: 0.04 }),
            new THREE.MeshStandardMaterial({ map: createHatchTexture('#5c3a1e', 'rgba(255,235,205,0.28)', -45, 10), roughness: 0.8 })
          ]
        );
        g.add(mmtMesh);
        registerMesh(mmtMesh, 'mmtAssembly', false);

        // Forward Thrust Stop Ring inside MMT (Y = 252 to 257, ID 22, OD 29.3)
        const stopProf = [
          [11.0, 252.0],
          [14.65, 252.0],
          [14.65, 257.0],
          [11.0, 257.0]
        ];
        const stopMesh = new THREE.Mesh(
          buildRevolvedSolidY(stopProf, isAirframeCut, 56, true),
          [
            new THREE.MeshStandardMaterial({ color: 0x475569, metalness: 0.72, roughness: 0.32 }),
            new THREE.MeshStandardMaterial({ map: createHatchTexture('#475569', 'rgba(226,232,240,0.35)', 45, 8), roughness: 0.4 })
          ]
        );
        g.add(stopMesh);
        registerMesh(stopMesh, 'mmtAssembly', false);

        // Aft Screw-On Anodized Red Aluminum Motor Retainer Ring (Y = -4 to +6, OD 36)
        const retainerSub = new THREE.Group();
        retainerSub.name = 'aftRetainerSub';
        const retProf = [
          [12.0, -4.0],   // Inner aft retention lip catching 29 mm casing while clearing Ø16 nozzle exit
          [18.0, -4.0],   // OD 36.0 mm
          [18.0, 6.0],
          [15.75, 6.0],   // Threaded sleeve around Ø31.4 MMT
          [15.75, -0.2],
          [12.0, -0.2]
        ];
        const retMesh = new THREE.Mesh(
          buildRevolvedSolidY(retProf, isAirframeCut, 64, true),
          [
            new THREE.MeshStandardMaterial({ color: 0xdc2626, metalness: 0.82, roughness: 0.24 }),
            new THREE.MeshStandardMaterial({ map: createHatchTexture('#b91c1c', 'rgba(255,255,255,0.35)', 45, 9), metalness: 0.5, roughness: 0.4 })
          ]
        );
        retainerSub.add(retMesh);
        registerMesh(retMesh, 'mmtAssembly', false);
        g.add(retainerSub);
        g.userData.retainerSub = retainerSub;
      }

      // --- 5. 3× PLYWOOD CENTERING RINGS (Y = 10-14, 140-144, 256-260) ---
      {
        const g = getOrCreatePartGroup('centeringRings');
        const crBodyMat = new THREE.MeshStandardMaterial({ color: 0xd4b483, roughness: 0.76, metalness: 0.02 });
        const crCapMat = new THREE.MeshStandardMaterial({
          map: createHatchTexture('#c29f6d', 'rgba(67,20,7,0.35)', 30, 10),
          roughness: 0.8
        });

        SPEC.crYs.forEach((y0) => {
          const prof = [
            [SPEC.crIR, y0],
            [SPEC.crR, y0],
            [SPEC.crR, y0 + SPEC.crThick],
            [SPEC.crIR, y0 + SPEC.crThick]
          ];
          const m = new THREE.Mesh(buildRevolvedSolidY(prof, isAirframeCut, 64, true), [crBodyMat.clone(), crCapMat.clone()]);
          g.add(m);
          registerMesh(m, 'centeringRings', false);
        });

        // Backup stainless shock cord eye-bolt on Forward Ring (Y = 260 mm, at +X/+Z)
        const fwdEye = buildHardwareEyeBolt(false);
        fwdEye.position.set(18.0, 260.0, 11.0);
        fwdEye.scale.setScalar(0.72);
        fwdEye.traverse(c => { if (c.isMesh) registerMesh(c, 'centeringRings', false); });
        g.add(fwdEye);
      }

      // --- 6. INTERNAL G135 ALUMINUM ROCKET MOTOR (Y = 0 to 252.0 mm) ---
      // 6a. Aluminum Casing & Circlips
      {
        const g = getOrCreatePartGroup('motorCasing');
        const caseProf = [
          [12.5, 0.0],
          [14.5, 0.0],
          [14.5, 252.0],
          [12.5, 252.0],
          [12.5, 249.3],
          [13.1, 249.3],
          [13.1, 248.0],
          [12.5, 248.0],
          [12.5, 4.0],
          [13.1, 4.0],
          [13.1, 2.7],
          [12.5, 2.7]
        ];
        const caseMesh = new THREE.Mesh(
          buildRevolvedSolidY(caseProf, isMotorCut, 64, true),
          [
            new THREE.MeshStandardMaterial({ color: 0xd1d5db, metalness: 0.90, roughness: 0.22 }),
            new THREE.MeshStandardMaterial({ map: createHatchTexture('#cbd5e1', 'rgba(15,23,42,0.34)', 45, 10), metalness: 0.55, roughness: 0.35 })
          ]
        );
        g.add(caseMesh);
        registerMesh(caseMesh, 'motorCasing', false);

        // Aft & Forward Circlips
        const clipMat = new THREE.MeshStandardMaterial({ color: 0x334155, metalness: 0.85, roughness: 0.3 });
        [2.8, 248.0].forEach(y0 => {
          const cProf = [[11.1, y0], [13.0, y0], [13.0, y0 + 1.2], [11.1, y0 + 1.2]];
          const cm = new THREE.Mesh(buildRevolvedSolidY(cProf, isMotorCut, 48, true), [clipMat.clone(), clipMat.clone()]);
          g.add(cm);
          registerMesh(cm, 'motorCasing', false);
        });
      }

      // 6b. Graphite Nozzle (Y = 4 to 28) + Black O-Ring
      {
        const g = getOrCreatePartGroup('motorNozzle');
        const nozProf = [
          [8.0, 4.0],
          [12.425, 4.0],
          [12.425, 14.7],
          [10.8, 14.7],
          [10.8, 17.3],
          [12.425, 17.3],
          [12.425, 28.0],
          [9.5, 28.0],
          [3.0, 17.0],
          [3.0, 15.0]
        ];
        const nozMesh = new THREE.Mesh(
          buildRevolvedSolidY(nozProf, isMotorCut, 56, true),
          [
            new THREE.MeshStandardMaterial({ color: 0x4b5563, metalness: 0.30, roughness: 0.65 }),
            new THREE.MeshStandardMaterial({ map: createHatchTexture('#374151', 'rgba(226,232,240,0.3)', -45, 9), roughness: 0.65 })
          ]
        );
        g.add(nozMesh);
        registerMesh(nozMesh, 'motorNozzle', false);

        const oringMat = new THREE.MeshStandardMaterial({ color: 0x111827, roughness: 0.8, metalness: 0.05 });
        const aftOring = new THREE.Mesh(
          buildRevolvedSolidY(makeORingProfile(11.65, 16.0, 1.7, 18), isMotorCut, 48, true),
          [oringMat, oringMat.clone()]
        );
        g.add(aftOring);
        registerMesh(aftOring, 'motorNozzle', false);
      }

      // 6c. 200 mm Cardboard Liner & Main Propellant Grain (Y = 28 to 228)
      {
        const g = getOrCreatePartGroup('motorGrain');
        // Liner (OD 25 / ID 21)
        const linerProf = [[10.5, 28.0], [12.46, 28.0], [12.46, 228.0], [10.5, 228.0]];
        const linerMesh = new THREE.Mesh(
          buildRevolvedSolidY(linerProf, isMotorCut, 56, true),
          [
            new THREE.MeshStandardMaterial({ color: 0xb4773e, roughness: 0.85, metalness: 0.02 }),
            new THREE.MeshStandardMaterial({ map: createHatchTexture('#a36732', 'rgba(67,20,7,0.35)', 30, 10), roughness: 0.85 })
          ]
        );
        g.add(linerMesh);
        registerMesh(linerMesh, 'motorGrain', false);

        // Main Propellant Grain (OD 21 / 8 mm hollow core)
        const grainProf = [[4.0, 28.0], [10.45, 28.0], [10.45, 228.0], [4.0, 228.0]];
        const grainMesh = new THREE.Mesh(
          buildRevolvedSolidY(grainProf, isMotorCut, 56, true),
          [
            new THREE.MeshStandardMaterial({ color: 0xeab308, roughness: 0.55, metalness: 0.05 }),
            new THREE.MeshStandardMaterial({ map: createHatchTexture('#d9a306', 'rgba(66,32,6,0.34)', 45, 11), roughness: 0.6 })
          ]
        );
        g.add(grainMesh);
        g.userData.grainMesh = grainMesh;
        registerMesh(grainMesh, 'motorGrain', false);
      }

      // 6d. Forward Closure (Y = 228 to 248), O-Ring, 12 mm Delay Grain & 6 mm Ejection Charge
      {
        const g = getOrCreatePartGroup('motorClosure');
        const closProf = [
          [6.0, 228.0],
          [12.425, 228.0],
          [12.425, 233.7],
          [10.8, 233.7],
          [10.8, 236.3],
          [12.425, 236.3],
          [12.425, 248.0],
          [6.6, 248.0],
          [6.0, 247.3],
          [6.0, 242.0],
          [1.0, 242.0],
          [1.0, 240.0],
          [6.0, 240.0]
        ];
        const closMesh = new THREE.Mesh(
          buildRevolvedSolidY(closProf, isMotorCut, 56, true),
          [
            new THREE.MeshStandardMaterial({ color: 0x2563eb, metalness: 0.78, roughness: 0.26 }),
            new THREE.MeshStandardMaterial({ map: createHatchTexture('#1d4ed8', 'rgba(224,242,254,0.38)', -45, 9), metalness: 0.45, roughness: 0.35 })
          ]
        );
        g.add(closMesh);
        registerMesh(closMesh, 'motorClosure', false);

        // Forward O-Ring
        const fOringMat = new THREE.MeshStandardMaterial({ color: 0x111827, roughness: 0.8 });
        const fOring = new THREE.Mesh(
          buildRevolvedSolidY(makeORingProfile(11.65, 235.0, 1.7, 18), isMotorCut, 48, true),
          [fOringMat, fOringMat.clone()]
        );
        g.add(fOring);
        registerMesh(fOring, 'motorClosure', false);

        // 12 mm Orange Delay Grain (anchored at top Y = 240 so scaling Y shrinks upward during Coast!)
        const delayProf = [[0.0, -11.9], [5.85, -11.9], [5.85, 0.0], [0.0, 0.0]];
        const delayMat = new THREE.MeshStandardMaterial({ color: 0xf97316, roughness: 0.62, metalness: 0.04 });
        const delayMesh = new THREE.Mesh(buildRevolvedSolidY(delayProf, isMotorCut, 40, true), [delayMat, delayMat.clone()]);
        delayMesh.position.y = 240.0;
        g.add(delayMesh);
        simObjs.delayGrainMesh = delayMesh;
        registerMesh(delayMesh, 'motorClosure', false);

        // 6 mm Ejection Charge Well block (Y = 242 to 247.5)
        const ejProf = [[0.0, 242.1], [5.8, 242.1], [5.8, 247.4], [0.0, 247.4]];
        const ejMat = new THREE.MeshStandardMaterial({ color: 0x1e293b, roughness: 0.88 });
        const ejMesh = new THREE.Mesh(buildRevolvedSolidY(ejProf, isMotorCut, 40, true), [ejMat, ejMat.clone()]);
        g.add(ejMesh);
        registerMesh(ejMesh, 'motorClosure', false);
      }

      // --- 7. DUAL-PLATE EJECTION BAFFLE COUPLER (Y = 280 to 335, OD 53.7) ---
      {
        const g = getOrCreatePartGroup('baffle');
        const bafProf = [[24.75, 280.0], [SPEC.baffleR, 280.0], [SPEC.baffleR, 335.0], [24.75, 335.0]];
        const bafMat = new THREE.MeshStandardMaterial({ color: 0x64748b, metalness: 0.45, roughness: 0.55 });
        const bafCapMat = new THREE.MeshStandardMaterial({
          map: createHatchTexture('#475569', 'rgba(226,232,240,0.34)', 45, 10),
          roughness: 0.6
        });
        const sleeve = new THREE.Mesh(buildRevolvedSolidY(bafProf, isAirframeCut, 64, true), [bafMat, bafCapMat]);
        g.add(sleeve);
        registerMesh(sleeve, 'baffle', false);

        // Bottom staggered plate (Y = 286..290, 6 perimeter holes)
        const plateMat = new THREE.MeshStandardMaterial({ color: 0x94a3b8, metalness: 0.58, roughness: 0.42 });
        const botPlate = new THREE.Mesh(buildPerforatedBafflePlate(286.0, 4.0, 24.8, isAirframeCut, false), plateMat);
        g.add(botPlate);
        registerMesh(botPlate, 'baffle', false);

        // Top staggered plate (Y = 326..330, 4 inner offset holes)
        const topPlate = new THREE.Mesh(buildPerforatedBafflePlate(326.0, 4.0, 24.8, isAirframeCut, true), plateMat.clone());
        g.add(topPlate);
        registerMesh(topPlate, 'baffle', false);

        // Top stainless steel U-bolt anchored at Y = 330..340 mm
        const uBolt = buildHardwareEyeBolt(false);
        uBolt.position.y = 330.0;
        uBolt.traverse(c => { if (c.isMesh) registerMesh(c, 'baffle', false); });
        g.add(uBolt);
      }

      // --- 8. PARACHUTE BAY, PACKED BUNDLE, DYNAMIC KEVLAR CORD & UNFURLED CANOPY ---
      {
        const g = getOrCreatePartGroup('recovery');

        // 8a. Neatly Folded Ripstop Nylon Parachute Bundle (Y = 445 to 585)
        const bundleGroup = new THREE.Group();
        bundleGroup.position.y = 515.0;
        const layers = 8;
        for (let i = 0; i < layers; i++) {
          const yOff = -62 + i * 17.5;
          const r = 21.5 + (i % 2 === 0 ? 1.2 : -0.6);
          const seg = new THREE.Mesh(
            new THREE.CylinderGeometry(r, r * 0.96, 15.5, 24),
            new THREE.MeshStandardMaterial({
              color: i % 2 === 0 ? 0xf97316 : 0xf8fafc,
              roughness: 0.78,
              metalness: 0.02
            })
          );
          seg.position.y = yOff;
          seg.scale.set(1, 1, 0.95);
          bundleGroup.add(seg);
          registerMesh(seg, 'recovery', false);
        }
        // Subtle retaining shroud wrap bands
        for (const yBand of [-32, 0, 32]) {
          const band = new THREE.Mesh(
            new THREE.TorusGeometry(22.3, 1.0, 8, 28),
            new THREE.MeshStandardMaterial({ color: 0xe2e8f0, roughness: 0.65 })
          );
          band.rotation.x = Math.PI / 2;
          band.position.y = yBand;
          bundleGroup.add(band);
          registerMesh(band, 'recovery', false);
        }
        g.add(bundleGroup);
        simObjs.packedChute = bundleGroup;

        // 8b. Unfurled 3D Domed Octagonal Parachute Canopy (hidden until Stage 4)
        const unfurled = buildUnfurledParachuteGroup();
        unfurled.visible = false;
        unfurled.scale.setScalar(0.01);
        g.add(unfurled);
        simObjs.unfurledChute = unfurled;

        // 8c. Dynamic Kevlar Shock Cord (updated every frame via updateShockCord)
        const cordMat = new THREE.MeshStandardMaterial({ color: 0xfacc15, roughness: 0.85, metalness: 0.02 });
        const dummyCurve = new THREE.CatmullRomCurve3([new THREE.Vector3(0, 340, 0), new THREE.Vector3(0, 635, 0)]);
        const cordMesh = new THREE.Mesh(new THREE.TubeGeometry(dummyCurve, 36, 1.8, 8, false), cordMat);
        g.add(cordMesh);
        simObjs.shockCordMesh = cordMesh;
        registerMesh(cordMesh, 'recovery', false);
      }

      // --- 9. 2× BLACK 1010 LAUNCH RAIL BUTTONS (Y = 60 & 460 mm at θ = 90°, +Z) ---
      {
        const g = getOrCreatePartGroup('railButtons');
        const btnMat = new THREE.MeshStandardMaterial({ color: 0x1e293b, roughness: 0.42, metalness: 0.12 });
        const screwMat = new THREE.MeshStandardMaterial({ color: 0xe2e8f0, metalness: 0.9, roughness: 0.22 });

        [60.0, 460.0].forEach(yPos => {
          const btn = new THREE.Group();
          btn.position.set(0, yPos, SPEC.bodyR);
          btn.rotation.x = Math.PI / 2; // Point outward along +Z

          const base = new THREE.Mesh(new THREE.CylinderGeometry(4.75, 4.75, 2.2, 20), btnMat);
          base.position.y = 1.1;
          const neck = new THREE.Mesh(new THREE.CylinderGeometry(3.1, 3.1, 3.2, 20), btnMat);
          neck.position.y = 3.8;
          const cap = new THREE.Mesh(new THREE.CylinderGeometry(4.75, 4.75, 2.0, 20), btnMat);
          cap.position.y = 6.4;
          const screw = new THREE.Mesh(new THREE.CylinderGeometry(1.8, 1.8, 0.8, 12), screwMat);
          screw.position.y = 7.6;

          [base, neck, cap, screw].forEach(m => {
            btn.add(m);
            registerMesh(m, 'railButtons', false);
          });
          g.add(btn);
        });
      }

      applyMaterialStates();
    }

    // =========================================================================
    // 7. LIVE FLIGHT, EXHAUST PLUME, SMOKE & EJECTION GAS PARTICLE EFFECTS
    // =========================================================================
    function buildFlightEffects() {
      // 1. Multi-Layer Glowing Exhaust Plume out of 6 mm Nozzle Throat (Y = 4 downward)
      const plumeGroup = new THREE.Group();
      plumeGroup.position.set(0, 4.0, 0);
      plumeGroup.visible = false;

      const outerFlame = new THREE.Mesh(
        new THREE.ConeGeometry(28, 250, 24, 1, true),
        new THREE.MeshBasicMaterial({
          color: 0xf97316,
          transparent: true,
          opacity: 0.65,
          side: THREE.DoubleSide,
          blending: THREE.AdditiveBlending,
          depthWrite: false
        })
      );
      outerFlame.rotation.x = Math.PI;
      outerFlame.position.y = -125;

      const midFlame = new THREE.Mesh(
        new THREE.ConeGeometry(16, 175, 20, 1, true),
        new THREE.MeshBasicMaterial({
          color: 0xfef08a,
          transparent: true,
          opacity: 0.82,
          side: THREE.DoubleSide,
          blending: THREE.AdditiveBlending,
          depthWrite: false
        })
      );
      midFlame.rotation.x = Math.PI;
      midFlame.position.y = -88;

      const coreFlame = new THREE.Mesh(
        new THREE.ConeGeometry(7.5, 90, 16),
        new THREE.MeshBasicMaterial({
          color: 0xffffff,
          transparent: true,
          opacity: 0.94,
          blending: THREE.AdditiveBlending,
          depthWrite: false
        })
      );
      coreFlame.rotation.x = Math.PI;
      coreFlame.position.y = -45;

      plumeGroup.add(outerFlame, midFlame, coreFlame);
      plumeGroup.userData = { outerFlame, midFlame, coreFlame };
      rocketRoot.add(plumeGroup);
      simObjs.plumeGroup = plumeGroup;

      // 2. Chamber Core Combustion Glow (inside 8 mm hollow grain core Y = 28..228)
      const coreGlow = new THREE.Mesh(
        new THREE.CylinderGeometry(3.8, 3.8, 200, 16),
        new THREE.MeshBasicMaterial({
          color: 0xffb703,
          transparent: true,
          opacity: 0.85,
          blending: THREE.AdditiveBlending,
          depthWrite: false
        })
      );
      coreGlow.position.y = 128;
      coreGlow.visible = false;
      rocketRoot.add(coreGlow);
      simObjs.coreGlowMesh = coreGlow;

      // Dynamic Nozzle PointLight
      const nozzleLight = new THREE.PointLight(0xff8c00, 0, 420);
      nozzleLight.position.set(0, -35, -35);
      rocketRoot.add(nozzleLight);
      simObjs.nozzleLight = nozzleLight;

      // 3. Ejection Charge Flash Sphere in 6 mm Ejection Well (Y = 246)
      const ejFlash = new THREE.Mesh(
        new THREE.SphereGeometry(12, 16, 16),
        new THREE.MeshBasicMaterial({
          color: 0xfffbeb,
          transparent: true,
          opacity: 0.0,
          blending: THREE.AdditiveBlending,
          depthWrite: false
        })
      );
      ejFlash.position.y = 246;
      ejFlash.visible = false;
      rocketRoot.add(ejFlash);
      simObjs.ejectFlashMesh = ejFlash;

      const ejLight = new THREE.PointLight(0xfbbf24, 0, 260);
      ejLight.position.set(0, 265, -25);
      rocketRoot.add(ejLight);
      simObjs.ejectLight = ejLight;

      // 4. Soft White Tracking Smoke Particles (Stage 2 Coast & Delay Burn)
      const smokeCount = 55;
      const smokePos = new Float32Array(smokeCount * 3);
      simObjs.smokeData = [];
      for (let i = 0; i < smokeCount; i++) {
        simObjs.smokeData.push({
          phase: i / smokeCount,
          driftX: (Math.random() - 0.5) * 28,
          driftZ: (Math.random() - 0.5) * 28
        });
      }
      const smokeGeo = new THREE.BufferGeometry();
      smokeGeo.setAttribute('position', new THREE.BufferAttribute(smokePos, 3));
      const smokePts = new THREE.Points(
        smokeGeo,
        new THREE.PointsMaterial({
          color: 0xe2e8f0,
          size: 18,
          transparent: true,
          opacity: 0.48,
          depthWrite: false
        })
      );
      smokePts.visible = false;
      rocketRoot.add(smokePts);
      simObjs.smokeParticles = smokePts;

      // 5. Ejection Gas Pressure Particles Traveling Through Staggered Baffle (Stage 3)
      const ejectCount = 72;
      const ejectPos = new Float32Array(ejectCount * 3);
      const ejectCol = new Float32Array(ejectCount * 3);
      simObjs.ejectData = [];
      for (let i = 0; i < ejectCount; i++) {
        simObjs.ejectData.push({
          phase: i / ejectCount,
          angle: (i % 6) * (Math.PI / 3) + Math.PI / 6 + (Math.random() - 0.5) * 0.25,
          innerAngle: (i % 4) * (Math.PI / 2) + Math.PI / 4 + (Math.random() - 0.5) * 0.25
        });
      }
      const ejectGeo = new THREE.BufferGeometry();
      ejectGeo.setAttribute('position', new THREE.BufferAttribute(ejectPos, 3));
      ejectGeo.setAttribute('color', new THREE.BufferAttribute(ejectCol, 3));
      const ejectPts = new THREE.Points(
        ejectGeo,
        new THREE.PointsMaterial({
          size: 9.5,
          vertexColors: true,
          transparent: true,
          opacity: 0.92,
          blending: THREE.AdditiveBlending,
          depthWrite: false
        })
      );
      ejectPts.visible = false;
      rocketRoot.add(ejectPts);
      simObjs.ejectParticles = ejectPts;
    }

    // =========================================================================
    // 8. GRID, 900 mm VERTICAL SCALE RULER & 3D CG/CP STABILITY MARKERS
    // =========================================================================
    function buildGridAndScaleRuler() {
      gridGroup = new THREE.Group();

      const grid = new THREE.GridHelper(1100, 44, 0x1e3a5f, 0x0f1d35);
      grid.position.y = -12;
      gridGroup.add(grid);

      const shadowPlane = new THREE.Mesh(
        new THREE.PlaneGeometry(1100, 1100),
        new THREE.ShadowMaterial({ opacity: 0.28 })
      );
      shadowPlane.rotation.x = -Math.PI / 2;
      shadowPlane.position.y = -11.95;
      shadowPlane.receiveShadow = true;
      gridGroup.add(shadowPlane);

      // Precision 0–900 mm vertical engineering scale ruler at X = +142 mm
      rulerGroup = new THREE.Group();
      const rx = 142.0;
      const majorVerts = [rx, 0, 0, rx, 900, 0];
      const minorVerts = [];
      for (let y = 0; y <= 900; y += 25) {
        if (y % 100 === 0) {
          majorVerts.push(rx - 10, y, 0, rx + 8, y, 0);
        } else if (y % 50 === 0) {
          minorVerts.push(rx - 6, y, 0, rx + 4, y, 0);
        } else {
          minorVerts.push(rx - 3, y, 0, rx, y, 0);
        }
      }
      const majGeo = new THREE.BufferGeometry();
      majGeo.setAttribute('position', new THREE.Float32BufferAttribute(majorVerts, 3));
      rulerGroup.add(new THREE.LineSegments(majGeo, new THREE.LineBasicMaterial({ color: 0x38bdf8, transparent: true, opacity: 0.8 })));

      const minGeo = new THREE.BufferGeometry();
      minGeo.setAttribute('position', new THREE.Float32BufferAttribute(minorVerts, 3));
      rulerGroup.add(new THREE.LineSegments(minGeo, new THREE.LineBasicMaterial({ color: 0x475569, transparent: true, opacity: 0.6 })));

      gridGroup.add(rulerGroup);
      scene.add(gridGroup);
    }

    function buildCGCP3DMarkers() {
      cgcpGroup = new THREE.Group();

      // Horizontal pointer bars + Stability Margin Bracket at X = +88 mm
      const bx = 88.0;
      const bracketVerts = [
        // CG pointer line from body wall (29) to bx
        29, SPEC.cgY, 0, bx + 16, SPEC.cgY, 0,
        // CP pointer line from body wall (29) to bx
        29, SPEC.cpY, 0, bx + 16, SPEC.cpY, 0,
        // Vertical margin bracket line
        bx, SPEC.cpY, 0, bx, SPEC.cgY, 0
      ];
      const bGeo = new THREE.BufferGeometry();
      bGeo.setAttribute('position', new THREE.Float32BufferAttribute(bracketVerts, 3));
      cgcpGroup.add(new THREE.LineSegments(bGeo, new THREE.LineBasicMaterial({ color: 0x34d399, transparent: true, opacity: 0.9 })));

      // Subtle glowing ring on the airframe at CG (Y=308.6) and CP (Y=208.4)
      const cgRing = new THREE.Mesh(
        new THREE.TorusGeometry(SPEC.bodyR + 1.5, 1.0, 10, 48),
        new THREE.MeshBasicMaterial({ color: 0xffffff })
      );
      cgRing.rotation.x = Math.PI / 2;
      cgRing.position.y = SPEC.cgY;
      cgcpGroup.add(cgRing);

      const cpRing = new THREE.Mesh(
        new THREE.TorusGeometry(SPEC.bodyR + 1.5, 1.0, 10, 48),
        new THREE.MeshBasicMaterial({ color: 0xef4444 })
      );
      cpRing.rotation.x = Math.PI / 2;
      cpRing.position.y = SPEC.cpY;
      cgcpGroup.add(cpRing);

      scene.add(cgcpGroup);
    }

    // =========================================================================
    // 9. DYNAMIC SHOCK CORD, EXPLODED TRANSFORMS & 4-STAGE FLIGHT SIMULATOR
    // =========================================================================
    function updateShockCord(baffleTopY, noseEyeY, chutePos, deployedAmount) {
      const mesh = simObjs.shockCordMesh;
      if (!mesh) return;

      const pts = [];
      if (deployedAmount < 0.04 && state.explodePct < 5) {
        // Neatly coiled zigzag/helix inside parachute bay between baffle U-bolt (Y=342) and nose eye (Y=635)
        const coils = 28;
        for (let i = 0; i <= coils; i++) {
          const f = i / coils;
          const y = baffleTopY + f * (noseEyeY - baffleTopY);
          const env = Math.sin(f * Math.PI);
          const r = 16.5 * env;
          const a = f * Math.PI * 5.0;
          pts.push(new THREE.Vector3(r * Math.cos(a), y, Math.max(-4, r * Math.sin(a) + 4)));
        }
      } else {
        // Stretched Kevlar cord running from baffle U-bolt -> parachute swivel -> detached nose cone eye-bolt!
        const p0 = new THREE.Vector3(0, baffleTopY, 0);
        const pMid1 = new THREE.Vector3(
          chutePos.x * 0.35 - 12 * deployedAmount,
          baffleTopY + (chutePos.y - baffleTopY) * 0.45,
          chutePos.z * 0.35
        );
        const pChute = chutePos.clone();
        const pNose = new THREE.Vector3(
          partGroups.get('noseCone').position.x,
          noseEyeY,
          partGroups.get('noseCone').position.z
        );
        const pMid2 = pChute.clone().lerp(pNose, 0.5).add(new THREE.Vector3(10 * deployedAmount, -14 * deployedAmount, 0));
        pts.push(p0, pMid1, pChute, pMid2, pNose);
      }

      const curve = new THREE.CatmullRomCurve3(pts);
      const newGeo = new THREE.TubeGeometry(curve, 36, 1.8, 8, false);
      mesh.geometry.dispose();
      mesh.geometry = newGeo;
    }

    function applyAssemblyTransforms(nowMs = 0) {
      const exp = state.explodePct / 100;
      const simT = state.simProgress;

      // Base Exploded offsets (smoothly combined with Flight Sim nose/chute motion)
      const gNose = partGroups.get('noseCone');
      const gBaffle = partGroups.get('baffle');
      const gRecov = partGroups.get('recovery');
      const gFins = partGroups.get('fins');
      const gMMT = partGroups.get('mmtAssembly');
      const gCR = partGroups.get('centeringRings');
      const gMotorCase = partGroups.get('motorCasing');
      const gMotorNoz = partGroups.get('motorNozzle');
      const gMotorGrain = partGroups.get('motorGrain');
      const gMotorClos = partGroups.get('motorClosure');

      if (!gNose) return;

      // Stage 4 separation factor (simT 0.72 -> 1.00)
      const deployRaw = Math.max(0, Math.min(1, (simT - 0.72) / 0.28));
      const deployEase = deployRaw * deployRaw * (3 - 2 * deployRaw);

      // Nose Cone: Explodes +165 mm upward; during Stage 4 separates +235 mm upward with slight tilt
      gNose.position.set(
        deployEase * 48,
        exp * 165 + deployEase * 235,
        0
      );
      gNose.rotation.z = -deployEase * 0.28;

      // Baffle & Recovery Bay: Explodes upward slightly (+45 / +95 mm)
      gBaffle.position.set(0, exp * 48, 0);
      gRecov.position.set(0, 0, 0); // Keeps shock cord anchored in rocket root space

      // Fins: Explode radially outward by 75 mm
      if (gFins && gFins.userData.finMeshes) {
        gFins.userData.finMeshes.forEach(fp => {
          fp.position.set(fp.userData.dirX * exp * 78, 0, fp.userData.dirZ * exp * 78);
        });
      }

      // Motor Mount & Centering Rings stay anchored; Aft Retainer slides downward
      if (gMMT && gMMT.userData.retainerSub) {
        gMMT.userData.retainerSub.position.y = -exp * 265;
      }

      // Internal G135 Motor slides cleanly downward out of MMT during explode
      const motorDrop = -exp * 210;
      gMotorCase.position.y = motorDrop;
      gMotorNoz.position.y = motorDrop - exp * 40;
      gMotorGrain.position.y = motorDrop;
      gMotorClos.position.y = motorDrop + exp * 28;

      // --- FLIGHT SIMULATOR 4-STAGE EFFECTS ---
      // Stage 1: Main Burn (0.00 < simT <= 0.28)
      const inBurn = simT > 0.002 && simT <= 0.28;
      simObjs.plumeGroup.visible = inBurn;
      simObjs.coreGlowMesh.visible = inBurn;
      simObjs.plumeGroup.position.y = 4.0 + gMotorNoz.position.y;
      simObjs.coreGlowMesh.position.y = 128.0 + gMotorGrain.position.y;

      if (inBurn) {
        const burnEnv = Math.sin(((simT) / 0.28) * Math.PI);
        const flicker = 0.86 + 0.26 * Math.sin(nowMs * 0.055) * Math.cos(nowMs * 0.023);
        const sY = Math.max(0.25, burnEnv * 1.15 * flicker);
        const sXZ = 0.82 + 0.22 * flicker;
        simObjs.plumeGroup.scale.set(sXZ, sY, sXZ);
        simObjs.coreGlowMesh.material.opacity = 0.55 + 0.35 * flicker;
        simObjs.nozzleLight.intensity = 3.2 * burnEnv * flicker;
        simObjs.nozzleLight.position.y = -30 + gMotorNoz.position.y;
      } else {
        simObjs.nozzleLight.intensity = 0;
      }

      // Stage 2: Coast & Delay Burn (0.28 < simT <= 0.56)
      const inDelay = simT > 0.28 && simT <= 0.56;
      if (simObjs.delayGrainMesh) {
        let delayFrac = 1.0;
        if (simT <= 0.28) delayFrac = 1.0 - (simT / 0.28) * 0.14; // Small initial ignition burn during liftoff
        else if (simT <= 0.56) delayFrac = 0.86 * (1.0 - (simT - 0.28) / 0.28);
        else delayFrac = 0.02;
        simObjs.delayGrainMesh.scale.y = Math.max(0.02, delayFrac);
        simObjs.delayGrainMesh.visible = delayFrac > 0.03;
      }

      // Tracking Smoke Stream during Delay Burn
      simObjs.smokeParticles.visible = inDelay;
      if (inDelay) {
        const posAttr = simObjs.smokeParticles.geometry.getAttribute('position');
        const tAnim = (nowMs * 0.00075) % 1;
        for (let i = 0; i < simObjs.smokeData.length; i++) {
          const d = simObjs.smokeData[i];
          const p = (d.phase + tAnim) % 1;
          // Smoke flows down from delay grain (235) through nozzle (4) and puffs 220 mm aft
          const y = 225 - p * 445 + motorDrop;
          const spread = p > 0.5 ? (p - 0.5) * 2.4 : 0.12;
          posAttr.setXYZ(i, d.driftX * spread, y, d.driftZ * spread);
        }
        posAttr.needsUpdate = true;
      }

      // Stage 3: Ejection Charge Ignition & Staggered Baffle Gas Flow (0.56 < simT <= 0.76)
      const inEject = simT > 0.56 && simT <= 0.78;
      simObjs.ejectFlashMesh.visible = inEject;
      simObjs.ejectParticles.visible = inEject;
      if (inEject) {
        const eProg = (simT - 0.56) / 0.22;
        const flashEnv = Math.max(0, 1.0 - eProg * 1.9);
        simObjs.ejectFlashMesh.position.y = 246 + gMotorClos.position.y;
        simObjs.ejectFlashMesh.scale.setScalar(0.6 + flashEnv * 1.9);
        simObjs.ejectFlashMesh.material.opacity = flashEnv * 0.92;
        simObjs.ejectLight.intensity = flashEnv * 4.5;

        const posAttr = simObjs.ejectParticles.geometry.getAttribute('position');
        const colAttr = simObjs.ejectParticles.geometry.getAttribute('color');
        const tFlow = (nowMs * 0.0018) % 1;
        for (let i = 0; i < simObjs.ejectData.length; i++) {
          const d = simObjs.ejectData[i];
          const p = (d.phase + tFlow) % 1;
          const y = 246 + p * 395; // Travels from ejection well (246) through baffle (280–335) into chute bay (641)
          let r = 8;
          let ang = d.angle;
          if (y < 286) {
            r = 4 + ((y - 246) / 40) * 14;
          } else if (y < 328) {
            // Deflects inward from outer perimeter holes (r=16.5) to inner staggered holes (r=9)
            const bf = (y - 286) / 42;
            r = 16.5 * (1 - bf) + 9.0 * bf;
            ang = d.angle * (1 - bf) + d.innerAngle * bf;
          } else {
            // Expands into parachute bay as cooled pressurizing gas
            r = 9 + Math.sin(((y - 328) / 310) * Math.PI) * 16;
            ang = d.innerAngle + (y - 328) * 0.012;
          }
          posAttr.setXYZ(i, r * Math.cos(ang), y, Math.abs(r * Math.sin(ang))); // Keep cleanly visible in cutaway

          // Color transitions from hot orange-amber (below baffle) to cooled cyan-white gas (above baffle)
          if (y < 305) {
            colAttr.setXYZ(i, 1.0, 0.55, 0.12);
          } else {
            colAttr.setXYZ(i, 0.55, 0.88, 1.0);
          }
        }
        posAttr.needsUpdate = true;
        colAttr.needsUpdate = true;
      } else {
        simObjs.ejectLight.intensity = 0;
      }

      // Stage 4: Parachute Bundle Pop-Out -> Unfurled 3D Domed Canopy
      const packed = simObjs.packedChute;
      const unfurled = simObjs.unfurledChute;
      let chuteAttachPos = new THREE.Vector3(0, 515 + exp * 100, 0);

      if (deployEase < 0.01) {
        packed.visible = true;
        packed.position.set(0, 515 + exp * 102, 0);
        packed.scale.setScalar(1.0);
        unfurled.visible = false;
        chuteAttachPos.copy(packed.position);
      } else if (deployEase < 0.38) {
        // Bundle slides smoothly out of the body tube (Y=515 -> Y=755)
        const p = deployEase / 0.38;
        packed.visible = true;
        packed.position.set(-14 * p, 515 + p * 245, 0);
        packed.scale.setScalar(1.0 - p * 0.25);
        unfurled.visible = false;
        chuteAttachPos.copy(packed.position);
      } else {
        // Unfurls smoothly into vibrant 3D domed octagonal ripstop canopy above body tube!
        const u = (deployEase - 0.38) / 0.62;
        const uEase = 1 - Math.pow(1 - u, 3);
        packed.visible = u < 0.18;
        packed.scale.setScalar(Math.max(0.01, 0.75 * (1 - u / 0.18)));

        unfurled.visible = true;
        const sway = Math.sin(nowMs * 0.0022) * 0.07;
        unfurled.position.set(-38 * uEase, 755 + uEase * 48, 0);
        unfurled.rotation.z = 0.14 + sway;
        unfurled.scale.set(
          Math.max(0.05, uEase),
          Math.max(0.12, 0.35 + uEase * 0.65),
          Math.max(0.05, uEase)
        );
        chuteAttachPos.copy(unfurled.position);
      }

      // Update dynamic Kevlar shock cord connecting Baffle U-bolt -> Chute Swivel -> Nose Eye-bolt
      const baffleUBoltY = 341 + gBaffle.position.y;
      const noseEyeY = 636 + gNose.position.y;
      updateShockCord(baffleUBoltY, noseEyeY, chuteAttachPos, deployEase);

      // Update Live Flight Stage UI Badge
      updateFlightStageUI(simT);
    }

    function updateFlightStageUI(t) {
      const titleEl = document.getElementById('sim-stage-title');
      const descEl = document.getElementById('sim-stage-desc');
      const timeEl = document.getElementById('sim-time-readout');
      const dotEl = document.getElementById('sim-pulse-dot');

      dotEl.className = state.simPlaying
        ? 'w-2 h-2 rounded-full bg-orange-400 animate-pulse'
        : 'w-2 h-2 rounded-full bg-slate-500';

      if (t <= 0.002) {
        timeEl.textContent = 'T +0.00 s';
        titleEl.textContent = 'Ready on Launch Pad';
        titleEl.className = 'text-[11px] font-bold text-sky-300';
        descEl.textContent = 'G135 loaded (760 g, 1.76 Cal). Press Play or scrub to inspect all 4 stages.';
      } else if (t <= 0.28) {
        const sec = (t / 0.28) * 1.05;
        timeEl.textContent = `T +${sec.toFixed(2)} s`;
        titleEl.textContent = 'Stage 1: Main Burn (135 N Thrust)';
        titleEl.className = 'text-[11px] font-bold text-amber-300';
        descEl.textContent = '200 mm core grain burns rapidly; supersonic plume exits the 6 mm graphite nozzle.';
      } else if (t <= 0.56) {
        const sec = 1.05 + ((t - 0.28) / 0.28) * 5.95;
        timeEl.textContent = `T +${sec.toFixed(2)} s`;
        titleEl.textContent = 'Stage 2: Coast & Delay Grain Burn';
        titleEl.className = 'text-[11px] font-bold text-orange-300';
        descEl.textContent = 'Rocket coasts to apogee while orange 12 mm delay grain burns slowly upward with tracking smoke.';
      } else if (t <= 0.72) {
        const sec = 7.00 + ((t - 0.56) / 0.16) * 0.25;
        timeEl.textContent = `T +${sec.toFixed(2)} s`;
        titleEl.textContent = 'Stage 3: Ejection Charge & Baffle Flow';
        titleEl.className = 'text-[11px] font-bold text-sky-300';
        descEl.textContent = 'Flame clears 2 mm flash hole, pops 6 mm charge; staggered baffle cools gas & blocks embers.';
      } else {
        const sec = 7.25 + ((t - 0.72) / 0.28) * 1.75;
        timeEl.textContent = `T +${sec.toFixed(2)} s`;
        titleEl.textContent = 'Stage 4: Nose Separation & Chute Deploy';
        titleEl.className = 'text-[11px] font-bold text-emerald-300';
        descEl.textContent = 'Detachable Tangent Ogive nose slides off; Kevlar shock cord pulls out the domed ripstop canopy!';
      }
    }

    // =========================================================================
    // 10. MATERIAL MODES (CUTAWAY / SOLID / X-RAY) & SELECTION HIGHLIGHTING
    // =========================================================================
    function applyMaterialStates() {
      const sel = state.selectedId;
      const isXray = state.viewMode === 'xray';

      for (const [bomId, entries] of partMaterials.entries()) {
        const isSelected = sel === bomId;
        for (const item of entries) {
          const { mat, origOpacity, origTransparent, isOuterShell } = item;

          if (sel) {
            if (isSelected) {
              mat.emissive.setHex(0x38bdf8);
              mat.emissiveIntensity = 0.36;
              mat.transparent = isXray && isOuterShell;
              mat.opacity = (isXray && isOuterShell) ? 0.52 : 1.0;
              mat.depthWrite = !(isXray && isOuterShell);
            } else {
              mat.emissive.setHex(0x000000);
              mat.emissiveIntensity = 0;
              mat.transparent = true;
              mat.opacity = (isXray && isOuterShell) ? 0.12 : Math.min(origOpacity, 0.34);
              mat.depthWrite = false;
            }
          } else {
            mat.emissive.setHex(0x000000);
            mat.emissiveIntensity = 0;
            if (isXray && isOuterShell) {
              mat.transparent = true;
              mat.opacity = 0.22;
              mat.depthWrite = false;
            } else {
              mat.transparent = origTransparent;
              mat.opacity = origOpacity;
              mat.depthWrite = !origTransparent;
            }
          }
          mat.needsUpdate = true;
        }
      }

      // Sync BOM rows
      document.querySelectorAll('.bom-row').forEach(btn => {
        const active = btn.dataset.id === sel;
        btn.classList.toggle('bg-sky-500/20', active);
        btn.classList.toggle('border-sky-400/55', active);
        btn.classList.toggle('text-white', active);
        btn.classList.toggle('bg-slate-900/60', !active);
        btn.classList.toggle('border-transparent', !active);
        btn.classList.toggle('text-slate-300', !active);
      });

      document.getElementById('clear-sel-btn').classList.toggle('hidden', !sel);

      // Update Inspector Card
      const card = document.getElementById('inspector-card');
      const spec = BOM_DATA.find(b => b.id === sel);
      if (spec) {
        document.getElementById('insp-swatch').style.backgroundColor = spec.swatch;
        document.getElementById('insp-name').textContent = spec.name;
        document.getElementById('insp-material').textContent = spec.material;
        document.getElementById('insp-span').textContent = spec.span;
        document.getElementById('insp-mass').textContent = spec.mass;
        document.getElementById('insp-dims').textContent = spec.dims;
        document.getElementById('insp-role').textContent = spec.role;
        card.classList.remove('hidden');
      } else {
        card.classList.add('hidden');
      }
    }

    function selectComponent(id) {
      state.selectedId = (state.selectedId === id) ? null : id;
      applyMaterialStates();
    }

    // =========================================================================
    // 11. PROJECTED CALLOUT PINS, 900 mm RULER & CG/CP STABILITY OVERLAY
    // =========================================================================
    const calloutItems = [];
    const rulerLabels = [];
    let cgBadgeEl, cpBadgeEl, marginBadgeEl;

    function buildCalloutsDOM() {
      const layer = document.getElementById('labels-layer');
      const svg = document.getElementById('leader-svg');
      layer.innerHTML = '';
      svg.innerHTML = '';
      calloutItems.length = 0;
      rulerLabels.length = 0;

      // Component Callout Badges
      for (const def of CALLOUT_DEFS) {
        const el = document.createElement('button');
        el.type = 'button';
        el.className = 'overlay-el pointer-events-auto cursor-pointer absolute top-0 left-0 -translate-x-1/2 -translate-y-1/2 px-2 py-0.5 rounded-lg bg-slate-950/88 border border-sky-400/50 font-mono-tech text-[10px] font-semibold text-sky-200 whitespace-nowrap shadow-lg hover:bg-sky-500 hover:text-slate-950';
        el.textContent = def.label;
        el.addEventListener('click', (e) => {
          e.stopPropagation();
          selectComponent(def.bom);
        });
        layer.appendChild(el);

        const line = document.createElementNS('http://www.w3.org/2000/svg', 'line');
        line.setAttribute('stroke', 'rgba(56, 189, 248, 0.5)');
        line.setAttribute('stroke-width', '1.2');
        svg.appendChild(line);

        const dot = document.createElementNS('http://www.w3.org/2000/svg', 'circle');
        dot.setAttribute('r', '2.5');
        dot.setAttribute('fill', '#38bdf8');
        svg.appendChild(dot);

        calloutItems.push({ def, el, line, dot });
      }

      // 0..900 mm Ruler Station Labels
      for (let mm = 0; mm <= 900; mm += 100) {
        const el = document.createElement('div');
        el.className = 'overlay-el absolute top-0 left-0 -translate-y-1/2 font-mono-tech text-[10px] font-medium text-sky-300/80 bg-slate-950/75 px-1.5 py-0.5 rounded border border-slate-700/60 whitespace-nowrap';
        el.textContent = `${mm} mm`;
        layer.appendChild(el);
        rulerLabels.push({ mm, el });
      }

      // Classic Black/White 4-Quadrant CG Marker Badge
      cgBadgeEl = document.createElement('div');
      cgBadgeEl.className = 'overlay-el absolute top-0 left-0 -translate-y-1/2 flex items-center gap-1.5 px-2 py-1 rounded-xl bg-slate-950/92 border border-white/50 shadow-xl whitespace-nowrap';
      cgBadgeEl.innerHTML = `
        <svg class="w-4 h-4 shrink-0" viewBox="0 0 24 24">
          <circle cx="12" cy="12" r="10" fill="#ffffff" stroke="#0f172a" stroke-width="2"/>
          <path d="M12,2 A10,10 0 0,1 22,12 L12,12 Z" fill="#0f172a"/>
          <path d="M12,22 A10,10 0 0,1 2,12 L12,12 Z" fill="#0f172a"/>
        </svg>
        <div class="leading-tight">
          <div class="font-mono-tech text-[10px] font-bold text-white">CG: 308.6 mm</div>
          <div class="font-mono-tech text-[9px] text-slate-400">591.4 from tip | 760 g</div>
        </div>
      `;
      layer.appendChild(cgBadgeEl);

      // Classic Red/White Bullseye CP Marker Badge
      cpBadgeEl = document.createElement('div');
      cpBadgeEl.className = 'overlay-el absolute top-0 left-0 -translate-y-1/2 flex items-center gap-1.5 px-2 py-1 rounded-xl bg-slate-950/92 border border-red-400/60 shadow-xl whitespace-nowrap';
      cpBadgeEl.innerHTML = `
        <svg class="w-4 h-4 shrink-0" viewBox="0 0 24 24">
          <circle cx="12" cy="12" r="10" fill="#ffffff" stroke="#ef4444" stroke-width="2.2"/>
          <circle cx="12" cy="12" r="5" fill="#ef4444"/>
        </svg>
        <div class="leading-tight">
          <div class="font-mono-tech text-[10px] font-bold text-red-300">CP: 208.4 mm</div>
          <div class="font-mono-tech text-[9px] text-slate-400">691.6 from tip</div>
        </div>
      `;
      layer.appendChild(cpBadgeEl);

      // Stability Margin Badge
      marginBadgeEl = document.createElement('div');
      marginBadgeEl.className = 'overlay-el absolute top-0 left-0 -translate-y-1/2 px-2 py-0.5 rounded-lg bg-emerald-950/92 border border-emerald-400/65 font-mono-tech text-[10px] font-bold text-emerald-300 shadow-lg whitespace-nowrap';
      marginBadgeEl.textContent = 'Margin: 100.2 mm (1.76 Cal — Optimal)';
      layer.appendChild(marginBadgeEl);
    }

    const _proj = new THREE.Vector3();

    function projectToScreen(x, y, z) {
      _proj.set(x, y, z).project(camera);
      if (_proj.z > 1) return null;
      return {
        x: (_proj.x * 0.5 + 0.5) * window.innerWidth,
        y: (-_proj.y * 0.5 + 0.5) * window.innerHeight
      };
    }

    function update2DOverlays() {
      // Component Callout Pins
      for (const { def, el, line, dot } of calloutItems) {
        if (!state.showCallouts) {
          el.style.opacity = '0';
          el.style.pointerEvents = 'none';
          line.style.display = 'none';
          dot.style.display = 'none';
          continue;
        }
        const g = partGroups.get(def.bom);
        const gx = g ? g.position.x : 0;
        const gy = g ? g.position.y : 0;
        const pt = projectToScreen(def.x + gx, def.y + gy, 0);
        if (!pt) {
          el.style.opacity = '0';
          el.style.pointerEvents = 'none';
          line.style.display = 'none';
          dot.style.display = 'none';
          continue;
        }
        const bx = pt.x + def.dx;
        const by = pt.y + def.dy;
        el.style.opacity = '1';
        el.style.pointerEvents = 'auto';
        el.style.transform = `translate3d(${bx.toFixed(1)}px, ${by.toFixed(1)}px, 0) translate(-50%, -50%)`;

        line.style.display = '';
        dot.style.display = '';
        line.setAttribute('x1', pt.x.toFixed(1));
        line.setAttribute('y1', pt.y.toFixed(1));
        line.setAttribute('x2', bx.toFixed(1));
        line.setAttribute('y2', by.toFixed(1));
        dot.setAttribute('cx', pt.x.toFixed(1));
        dot.setAttribute('cy', pt.y.toFixed(1));
      }

      // Ruler Labels
      for (const { mm, el } of rulerLabels) {
        if (!state.showGrid) {
          el.style.opacity = '0';
          continue;
        }
        const pt = projectToScreen(156, mm, 0);
        if (!pt) { el.style.opacity = '0'; continue; }
        el.style.opacity = '1';
        el.style.transform = `translate3d(${(pt.x + 8).toFixed(1)}px, ${pt.y.toFixed(1)}px, 0) translate(0, -50%)`;
      }

      // CG, CP & Stability Margin Markers
      if (cgcpGroup) cgcpGroup.visible = state.showCGCP;
      const showStab = state.showCGCP;
      const cgPt = showStab ? projectToScreen(106, SPEC.cgY, 0) : null;
      const cpPt = showStab ? projectToScreen(106, SPEC.cpY, 0) : null;
      const mgPt = showStab ? projectToScreen(98, (SPEC.cgY + SPEC.cpY) / 2, 0) : null;

      if (cgPt) {
        cgBadgeEl.style.opacity = '1';
        cgBadgeEl.style.transform = `translate3d(${(cgPt.x + 8).toFixed(1)}px, ${cgPt.y.toFixed(1)}px, 0) translate(0, -50%)`;
      } else { cgBadgeEl.style.opacity = '0'; }

      if (cpPt) {
        cpBadgeEl.style.opacity = '1';
        cpBadgeEl.style.transform = `translate3d(${(cpPt.x + 8).toFixed(1)}px, ${cpPt.y.toFixed(1)}px, 0) translate(0, -50%)`;
      } else { cpBadgeEl.style.opacity = '0'; }

      if (mgPt) {
        marginBadgeEl.style.opacity = '1';
        marginBadgeEl.style.transform = `translate3d(${(mgPt.x + 12).toFixed(1)}px, ${mgPt.y.toFixed(1)}px, 0) translate(0, -50%)`;
      } else { marginBadgeEl.style.opacity = '0'; }
    }

    // =========================================================================
    // 12. ZERO-DEPENDENCY BINARY STL EXPORTER (VERIFIED OUTWARD NORMALS, Z=0)
    // =========================================================================
    function writeGroupToBinarySTL(rootGroup) {
      rootGroup.updateMatrixWorld(true);
      const triangles = [];
      const vA = new THREE.Vector3();
      const vB = new THREE.Vector3();
      const vC = new THREE.Vector3();
      const cb = new THREE.Vector3();
      const ab = new THREE.Vector3();

      rootGroup.traverse(obj => {
        if (!obj.isMesh || !obj.geometry) return;
        const geo = obj.geometry;
        const pos = geo.getAttribute('position');
        if (!pos) return;
        const idx = geo.index;
        const mw = obj.matrixWorld;

        const pushFace = (i0, i1, i2) => {
          vA.fromBufferAttribute(pos, i0).applyMatrix4(mw);
          vB.fromBufferAttribute(pos, i1).applyMatrix4(mw);
          vC.fromBufferAttribute(pos, i2).applyMatrix4(mw);
          cb.subVectors(vC, vB);
          ab.subVectors(vA, vB);
          cb.cross(ab).normalize();
          triangles.push([
            cb.x, cb.y, cb.z,
            vA.x, vA.y, vA.z,
            vB.x, vB.y, vB.z,
            vC.x, vC.y, vC.z
          ]);
        };

        if (idx) {
          for (let i = 0; i < idx.count; i += 3) {
            pushFace(idx.getX(i), idx.getX(i + 1), idx.getX(i + 2));
          }
        } else {
          for (let i = 0; i < pos.count; i += 3) {
            pushFace(i, i + 1, i + 2);
          }
        }
      });

      const bufLen = 84 + triangles.length * 50;
      const buffer = new ArrayBuffer(bufLen);
      const view = new DataView(buffer);

      // 80-byte ASCII header
      const header = '900mm G135 High-Power Rocket CAD - Binary STL (units: mm)';
      for (let i = 0; i < header.length && i < 80; i++) {
        view.setUint8(i, header.charCodeAt(i));
      }
      view.setUint32(80, triangles.length, true);

      let offset = 84;
      for (const t of triangles) {
        for (let k = 0; k < 12; k++) {
          view.setFloat32(offset, t[k], true);
          offset += 4;
        }
        view.setUint16(offset, 0, true);
        offset += 2;
      }
      return buffer;
    }

    function exportPrintableSTL(presetKey) {
      try {
        const exportRoot = new THREE.Group();
        const dummyMat = new THREE.MeshBasicMaterial();
        let filename = 'rocket_part.stl';

        if (presetKey === 'noseCone') {
          // 1:1 Detachable Tangent Ogive Nose Cone (360° solid, upright with flat bulkhead on Z=0)
          const geo = buildRevolvedSolidY(buildTangentOgiveProfile(), false, 96, false);
          const mesh = new THREE.Mesh(geo, dummyMat);
          mesh.rotation.x = Math.PI / 2;   // Rocket +Y -> Slicer +Z
          mesh.position.z = -645.0;        // Shift Y=645 shoulder base cleanly to Z=0
          exportRoot.add(mesh);
          filename = 'G135_detachable_ogive_nosecone_1to1_255mm.stl';
        } else if (presetKey === 'centeringRings') {
          // All 3 Centering Rings (OD 53.8, ID 31.6, H 4.0) laid flat side-by-side on Z=0
          const prof = [[SPEC.crIR, 0], [SPEC.crR, 0], [SPEC.crR, SPEC.crThick], [SPEC.crIR, SPEC.crThick]];
          const baseGeo = buildRevolvedSolidY(prof, false, 84, false);
          [-62, 0, 62].forEach(xOff => {
            const m = new THREE.Mesh(baseGeo, dummyMat);
            m.rotation.x = Math.PI / 2;
            m.position.set(xOff, 0, 0);
            exportRoot.add(m);
          });
          filename = 'G135_centering_rings_3x_53.8x31.6mm.stl';
        } else if (presetKey === 'baffle') {
          // Support-Free Ejection Baffle Kit: Coupler Sleeve + Bottom Plate + Top Plate on Z=0
          const sleeveProf = [[24.75, 0], [SPEC.baffleR, 0], [SPEC.baffleR, 55.0], [24.75, 55.0]];
          const sleeve = new THREE.Mesh(buildRevolvedSolidY(sleeveProf, false, 80, false), dummyMat);
          sleeve.rotation.x = Math.PI / 2;
          sleeve.position.set(-34, 0, 0);
          exportRoot.add(sleeve);

          const pBot = new THREE.Mesh(buildPerforatedBafflePlate(0, 4.0, 24.8, false, false), dummyMat);
          pBot.rotation.x = Math.PI / 2;
          pBot.position.set(32, 30, 0);
          exportRoot.add(pBot);

          const pTop = new THREE.Mesh(buildPerforatedBafflePlate(0, 4.0, 24.8, false, true), dummyMat);
          pTop.rotation.x = Math.PI / 2;
          pTop.position.set(32, -30, 0);
          exportRoot.add(pTop);
          filename = 'G135_dual_plate_ejection_baffle_1to1.stl';
        } else if (presetKey === 'cutawayDemo50') {
          // 50% Scale Cutaway Demo Model (450 mm long) with flat cut plane cleanly resting on Z=0!
          const addCut = (prof, segs = 48) => {
            exportRoot.add(new THREE.Mesh(buildRevolvedSolidY(prof, true, segs, true), dummyMat));
          };
          addCut([[SPEC.bodyIR, 0], [SPEC.bodyR, 0], [SPEC.bodyR, 700], [SPEC.bodyIR, 700]], 56);
          addCut(buildTangentOgiveProfile(), 56);
          addCut([[SPEC.mmtIR, 0], [SPEC.mmtR, 0], [SPEC.mmtR, 265], [SPEC.mmtIR, 265]], 44);
          SPEC.crYs.forEach(y0 => addCut([[SPEC.crIR, y0], [SPEC.crR, y0], [SPEC.crR, y0 + 4], [SPEC.crIR, y0 + 4]], 44));
          addCut([[12.5, 0], [14.5, 0], [14.5, 252], [12.5, 252]], 44);
          addCut([[8, 4], [12.425, 4], [12.425, 28], [9.5, 28], [3, 17], [3, 15]], 40);
          addCut([[4, 28], [12.45, 28], [12.45, 228], [4, 228]], 40);
          addCut([[6, 228], [12.425, 228], [12.425, 248], [6, 248], [6, 242], [1, 242], [1, 240], [6, 240]], 40);
          addCut([[24.75, 280], [SPEC.baffleR, 280], [SPEC.baffleR, 335], [24.75, 335]], 44);
          exportRoot.add(new THREE.Mesh(buildPerforatedBafflePlate(286, 4, 24.8, true, false), dummyMat));
          exportRoot.add(new THREE.Mesh(buildPerforatedBafflePlate(326, 4, 24.8, true, true), dummyMat));

          // Add the 2 back-half TTW fins (30° and 150°)
          const finGeo = buildTTWFinGeometry();
          [30, 150].forEach(deg => {
            const fm = new THREE.Mesh(finGeo, dummyMat);
            fm.rotation.y = -(deg * Math.PI) / 180;
            exportRoot.add(fm);
          });

          // Scale 50% (flat cut plane is already at Z=0, body extends into +Z!)
          exportRoot.scale.setScalar(0.5);
          filename = 'G135_rocket_50pct_cutaway_demo_flatZ0.stl';
        }

        const stlBuffer = writeGroupToBinarySTL(exportRoot);

        // Dispose temporary export geometries
        const disposed = new Set();
        exportRoot.traverse(c => {
          if (c.geometry && !disposed.has(c.geometry)) {
            disposed.add(c.geometry);
            c.geometry.dispose();
          }
        });
        dummyMat.dispose();

        const blob = new Blob([stlBuffer], { type: 'application/octet-stream' });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = filename;
        document.body.appendChild(a);
        a.click();
        document.body.removeChild(a);
        setTimeout(() => URL.revokeObjectURL(url), 1200);

        showToast(`Exported ${filename} (${(blob.size / 1024).toFixed(0)} KB)`);
      } catch (err) {
        console.error('STL export failed:', err);
        showToast('STL export error — check console.');
      }
    }

    // =========================================================================
    // 13. CAMERA PRESETS, UI WIRING & RAYCASTING
    // =========================================================================
    function animateCameraTo(pos, target) {
      camAnim.active = true;
      camAnim.startTime = performance.now();
      camAnim.startPos.copy(camera.position);
      camAnim.endPos.copy(pos);
      camAnim.startTarget.copy(controls.target);
      camAnim.endTarget.copy(target);
    }

    function applyCameraPreset(key) {
      document.querySelectorAll('.cam-btn').forEach(btn => {
        const active = btn.dataset.cam === key;
        btn.classList.toggle('bg-sky-500/25', active);
        btn.classList.toggle('text-sky-200', active);
        btn.classList.toggle('border-sky-400/45', active);
      });

      switch (key) {
        case 'full':
          animateCameraTo(new THREE.Vector3(270, 500, -1040), new THREE.Vector3(0, 445, 0));
          break;
        case 'motor':
          animateCameraTo(new THREE.Vector3(140, 155, -365), new THREE.Vector3(0, 130, 0));
          break;
        case 'recovery':
          animateCameraTo(new THREE.Vector3(165, 620, -490), new THREE.Vector3(0, 575, 0));
          break;
        case 'top':
          animateCameraTo(new THREE.Vector3(0, 1180, -30), new THREE.Vector3(0, 120, 0));
          break;
        case 'side':
          animateCameraTo(new THREE.Vector3(0, 450, -1120), new THREE.Vector3(0, 450, 0));
          break;
      }
    }

    function buildBOMListUI() {
      const container = document.getElementById('bom-list');
      container.innerHTML = '';
      BOM_DATA.forEach((item, idx) => {
        const btn = document.createElement('button');
        btn.dataset.id = item.id;
        btn.className = 'bom-row w-full flex items-center justify-between gap-2 px-2 py-1.5 rounded-xl bg-slate-900/60 hover:bg-slate-800/90 border border-transparent text-left text-slate-300 transition';
        btn.innerHTML = `
          <div class="flex items-center gap-2 min-w-0">
            <span class="font-mono-tech text-[10px] text-slate-500 w-4 text-right shrink-0">${idx + 1}.</span>
            <span class="w-2.5 h-2.5 rounded-full shrink-0 ring-1 ring-white/25" style="background:${item.swatch}"></span>
            <span class="text-[11px] font-medium truncate">${item.name}</span>
          </div>
          <span class="font-mono-tech text-[10px] text-slate-400 shrink-0">${item.mass}</span>
        `;
        btn.addEventListener('click', () => selectComponent(item.id));
        container.appendChild(btn);
      });
    }

    function applyPanelStates() {
      const lp = document.getElementById('left-panel');
      const rp = document.getElementById('right-panel');
      lp.classList.toggle('opacity-0', !state.leftOpen);
      lp.classList.toggle('scale-95', !state.leftOpen);
      lp.classList.toggle('pointer-events-none', !state.leftOpen);

      rp.classList.toggle('opacity-0', !state.rightOpen);
      rp.classList.toggle('scale-95', !state.rightOpen);
      rp.classList.toggle('pointer-events-none', !state.rightOpen);
    }

    let toastTimer = null;
    function showToast(msg) {
      const box = document.getElementById('toast-box');
      document.getElementById('toast-msg').textContent = msg;
      box.classList.remove('opacity-0', 'translate-y-2');
      box.classList.add('opacity-100', 'translate-y-0');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        box.classList.add('opacity-0', 'translate-y-2');
        box.classList.remove('opacity-100', 'translate-y-0');
      }, 3600);
    }

    function updatePlayButtonUI() {
      const text = document.getElementById('sim-play-text');
      const icon = document.getElementById('sim-play-icon');
      if (state.simPlaying) {
        text.textContent = 'Pause Sim';
        icon.innerHTML = '<path d="M6 5h4v14H6zm8 0h4v14h-4z" />';
      } else {
        text.textContent = state.simProgress > 0.01 && state.simProgress < 0.99 ? 'Resume Sim' : 'Play Mechanism';
        icon.innerHTML = '<path d="M8 5v14l11-7z" />';
      }
    }

    function setupEventListeners() {
      // Collapsible Panels
      document.getElementById('left-toggle-btn').addEventListener('click', () => {
        state.leftOpen = !state.leftOpen;
        if (window.innerWidth < 768 && state.leftOpen) state.rightOpen = false;
        applyPanelStates();
      });
      document.getElementById('right-toggle-btn').addEventListener('click', () => {
        state.rightOpen = !state.rightOpen;
        if (window.innerWidth < 768 && state.rightOpen) state.leftOpen = false;
        applyPanelStates();
      });

      // Right Tabs
      document.querySelectorAll('.rtab-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          state.rightTab = btn.dataset.rtab;
          document.querySelectorAll('.rtab-btn').forEach(b => {
            const active = b.dataset.rtab === state.rightTab;
            b.className = active
              ? 'rtab-btn py-1.5 px-2 rounded-xl text-xs font-semibold bg-sky-500/25 text-sky-200 border border-sky-400/45 transition'
              : 'rtab-btn py-1.5 px-2 rounded-xl text-xs font-semibold text-slate-400 hover:text-white border border-transparent transition';
          });
          document.getElementById('rtab-bom').classList.toggle('hidden', state.rightTab !== 'bom');
          document.getElementById('rtab-stl').classList.toggle('hidden', state.rightTab !== 'stl');
        });
      });

      // View Modes (Cutaway / Solid / X-Ray)
      document.querySelectorAll('.view-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          const next = btn.dataset.view;
          if (state.viewMode === next) return;
          const needsRebuild = (state.viewMode === 'cutaway') !== (next === 'cutaway');
          state.viewMode = next;

          document.querySelectorAll('.view-btn').forEach(b => {
            const active = b.dataset.view === next;
            b.className = active
              ? 'view-btn py-1.5 px-1.5 rounded-lg text-[11px] font-semibold bg-sky-500/25 text-sky-200 border border-sky-400/45 transition'
              : 'view-btn py-1.5 px-1.5 rounded-lg text-[11px] font-semibold text-slate-400 hover:text-white border border-transparent transition';
          });

          if (needsRebuild) buildRocketAssembly();
          else applyMaterialStates();
          applyAssemblyTransforms(performance.now());
        });
      });

      // Exploded Assembly Slider
      document.getElementById('slider-explode').addEventListener('input', (e) => {
        state.explodePct = Number(e.target.value);
        document.getElementById('explode-val').textContent = `${state.explodePct}%`;
        applyAssemblyTransforms(performance.now());
      });

      // Flight & Recovery Simulator Controls
      document.getElementById('sim-play-btn').addEventListener('click', () => {
        if (state.simProgress >= 0.995) state.simProgress = 0;
        state.simPlaying = !state.simPlaying;
        if (state.simPlaying && state.explodePct > 0) {
          state.explodePct = 0;
          document.getElementById('slider-explode').value = 0;
          document.getElementById('explode-val').textContent = '0%';
        }
        updatePlayButtonUI();
      });

      document.getElementById('sim-reset-btn').addEventListener('click', () => {
        state.simPlaying = false;
        state.simProgress = 0;
        document.getElementById('slider-sim').value = 0;
        updatePlayButtonUI();
        applyAssemblyTransforms(performance.now());
      });

      document.getElementById('slider-sim').addEventListener('input', (e) => {
        state.simPlaying = false;
        state.simProgress = Number(e.target.value) / 1000;
        updatePlayButtonUI();
        applyAssemblyTransforms(performance.now());
      });

      // Display Toggles
      document.getElementById('toggle-cgcp').addEventListener('change', (e) => {
        state.showCGCP = e.target.checked;
      });
      document.getElementById('toggle-callouts').addEventListener('change', (e) => {
        state.showCallouts = e.target.checked;
      });
      document.getElementById('toggle-motor-cut').addEventListener('change', (e) => {
        state.motorCutaway = e.target.checked;
        if (state.viewMode === 'cutaway') {
          buildRocketAssembly();
          applyAssemblyTransforms(performance.now());
        }
      });
      document.getElementById('toggle-grid').addEventListener('change', (e) => {
        state.showGrid = e.target.checked;
        if (gridGroup) gridGroup.visible = state.showGrid;
      });

      // Camera Presets
      document.querySelectorAll('.cam-btn').forEach(btn => {
        btn.addEventListener('click', () => applyCameraPreset(btn.dataset.cam));
      });

      // Inspector Controls
      document.getElementById('clear-sel-btn').addEventListener('click', () => {
        state.selectedId = null;
        applyMaterialStates();
      });
      document.getElementById('insp-close-btn').addEventListener('click', () => {
        state.selectedId = null;
        applyMaterialStates();
      });
      document.getElementById('insp-focus-btn').addEventListener('click', () => {
        const spec = BOM_DATA.find(b => b.id === state.selectedId);
        if (!spec) return;
        const g = partGroups.get(spec.id);
        const yOff = g ? g.position.y : 0;
        const yTarget = spec.focusY + yOff;
        animateCameraTo(
          new THREE.Vector3(spec.focusDist * 0.34, yTarget + spec.focusDist * 0.14, -spec.focusDist),
          new THREE.Vector3(0, yTarget, 0)
        );
      });

      // STL Exports
      document.querySelectorAll('.stl-export-btn').forEach(btn => {
        btn.addEventListener('click', () => exportPrintableSTL(btn.dataset.stl));
      });

      // 3D Raycast Part Selection
      const raycaster = new THREE.Raycaster();
      const pointer = new THREE.Vector2();
      let downPos = { x: 0, y: 0 };

      renderer.domElement.addEventListener('pointerdown', (e) => {
        downPos = { x: e.clientX, y: e.clientY };
      });

      renderer.domElement.addEventListener('pointerup', (e) => {
        if (Math.hypot(e.clientX - downPos.x, e.clientY - downPos.y) > 6) return;
        const rect = renderer.domElement.getBoundingClientRect();
        pointer.x = ((e.clientX - rect.left) / rect.width) * 2 - 1;
        pointer.y = -((e.clientY - rect.top) / rect.height) * 2 + 1;

        raycaster.setFromCamera(pointer, camera);
        const hits = raycaster.intersectObjects(clickableMeshes, false);
        if (hits.length > 0 && hits[0].object.userData.bomId) {
          selectComponent(hits[0].object.userData.bomId);
          if (!state.rightOpen && window.innerWidth >= 768) {
            state.rightOpen = true;
            applyPanelStates();
          }
        } else if (state.selectedId) {
          state.selectedId = null;
          applyMaterialStates();
        }
      });

      // Responsive Resize
      window.addEventListener('resize', () => {
        camera.aspect = window.innerWidth / window.innerHeight;
        camera.updateProjectionMatrix();
        renderer.setSize(window.innerWidth, window.innerHeight);
      });
    }

    // =========================================================================
    // 14. MAIN 60FPS ANIMATION LOOP
    // =========================================================================
    let lastTime = 0;
    function animate(now) {
      requestAnimationFrame(animate);
      const dt = lastTime ? Math.min((now - lastTime) / 1000, 0.05) : 0.016;
      lastTime = now;

      // Advance Live Flight & Parachute Simulation
      if (state.simPlaying) {
        state.simProgress += dt / state.simDurationSec;
        if (state.simProgress >= 1.0) {
          state.simProgress = 1.0;
          state.simPlaying = false;
          updatePlayButtonUI();
        }
        document.getElementById('slider-sim').value = Math.round(state.simProgress * 1000);
        applyAssemblyTransforms(now);
      } else if (state.simProgress > 0.002) {
        // Keep exhaust flicker, smoke drift, baffle gas flow, and canopy sway alive while paused on a stage
        applyAssemblyTransforms(now);
      }

      // Smooth Camera Transitions
      if (camAnim.active) {
        const t = Math.min((now - camAnim.startTime) / camAnim.duration, 1);
        const ease = 1 - Math.pow(1 - t, 3);
        camera.position.lerpVectors(camAnim.startPos, camAnim.endPos, ease);
        controls.target.lerpVectors(camAnim.startTarget, camAnim.endTarget, ease);
        if (t >= 1) camAnim.active = false;
      }

      controls.update();
      renderer.render(scene, camera);
      update2DOverlays();
    }

    window.onload = function () {
      try {
        initThreeScene();
        requestAnimationFrame(animate);
      } catch (err) {
        console.error('3D CAD Viewer failed to start:', err);
        document.getElementById('viewport').innerHTML =
          '<div class="flex items-center justify-center h-full text-slate-300 text-sm p-6 text-center">Unable to start WebGL 3D viewer. Please ensure hardware acceleration is enabled.</div>';
      }
    };
  </script>
</body>
