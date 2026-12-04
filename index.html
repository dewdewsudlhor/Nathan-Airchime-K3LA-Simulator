# Nathan-Airchime-K3LA-Simulator
For SRT Diesel multiple units car horn lover , You can play/tunning these horn!
<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>K3LA BY DEWDEW - AirChime K3LA / ดีเซลรางแดวู รฟท. (#1128)</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;800&family=JetBrains+Mono:wght@500;700;800&family=Noto+Sans+Thai:wght@400;600;700;800&display=swap" rel="stylesheet">
  <style>
    * {
      -webkit-tap-highlight-color: transparent;
      -webkit-touch-callout: none;
    }

    html, body {
      font-family: 'Noto Sans Thai', 'Inter', sans-serif;
      background-color: #090c12;
      color: #f1f5f9;
      user-select: none;
      -webkit-user-select: none;
      overscroll-behavior: none;
      -webkit-text-size-adjust: 100%;
    }

    .font-mono-tech {
      font-family: 'JetBrains Mono', monospace;
    }

    /* Bulletproof iOS touch handling: prevents callout menu, magnifier, text selection & page scroll */
    .no-touch-action {
      touch-action: manipulation;
      user-select: none;
      -webkit-user-select: none;
      -webkit-touch-callout: none;
    }

    .hold-horn-zone {
      touch-action: none !important;
      user-select: none !important;
      -webkit-user-select: none !important;
      -webkit-touch-callout: none !important;
    }

    @keyframes hornVibrate {
      0% { transform: translate(0px, 0px) rotate(0deg); }
      25% { transform: translate(-1.2px, 0.8px) rotate(-0.35deg); }
      50% { transform: translate(1.2px, -0.8px) rotate(0.35deg); }
      75% { transform: translate(-0.8px, -1px) rotate(-0.2deg); }
      100% { transform: translate(0.8px, 1px) rotate(0.2deg); }
    }

    .horn-active {
      animation: hornVibrate 0.065s infinite linear;
      filter: drop-shadow(0 0 22px rgba(245, 158, 11, 0.55));
    }

    /* Expanding sound wave ring */
    @keyframes wavePulse {
      0% {
        transform: translate(-50%, -50%) scale(0.45);
        opacity: 0.8;
      }
      100% {
        transform: translate(-50%, -50%) scale(2.4);
        opacity: 0;
      }
    }

    .sound-ring {
      position: absolute;
      top: 50%;
      left: 50%;
      width: 150px;
      height: 150px;
      border-radius: 9999px;
      border: 2px solid rgba(251, 191, 36, 0.65);
      pointer-events: none;
      animation: wavePulse 0.9s cubic-bezier(0.16, 1, 0.3, 1) forwards;
    }

    /* Manual Horn 3D Button */
    .btn-manual-horn {
      background: linear-gradient(180deg, #ef4444 0%, #b91c1c 100%);
      box-shadow: 0 6px 0 #7f1d1d, 0 12px 24px rgba(220, 38, 38, 0.4);
      transition: transform 0.06s ease, box-shadow 0.06s ease, filter 0.1s ease;
    }

    .btn-manual-horn.is-pressing {
      transform: translateY(5px);
      box-shadow: 0 1px 0 #7f1d1d, 0 4px 16px rgba(239, 68, 68, 0.75);
      filter: brightness(1.15);
    }

    /* Auto 3-Blast Yellow Button */
    .btn-auto-horn {
      background: linear-gradient(180deg, #f59e0b 0%, #d97706 100%);
      box-shadow: 0 5px 0 #92400e, 0 10px 20px rgba(245, 158, 11, 0.3);
      transition: transform 0.08s ease, box-shadow 0.08s ease;
    }

    .btn-auto-horn:active,
    .btn-auto-horn.is-running {
      transform: translateY(4px);
      box-shadow: 0 1px 0 #92400e, 0 4px 12px rgba(245, 158, 11, 0.5);
    }

    /* Custom Range Sliders */
    input[type="range"].loco-slider {
      -webkit-appearance: none;
      appearance: none;
      width: 100%;
      height: 8px;
      background: #1e293b;
      border-radius: 9999px;
      outline: none;
      touch-action: pan-x;
    }

    input[type="range"].loco-slider::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      width: 26px;
      height: 26px;
      border-radius: 50%;
      background: radial-gradient(circle at 35% 35%, #ffffff, #94a3b8);
      border: 2px solid #f59e0b;
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.6);
      cursor: pointer;
    }

    @keyframes headlightSweep {
      0%, 100% { opacity: 0.85; transform: scale(1); }
      50% { opacity: 1; transform: scale(1.06); }
    }
    .headlight-glow {
      animation: headlightSweep 1.2s infinite ease-in-out;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col items-center justify-start py-3 px-3 sm:py-5 sm:px-4">

  <!-- Silent HTML5 Media Channel Unlocker (Forces iOS Safari & WKWebView to route Web Audio through Speaker even if Mute Switch is ON) -->
  <audio id="ios-media-unlock" playsinline webkit-playsinline loop preload="auto"
    src="data:audio/wav;base64,UklGRigAAABXQVZFZm10IBIAAAABAAEARKwAAIhYAQACABAAAABkYXRhAgAAAAEA"></audio>

  <!-- Main Container -->
  <main class="w-full max-w-md space-y-3">

    <!-- iOS Audio Hardware Status & Quick Test Bar -->
    <div id="audio-status-bar"
      class="w-full bg-[#101622] border border-amber-500/40 rounded-xl px-3 py-2 flex items-center justify-between gap-2 text-xs transition">
      <button id="audio-status-btn" type="button" class="flex items-center gap-2 text-left flex-1 min-w-0 no-touch-action">
        <span id="audio-status-dot" class="w-2.5 h-2.5 rounded-full bg-amber-400 animate-pulse shrink-0"></span>
        <span id="audio-status-text" class="font-bold text-amber-300 truncate">แตะปุ่มใดก็ได้เพื่อเปิดเสียง iOS</span>
      </button>
      <div class="flex items-center gap-1.5 shrink-0">
        <button id="btn-test-beep" type="button"
          class="font-mono-tech text-[10px] font-bold px-2 py-1 rounded-lg bg-amber-500/20 hover:bg-amber-500/30 text-amber-300 border border-amber-500/40 active:scale-95 no-touch-action">
          🔊 ทดสอบเสียง
        </button>
        <span id="audio-state-tag" class="font-mono-tech text-[10px] px-1.5 py-1 rounded bg-slate-800 text-slate-300">iOS</span>
      </div>
    </div>

    <!-- 1. HEADER CARD -->
    <header class="bg-[#121824] border border-slate-800 rounded-2xl p-3.5 shadow-xl space-y-2.5">
      <!-- Game Title Banner -->
      <div class="flex items-center justify-between bg-gradient-to-r from-amber-500/20 via-amber-400/10 to-transparent border border-amber-500/35 rounded-xl px-3 py-1.5">
        <div class="flex items-center gap-2">
          <span class="text-sm">🚂</span>
          <span class="font-mono-tech text-sm sm:text-base font-extrabold tracking-wider bg-gradient-to-r from-amber-300 via-yellow-200 to-amber-400 bg-clip-text text-transparent">
            K3LA BY DEWDEW
          </span>
        </div>
        <span class="font-mono-tech text-[10px] font-bold px-2 py-0.5 rounded-md bg-amber-500/20 text-amber-300 border border-amber-500/40">
          iOS READY
        </span>
      </div>

      <div class="flex items-center justify-between gap-2">
        <!-- Brand Badge & Title -->
        <div class="flex items-center gap-2.5 min-w-0">
          <div class="shrink-0 bg-gradient-to-b from-slate-200 to-slate-400 text-slate-900 font-mono-tech font-extrabold text-xs px-2.5 py-1.5 rounded-lg shadow border border-white/60 tracking-wider">
            NATHAN
          </div>
          <div class="min-w-0">
            <div class="flex items-center gap-1.5 flex-wrap">
              <h1 class="text-sm sm:text-base font-extrabold text-white tracking-tight truncate">
                AirChime K3LA
              </h1>
              <span class="px-2 py-0.5 text-[10px] font-mono-tech font-bold rounded-full bg-amber-500/15 text-amber-400 border border-amber-500/40 shrink-0">
                3-CHIME
              </span>
            </div>
            <p id="header-preset-subtitle" class="text-[11px] text-amber-300/95 font-medium truncate">
              ดีเซลรางแดวู รฟท. (#1128) • D# • F# • B major
            </p>
          </div>
        </div>

        <!-- Live dB & PSI Digital Readout -->
        <div class="shrink-0 bg-[#090d14] border border-slate-800 rounded-xl px-2.5 py-1.5 text-right font-mono-tech">
          <div class="flex items-center justify-end gap-1.5">
            <span id="active-led" class="w-2 h-2 rounded-full bg-slate-600 transition-colors"></span>
            <span id="db-display" class="text-sm font-extrabold text-white">0</span>
            <span class="text-[10px] text-slate-400">dB</span>
          </div>
          <div class="text-[11px] font-bold text-amber-400 leading-tight mt-0.5">
            <span id="psi-display">135</span> PSI
          </div>
        </div>
      </div>

      <!-- Mode Switcher Bar -->
      <div class="grid grid-cols-2 gap-1.5 bg-[#0a0e17] p-1 rounded-xl border border-slate-800/80">
        <button id="btn-mode-sim" type="button"
          class="py-1.5 px-2 rounded-lg text-xs font-bold bg-amber-500 text-slate-950 shadow transition no-touch-action">
          🎛️ แผงควบคุมแตร
        </button>
        <button id="btn-mode-game" type="button"
          class="py-1.5 px-2 rounded-lg text-xs font-bold text-slate-300 hover:text-white transition no-touch-action">
          🎮 โหมดเกมทางข้าม
        </button>
      </div>
    </header>

    <!-- 2. CROSSING RHYTHM GAME PANEL (Hidden in Simulator Mode) -->
    <section id="game-panel" class="hidden bg-[#121824] border border-amber-500/40 rounded-2xl p-3.5 shadow-xl space-y-3">
      <div class="flex items-center justify-between">
        <div>
          <span class="text-[11px] text-amber-400 font-bold uppercase tracking-wider">ภารกิจสัญญาณทางข้ามรถไฟ</span>
          <h2 id="game-pattern-title" class="text-xs sm:text-sm font-bold text-white">
            สัญญาณทางข้าม: ยาว – ยาว – สั้น – ยาว
          </h2>
        </div>
        <div class="flex items-center gap-2 font-mono-tech">
          <div class="bg-[#090d14] border border-slate-800 px-2.5 py-1 rounded-lg text-center">
            <div class="text-[9px] text-slate-400">COMBO</div>
            <div id="game-streak" class="text-xs font-extrabold text-emerald-400">0x</div>
          </div>
          <div class="bg-[#090d14] border border-slate-800 px-2.5 py-1 rounded-lg text-center">
            <div class="text-[9px] text-slate-400">SCORE</div>
            <div id="game-score" class="text-xs font-extrabold text-amber-400">0</div>
          </div>
        </div>
      </div>

      <!-- Visual Railway Crossing Scene with Approaching SRT Daewoo #1128 Train -->
      <div class="relative h-24 rounded-xl bg-gradient-to-b from-[#0b1322] via-[#132036] to-[#1a2840] border border-slate-800 overflow-hidden flex items-end justify-between px-3 pb-2">
        <div class="absolute bottom-5 inset-x-0 h-4 bg-emerald-950/40 border-t border-emerald-900/30"></div>

        <!-- Crossing Signal Post (Left) -->
        <div class="relative z-10 flex flex-col items-center">
          <div class="bg-slate-900 border border-slate-700 px-1.5 py-1 rounded-md flex items-center gap-1.5 shadow">
            <span id="game-lamp-l" class="w-3 h-3 rounded-full bg-red-950 transition-colors"></span>
            <span id="game-lamp-r" class="w-3 h-3 rounded-full bg-red-950 transition-colors"></span>
          </div>
          <div class="w-1.5 h-10 bg-slate-500"></div>
        </div>

        <!-- Approaching SRT Daewoo #1128 Train Visual -->
        <div id="game-train" class="relative z-10 flex flex-col items-center transition-transform duration-100" style="transform: scale(0.65) translateY(-6px);">
          <div class="w-24 h-14 bg-gradient-to-b from-blue-900 via-blue-800 to-orange-500 rounded-t-xl border-2 border-slate-300 shadow-2xl flex flex-col items-center justify-between p-1.5 relative">
            <div class="w-9 h-2.5 bg-slate-950 rounded-full flex items-center justify-around px-1">
              <div class="w-2 h-2 rounded-full bg-amber-100 shadow-[0_0_12px_4px_rgba(253,224,71,0.95)] headlight-glow"></div>
              <div class="w-2 h-2 rounded-full bg-amber-100 shadow-[0_0_12px_4px_rgba(253,224,71,0.95)] headlight-glow"></div>
            </div>
            <div class="w-full grid grid-cols-2 gap-1 px-1">
              <div class="h-4 bg-sky-950/90 rounded-sm border border-slate-400"></div>
              <div class="h-4 bg-sky-950/90 rounded-sm border border-slate-400"></div>
            </div>
            <div class="w-full flex items-center justify-between px-1.5">
              <div class="w-2 h-2 rounded-full bg-red-500 shadow-[0_0_6px_#ef4444]"></div>
              <span class="text-[8px] font-mono-tech font-extrabold text-white bg-slate-950/70 px-1 rounded">SRT 1128</span>
              <div class="w-2 h-2 rounded-full bg-red-500 shadow-[0_0_6px_#ef4444]"></div>
            </div>
          </div>
          <div class="w-36 h-1.5 bg-slate-500 rounded-full mt-0.5"></div>
        </div>

        <!-- Crossing Gate Arm (Right) -->
        <div class="relative z-10 flex flex-col items-center">
          <div id="game-gate-arm" class="w-20 h-2 rounded-full origin-right transition-transform duration-500 bg-gradient-to-r from-red-500 via-white to-red-500 border border-slate-700" style="transform: rotate(35deg);"></div>
          <div class="w-2 h-9 bg-amber-500 rounded-t"></div>
        </div>

        <!-- Feedback Overlay Text -->
        <div id="game-feedback" class="absolute inset-0 flex items-center justify-center pointer-events-none">
          <span class="text-xs font-bold px-3 py-1 rounded-full bg-slate-950/85 text-slate-200 border border-slate-700">
            เลือกด่านแล้วกด "เริ่มภารกิจ" ด้านล่าง
          </span>
        </div>
      </div>

      <!-- Rhythm Timeline Bar -->
      <div class="space-y-1">
        <div class="relative h-7 bg-[#080b12] border border-slate-800 rounded-xl overflow-hidden" id="rhythm-track">
          <div id="rhythm-notes-layer" class="absolute inset-0"></div>
          <div id="rhythm-user-layer" class="absolute inset-0 pointer-events-none"></div>
          <div id="rhythm-playhead" class="absolute top-0 bottom-0 w-0.5 bg-white shadow-[0_0_8px_#fff] z-20" style="left: 0%;"></div>
        </div>
        <div class="flex justify-between text-[10px] text-slate-400 px-1">
          <span>กดปุ่มแดง "บีบแตรเอง" ให้ตรงแถบสีเหลือง</span>
          <span id="game-timer-text" class="font-mono-tech">0.0s</span>
        </div>
      </div>

      <!-- Pattern Selector & Start Button -->
      <div class="flex items-center gap-2">
        <select id="game-pattern-select" class="bg-[#0a0f18] border border-slate-700 text-slate-200 text-xs rounded-xl px-2.5 py-2 outline-none flex-1">
          <option value="crossing">ด่าน 1: ทางข้าม (ยาว - ยาว - สั้น - ยาว)</option>
          <option value="triple">ด่าน 2: หวีด 3 ครั้ง (ปู๊นน - ปู๊นน - ปู๊นน)</option>
          <option value="station">ด่าน 3: ออกจากสถานี (ยาว - สั้น - ยาว)</option>
          <option value="emergency">ด่าน 4: เตือนฉุกเฉิน (สั้นถี่ 5 ครั้ง)</option>
        </select>
        <button id="btn-game-start" type="button"
          class="bg-emerald-500 hover:bg-emerald-400 text-slate-950 font-extrabold text-xs px-4 py-2 rounded-xl shadow transition active:scale-95 shrink-0 no-touch-action">
          ▶ เริ่มภารกิจ
        </button>
      </div>
    </section>

    <!-- 3. VISUAL HORN STAGE, TONE PRESETS & CHIME CONTROLS -->
    <section class="bg-[#121824] border border-slate-800 rounded-2xl p-3.5 shadow-xl space-y-3 relative overflow-hidden">
      <!-- Ambient & Crossing Bell Toggles -->
      <div class="flex items-center justify-between gap-2 relative z-10">
        <button id="btn-bell" type="button"
          class="flex-1 bg-[#0b101b] hover:bg-[#151d2e] border border-slate-700/80 rounded-xl py-2 px-2.5 flex items-center justify-center gap-2 text-xs font-bold text-slate-200 transition active:scale-95 no-touch-action">
          <span class="flex items-center gap-1">
            <span id="bell-dot-1" class="w-2.5 h-2.5 rounded-full bg-red-950 transition-colors"></span>
            <span id="bell-dot-2" class="w-2.5 h-2.5 rounded-full bg-red-950 transition-colors"></span>
          </span>
          <span>ระฆังทางข้าม</span>
        </button>

        <button id="btn-night" type="button"
          class="flex-1 bg-[#0b101b] hover:bg-[#151d2e] border border-slate-700/80 rounded-xl py-2 px-2.5 flex items-center justify-center gap-1.5 text-xs font-bold text-slate-200 transition active:scale-95 no-touch-action">
          <span>🌙</span>
          <span>บรรยากาศกลางคืน</span>
        </button>
      </div>

      <!-- 3-Blast Sequence Indicator -->
      <div class="flex items-center justify-between bg-[#0a0e17] border border-slate-800/90 rounded-xl px-3 py-1.5 relative z-10">
        <span class="text-[11px] text-slate-400 font-medium">จังหวะหวีด 3 ครั้ง:</span>
        <div class="flex items-center gap-1.5">
          <span id="seq-pill-0" class="w-7 h-2 rounded-full bg-slate-700 transition-all"></span>
          <span id="seq-pill-1" class="w-7 h-2 rounded-full bg-slate-700 transition-all"></span>
          <span id="seq-pill-2" class="w-7 h-2 rounded-full bg-slate-700 transition-all"></span>
        </div>
      </div>

      <!-- 3D-Style SVG Illustration of Nathan AirChime K3LA -->
      <div class="relative h-40 sm:h-44 flex items-center justify-center my-0.5">
        <div id="wave-container" class="absolute inset-0 pointer-events-none overflow-hidden"></div>
        <div id="horn-glow" class="w-40 h-40 rounded-full bg-amber-500/5 blur-2xl absolute transition-opacity duration-200"></div>

        <svg id="k3la-svg" viewBox="0 0 320 200" class="w-60 sm:w-68 h-auto relative z-10 transition-transform duration-75">
          <defs>
            <radialGradient id="bellMetal" cx="40%" cy="35%" r="65%">
              <stop offset="0%" stop-color="#f8fafc"/>
              <stop offset="45%" stop-color="#94a3b8"/>
              <stop offset="85%" stop-color="#475569"/>
              <stop offset="100%" stop-color="#1e293b"/>
            </radialGradient>
            <radialGradient id="throatDark" cx="50%" cy="50%" r="50%">
              <stop offset="0%" stop-color="#020617"/>
              <stop offset="70%" stop-color="#0f172a"/>
              <stop offset="100%" stop-color="#334155"/>
            </radialGradient>
            <linearGradient id="manifoldGrad" x1="0%" y1="0%" x2="100%" y2="100%">
              <stop offset="0%" stop-color="#cbd5e1"/>
              <stop offset="50%" stop-color="#64748b"/>
              <stop offset="100%" stop-color="#334155"/>
            </linearGradient>
          </defs>

          <!-- Cast Manifold Base & Rear Power Chambers -->
          <g opacity="0.95">
            <circle cx="115" cy="68" r="24" fill="url(#bellMetal)" stroke="#334155" stroke-width="2"/>
            <circle cx="172" cy="64" r="26" fill="url(#bellMetal)" stroke="#334155" stroke-width="2"/>
            <circle cx="228" cy="76" r="22" fill="url(#bellMetal)" stroke="#334155" stroke-width="2"/>
            <rect x="105" y="76" width="125" height="36" rx="14" fill="url(#manifoldGrad)" stroke="#1e293b" stroke-width="2"/>
          </g>

          <!-- Chime #3 (High) Left Rear Bell -->
          <g id="svg-horn-3" class="transition-opacity duration-150">
            <ellipse cx="86" cy="94" rx="26" ry="28" fill="url(#bellMetal)" stroke="#cbd5e1" stroke-width="2"/>
            <ellipse cx="84" cy="94" rx="15" ry="17" fill="url(#throatDark)"/>
          </g>

          <!-- Chime #2 (Mid) Right Front Bell -->
          <g id="svg-horn-2" class="transition-opacity duration-150">
            <path d="M175,85 L212,115 L186,142 L152,105 Z" fill="url(#manifoldGrad)"/>
            <ellipse cx="204" cy="122" rx="34" ry="36" fill="url(#bellMetal)" stroke="#e2e8f0" stroke-width="2.5"/>
            <ellipse cx="202" cy="122" rx="19" ry="21" fill="url(#throatDark)"/>
          </g>

          <!-- Chime #1 (Low) Main Front Left Bell -->
          <g id="svg-horn-1" class="transition-opacity duration-150">
            <path d="M122,88 L138,128 L102,145 L95,102 Z" fill="url(#manifoldGrad)"/>
            <ellipse cx="122" cy="134" rx="42" ry="44" fill="url(#bellMetal)" stroke="#f8fafc" stroke-width="3"/>
            <ellipse cx="120" cy="134" rx="23" ry="25" fill="url(#throatDark)"/>
          </g>
        </svg>
      </div>

      <!-- TONE PRESET SELECTOR (3 CLEAN MODES) -->
      <div class="bg-[#0a0e17] border border-slate-800/90 rounded-xl p-2 space-y-1.5 relative z-10">
        <div class="flex items-center justify-between px-0.5">
          <span class="text-[11px] font-bold text-slate-300">🎼 เลือกโทนเสียงแตร (สลับขณะบีบแตรได้):</span>
          <span id="active-preset-badge" class="font-mono-tech text-[10px] font-bold text-amber-400">D# • F# • B major</span>
        </div>
        <div class="grid grid-cols-3 gap-1.5">
          <button type="button" data-preset="standard"
            class="preset-btn py-2 px-1.5 rounded-lg border text-center transition active:scale-95 bg-amber-500/20 border-amber-400 text-amber-300 shadow-[0_0_12px_rgba(245,158,11,0.2)] no-touch-action">
            <div class="text-[10px] font-extrabold leading-tight">โทนเสียงมาตรฐาน<br><span class="text-[9px] text-amber-200/90">(Narrow font)</span></div>
            <div class="font-mono-tech text-[9px] opacity-90 mt-0.5">D# • F# • B major</div>
          </button>

          <button type="button" data-preset="raised"
            class="preset-btn py-2 px-1.5 rounded-lg border text-center transition active:scale-95 bg-[#0f1623] border-slate-800 text-slate-300 hover:border-slate-700 no-touch-action">
            <div class="text-[10.5px] font-extrabold leading-tight">โทน Raised Letter</div>
            <div class="font-mono-tech text-[9px] opacity-90 mt-0.5">E • G • C major</div>
            <div class="text-[8.5px] text-sky-300/90 mt-0.5">ไดอะแฟรมเหล็ก แหบใส</div>
          </button>

          <button type="button" data-preset="doppler"
            class="preset-btn py-2 px-1.5 rounded-lg border text-center transition active:scale-95 bg-[#0f1623] border-slate-800 text-slate-300 hover:border-slate-700 no-touch-action">
            <div class="text-[10px] font-extrabold leading-tight">โทนเสียงวิ่งผ่านไปแล้ว</div>
            <div class="font-mono-tech text-[9px] opacity-90 mt-0.5">D • F • A#</div>
            <div class="text-[8.5px] opacity-75 mt-0.5">(Doppler Pass)</div>
          </button>
        </div>
      </div>

      <!-- STAGGERED BELL ONSET SELECTOR (4 MODES + VALVE LAG SLIDER) -->
      <div class="bg-[#0a0e17] border border-slate-800/90 rounded-xl p-2 space-y-2 relative z-10">
        <div class="flex items-center justify-between px-0.5">
          <span class="text-[11px] font-bold text-slate-300">🌬️ จังหวะลมเข้าแต่ละปากแตร (ออกไม่พร้อมกัน):</span>
          <span id="active-stagger-badge" class="font-mono-tech text-[10px] font-bold text-sky-400">พร้อมกัน 3 ปาก</span>
        </div>

        <div class="grid grid-cols-2 gap-1.5">
          <button type="button" data-stagger="sync"
            class="stagger-btn py-1.5 px-2 rounded-lg border text-left transition active:scale-95 bg-sky-500/20 border-sky-400 text-sky-300 shadow-[0_0_10px_rgba(56,189,248,0.18)] no-touch-action">
            <div class="text-[10.5px] font-extrabold leading-tight">พร้อมกัน 3 ปาก</div>
            <div class="font-mono-tech text-[9px] opacity-85 mt-0.5">0ms • 0ms • 0ms</div>
          </button>

          <button type="button" data-stagger="two_then_one"
            class="stagger-btn py-1.5 px-2 rounded-lg border text-left transition active:scale-95 bg-[#0f1623] border-slate-800 text-slate-300 hover:border-slate-700 no-touch-action">
            <div class="text-[10.5px] font-extrabold leading-tight">ออก 2 ปากก่อน → ปาก #3 ตาม</div>
            <div class="font-mono-tech text-[9px] opacity-85 mt-0.5">ปาก #1+#2 ก่อน • ปาก #3 ตาม</div>
          </button>

          <button type="button" data-stagger="one_then_two"
            class="stagger-btn py-1.5 px-2 rounded-lg border text-left transition active:scale-95 bg-[#0f1623] border-slate-800 text-slate-300 hover:border-slate-700 no-touch-action">
            <div class="text-[10.5px] font-extrabold leading-tight">ออก 1 ปากก่อน → 2 ปากตามพร้อมกัน</div>
            <div class="font-mono-tech text-[9px] opacity-85 mt-0.5">ปาก #1 ก่อน • ปาก #2+#3 ตาม</div>
          </button>

          <button type="button" data-stagger="cascade"
            class="stagger-btn py-1.5 px-2 rounded-lg border text-left transition active:scale-95 bg-[#0f1623] border-slate-800 text-slate-300 hover:border-slate-700 no-touch-action">
            <div class="text-[10.5px] font-extrabold leading-tight">ไล่ทีละปาก (1 → 2 → 3)</div>
            <div class="font-mono-tech text-[9px] opacity-85 mt-0.5">ทุ้ม → กลาง → แหลม ตามลำดับ</div>
          </button>
        </div>

        <!-- Valve Lag Time Slider -->
        <div id="stagger-lag-box" class="bg-[#0f1623] border border-slate-800/80 rounded-lg px-2.5 py-1.5 space-y-1 opacity-55 transition-opacity">
          <div class="flex items-center justify-between">
            <label for="slider-stagger-lag" class="text-[10px] font-bold text-slate-300">
              หน่วงเวลาปากที่ตาม (Valve Lag):
            </label>
            <span id="slider-stagger-lag-val" class="font-mono-tech text-[10px] font-extrabold text-sky-400">
              150 ms (0.15 วิ)
            </span>
          </div>
          <input id="slider-stagger-lag" type="range" min="60" max="320" step="10" value="150" class="loco-slider">
        </div>
      </div>

      <!-- 3 INDIVIDUAL CHIME CARDS (0%, 25%, 50%, 100%) -->
      <div class="grid grid-cols-3 gap-2 relative z-10">
        <!-- Chime #1 -->
        <div class="chime-card bg-[#0b101b] border border-amber-500/40 rounded-xl p-2 flex flex-col justify-between transition cursor-pointer no-touch-action" data-chime="0">
          <div>
            <div class="flex items-center justify-between gap-1">
              <div class="flex items-center gap-1 min-w-0">
                <span id="chime-live-dot-0" class="w-1.5 h-1.5 rounded-full bg-slate-600 shrink-0 transition-colors"></span>
                <span class="text-[11px] font-bold text-amber-400 truncate">ปาก #1 (ทุ้ม)</span>
              </div>
              <span id="chime-pct-0" class="font-mono-tech text-[10px] font-bold px-1.5 py-0.5 rounded bg-emerald-500/20 text-emerald-300">100%</span>
            </div>
            <div id="chime-note-0" class="font-mono-tech text-[10px] text-slate-300 font-semibold mt-0.5 truncate">
              D#4 • 311 Hz
            </div>
          </div>
          <div class="w-full h-1.5 bg-slate-800 rounded-full overflow-hidden my-1.5">
            <div id="chime-bar-0" class="h-full bg-amber-400 transition-all duration-150" style="width: 100%"></div>
          </div>
          <div class="grid grid-cols-4 gap-0.5">
            <button type="button" data-chime="0" data-lvl="0" class="chime-step-btn text-[9px] font-mono-tech py-1.5 rounded bg-slate-900 text-slate-400 border border-slate-800 no-touch-action">0%</button>
            <button type="button" data-chime="0" data-lvl="0.25" class="chime-step-btn text-[9px] font-mono-tech py-1.5 rounded bg-slate-900 text-slate-400 border border-slate-800 no-touch-action">25</button>
            <button type="button" data-chime="0" data-lvl="0.5" class="chime-step-btn text-[9px] font-mono-tech py-1.5 rounded bg-slate-900 text-slate-400 border border-slate-800 no-touch-action">50</button>
            <button type="button" data-chime="0" data-lvl="1" class="chime-step-btn text-[9px] font-mono-tech py-1.5 rounded bg-amber-500/30 text-amber-300 font-bold border border-amber-500/60 no-touch-action">100</button>
          </div>
        </div>

        <!-- Chime #2 -->
        <div class="chime-card bg-[#0b101b] border border-amber-500/40 rounded-xl p-2 flex flex-col justify-between transition cursor-pointer no-touch-action" data-chime="1">
          <div>
            <div class="flex items-center justify-between gap-1">
              <div class="flex items-center gap-1 min-w-0">
                <span id="chime-live-dot-1" class="w-1.5 h-1.5 rounded-full bg-slate-600 shrink-0 transition-colors"></span>
                <span class="text-[11px] font-bold text-amber-400 truncate">ปาก #2 (กลาง)</span>
              </div>
              <span id="chime-pct-1" class="font-mono-tech text-[10px] font-bold px-1.5 py-0.5 rounded bg-emerald-500/20 text-emerald-300">100%</span>
            </div>
            <div id="chime-note-1" class="font-mono-tech text-[10px] text-slate-300 font-semibold mt-0.5 truncate">
              F#4 • 370 Hz
            </div>
          </div>
          <div class="w-full h-1.5 bg-slate-800 rounded-full overflow-hidden my-1.5">
            <div id="chime-bar-1" class="h-full bg-amber-400 transition-all duration-150" style="width: 100%"></div>
          </div>
          <div class="grid grid-cols-4 gap-0.5">
            <button type="button" data-chime="1" data-lvl="0" class="chime-step-btn text-[9px] font-mono-tech py-1.5 rounded bg-slate-900 text-slate-400 border border-slate-800 no-touch-action">0%</button>
            <button type="button" data-chime="1" data-lvl="0.25" class="chime-step-btn text-[9px] font-mono-tech py-1.5 rounded bg-slate-900 text-slate-400 border border-slate-800 no-touch-action">25</button>
            <button type="button" data-chime="1" data-lvl="0.5" class="chime-step-btn text-[9px] font-mono-tech py-1.5 rounded bg-slate-900 text-slate-400 border border-slate-800 no-touch-action">50</button>
            <button type="button" data-chime="1" data-lvl="1" class="chime-step-btn text-[9px] font-mono-tech py-1.5 rounded bg-amber-500/30 text-amber-300 font-bold border border-amber-500/60 no-touch-action">100</button>
          </div>
        </div>

        <!-- Chime #3 -->
        <div class="chime-card bg-[#0b101b] border border-amber-500/40 rounded-xl p-2 flex flex-col justify-between transition cursor-pointer no-touch-action" data-chime="2">
          <div>
            <div class="flex items-center justify-between gap-1">
              <div class="flex items-center gap-1 min-w-0">
                <span id="chime-live-dot-2" class="w-1.5 h-1.5 rounded-full bg-slate-600 shrink-0 transition-colors"></span>
                <span class="text-[11px] font-bold text-amber-400 truncate">ปาก #3 (แหลม)</span>
              </div>
              <span id="chime-pct-2" class="font-mono-tech text-[10px] font-bold px-1.5 py-0.5 rounded bg-emerald-500/20 text-emerald-300">100%</span>
            </div>
            <div id="chime-note-2" class="font-mono-tech text-[10px] text-slate-300 font-semibold mt-0.5 truncate">
              B4 • 494 Hz
            </div>
          </div>
          <div class="w-full h-1.5 bg-slate-800 rounded-full overflow-hidden my-1.5">
            <div id="chime-bar-2" class="h-full bg-amber-400 transition-all duration-150" style="width: 100%"></div>
          </div>
          <div class="grid grid-cols-4 gap-0.5">
            <button type="button" data-chime="2" data-lvl="0" class="chime-step-btn text-[9px] font-mono-tech py-1.5 rounded bg-slate-900 text-slate-400 border border-slate-800 no-touch-action">0%</button>
            <button type="button" data-chime="2" data-lvl="0.25" class="chime-step-btn text-[9px] font-mono-tech py-1.5 rounded bg-slate-900 text-slate-400 border border-slate-800 no-touch-action">25</button>
            <button type="button" data-chime="2" data-lvl="0.5" class="chime-step-btn text-[9px] font-mono-tech py-1.5 rounded bg-slate-900 text-slate-400 border border-slate-800 no-touch-action">50</button>
            <button type="button" data-chime="2" data-lvl="1" class="chime-step-btn text-[9px] font-mono-tech py-1.5 rounded bg-amber-500/30 text-amber-300 font-bold border border-amber-500/60 no-touch-action">100</button>
          </div>
        </div>
      </div>
    </section>

    <!-- 4. PRIMARY HORN CONTROLS & ACOUSTIC SLIDERS -->
    <section class="bg-[#121824] border border-slate-800 rounded-2xl p-3.5 shadow-xl space-y-3.5">

      <!-- Yellow Auto 3-Blast Button -->
      <button id="btn-auto-3" type="button"
        class="btn-auto-horn w-full py-3.5 px-4 rounded-2xl text-slate-950 flex flex-col items-center justify-center no-touch-action">
        <div class="flex items-center gap-2 text-base font-extrabold">
          <span>▶</span>
          <span>กดหวีด 3 ครั้ง (จังหวะรถไฟ)</span>
        </div>
        <span class="text-xs font-bold text-slate-900/80 mt-0.5">
          บีบ 3 จังหวะ (ปู๊นน – ปู๊นน – ปู๊นน)
        </span>
      </button>

      <!-- Red Big Manual Horn Button -->
      <button id="btn-manual" type="button"
        class="btn-manual-horn hold-horn-zone w-full py-5 px-4 rounded-2xl text-white flex flex-col items-center justify-center">
        <div class="flex items-center gap-2 text-lg font-extrabold tracking-wide">
          <span>🔊</span>
          <span>กดค้างบีบแตรเอง (Manual)</span>
        </div>
        <span class="text-xs text-red-100/90 mt-1">
          กดค้างที่ปุ่ม หรือกด Spacebar บนคีย์บอร์ด
        </span>
      </button>

      <!-- Slider 1: Air Pressure / Volume (dB / PSI) -->
      <div class="bg-[#0b101b] border border-slate-800/90 rounded-xl p-3 space-y-2">
        <div class="flex items-center justify-between">
          <label for="slider-psi" class="text-xs font-bold text-slate-200">
            แรงดันลมถัง / ความดัง (Air PSI / dB)
          </label>
          <span id="slider-psi-val" class="font-mono-tech text-xs font-extrabold text-amber-400">
            135 PSI (~116 dB)
          </span>
        </div>
        <input id="slider-psi" type="range" min="30" max="135" value="135" class="loco-slider">
        <div class="flex items-center justify-between text-[10px] text-slate-400">
          <span>เสียงเบา • ออกช้า (กดแช่) & ทุ้มนุ่ม</span>
          <span>เต็มถัง 135 PSI • พุ่งไว & กังวาน</span>
        </div>
      </div>

      <!-- Slider 2: Open-Field Acoustic Reverb (เสียงกังวาลกลางทุ่ง) -->
      <div class="bg-[#0b101b] border border-slate-800/90 rounded-xl p-3 space-y-2">
        <div class="flex items-center justify-between">
          <label for="slider-reverb" class="text-xs font-bold text-slate-200">
            เสียงกังวาลกลางทุ่ง (Open-Field Reverb)
          </label>
          <span id="slider-reverb-val" class="font-mono-tech text-xs font-extrabold text-sky-400">
            55%
          </span>
        </div>
        <input id="slider-reverb" type="range" min="0" max="100" value="55" class="loco-slider">
        <div class="flex items-center justify-between text-[10px] text-slate-400">
          <span>ใกล้หัวรถจักร (แห้งกระชับ)</span>
          <span>กังวาลไกลข้ามทุ่งโล่งกว้าง</span>
        </div>
      </div>

    </section>

  </main>

  <script>
    /**
     * K3LA BY DEWDEW - Nathan AirChime K3LA / SRT Daewoo #1128 Train Horn Simulator & Crossing Game
     * Bulletproof iOS Safari & WKWebView Pure Web Audio API Engine:
     * 1. Synchronous AudioContext creation & HTML5 <audio> silent channel unlock on first touch/click
     * 2. 3 Live Tone Presets:
     *    - โทนเสียงมาตรฐาน (Narrow font): D#4 (311.13 Hz), F#4 (370.00 Hz), B4 (493.88 Hz)
     *    - โทน Raised Letter (+1 Semitone Steel Diaphragm Rasp & Bright Resonance): E4 (329.63 Hz), G4 (392.00 Hz), C5 (523.25 Hz)
     *    - โทนเสียงวิ่งผ่านไปแล้ว (Doppler): D4 (293.66 Hz), F4 (349.23 Hz), A#4 (466.16 Hz)
     * 3. Continuous Air Manifold Physics (0.23s Air-In Swell, 0.42s Air-Out Decay, Seamless Re-pressurization)
     */

    const TONE_PRESETS = {
      standard: {
        id: 'standard',
        name: 'โทนเสียงมาตรฐาน (Narrow font)',
        badge: 'D# • F# • B major',
        subtitle: 'ดีเซลรางแดวู รฟท. (#1128) • D# • F# • B major',
        isSteelDiaphragm: false,
        chimes: [
          { label: 'D#4 • 311 Hz', freq: 311.13 },
          { label: 'F#4 • 370 Hz', freq: 370.00 },
          { label: 'B4 • 494 Hz',  freq: 493.88 }
        ]
      },
      raised: {
        id: 'raised',
        name: 'โทน Raised Letter',
        badge: 'E • G • C major (เหล็กแหบใส)',
        subtitle: 'K3LA Raised Letter • E • G • C major (ไดอะแฟรมเหล็ก)',
        isSteelDiaphragm: true,
        chimes: [
          { label: 'E4 • 330 Hz', freq: 329.63 },
          { label: 'G4 • 392 Hz', freq: 392.00 },
          { label: 'C5 • 523 Hz', freq: 523.25 }
        ]
      },
      doppler: {
        id: 'doppler',
        name: 'โทนเสียงวิ่งผ่านไปแล้ว',
        badge: 'D • F • A#',
        subtitle: 'เสียงวิ่งผ่านไปแล้ว (Doppler) • D • F • A#',
        isSteelDiaphragm: false,
        chimes: [
          { label: 'D4 • 294 Hz',  freq: 293.66 },
          { label: 'F4 • 349 Hz',  freq: 349.23 },
          { label: 'A#4 • 466 Hz', freq: 466.16 }
        ]
      }
    };

    const STAGGER_PRESETS = {
      sync: {
        id: 'sync',
        badge: 'พร้อมกัน 3 ปาก',
        offsetsMs: [0, 0, 0]
      },
      two_then_one: {
        id: 'two_then_one',
        badge: '2 ปากก่อน → #3 ตาม',
        offsetsMs: [0, 0, 150]
      },
      one_then_two: {
        id: 'one_then_two',
        badge: '1 ปากก่อน → #2+#3 ตาม',
        offsetsMs: [0, 150, 150]
      },
      cascade: {
        id: 'cascade',
        badge: 'ไล่ทีละปาก (1→2→3)',
        offsetsMs: [0, 150, 300]
      }
    };

    const CHIME_SPECS = [
      { id: 0, weight: 1.00, detune: -0.8 },
      { id: 1, weight: 0.96, detune: 0.6 },
      { id: 2, weight: 0.80, detune: 0.8 }
    ];

    const GAME_PATTERNS = {
      crossing: {
        title: 'สัญญาณทางข้าม: ยาว – ยาว – สั้น – ยาว',
        duration: 6.4,
        notes: [
          { start: 0.4, end: 1.5, label: 'ยาว' },
          { start: 1.9, end: 3.0, label: 'ยาว' },
          { start: 3.4, end: 3.9, label: 'สั้น' },
          { start: 4.3, end: 5.9, label: 'ยาว' }
        ]
      },
      triple: {
        title: 'หวีด 3 ครั้ง (ปู๊นน – ปู๊นน – ปู๊นน)',
        duration: 4.8,
        notes: [
          { start: 0.4, end: 1.2, label: 'ปู๊น 1' },
          { start: 1.7, end: 2.5, label: 'ปู๊น 2' },
          { start: 3.0, end: 4.1, label: 'ปู๊น 3' }
        ]
      },
      station: {
        title: 'ออกจากสถานี: ยาว – สั้น – ยาว',
        duration: 5.2,
        notes: [
          { start: 0.4, end: 1.6, label: 'ยาว' },
          { start: 2.1, end: 2.6, label: 'สั้น' },
          { start: 3.1, end: 4.6, label: 'ยาว' }
        ]
      },
      emergency: {
        title: 'เตือนฉุกเฉิน: สั้นถี่ 5 ครั้ง',
        duration: 5.0,
        notes: [
          { start: 0.4, end: 0.8, label: '1' },
          { start: 1.2, end: 1.6, label: '2' },
          { start: 2.0, end: 2.4, label: '3' },
          { start: 2.8, end: 3.2, label: '4' },
          { start: 3.6, end: 4.1, label: '5' }
        ]
      }
    };

    const state = {
      activePreset: 'standard',
      activeStagger: 'sync',
      staggerLagMs: 150,
      chimeLevels: [1.0, 1.0, 1.0],
      currentPsi: 135,
      reverbMix: 0.55,
      isManualPressed: false,
      isAutoPlaying: false,
      autoTimers: [],
      bellActive: false,
      bellInterval: null,
      bellToggleSide: false,
      nightMode: true,
      mode: 'sim',
      audioUnlocked: false,
      // Per-bell independent pneumatic manifold pressure (0.0 -> 1.0)
      bellPressures: [0, 0, 0],
      hornPressStartTime: 0,
      lastPhysicsTick: performance.now(),
      // Game state
      gameRunning: false,
      gameStartTime: 0,
      gameScore: 0,
      gameStreak: 0,
      gameRecordedSegments: [],
      currentUserSegment: null,
      gameRafId: null
    };

    // DOM References
    const audioStatusBar = document.getElementById('audio-status-bar');
    const audioStatusDot = document.getElementById('audio-status-dot');
    const audioStatusText = document.getElementById('audio-status-text');
    const audioStateTag = document.getElementById('audio-state-tag');
    const iosMediaUnlock = document.getElementById('ios-media-unlock');
    const headerPresetSubtitle = document.getElementById('header-preset-subtitle');
    const activePresetBadge = document.getElementById('active-preset-badge');
    const activeStaggerBadge = document.getElementById('active-stagger-badge');
    const staggerLagBox = document.getElementById('stagger-lag-box');
    const sliderStaggerLag = document.getElementById('slider-stagger-lag');
    const sliderStaggerLagVal = document.getElementById('slider-stagger-lag-val');

    const dbDisplay = document.getElementById('db-display');
    const psiDisplay = document.getElementById('psi-display');
    const activeLed = document.getElementById('active-led');
    const k3laSvg = document.getElementById('k3la-svg');
    const hornGlow = document.getElementById('horn-glow');
    const waveContainer = document.getElementById('wave-container');
    const btnManual = document.getElementById('btn-manual');
    const btnAuto3 = document.getElementById('btn-auto-3');
    const sliderPsi = document.getElementById('slider-psi');
    const sliderPsiVal = document.getElementById('slider-psi-val');
    const sliderReverb = document.getElementById('slider-reverb');
    const sliderReverbVal = document.getElementById('slider-reverb-val');

    // Web Audio Nodes
    let audioCtx = null;
    let masterGain = null;
    let dryGain = null;
    let wetGain = null;
    let reverbToneFilter = null;
    let compressor = null;
    let hornEngine = null;
    let waveSpawnTimer = null;

    /**
     * 1. BULLETPROOF SYNCHRONOUS iOS AUDIO UNLOCKER
     * Runs synchronously inside user touch/click gesture to satisfy iOS Safari & WKWebView security policies
     */
    function unlockAndInitAudioSync() {
      // A. Play silent HTML5 <audio playsinline loop> to force iOS Speaker output even when Mute Switch is ON
      if (iosMediaUnlock) {
        try {
          iosMediaUnlock.volume = 0.01;
          const p = iosMediaUnlock.play();
          if (p && typeof p.catch === 'function') p.catch(() => {});
        } catch (e) {}
      }

      // B. Create AudioContext (or webkitAudioContext) synchronously inside touch handler
      const AudioContextClass = window.AudioContext || window.webkitAudioContext;
      if (!AudioContextClass) return;

      if (!audioCtx) {
        audioCtx = new AudioContextClass();

        compressor = audioCtx.createDynamicsCompressor();
        compressor.threshold.setValueAtTime(-16, audioCtx.currentTime);
        compressor.knee.setValueAtTime(18, audioCtx.currentTime);
        compressor.ratio.setValueAtTime(3.2, audioCtx.currentTime);
        compressor.attack.setValueAtTime(0.01, audioCtx.currentTime);
        compressor.release.setValueAtTime(0.20, audioCtx.currentTime);

        masterGain = audioCtx.createGain();
        masterGain.gain.setValueAtTime(0.62, audioCtx.currentTime);

        dryGain = audioCtx.createGain();
        dryGain.gain.setValueAtTime(1.0, audioCtx.currentTime);

        wetGain = audioCtx.createGain();
        wetGain.gain.setValueAtTime(state.reverbMix * 0.65, audioCtx.currentTime);

        reverbToneFilter = audioCtx.createBiquadFilter();
        reverbToneFilter.type = 'lowpass';
        reverbToneFilter.frequency.setValueAtTime(1350, audioCtx.currentTime);
        reverbToneFilter.Q.setValueAtTime(0.6, audioCtx.currentTime);

        dryGain.connect(compressor);
        reverbToneFilter.connect(wetGain);
        wetGain.connect(compressor);
        compressor.connect(masterGain);
        masterGain.connect(audioCtx.destination);
      }

      // C. Resume AudioContext immediately & fire 1-sample silent buffer into destination
      if (audioCtx.state === 'suspended' || audioCtx.state === 'interrupted') {
        try {
          audioCtx.resume();
        } catch (e) {}
      }

      try {
        const silentBuf = audioCtx.createBuffer(1, 1, audioCtx.sampleRate || 22050);
        const silentSrc = audioCtx.createBufferSource();
        silentSrc.buffer = silentBuf;
        silentSrc.connect(audioCtx.destination);
        silentSrc.start(0);
      } catch (e) {}

      // D. Build persistent Pure Web Audio Horn Engine
      initPersistentHornEngine();

      // E. Update iOS Audio Status UI
      if (audioCtx && (audioCtx.state === 'running' || !state.audioUnlocked)) {
        state.audioUnlocked = true;
        audioStatusBar.className = 'w-full bg-[#0d1c18] border border-emerald-500/40 rounded-xl px-3 py-2 flex items-center justify-between gap-2 text-xs transition';
        audioStatusDot.className = 'w-2.5 h-2.5 rounded-full bg-emerald-400 shrink-0';
        audioStatusText.className = 'font-bold text-emerald-300 truncate';
        audioStatusText.textContent = 'ระบบเสียง iOS พร้อมใช้งาน (เล่นได้ทันที)';
        audioStateTag.textContent = audioCtx.state.toUpperCase();
        audioStateTag.className = 'font-mono-tech text-[10px] px-1.5 py-1 rounded bg-emerald-950 text-emerald-300';
      }
    }

    // Play a short test chime when tapping "ทดสอบเสียง"
    function playTestBeep() {
      unlockAndInitAudioSync();
      if (!audioCtx) return;
      const now = audioCtx.currentTime;
      const osc = audioCtx.createOscillator();
      const gain = audioCtx.createGain();
      osc.type = 'triangle';
      osc.frequency.setValueAtTime(587.33, now);
      gain.gain.setValueAtTime(0.001, now);
      gain.gain.linearRampToValueAtTime(0.22, now + 0.02);
      gain.gain.exponentialRampToValueAtTime(0.001, now + 0.25);
      osc.connect(gain);
      gain.connect(audioCtx.destination);
      osc.start(now);
      osc.stop(now + 0.26);
    }

    /**
     * Pure Web Audio Open-Field Delay Network (Zero ConvolverNode for 100% iOS WKWebView compatibility)
     */
    function buildPureOpenFieldReverb(ctx, inputNode, outputNode) {
      const now = ctx.currentTime;
      const taps = [
        { delay: 0.095, fb: 0.34, gain: 0.36, lpf: 1650 },
        { delay: 0.165, fb: 0.40, gain: 0.32, lpf: 1350 },
        { delay: 0.255, fb: 0.44, gain: 0.28, lpf: 1100 },
        { delay: 0.370, fb: 0.48, gain: 0.24, lpf: 880 }
      ];

      taps.forEach(tap => {
        const delayNode = ctx.createDelay(1.0);
        delayNode.delayTime.setValueAtTime(tap.delay, now);

        const fbGain = ctx.createGain();
        fbGain.gain.setValueAtTime(tap.fb, now);

        const dampFilter = ctx.createBiquadFilter();
        dampFilter.type = 'lowpass';
        dampFilter.frequency.setValueAtTime(tap.lpf, now);
        dampFilter.Q.setValueAtTime(0.5, now);

        const tapOutGain = ctx.createGain();
        tapOutGain.gain.setValueAtTime(tap.gain, now);

        inputNode.connect(delayNode);
        delayNode.connect(dampFilter);
        dampFilter.connect(fbGain);
        fbGain.connect(delayNode);
        dampFilter.connect(tapOutGain);
        tapOutGain.connect(outputNode);
      });
    }

    /**
     * 2. PERSISTENT CONTINUOUS HORN SYNTHESIS ENGINE
     * Each bell has its own dynamic valve gain, brightness low-pass filter, oscillator group,
     * plus a dedicated Steel Diaphragm Air-Turbulence & Metallic Rasp layer for Raised Letter mode.
     */
    function createLoopingAirNoiseBuffer(ctx) {
      const length = ctx.sampleRate * 2;
      const buffer = ctx.createBuffer(1, length, ctx.sampleRate);
      const data = buffer.getChannelData(0);
      let lastOut = 0.0;
      for (let i = 0; i < length; i++) {
        const white = Math.random() * 2 - 1;
        lastOut = (lastOut + (0.18 * white)) / 1.18;
        data[i] = lastOut * 2.4;
      }
      return buffer;
    }

    function initPersistentHornEngine() {
      if (!audioCtx || hornEngine) return;
      const now = audioCtx.currentTime;
      const preset = TONE_PRESETS[state.activePreset];
      const airNoiseBuffer = createLoopingAirNoiseBuffer(audioCtx);

      const hornBus = audioCtx.createGain();
      hornBus.gain.setValueAtTime(1.0, now);

      // Warm Low-Mid Throat Resonance (360 Hz)
      const bodyRes = audioCtx.createBiquadFilter();
      bodyRes.type = 'peaking';
      bodyRes.frequency.setValueAtTime(360, now);
      bodyRes.gain.setValueAtTime(3.0, now);
      bodyRes.Q.setValueAtTime(1.0, now);

      // Dignified Brass / Steel Formant Peak
      const clarityPeak = audioCtx.createBiquadFilter();
      clarityPeak.type = 'peaking';
      clarityPeak.frequency.setValueAtTime(1380, now);
      clarityPeak.gain.setValueAtTime(0.0, now);
      clarityPeak.Q.setValueAtTime(1.1, now);

      // High-frequency metallic sheen shelf for Raised Letter diaphragm clarity
      const steelSheenShelf = audioCtx.createBiquadFilter();
      steelSheenShelf.type = 'highshelf';
      steelSheenShelf.frequency.setValueAtTime(2900, now);
      steelSheenShelf.gain.setValueAtTime(0.0, now);

      hornBus.connect(bodyRes);
      bodyRes.connect(clarityPeak);
      clarityPeak.connect(steelSheenShelf);

      steelSheenShelf.connect(dryGain);
      buildPureOpenFieldReverb(audioCtx, steelSheenShelf, reverbToneFilter);

      const chimeChannels = [];

      CHIME_SPECS.forEach((chime, idx) => {
        const baseFreq = preset.chimes[idx].freq;
        const level = state.chimeLevels[idx];

        const cGain = audioCtx.createGain();
        cGain.gain.setValueAtTime(Math.max(0.0001, chime.weight * level), now);

        const valveGain = audioCtx.createGain();
        valveGain.gain.setValueAtTime(0.0001, now);

        const bellFilter = audioCtx.createBiquadFilter();
        bellFilter.type = 'lowpass';
        bellFilter.frequency.setValueAtTime(240, now);
        bellFilter.Q.setValueAtTime(0.85, now);

        // 1. Warm Fundamental Sine
        const oscFund = audioCtx.createOscillator();
        oscFund.type = 'sine';
        oscFund.frequency.setValueAtTime(baseFreq, now);
        oscFund.detune.setValueAtTime(chime.detune, now);
        const fundGain = audioCtx.createGain();
        fundGain.gain.setValueAtTime(0.56, now);

        // 2. Smooth Triangle
        const oscTri = audioCtx.createOscillator();
        oscTri.type = 'triangle';
        oscTri.frequency.setValueAtTime(baseFreq, now);
        oscTri.detune.setValueAtTime(-chime.detune, now);
        const triGain = audioCtx.createGain();
        triGain.gain.setValueAtTime(0.46, now);

        // 3. Controlled Sawtooth
        const oscSaw = audioCtx.createOscillator();
        oscSaw.type = 'sawtooth';
        oscSaw.frequency.setValueAtTime(baseFreq, now);
        oscSaw.detune.setValueAtTime(chime.detune * 0.75, now);
        const sawGain = audioCtx.createGain();
        sawGain.gain.setValueAtTime(0.30, now);

        // 4. Steel Diaphragm Bite Oscillator (active in Raised Letter mode)
        const oscSteel = audioCtx.createOscillator();
        oscSteel.type = 'square';
        oscSteel.frequency.setValueAtTime(baseFreq, now);
        oscSteel.detune.setValueAtTime(chime.detune * 2.2, now);
        const steelHarmGain = audioCtx.createGain();
        steelHarmGain.gain.setValueAtTime(0.0001, now);

        // 5. Gentle Octave Harmonic
        const oscOver = audioCtx.createOscillator();
        oscOver.type = 'triangle';
        oscOver.frequency.setValueAtTime(baseFreq * 2.0, now);
        oscOver.detune.setValueAtTime(0, now);
        const overGain = audioCtx.createGain();
        overGain.gain.setValueAtTime(idx === 2 ? 0.08 : 0.11, now);

        // 6. Sub-Octave Foundation
        const oscSub = audioCtx.createOscillator();
        oscSub.type = 'sine';
        oscSub.frequency.setValueAtTime(baseFreq * 0.5, now);
        const subGain = audioCtx.createGain();
        subGain.gain.setValueAtTime(idx === 0 ? 0.24 : 0.10, now);

        // 7. Steel Diaphragm Air-Turbulence & Rasp Layer
        const airNoiseSrc = audioCtx.createBufferSource();
        airNoiseSrc.buffer = airNoiseBuffer;
        airNoiseSrc.loop = true;

        const steelAirBandpass = audioCtx.createBiquadFilter();
        steelAirBandpass.type = 'bandpass';
        steelAirBandpass.frequency.setValueAtTime(2850 + (idx * 580), now);
        steelAirBandpass.Q.setValueAtTime(3.2, now);

        const flutterOsc = audioCtx.createOscillator();
        flutterOsc.type = 'sawtooth';
        flutterOsc.frequency.setValueAtTime(58 + (idx * 7), now);

        const flutterDepth = audioCtx.createGain();
        flutterDepth.gain.setValueAtTime(0.08, now);

        const steelAirGain = audioCtx.createGain();
        steelAirGain.gain.setValueAtTime(0.0001, now);

        flutterOsc.connect(flutterDepth);
        flutterDepth.connect(steelAirGain.gain);

        airNoiseSrc.connect(steelAirBandpass);
        steelAirBandpass.connect(steelAirGain);
        steelAirGain.connect(cGain);

        oscFund.connect(fundGain);
        fundGain.connect(cGain);
        oscTri.connect(triGain);
        triGain.connect(cGain);
        oscSaw.connect(sawGain);
        sawGain.connect(cGain);
        oscSteel.connect(steelHarmGain);
        steelHarmGain.connect(cGain);
        oscOver.connect(overGain);
        overGain.connect(cGain);
        oscSub.connect(subGain);
        subGain.connect(cGain);

        cGain.connect(bellFilter);
        bellFilter.connect(valveGain);
        valveGain.connect(hornBus);

        oscFund.start(now);
        oscTri.start(now);
        oscSaw.start(now);
        oscSteel.start(now);
        oscOver.start(now);
        oscSub.start(now);
        airNoiseSrc.start(now);
        flutterOsc.start(now);

        chimeChannels.push({
          cGain,
          valveGain,
          bellFilter,
          sawGain,
          steelHarmGain,
          overGain,
          steelAirGain,
          oscFund,
          oscTri,
          oscSaw,
          oscSteel,
          oscOver,
          oscSub,
          oscillators: [
            { osc: oscFund, baseDetune: chime.detune },
            { osc: oscTri, baseDetune: -chime.detune },
            { osc: oscSaw, baseDetune: chime.detune * 0.75 },
            { osc: oscSteel, baseDetune: chime.detune * 2.2 },
            { osc: oscOver, baseDetune: 0 },
            { osc: oscSub, baseDetune: 0 }
          ]
        });
      });

      hornEngine = {
        hornBus,
        bodyRes,
        clarityPeak,
        steelSheenShelf,
        chimeChannels
      };
    }

    /**
     * 3. LIVE TONE PRESET & STAGGERED ONSET SWITCHERS
     */
    function applyTonePreset(presetKey) {
      const preset = TONE_PRESETS[presetKey];
      if (!preset) return;

      unlockAndInitAudioSync();
      state.activePreset = presetKey;

      headerPresetSubtitle.textContent = preset.subtitle;
      activePresetBadge.textContent = preset.badge;

      preset.chimes.forEach((cInfo, idx) => {
        const noteEl = document.getElementById(`chime-note-${idx}`);
        if (noteEl) noteEl.textContent = cInfo.label;
      });

      document.querySelectorAll('.preset-btn').forEach(btn => {
        if (btn.dataset.preset === presetKey) {
          btn.className = 'preset-btn py-2 px-1.5 rounded-lg border text-center transition active:scale-95 bg-amber-500/20 border-amber-400 text-amber-300 shadow-[0_0_12px_rgba(245,158,11,0.2)] no-touch-action';
        } else {
          btn.className = 'preset-btn py-2 px-1.5 rounded-lg border text-center transition active:scale-95 bg-[#0f1623] border-slate-800 text-slate-300 hover:border-slate-700 no-touch-action';
        }
      });

      if (hornEngine && audioCtx && hornEngine.chimeChannels) {
        const now = audioCtx.currentTime;
        const isSteel = Boolean(preset.isSteelDiaphragm);

        hornEngine.bodyRes.gain.setTargetAtTime(isSteel ? 1.2 : 3.0, now, 0.03);
        hornEngine.clarityPeak.frequency.setTargetAtTime(isSteel ? 2450 : 1380, now, 0.03);
        hornEngine.steelSheenShelf.gain.setTargetAtTime(isSteel ? 5.5 : 0.0, now, 0.03);

        preset.chimes.forEach((cInfo, idx) => {
          const ch = hornEngine.chimeChannels[idx];
          if (!ch) return;
          const f = cInfo.freq;
          ch.oscFund.frequency.setTargetAtTime(f, now, 0.025);
          ch.oscTri.frequency.setTargetAtTime(f, now, 0.025);
          ch.oscSaw.frequency.setTargetAtTime(f, now, 0.025);
          ch.oscSteel.frequency.setTargetAtTime(f, now, 0.025);
          ch.oscOver.frequency.setTargetAtTime(f * 2.0, now, 0.025);
          ch.oscSub.frequency.setTargetAtTime(f * 0.5, now, 0.025);

          ch.sawGain.gain.setTargetAtTime(isSteel ? 0.44 : 0.30, now, 0.03);
          ch.steelHarmGain.gain.setTargetAtTime(isSteel ? 0.16 : 0.0001, now, 0.03);
          ch.overGain.gain.setTargetAtTime(isSteel ? (idx === 2 ? 0.19 : 0.21) : (idx === 2 ? 0.08 : 0.11), now, 0.03);
          ch.steelAirGain.gain.setTargetAtTime(isSteel ? 0.24 : 0.0001, now, 0.03);
        });
      }
    }

    function applyStaggerPreset(staggerKey) {
      const cfg = STAGGER_PRESETS[staggerKey];
      if (!cfg) return;
      unlockAndInitAudioSync();
      state.activeStagger = staggerKey;
      activeStaggerBadge.textContent = cfg.badge;

      if (staggerKey === 'sync') {
        staggerLagBox.classList.add('opacity-55');
      } else {
        staggerLagBox.classList.remove('opacity-55');
      }

      document.querySelectorAll('.stagger-btn').forEach(btn => {
        if (btn.dataset.stagger === staggerKey) {
          btn.className = 'stagger-btn py-1.5 px-2 rounded-lg border text-left transition active:scale-95 bg-sky-500/20 border-sky-400 text-sky-300 shadow-[0_0_10px_rgba(56,189,248,0.18)] no-touch-action';
        } else {
          btn.className = 'stagger-btn py-1.5 px-2 rounded-lg border text-left transition active:scale-95 bg-[#0f1623] border-slate-800 text-slate-300 hover:border-slate-700 no-touch-action';
        }
      });
    }

    function getBellDelayMs(bellIdx) {
      const lag = state.staggerLagMs;
      switch (state.activeStagger) {
        case 'two_then_one':
          return bellIdx === 2 ? lag : 0;
        case 'one_then_two':
          return bellIdx === 0 ? 0 : lag;
        case 'cascade':
          return bellIdx * lag;
        case 'sync':
        default:
          return 0;
      }
    }

    /**
     * 4. ACOUSTIC PROFILE CALCULATOR & CONTINUOUS AIR MANIFOLD PHYSICS
     * 0.23s Air-In Swell at 135 PSI (scales slower when PSI/dB is reduced while preserving exact pitch)
     * 0.42s Air-Out Decay with seamless re-pressurization if pressed again mid-decay
     */
    function getAcousticProfile(psi, isSteel = false) {
      const norm = Math.max(0, Math.min(1, (psi - 30) / 105));
      const maxGain = (isSteel ? 0.25 : 0.22) + (Math.pow(norm, 1.05) * (isSteel ? 0.72 : 0.68));
      const attackDuration = 0.23 + (Math.pow(1 - norm, 1.5) * 0.38);
      const releaseDuration = 0.42;
      const cutoffFreq = isSteel
        ? (1650 + (Math.pow(norm, 1.1) * 1800))
        : (1150 + (Math.pow(norm, 1.2) * 630));
      const clarityBoostDb = norm * (isSteel ? 4.8 : 2.2);
      return { norm, maxGain, attackDuration, releaseDuration, cutoffFreq, clarityBoostDb };
    }

    function tickAirManifoldPhysics(nowTime) {
      const dt = Math.min(0.05, Math.max(0.001, (nowTime - state.lastPhysicsTick) / 1000));
      state.lastPhysicsTick = nowTime;

      const isCommandedOn = state.isManualPressed || state.isAutoPlaying;
      const elapsedSincePressMs = isCommandedOn ? (nowTime - state.hornPressStartTime) : 0;
      const totalChimePower = state.chimeLevels.reduce((sum, v) => sum + v, 0);
      const isSteelMode = Boolean(TONE_PRESETS[state.activePreset]?.isSteelDiaphragm);
      const profile = getAcousticProfile(state.currentPsi, isSteelMode);

      for (let i = 0; i < 3; i++) {
        let p = state.bellPressures[i];
        const bellDelay = getBellDelayMs(i);
        const isBellActive = isCommandedOn && totalChimePower > 0 && (elapsedSincePressMs >= bellDelay);

        if (isBellActive) {
          p = Math.min(1.0, p + (dt / profile.attackDuration));
        } else {
          p = Math.max(0.0, p - (dt / profile.releaseDuration));
        }
        state.bellPressures[i] = p;
      }

      const avgPressure = (state.bellPressures[0] + state.bellPressures[1] + state.bellPressures[2]) / 3;

      if (hornEngine && audioCtx) {
        const tNow = audioCtx.currentTime;
        hornEngine.clarityPeak.gain.setTargetAtTime(profile.clarityBoostDb * avgPressure, tNow, 0.02);

        for (let i = 0; i < 3; i++) {
          const ch = hornEngine.chimeChannels[i];
          if (!ch) continue;
          const p = state.bellPressures[i];

          const targetGain = p > 0.001 ? Math.max(0.0001, Math.pow(p, 1.25) * profile.maxGain) : 0.0001;
          ch.valveGain.gain.setTargetAtTime(targetGain, tNow, 0.016);

          const dynamicCutoff = 220 + (Math.pow(p, 1.1) * (profile.cutoffFreq - 220));
          ch.bellFilter.frequency.setTargetAtTime(dynamicCutoff, tNow, 0.02);

          const pitchBendCents = -55 * Math.pow(1 - p, 1.65);
          const steelFlutterCents = isSteelMode ? (Math.sin(nowTime * 0.24 + i * 2.1) * 3.2 * p) : 0;
          ch.oscillators.forEach(item => {
            item.osc.detune.setTargetAtTime(item.baseDetune + pitchBendCents + steelFlutterCents, tNow, 0.018);
          });
        }
      }

      // Live UI feedback (dB meter, per-bell LED dots, SVG vibration)
      const isSounding = avgPressure > 0.015 && totalChimePower > 0;
      if (isSounding) {
        const liveDb = Math.round(45 + (avgPressure * profile.norm * 71 * (totalChimePower / 3)));
        dbDisplay.textContent = liveDb;
        activeLed.className = 'w-2 h-2 rounded-full bg-amber-400 shadow-[0_0_8px_#fbbf24]';
        hornGlow.style.opacity = String(0.2 + avgPressure * 0.8);

        if (avgPressure > 0.12) {
          k3laSvg.classList.add('horn-active');
        } else {
          k3laSvg.classList.remove('horn-active');
        }

        if (isCommandedOn && !waveSpawnTimer) {
          spawnSoundWave();
          waveSpawnTimer = setInterval(spawnSoundWave, 340);
        }
      } else {
        dbDisplay.textContent = '0';
        activeLed.className = 'w-2 h-2 rounded-full bg-slate-600';
        hornGlow.style.opacity = '0.05';
        k3laSvg.classList.remove('horn-active');
      }

      if (!isCommandedOn && waveSpawnTimer) {
        clearInterval(waveSpawnTimer);
        waveSpawnTimer = null;
      }

      for (let i = 0; i < 3; i++) {
        const dotEl = document.getElementById(`chime-live-dot-${i}`);
        if (!dotEl) continue;
        const bp = state.bellPressures[i];
        if (bp > 0.12 && state.chimeLevels[i] > 0) {
          dotEl.className = 'w-1.5 h-1.5 rounded-full bg-amber-400 shadow-[0_0_6px_#fbbf24] shrink-0 transition-colors';
        } else {
          dotEl.className = 'w-1.5 h-1.5 rounded-full bg-slate-600 shrink-0 transition-colors';
        }
      }

      requestAnimationFrame(tickAirManifoldPhysics);
    }

    function engageHornCommand(source) {
      unlockAndInitAudioSync();
      const wasActive = state.isManualPressed || state.isAutoPlaying;
      if (source === 'manual') {
        state.isManualPressed = true;
        btnManual.classList.add('is-pressing');
      } else if (source === 'auto') {
        state.isAutoPlaying = true;
      }

      if (!wasActive) {
        state.hornPressStartTime = performance.now();
      }
      if (state.gameRunning && source === 'manual') {
        startGameUserSegment();
      }
    }

    function releaseHornCommand(source) {
      if (source === 'manual') {
        state.isManualPressed = false;
        btnManual.classList.remove('is-pressing');
      } else if (source === 'auto') {
        state.isAutoPlaying = false;
      }
      if (!state.isManualPressed && !state.isAutoPlaying && state.gameRunning) {
        endGameUserSegment();
      }
    }

    function spawnSoundWave() {
      const ring = document.createElement('div');
      ring.className = 'sound-ring';
      waveContainer.appendChild(ring);
      setTimeout(() => ring.remove(), 920);
    }

    /**
     * 5. AUTO 3-BLAST SEQUENCE
     */
    function triggerAuto3Blast() {
      unlockAndInitAudioSync();
      if (state.isAutoPlaying) return;

      btnAuto3.classList.add('is-running');
      const pills = [
        document.getElementById('seq-pill-0'),
        document.getElementById('seq-pill-1'),
        document.getElementById('seq-pill-2')
      ];

      const schedule = [
        { start: 0,    end: 580,  pill: 0 },
        { start: 840,  end: 1420, pill: 1 },
        { start: 1680, end: 2560, pill: 2 }
      ];

      state.autoTimers.forEach(t => clearTimeout(t));
      state.autoTimers = [];

      schedule.forEach(step => {
        const tOn = setTimeout(() => {
          pills[step.pill].className = 'w-7 h-2 rounded-full bg-amber-400 shadow-[0_0_8px_#fbbf24] transition-all';
          engageHornCommand('auto');
        }, step.start);

        const tOff = setTimeout(() => {
          pills[step.pill].className = 'w-7 h-2 rounded-full bg-slate-700 transition-all';
          releaseHornCommand('auto');
        }, step.end);

        state.autoTimers.push(tOn, tOff);
      });

      const tFinish = setTimeout(() => {
        btnAuto3.classList.remove('is-running');
        pills.forEach(p => p.className = 'w-7 h-2 rounded-full bg-slate-700 transition-all');
      }, 2750);
      state.autoTimers.push(tFinish);
    }

    /**
     * 6. INDIVIDUAL CHIME LEVEL CONTROLS (0%, 25%, 50%, 100%)
     */
    function setChimeLevel(index, level) {
      unlockAndInitAudioSync();
      state.chimeLevels[index] = level;

      if (hornEngine && audioCtx && hornEngine.chimeChannels[index]) {
        const now = audioCtx.currentTime;
        const targetWeight = Math.max(0.0001, CHIME_SPECS[index].weight * level);
        hornEngine.chimeChannels[index].cGain.gain.setTargetAtTime(targetWeight, now, 0.02);
      }

      const pct = Math.round(level * 100);
      const pctEl = document.getElementById(`chime-pct-${index}`);
      const barEl = document.getElementById(`chime-bar-${index}`);
      const cardEl = document.querySelector(`.chime-card[data-chime="${index}"]`);
      const svgHorn = document.getElementById(`svg-horn-${index + 1}`);

      pctEl.textContent = `${pct}%`;
      barEl.style.width = `${pct}%`;

      if (level === 0) {
        pctEl.className = 'font-mono-tech text-[10px] font-bold px-1.5 py-0.5 rounded bg-slate-800 text-slate-400';
        cardEl.classList.remove('border-amber-500/40');
        cardEl.classList.add('border-slate-800', 'opacity-70');
        svgHorn.style.opacity = '0.35';
      } else {
        pctEl.className = 'font-mono-tech text-[10px] font-bold px-1.5 py-0.5 rounded bg-emerald-500/20 text-emerald-300';
        cardEl.classList.add('border-amber-500/40');
        cardEl.classList.remove('border-slate-800', 'opacity-70');
        svgHorn.style.opacity = String(0.55 + level * 0.45);
      }

      document.querySelectorAll(`.chime-step-btn[data-chime="${index}"]`).forEach(btn => {
        const btnLvl = parseFloat(btn.dataset.lvl);
        if (Math.abs(btnLvl - level) < 0.01) {
          btn.className = 'chime-step-btn text-[9px] font-mono-tech py-1.5 rounded bg-amber-500/30 text-amber-300 font-bold border border-amber-500/60 no-touch-action';
        } else {
          btn.className = 'chime-step-btn text-[9px] font-mono-tech py-1.5 rounded bg-slate-900 text-slate-400 border border-slate-800 no-touch-action';
        }
      });
    }

    /**
     * 7. CROSSING BELL SYNTHESIS
     */
    function triggerBellStrike() {
      if (!audioCtx) return;
      const now = audioCtx.currentTime;
      const freqs = [1185, 1790, 2460];
      freqs.forEach((f, idx) => {
        const osc = audioCtx.createOscillator();
        const gain = audioCtx.createGain();
        osc.type = 'sine';
        osc.frequency.setValueAtTime(f, now);

        gain.gain.setValueAtTime(0.0001, now);
        gain.gain.linearRampToValueAtTime(0.11 / (idx + 1), now + 0.008);
        gain.gain.exponentialRampToValueAtTime(0.0001, now + 0.36);

        osc.connect(gain);
        gain.connect(masterGain);
        osc.start(now);
        osc.stop(now + 0.38);
      });
    }

    function toggleCrossingBell() {
      unlockAndInitAudioSync();
      state.bellActive = !state.bellActive;
      const btnBell = document.getElementById('btn-bell');
      const dot1 = document.getElementById('bell-dot-1');
      const dot2 = document.getElementById('bell-dot-2');

      if (state.bellActive) {
        btnBell.classList.add('border-red-500/60', 'bg-red-950/30');
        triggerBellStrike();
        state.bellInterval = setInterval(() => {
          triggerBellStrike();
          state.bellToggleSide = !state.bellToggleSide;
          dot1.className = state.bellToggleSide
            ? 'w-2.5 h-2.5 rounded-full bg-red-500 shadow-[0_0_8px_#ef4444]'
            : 'w-2.5 h-2.5 rounded-full bg-red-950';
          dot2.className = !state.bellToggleSide
            ? 'w-2.5 h-2.5 rounded-full bg-red-500 shadow-[0_0_8px_#ef4444]'
            : 'w-2.5 h-2.5 rounded-full bg-red-950';
        }, 420);
      } else {
        btnBell.classList.remove('border-red-500/60', 'bg-red-950/30');
        clearInterval(state.bellInterval);
        dot1.className = 'w-2.5 h-2.5 rounded-full bg-red-950';
        dot2.className = 'w-2.5 h-2.5 rounded-full bg-red-950';
      }
    }

    /**
     * 8. CROSSING RHYTHM GAME ENGINE
     */
    function renderGameTrack() {
      const key = document.getElementById('game-pattern-select').value;
      const pattern = GAME_PATTERNS[key];
      document.getElementById('game-pattern-title').textContent = `สัญญาณทางข้าม: ${pattern.title}`;

      const notesLayer = document.getElementById('rhythm-notes-layer');
      notesLayer.innerHTML = '';

      pattern.notes.forEach(note => {
        const leftPct = (note.start / pattern.duration) * 100;
        const widthPct = ((note.end - note.start) / pattern.duration) * 100;
        const block = document.createElement('div');
        block.className = 'absolute top-1 bottom-1 rounded-md bg-amber-500/35 border border-amber-400 flex items-center justify-center text-[10px] font-bold text-amber-200';
        block.style.left = `${leftPct}%`;
        block.style.width = `${widthPct}%`;
        block.textContent = note.label;
        notesLayer.appendChild(block);
      });
    }

    function startCrossingGame() {
      unlockAndInitAudioSync();
      const key = document.getElementById('game-pattern-select').value;
      const pattern = GAME_PATTERNS[key];

      state.gameRunning = true;
      state.gameStartTime = performance.now();
      state.gameRecordedSegments = [];
      state.currentUserSegment = null;

      document.getElementById('rhythm-user-layer').innerHTML = '';
      document.getElementById('game-feedback').innerHTML = '';
      document.getElementById('game-gate-arm').style.transform = 'rotate(0deg)';

      if (state.isManualPressed) {
        startGameUserSegment();
      }

      if (state.gameRafId) cancelAnimationFrame(state.gameRafId);
      state.gameRafId = requestAnimationFrame(updateCrossingGameLoop);
    }

    function startGameUserSegment() {
      if (!state.gameRunning || state.currentUserSegment) return;
      const elapsed = (performance.now() - state.gameStartTime) / 1000;
      const el = document.createElement('div');
      el.className = 'absolute top-2 bottom-2 rounded bg-emerald-400/80 shadow-[0_0_8px_#34d399]';
      document.getElementById('rhythm-user-layer').appendChild(el);
      state.currentUserSegment = { start: elapsed, end: elapsed, el };
    }

    function endGameUserSegment() {
      if (!state.gameRunning || !state.currentUserSegment) return;
      const elapsed = (performance.now() - state.gameStartTime) / 1000;
      state.currentUserSegment.end = elapsed;
      state.gameRecordedSegments.push({
        start: state.currentUserSegment.start,
        end: state.currentUserSegment.end
      });
      state.currentUserSegment = null;
    }

    function updateCrossingGameLoop(now) {
      if (!state.gameRunning) return;
      const key = document.getElementById('game-pattern-select').value;
      const pattern = GAME_PATTERNS[key];
      const elapsed = (now - state.gameStartTime) / 1000;
      const progress = Math.min(1, elapsed / pattern.duration);

      document.getElementById('rhythm-playhead').style.left = `${progress * 100}%`;
      document.getElementById('game-timer-text').textContent = `${elapsed.toFixed(1)}s`;

      const trainScale = 0.55 + progress * 0.65;
      const trainY = -8 + progress * 12;
      document.getElementById('game-train').style.transform = `scale(${trainScale.toFixed(2)}) translateY(${trainY.toFixed(1)}px)`;

      const blink = Math.floor(elapsed * 4) % 2 === 0;
      document.getElementById('game-lamp-l').className = blink
        ? 'w-3 h-3 rounded-full bg-red-500 shadow-[0_0_8px_#ef4444]'
        : 'w-3 h-3 rounded-full bg-red-950';
      document.getElementById('game-lamp-r').className = !blink
        ? 'w-3 h-3 rounded-full bg-red-500 shadow-[0_0_8px_#ef4444]'
        : 'w-3 h-3 rounded-full bg-red-950';

      if (state.currentUserSegment) {
        state.currentUserSegment.end = elapsed;
        const leftPct = (state.currentUserSegment.start / pattern.duration) * 100;
        const widthPct = Math.max(0.5, ((elapsed - state.currentUserSegment.start) / pattern.duration) * 100);
        state.currentUserSegment.el.style.left = `${leftPct}%`;
        state.currentUserSegment.el.style.width = `${widthPct}%`;
      }

      if (elapsed >= pattern.duration) {
        finishCrossingGame(pattern);
      } else {
        state.gameRafId = requestAnimationFrame(updateCrossingGameLoop);
      }
    }

    function finishCrossingGame(pattern) {
      if (state.currentUserSegment) endGameUserSegment();
      state.gameRunning = false;

      document.getElementById('game-lamp-l').className = 'w-3 h-3 rounded-full bg-red-950';
      document.getElementById('game-lamp-r').className = 'w-3 h-3 rounded-full bg-red-950';
      document.getElementById('game-gate-arm').style.transform = 'rotate(35deg)';

      const step = 0.05;
      let hitSteps = 0;
      let targetSteps = 0;
      let falseSteps = 0;

      for (let t = 0; t < pattern.duration; t += step) {
        const inTarget = pattern.notes.some(n => t >= n.start - 0.14 && t <= n.end + 0.14);
        const inUser = state.gameRecordedSegments.some(s => t >= s.start && t <= s.end);
        if (inTarget) {
          targetSteps++;
          if (inUser) hitSteps++;
        } else if (inUser) {
          falseSteps++;
        }
      }

      const rawAccuracy = targetSteps > 0 ? ((hitSteps - falseSteps * 0.45) / targetSteps) * 100 : 0;
      const accuracy = Math.max(0, Math.min(100, Math.round(rawAccuracy)));
      const earned = Math.round(accuracy * 10);

      if (accuracy >= 65) {
        state.gameStreak += 1;
        state.gameScore += earned + state.gameStreak * 50;
      } else {
        state.gameStreak = 0;
        state.gameScore += earned;
      }

      document.getElementById('game-score').textContent = state.gameScore;
      document.getElementById('game-streak').textContent = `${state.gameStreak}x`;

      const gradeText = accuracy >= 88
        ? `ยอดเยี่ยมมาก! แม่นยำ ${accuracy}% (+${earned} แต้ม)`
        : accuracy >= 65
          ? `ผ่านภารกิจ! แม่นยำ ${accuracy}% (+${earned} แต้ม)`
          : `ลองใหม่อีกครั้ง! แม่นยำ ${accuracy}%`;

      document.getElementById('game-feedback').innerHTML = `
        <span class="text-xs font-extrabold px-3 py-1.5 rounded-full bg-slate-950/90 text-amber-300 border border-amber-500/60 shadow-lg">
          ${gradeText}
        </span>
      `;
    }

    /**
     * 9. EVENT LISTENERS (iOS SAFARI & TOUCH OPTIMIZED)
     */
    function setupEventListeners() {
      // Global first-gesture iOS audio unlock listener
      const globalUnlockOnce = () => {
        unlockAndInitAudioSync();
        if (state.audioUnlocked) {
          document.removeEventListener('touchstart', globalUnlockOnce, true);
          document.removeEventListener('touchend', globalUnlockOnce, true);
          document.removeEventListener('click', globalUnlockOnce, true);
        }
      };
      document.addEventListener('touchstart', globalUnlockOnce, { capture: true, passive: true });
      document.addEventListener('touchend', globalUnlockOnce, { capture: true, passive: true });
      document.addEventListener('click', globalUnlockOnce, { capture: true, passive: true });

      document.getElementById('audio-status-btn').addEventListener('click', unlockAndInitAudioSync);
      document.getElementById('btn-test-beep').addEventListener('click', playTestBeep);

      // Tone Preset Buttons
      document.querySelectorAll('.preset-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          applyTonePreset(btn.dataset.preset);
        });
      });

      // Staggered Onset Buttons
      document.querySelectorAll('.stagger-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          applyStaggerPreset(btn.dataset.stagger);
        });
      });

      // Stagger Lag Slider
      sliderStaggerLag.addEventListener('input', (e) => {
        state.staggerLagMs = parseInt(e.target.value, 10);
        sliderStaggerLagVal.textContent = `${state.staggerLagMs} ms (${(state.staggerLagMs / 1000).toFixed(2)} วิ)`;
      });

      // Manual Horn Hold Button - Dedicated iOS Touch + Desktop Mouse handlers (no double-firing)
      let isTouchDeviceActive = false;

      btnManual.addEventListener('touchstart', (e) => {
        e.preventDefault();
        isTouchDeviceActive = true;
        engageHornCommand('manual');
      }, { passive: false });

      btnManual.addEventListener('touchend', (e) => {
        e.preventDefault();
        releaseHornCommand('manual');
      }, { passive: false });

      btnManual.addEventListener('touchcancel', (e) => {
        e.preventDefault();
        releaseHornCommand('manual');
      }, { passive: false });

      btnManual.addEventListener('mousedown', (e) => {
        if (isTouchDeviceActive) return;
        e.preventDefault();
        engageHornCommand('manual');
      });

      window.addEventListener('mouseup', () => {
        if (isTouchDeviceActive) return;
        if (state.isManualPressed) releaseHornCommand('manual');
      });

      // Suppress iOS long-press context menu on hold button
      btnManual.addEventListener('contextmenu', (e) => e.preventDefault());

      // Auto 3-Blast Button
      btnAuto3.addEventListener('click', triggerAuto3Blast);

      // Spacebar Keyboard Support
      window.addEventListener('keydown', (e) => {
        if (e.code === 'Space' && !e.repeat && document.activeElement.tagName !== 'SELECT') {
          e.preventDefault();
          engageHornCommand('manual');
        }
      });

      window.addEventListener('keyup', (e) => {
        if (e.code === 'Space') {
          e.preventDefault();
          releaseHornCommand('manual');
        }
      });

      // Air PSI / Volume Slider
      sliderPsi.addEventListener('input', (e) => {
        state.currentPsi = parseInt(e.target.value, 10);
        psiDisplay.textContent = state.currentPsi;
        const estDb = Math.round(74 + ((state.currentPsi - 30) / 105) * 42);
        sliderPsiVal.textContent = `${state.currentPsi} PSI (~${estDb} dB)`;
      });

      // Open-Field Reverb Slider
      sliderReverb.addEventListener('input', (e) => {
        const val = parseInt(e.target.value, 10);
        state.reverbMix = val / 100;
        sliderReverbVal.textContent = `${val}%`;
        if (wetGain && audioCtx) {
          wetGain.gain.setTargetAtTime(state.reverbMix * 0.65, audioCtx.currentTime, 0.03);
        }
      });

      // Individual Chime Step Buttons (0%, 25%, 50%, 100%)
      document.querySelectorAll('.chime-step-btn').forEach(btn => {
        btn.addEventListener('click', (e) => {
          e.stopPropagation();
          const idx = parseInt(btn.dataset.chime, 10);
          const lvl = parseFloat(btn.dataset.lvl);
          setChimeLevel(idx, lvl);
        });
      });

      // Clicking Chime Card Cycles 100% -> 50% -> 25% -> 0% -> 100%
      document.querySelectorAll('.chime-card').forEach(card => {
        card.addEventListener('click', () => {
          const idx = parseInt(card.dataset.chime, 10);
          const cur = state.chimeLevels[idx];
          const next = cur >= 1 ? 0.5 : cur >= 0.5 ? 0.25 : cur >= 0.25 ? 0 : 1.0;
          setChimeLevel(idx, next);
        });
      });

      // Crossing Bell Toggle
      document.getElementById('btn-bell').addEventListener('click', toggleCrossingBell);

      // Night/Day Atmosphere Toggle
      document.getElementById('btn-night').addEventListener('click', () => {
        state.nightMode = !state.nightMode;
        const btnNight = document.getElementById('btn-night');
        if (state.nightMode) {
          document.body.style.backgroundColor = '#090c12';
          btnNight.innerHTML = '<span>🌙</span><span>บรรยากาศกลางคืน</span>';
        } else {
          document.body.style.backgroundColor = '#172033';
          btnNight.innerHTML = '<span>☀️</span><span>บรรยากาศกลางวัน</span>';
        }
      });

      // Mode Switcher (Simulator vs Crossing Game)
      const btnModeSim = document.getElementById('btn-mode-sim');
      const btnModeGame = document.getElementById('btn-mode-game');
      const gamePanel = document.getElementById('game-panel');

      btnModeSim.addEventListener('click', () => {
        state.mode = 'sim';
        gamePanel.classList.add('hidden');
        btnModeSim.className = 'py-1.5 px-2 rounded-lg text-xs font-bold bg-amber-500 text-slate-950 shadow transition no-touch-action';
        btnModeGame.className = 'py-1.5 px-2 rounded-lg text-xs font-bold text-slate-300 hover:text-white transition no-touch-action';
      });

      btnModeGame.addEventListener('click', () => {
        state.mode = 'game';
        gamePanel.classList.remove('hidden');
        btnModeGame.className = 'py-1.5 px-2 rounded-lg text-xs font-bold bg-amber-500 text-slate-950 shadow transition no-touch-action';
        btnModeSim.className = 'py-1.5 px-2 rounded-lg text-xs font-bold text-slate-300 hover:text-white transition no-touch-action';
        renderGameTrack();
      });

      document.getElementById('game-pattern-select').addEventListener('change', renderGameTrack);
      document.getElementById('btn-game-start').addEventListener('click', startCrossingGame);
    }

    window.addEventListener('load', () => {
      setupEventListeners();
      renderGameTrack();
      state.lastPhysicsTick = performance.now();
      requestAnimationFrame(tickAirManifoldPhysics);
    });
  </script>
</body>
</html>
