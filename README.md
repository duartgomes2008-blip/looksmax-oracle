<!DOCTYPE html>
<html lang="pt">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>LOOKSMAX ORACLE — BP Rating System</title>
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=DM+Sans:ital,wght@0,300;0,400;0,600;1,300&family=Space+Mono:wght@400;700&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #090909;
    --surface: #111111;
    --surface2: #181818;
    --border: #222;
    --accent: #d4ff00;
    --accent2: #ff3c5f;
    --accent3: #00d4ff;
    --gold: #ffd700;
    --text: #f0f0f0;
    --muted: #666;
    --radius: 4px;
  }

  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    background: var(--bg);
    color: var(--text);
    font-family: 'DM Sans', sans-serif;
    min-height: 100vh;
    overflow-x: hidden;
  }

  /* Grain overlay */
  body::before {
    content: '';
    position: fixed;
    inset: 0;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.04'/%3E%3C/svg%3E");
    pointer-events: none;
    z-index: 999;
    opacity: 0.4;
  }

  /* ── HEADER ── */
  header {
    padding: 20px 40px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    border-bottom: 1px solid var(--border);
    position: sticky;
    top: 0;
    background: rgba(9,9,9,0.92);
    backdrop-filter: blur(12px);
    z-index: 100;
  }

  .logo {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 2rem;
    letter-spacing: 3px;
    color: var(--accent);
    text-shadow: 0 0 30px rgba(212,255,0,0.4);
  }

  .logo span { color: var(--text); }

  .badge {
    font-family: 'Space Mono', monospace;
    font-size: 0.65rem;
    padding: 4px 10px;
    border: 1px solid var(--accent);
    color: var(--accent);
    letter-spacing: 2px;
    text-transform: uppercase;
  }

  /* ── HERO ── */
  .hero {
    text-align: center;
    padding: 80px 20px 60px;
    position: relative;
    overflow: hidden;
  }

  .hero::after {
    content: 'BP';
    position: absolute;
    font-family: 'Bebas Neue', sans-serif;
    font-size: 40vw;
    color: rgba(212,255,0,0.02);
    top: 50%;
    left: 50%;
    transform: translate(-50%,-50%);
    pointer-events: none;
    user-select: none;
    line-height: 1;
  }

  .hero h1 {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(3rem, 10vw, 7rem);
    line-height: 0.9;
    letter-spacing: 4px;
    margin-bottom: 20px;
    position: relative;
  }

  .hero h1 em {
    color: var(--accent);
    font-style: normal;
    display: block;
  }

  .hero p {
    color: var(--muted);
    font-size: 1rem;
    max-width: 500px;
    margin: 0 auto 40px;
    font-weight: 300;
    line-height: 1.6;
  }

  /* ── MAIN LAYOUT ── */
  .container {
    max-width: 1100px;
    margin: 0 auto;
    padding: 0 20px 80px;
  }

  /* ── SLIDERS ── */
  .section-title {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 1.6rem;
    letter-spacing: 3px;
    margin-bottom: 24px;
    color: var(--accent);
    display: flex;
    align-items: center;
    gap: 12px;
  }

  .section-title::after {
    content: '';
    flex: 1;
    height: 1px;
    background: linear-gradient(to right, var(--border), transparent);
  }

  .criteria-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
    gap: 16px;
    margin-bottom: 48px;
  }

  .criterion-card {
    background: var(--surface);
    border: 1px solid var(--border);
    padding: 20px;
    position: relative;
    transition: border-color 0.2s;
  }

  .criterion-card:hover { border-color: #333; }

  .crit-header {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    margin-bottom: 6px;
  }

  .crit-name {
    font-family: 'Space Mono', monospace;
    font-size: 0.78rem;
    letter-spacing: 1px;
    text-transform: uppercase;
    color: var(--text);
  }

  .crit-score {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 1.8rem;
    line-height: 1;
    color: var(--accent);
    min-width: 40px;
    text-align: right;
    transition: color 0.3s;
  }

  .crit-desc {
    font-size: 0.72rem;
    color: var(--muted);
    margin-bottom: 14px;
    line-height: 1.4;
  }

  .slider-wrap {
    position: relative;
  }

  input[type=range] {
    -webkit-appearance: none;
    width: 100%;
    height: 3px;
    background: var(--border);
    outline: none;
    cursor: pointer;
    position: relative;
  }

  input[type=range]::-webkit-slider-thumb {
    -webkit-appearance: none;
    width: 16px;
    height: 16px;
    border-radius: 50%;
    background: var(--accent);
    box-shadow: 0 0 10px rgba(212,255,0,0.5);
    cursor: pointer;
    transition: transform 0.15s, box-shadow 0.15s;
  }

  input[type=range]::-webkit-slider-thumb:hover {
    transform: scale(1.3);
    box-shadow: 0 0 20px rgba(212,255,0,0.8);
  }

  .slider-labels {
    display: flex;
    justify-content: space-between;
    margin-top: 6px;
    font-size: 0.6rem;
    color: var(--muted);
    font-family: 'Space Mono', monospace;
  }

  .weight-tag {
    position: absolute;
    top: 20px;
    right: 60px;
    font-size: 0.55rem;
    font-family: 'Space Mono', monospace;
    letter-spacing: 1px;
    padding: 2px 6px;
    border: 1px solid;
    text-transform: uppercase;
  }

  .weight-high { border-color: var(--accent2); color: var(--accent2); }
  .weight-med  { border-color: var(--accent3); color: var(--accent3); }
  .weight-low  { border-color: var(--muted); color: var(--muted); }

  /* ── GENDER TOGGLE ── */
  .gender-toggle {
    display: flex;
    gap: 0;
    margin-bottom: 40px;
    border: 1px solid var(--border);
    width: fit-content;
    margin: 0 auto 40px;
  }

  .gender-btn {
    padding: 10px 32px;
    background: transparent;
    border: none;
    color: var(--muted);
    font-family: 'Space Mono', monospace;
    font-size: 0.75rem;
    letter-spacing: 2px;
    cursor: pointer;
    transition: all 0.2s;
    text-transform: uppercase;
  }

  .gender-btn.active {
    background: var(--accent);
    color: #000;
  }

  /* ── RESULT PANEL ── */
  .result-panel {
    background: var(--surface);
    border: 1px solid var(--border);
    padding: 40px;
    margin-top: 40px;
    text-align: center;
    position: relative;
    overflow: hidden;
  }

  .result-panel::before {
    content: '';
    position: absolute;
    inset: 0;
    background: radial-gradient(ellipse at 50% 0%, rgba(212,255,0,0.05) 0%, transparent 70%);
    pointer-events: none;
  }

  .score-display {
    position: relative;
    display: inline-block;
    margin-bottom: 16px;
  }

  .score-number {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 8rem;
    line-height: 1;
    color: var(--accent);
    text-shadow: 0 0 60px rgba(212,255,0,0.3);
    transition: all 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
  }

  .score-max {
    font-family: 'Space Mono', monospace;
    font-size: 1rem;
    color: var(--muted);
    position: absolute;
    bottom: 18px;
    right: -40px;
  }

  .tier-label {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 2.5rem;
    letter-spacing: 6px;
    margin-bottom: 8px;
    transition: color 0.4s;
  }

  .tier-desc {
    font-size: 0.85rem;
    color: var(--muted);
    max-width: 500px;
    margin: 0 auto 24px;
    line-height: 1.6;
    font-style: italic;
  }

  /* Tier colors */
  .tier-god     { color: #ffd700; text-shadow: 0 0 30px rgba(255,215,0,0.5); }
  .tier-high    { color: #d4ff00; text-shadow: 0 0 20px rgba(212,255,0,0.4); }
  .tier-above   { color: #7fff00; }
  .tier-average { color: #00d4ff; }
  .tier-below   { color: #ff9500; }
  .tier-low     { color: #ff3c5f; text-shadow: 0 0 20px rgba(255,60,95,0.4); }

  /* ── BREAKDOWN BAR ── */
  .breakdown {
    margin-top: 32px;
    text-align: left;
  }

  .breakdown-title {
    font-family: 'Space Mono', monospace;
    font-size: 0.7rem;
    letter-spacing: 2px;
    color: var(--muted);
    text-transform: uppercase;
    margin-bottom: 16px;
  }

  .bar-row {
    display: flex;
    align-items: center;
    gap: 12px;
    margin-bottom: 10px;
  }

  .bar-label {
    font-family: 'Space Mono', monospace;
    font-size: 0.65rem;
    color: var(--muted);
    text-transform: uppercase;
    width: 130px;
    flex-shrink: 0;
  }

  .bar-track {
    flex: 1;
    height: 4px;
    background: var(--border);
    position: relative;
    overflow: hidden;
  }

  .bar-fill {
    height: 100%;
    background: var(--accent);
    transition: width 0.6s cubic-bezier(0.4,0,0.2,1);
  }

  .bar-val {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 1rem;
    color: var(--text);
    width: 30px;
    text-align: right;
    flex-shrink: 0;
  }

  /* ── TIKTOK VERDICT ── */
  .tiktok-verdict {
    margin-top: 32px;
    padding: 20px;
    background: var(--surface2);
    border-left: 3px solid var(--accent);
  }

  .verdict-label {
    font-family: 'Space Mono', monospace;
    font-size: 0.6rem;
    letter-spacing: 2px;
    color: var(--accent);
    text-transform: uppercase;
    margin-bottom: 8px;
  }

  .verdict-text {
    font-size: 0.9rem;
    line-height: 1.6;
    color: var(--text);
  }

  /* ── BUTTONS ── */
  .btn-primary {
    background: var(--accent);
    color: #000;
    border: none;
    padding: 14px 40px;
    font-family: 'Bebas Neue', sans-serif;
    font-size: 1.2rem;
    letter-spacing: 3px;
    cursor: pointer;
    transition: all 0.2s;
    display: inline-block;
    margin-top: 24px;
  }

  .btn-primary:hover {
    background: #fff;
    transform: translateY(-2px);
    box-shadow: 0 10px 30px rgba(212,255,0,0.2);
  }

  .btn-secondary {
    background: transparent;
    color: var(--muted);
    border: 1px solid var(--border);
    padding: 12px 28px;
    font-family: 'Space Mono', monospace;
    font-size: 0.7rem;
    letter-spacing: 2px;
    cursor: pointer;
    transition: all 0.2s;
    margin-top: 12px;
    margin-left: 12px;
    text-transform: uppercase;
  }

  .btn-secondary:hover { border-color: var(--text); color: var(--text); }

  /* ── LOOKSMAX TIPS ── */
  .tips-section {
    margin-top: 56px;
  }

  .tips-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
    gap: 16px;
  }

  .tip-card {
    background: var(--surface);
    border: 1px solid var(--border);
    padding: 20px;
    position: relative;
  }

  .tip-type {
    font-family: 'Space Mono', monospace;
    font-size: 0.55rem;
    letter-spacing: 2px;
    text-transform: uppercase;
    margin-bottom: 4px;
  }

  .tip-type.soft { color: var(--accent3); }
  .tip-type.hard { color: var(--accent2); }
  .tip-type.lyle { color: var(--gold); }

  .tip-name {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 1.1rem;
    letter-spacing: 2px;
    margin-bottom: 8px;
  }

  .tip-desc {
    font-size: 0.75rem;
    color: var(--muted);
    line-height: 1.5;
  }

  .tip-impact {
    position: absolute;
    top: 20px;
    right: 20px;
    font-family: 'Bebas Neue', sans-serif;
    font-size: 0.9rem;
    color: var(--accent);
  }

  /* ── FACE MAP ── */
  .face-map-section {
    margin-top: 56px;
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 32px;
    align-items: start;
  }

  @media (max-width: 700px) {
    .face-map-section { grid-template-columns: 1fr; }
    header { padding: 16px 20px; }
    .criteria-grid { grid-template-columns: 1fr; }
  }

  .face-svg-wrap {
    background: var(--surface);
    border: 1px solid var(--border);
    padding: 32px;
    text-align: center;
  }

  .face-svg-wrap svg {
    max-width: 200px;
    width: 100%;
  }

  .face-labels {
    display: flex;
    flex-direction: column;
    gap: 10px;
  }

  .face-label-row {
    display: flex;
    align-items: center;
    gap: 10px;
    font-size: 0.78rem;
  }

  .face-dot {
    width: 8px;
    height: 8px;
    border-radius: 50%;
    flex-shrink: 0;
  }

  .face-label-name { color: var(--text); font-family: 'Space Mono', monospace; font-size: 0.65rem; letter-spacing: 1px; }
  .face-label-desc { color: var(--muted); font-size: 0.7rem; }

  /* ── PERCENTILE ── */
  .percentile-bar {
    margin-top: 20px;
    background: var(--surface);
    border: 1px solid var(--border);
    padding: 24px;
  }

  .percentile-track {
    height: 20px;
    background: var(--border);
    position: relative;
    margin: 16px 0 8px;
    overflow: visible;
  }

  .percentile-fill {
    height: 100%;
    background: linear-gradient(90deg, #ff3c5f, #ff9500, #d4ff00, #00d4ff, #ffd700);
    transition: width 0.8s cubic-bezier(0.4,0,0.2,1);
  }

  .percentile-marker {
    position: absolute;
    top: -6px;
    width: 2px;
    height: 32px;
    background: #fff;
    transition: left 0.8s cubic-bezier(0.4,0,0.2,1);
  }

  .percentile-labels {
    display: flex;
    justify-content: space-between;
    font-family: 'Space Mono', monospace;
    font-size: 0.55rem;
    color: var(--muted);
    letter-spacing: 1px;
  }

  .percentile-value {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 2rem;
    color: var(--text);
    text-align: center;
  }

  /* ── ANIME ── */
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(20px); }
    to   { opacity: 1; transform: translateY(0); }
  }

  @keyframes pulse {
    0%, 100% { opacity: 1; }
    50%       { opacity: 0.6; }
  }

  .animate-in {
    animation: fadeUp 0.5s ease forwards;
  }

  .live-indicator {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    font-family: 'Space Mono', monospace;
    font-size: 0.6rem;
    color: var(--accent2);
    letter-spacing: 2px;
    text-transform: uppercase;
  }

  .live-dot {
    width: 6px;
    height: 6px;
    border-radius: 50%;
    background: var(--accent2);
    animation: pulse 1.5s infinite;
  }

  /* ── INFO TOOLTIP ── */
  .info-icon {
    display: inline-block;
    width: 14px;
    height: 14px;
    border-radius: 50%;
    border: 1px solid var(--muted);
    font-size: 9px;
    text-align: center;
    line-height: 13px;
    color: var(--muted);
    cursor: help;
    font-family: 'Space Mono', monospace;
    position: relative;
    flex-shrink: 0;
  }

  .info-icon:hover::after {
    content: attr(data-tip);
    position: absolute;
    bottom: 20px;
    left: 50%;
    transform: translateX(-50%);
    background: #222;
    border: 1px solid var(--border);
    padding: 8px 12px;
    font-size: 0.65rem;
    width: 200px;
    line-height: 1.5;
    z-index: 10;
    white-space: normal;
    color: var(--text);
    font-family: 'DM Sans', sans-serif;
  }

  /* ── SHARE ── */
  .share-card {
    background: linear-gradient(135deg, #111 0%, #181818 100%);
    border: 1px solid var(--border);
    padding: 32px;
    margin-top: 24px;
    text-align: center;
  }

  .share-card-title {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 1.4rem;
    letter-spacing: 3px;
    margin-bottom: 16px;
    color: var(--muted);
  }

  .share-result-big {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 5rem;
    color: var(--accent);
    line-height: 1;
    margin-bottom: 4px;
  }

  .copy-btn {
    background: transparent;
    border: 1px solid var(--accent);
    color: var(--accent);
    padding: 10px 24px;
    font-family: 'Space Mono', monospace;
    font-size: 0.65rem;
    letter-spacing: 2px;
    cursor: pointer;
    margin-top: 16px;
    text-transform: uppercase;
    transition: all 0.2s;
  }

  .copy-btn:hover { background: var(--accent); color: #000; }

  .divider {
    border: none;
    border-top: 1px solid var(--border);
    margin: 48px 0;
  }

  /* Progress fill on sliders */
  .slider-track-wrapper {
    position: relative;
  }

  /* Custom range fill */
  input[type=range] {
    background: linear-gradient(to right, var(--accent) 0%, var(--accent) var(--val, 50%), var(--border) var(--val, 50%), var(--border) 100%);
  }

</style>
</head>
<body>

<header>
  <div class="logo">LOOKSMAX<span>ORACLE</span></div>
  <div style="display:flex; align-items:center; gap:16px;">
    <div class="live-indicator"><div class="live-dot"></div> Live Rating</div>
    <div class="badge">BP System v2.0</div>
  </div>
</header>

<div class="hero">
  <h1>BONE<em>STRUCTURE</em>RATING</h1>
  <p>Sistema de avaliação completo baseado nos critérios virais do TikTok Looksmaxing. Avalia cada critério e recebe o teu BP Score oficial.</p>

  <div class="gender-toggle">
    <button class="gender-btn active" id="btn-male" onclick="setGender('male')">♂ Masculino</button>
    <button class="gender-btn" id="btn-female" onclick="setGender('female')">♀ Feminino</button>
  </div>
</div>

<div class="container">

  <!-- ── FACIAL BONE STRUCTURE ── -->
  <div class="section-title">01 — Estrutura Facial</div>
  <div class="criteria-grid" id="facial-grid">
    <!-- JS rendered -->
  </div>

  <!-- ── EYES & MIDFACE ── -->
  <div class="section-title">02 — Olhos & Midface</div>
  <div class="criteria-grid" id="eyes-grid"></div>

  <!-- ── SKIN & HAIR ── -->
  <div class="section-title">03 — Pele, Cabelo & Grooming</div>
  <div class="criteria-grid" id="skin-grid"></div>

  <!-- ── BODY ── -->
  <div class="section-title">04 — Corpo & Físico</div>
  <div class="criteria-grid" id="body-grid"></div>

  <!-- ── RESULT ── -->
  <div class="result-panel animate-in" id="result-panel">
    <div class="score-display">
      <div class="score-number" id="score-number">5.0</div>
      <div class="score-max">/10</div>
    </div>
    <div class="tier-label tier-average" id="tier-label">AVERAGE</div>
    <div class="tier-desc" id="tier-desc">A média da população. Possuis traços normais sem grandes destaques positivos ou negativos.</div>

    <!-- Percentile -->
    <div class="percentile-bar">
      <div class="breakdown-title">Percentil Populacional</div>
      <div class="percentile-track">
        <div class="percentile-fill" id="percentile-fill" style="width:50%"></div>
        <div class="percentile-marker" id="percentile-marker" style="left:50%"></div>
      </div>
      <div class="percentile-labels">
        <span>0%</span><span>25%</span><span>50%</span><span>75%</span><span>100%</span>
      </div>
      <div class="percentile-value" id="percentile-text">Top 50%</div>
    </div>

    <!-- Category Breakdown -->
    <div class="breakdown" id="breakdown-bars"></div>

    <!-- TikTok Verdict -->
    <div class="tiktok-verdict">
      <div class="verdict-label">🎯 Veredicto TikTok Looksmaxxing</div>
      <div class="verdict-text" id="verdict-text">Ajusta os sliders para receber o teu veredicto personalizado.</div>
    </div>

    <div>
      <button class="btn-primary" onclick="randomize()">⚡ RANDOMIZAR</button>
      <button class="btn-secondary" onclick="resetAll()">Reset</button>
    </div>
  </div>

  <!-- ── FACE MAP ── -->
  <hr class="divider">
  <div class="section-title">Mapa Facial — Golden Ratio</div>
  <div class="face-map-section">
    <div class="face-svg-wrap">
      <svg viewBox="0 0 200 260" fill="none" xmlns="http://www.w3.org/2000/svg">
        <!-- Face outline -->
        <ellipse cx="100" cy="130" rx="72" ry="90" stroke="#333" stroke-width="1.5" fill="none"/>
        <!-- Jawline -->
        <path d="M50 170 Q100 220 150 170" stroke="#444" stroke-width="1" fill="none"/>
        <!-- Eyes -->
        <ellipse id="svg-eye-l" cx="72" cy="110" rx="16" ry="8" stroke="#d4ff00" stroke-width="1.5" fill="rgba(212,255,0,0.05)"/>
        <ellipse id="svg-eye-r" cx="128" cy="110" rx="16" ry="8" stroke="#d4ff00" stroke-width="1.5" fill="rgba(212,255,0,0.05)"/>
        <!-- Canthal tilt lines -->
        <line x1="60" y1="114" x2="84" y2="108" stroke="#ff3c5f" stroke-width="0.8" stroke-dasharray="3,2" opacity="0.7"/>
        <line x1="116" y1="108" x2="140" y2="114" stroke="#ff3c5f" stroke-width="0.8" stroke-dasharray="3,2" opacity="0.7"/>
        <!-- Nose -->
        <path d="M100 118 L94 148 Q100 154 106 148 Z" stroke="#555" stroke-width="1" fill="none"/>
        <!-- Lips -->
        <path d="M82 163 Q100 172 118 163" stroke="#ff3c5f" stroke-width="1.5" fill="none"/>
        <path d="M82 163 Q100 158 118 163" stroke="#ff3c5f" stroke-width="1.5" fill="rgba(255,60,95,0.1)"/>
        <!-- Cheekbones -->
        <path d="M40 120 Q60 108 76 115" stroke="#00d4ff" stroke-width="1" stroke-dasharray="4,2" fill="none" opacity="0.6"/>
        <path d="M124 115 Q140 108 160 120" stroke="#00d4ff" stroke-width="1" stroke-dasharray="4,2" fill="none" opacity="0.6"/>
        <!-- Jaw -->
        <path d="M50 170 L40 140" stroke="#ffd700" stroke-width="1" stroke-dasharray="3,2" opacity="0.6"/>
        <path d="M150 170 L160 140" stroke="#ffd700" stroke-width="1" stroke-dasharray="3,2" opacity="0.6"/>
        <!-- Forehead -->
        <line x1="70" y1="55" x2="130" y2="55" stroke="#7fff00" stroke-width="1" stroke-dasharray="4,2" opacity="0.5"/>
        <!-- Labels -->
        <text x="162" y="115" fill="#00d4ff" font-size="7" font-family="monospace">CHEEK</text>
        <text x="162" y="145" fill="#ffd700" font-size="7" font-family="monospace">JAW</text>
        <text x="10" y="115" fill="#00d4ff" font-size="7" font-family="monospace">ZYGO</text>
        <text x="68" y="95" fill="#d4ff00" font-size="7" font-family="monospace">CANTHAL</text>
        <text x="75" y="46" fill="#7fff00" font-size="7" font-family="monospace">FW RATIO</text>
        <text x="78" y="178" fill="#ff3c5f" font-size="7" font-family="monospace">PHILTRUM</text>
      </svg>
    </div>
    <div class="face-labels">
      <div style="font-family:'Space Mono',monospace; font-size:0.65rem; color:var(--muted); letter-spacing:2px; text-transform:uppercase; margin-bottom:12px;">Critérios Chave</div>
      <div class="face-label-row"><div class="face-dot" style="background:#d4ff00"></div><div><div class="face-label-name">CANTHAL TILT</div><div class="face-label-desc">Inclinação dos olhos. Positivo = mais atraente (Hunter eyes)</div></div></div>
      <div class="face-label-row"><div class="face-dot" style="background:#00d4ff"></div><div><div class="face-label-name">ZIGOMÁTICO</div><div class="face-label-desc">Maçãs do rosto proeminentes — estrutura facial masculina</div></div></div>
      <div class="face-label-row"><div class="face-dot" style="background:#ffd700"></div><div><div class="face-label-name">ÂNGULO MANDIBULAR</div><div class="face-label-desc">Ângulo da mandíbula. Ideal ~120° para homens</div></div></div>
      <div class="face-label-row"><div class="face-dot" style="background:#7fff00"></div><div><div class="face-label-name">FACE WIDTH RATIO</div><div class="face-label-desc">Largura vs comprimento facial. Golden ratio 1:1.618</div></div></div>
      <div class="face-label-row"><div class="face-dot" style="background:#ff3c5f"></div><div><div class="face-label-name">PHILTRUM</div><div class="face-label-desc">Comprimento entre nariz e lábio. Ideal: &lt;1.5cm</div></div></div>
      <div class="face-label-row"><div class="face-dot" style="background:#ff9500"></div><div><div class="face-label-name">TERÇOS FACIAIS</div><div class="face-label-desc">Proporcionalidade 1/3 superior, médio e inferior</div></div></div>
    </div>
  </div>

  <!-- ── LOOKSMAX TIPS ── -->
  <hr class="divider">
  <div class="tips-section">
    <div class="section-title">Looksmaxing — Guia de Maximização</div>
    <div class="tips-grid" id="tips-grid">
      <!-- JS rendered based on score -->
    </div>
  </div>

  <!-- ── SHARE CARD ── -->
  <hr class="divider">
  <div class="share-card">
    <div class="share-card-title">O TEU RESULTADO</div>
    <div class="share-result-big" id="share-score">5.0</div>
    <div style="font-family:'Space Mono',monospace; font-size:0.7rem; color:var(--muted); letter-spacing:2px;" id="share-tier">AVERAGE — Top 50%</div>
    <br>
    <button class="copy-btn" onclick="copyResult()">📋 COPIAR RESULTADO</button>
  </div>

</div>

<script>
// ═══════════════════════════════════════════════════
//  DATA
// ═══════════════════════════════════════════════════
const CRITERIA = {
  facial: [
    {
      id: 'canthal',
      name: 'Canthal Tilt',
      desc: 'Inclinação do canto exterior do olho vs canto interior. Positivo = "hunter eyes".',
      weight: 'high',
      weightVal: 1.5,
      info: 'O canthal tilt positivo (olhos ligeiramente inclinados para cima) é considerado um dos traços mais importantes no looksmaxing. "Hunter eyes" = canthal positivo + compact orbital rims.',
      labels: ['Muito Negativo', 'Negativo', 'Neutro', 'Positivo', 'Muito Positivo']
    },
    {
      id: 'jaw',
      name: 'Mandíbula / Jawline',
      desc: 'Definição e ângulo da mandíbula. Ângulo ideal ~120° para masculino.',
      weight: 'high',
      weightVal: 1.4,
      info: 'Mandíbula bem definida é um dos marcadores mais virais do TikTok Looksmax. Inclui ângulo goníaco, definição e largura do jaw.',
      labels: ['Muito Fraca', 'Fraca', 'Média', 'Boa', 'Excelente']
    },
    {
      id: 'cheekbones',
      name: 'Zigomáticos / Cheekbones',
      desc: 'Proeminência das maçãs do rosto. Definem sombra facial e estrutura.',
      weight: 'high',
      weightVal: 1.3,
      info: 'Zigomáticos altos e proeminentes criam shadows naturais no rosto e são associados a alta atratividade em ambos os géneros.',
      labels: ['Flat', 'Abaixo Média', 'Médio', 'Proeminente', 'Muito Proeminente']
    },
    {
      id: 'facewidth',
      name: 'Face Width Ratio (fWHR)',
      desc: 'Rácio largura/altura facial. Ideal: 1.6–2.0 para masc., 1.4–1.7 para fem.',
      weight: 'med',
      weightVal: 1.1,
      info: 'Face Width-to-Height Ratio — estudado na psicologia evolutiva. Homens com fWHR alto são percebidos como mais dominantes.',
      labels: ['Muito Estreito', 'Estreito', 'Ideal', 'Largo', 'Muito Largo']
    },
    {
      id: 'gonial',
      name: 'Ângulo Goníaco',
      desc: 'Ângulo da esquina da mandíbula. Baixo ângulo = mandíbula mais quadrada.',
      weight: 'med',
      weightVal: 1.1,
      info: 'Ângulo goníaco ideal: 115-130° para masculino. Ângulo muito alto (>135°) dá rosto oval/arredondado. Mewing pode ajudar a baixar.',
      labels: ['Muito Alto', 'Alto', 'Ideal', 'Baixo', 'Muito Baixo']
    },
    {
      id: 'philtrum',
      name: 'Comprimento do Philtrum',
      desc: 'Distância entre base do nariz e lábio superior. Ideal: <1.5cm.',
      weight: 'med',
      weightVal: 1.0,
      info: 'Philtrum curto = lábios parecem mais cheios e rosto mais harmonioso. Muito comprido é considerado um "flaw" sério no looksmaxing.',
      labels: ['Muito Comprido', 'Comprido', 'Médio', 'Curto', 'Ideal']
    },
  ],
  eyes: [
    {
      id: 'eyeshape',
      name: 'Forma dos Olhos',
      desc: 'Formato, tamanho e posicionamento. Hunter eyes vs doe eyes.',
      weight: 'high',
      weightVal: 1.4,
      info: 'Hunter eyes (compactos, inclinação positiva) são altamente valorizados em homens. Doe eyes (grandes e arredondados) preferidos em mulheres.',
      labels: ['Doe (Fraco)', 'Abaixo Média', 'Neutro', 'Acima Média', 'Hunter (Ótimo)']
    },
    {
      id: 'orbital',
      name: 'Orbital Rim',
      desc: 'Profundidade e compacticidade das órbitas oculares.',
      weight: 'med',
      weightVal: 1.1,
      info: 'Compact orbital rims (maxila bem desenvolvida) fazem os olhos parecerem mais afundados e masculinos. Associado a "deep-set eyes".',
      labels: ['Muito Exposto', 'Exposto', 'Médio', 'Compacto', 'Muito Compacto']
    },
    {
      id: 'nose',
      name: 'Nariz',
      desc: 'Proporcionalidade, projeção e forma da ponta. Rácio largura/face ideal 0.7.',
      weight: 'med',
      weightVal: 1.0,
      info: 'Nariz proporcional com ponta definida. Desvio do septo e bump nasal são os "flaws" mais comuns. Rinomodelação é o fix mais popular.',
      labels: ['Muito Desarmónico', 'Abaixo Média', 'Médio', 'Bom', 'Ideal']
    },
    {
      id: 'lips',
      name: 'Lábios',
      desc: 'Volume, forma e proporção 1:1.6 entre inferior e superior.',
      weight: 'low',
      weightVal: 0.9,
      info: 'Lábios cheios e bem definidos. Golden ratio: lábio inferior ~1.6x o superior. Desidratação e tabaco afetam negativamente.',
      labels: ['Muito Finos', 'Finos', 'Médios', 'Cheios', 'Muito Cheios']
    },
    {
      id: 'eyelashes',
      name: 'Pestanas & Sobrancelhas',
      desc: 'Espessura, arco e framing dos olhos.',
      weight: 'low',
      weightVal: 0.8,
      info: 'Sobrancelhas bem definidas e simétricas enquadram os olhos. Pestanas longas associadas a saúde e atratividade.',
      labels: ['Muito Fracas', 'Fracas', 'Médias', 'Boas', 'Excelentes']
    },
    {
      id: 'skin',
      name: 'Pele (Qualidade)',
      desc: 'Textura, luminosidade, acne, poros e uniformidade do tom.',
      weight: 'high',
      weightVal: 1.3,
      info: 'Pele clara e luminosa é um dos maiores multiplicadores de atratividade. Acne ativa pode reduzir o score em até 2 pontos.',
      labels: ['Acne Severa', 'Problemática', 'Média', 'Boa', 'Glass Skin']
    },
  ],
  skin: [
    {
      id: 'hair',
      name: 'Cabelo',
      desc: 'Textura, espessura, estilo e adaptação ao rosto.',
      weight: 'med',
      weightVal: 1.1,
      info: 'Cabelo saudável e bem cuidado. Recuo capilar e alopecia são considerados "flaws" sérios. Finasterida + minoxidil são os fixes populares.',
      labels: ['Alopecia Severa', 'Recuo Notável', 'Médio', 'Bom', 'Excelente']
    },
    {
      id: 'grooming',
      name: 'Grooming Geral',
      desc: 'Barba, hidratação, higiene e apresentação global.',
      weight: 'med',
      weightVal: 1.0,
      info: 'Grooming é um dos poucos critérios 100% controlável. Pode adicionar até 1-2 pontos ao score real. Básico mas crucial.',
      labels: ['Descuidado', 'Abaixo Média', 'Médio', 'Cuidado', 'Impecável']
    },
    {
      id: 'bodyfat',
      name: 'Body Fat Facial',
      desc: 'Percentagem de gordura que afeta a definição facial.',
      weight: 'high',
      weightVal: 1.2,
      info: 'Face mais magra = melhor definição de mandíbula e zigomáticos. 10-15% BF para masc., 18-22% para fem. é considerado ideal para face looksmax.',
      labels: ['Obeso', 'Excesso', 'Médio', 'Lean', 'Very Lean']
    },
    {
      id: 'symmetry',
      name: 'Simetria Facial',
      desc: 'Nível de simetria entre lado esquerdo e direito do rosto.',
      weight: 'high',
      weightVal: 1.2,
      info: 'Simetria facial perfeita não existe, mas desvios notáveis reduzem a atratividade. Mewing e mastigar mastic gum são os fixes naturais populares.',
      labels: ['Muito Assimétrico', 'Assimétrico', 'Médio', 'Simétrico', 'Muito Simétrico']
    },
    {
      id: 'style',
      name: 'Estilo / Moda',
      desc: 'Roupa, acessórios e estilo pessoal coerente.',
      weight: 'low',
      weightVal: 0.8,
      info: 'Estilo adequado ao fenótipo pode adicionar até 1 ponto. "Looksmaxxing sem style é desperdício."',
      labels: ['Muito Mau', 'Mau', 'Neutro', 'Bom', 'Excelente']
    },
    {
      id: 'teeth',
      name: 'Dentes & Sorriso',
      desc: 'Alinhamento, cor e aparência dos dentes.',
      weight: 'med',
      weightVal: 1.0,
      info: 'Dentes brancos e alinhados são um dos maiores soft-maxes acessíveis. Ortodontia e branqueamento têm ROI muito alto.',
      labels: ['Muito Maus', 'Maus', 'Médios', 'Bons', 'Perfeitos']
    },
  ],
  body: [
    {
      id: 'height',
      name: 'Altura',
      desc: 'Para masculino: <170cm penaliza. >180cm bónus. Para fem: inverso leve.',
      weight: 'high',
      weightVal: 1.3,
      info: 'Altura é um dos traços mais valorizados em homens. <170cm é considerado penalizador no looksmaxing. Para mulheres: 160-168cm é o ideal segundo TikTok.',
      labels: ['<165cm', '165-170cm', '170-175cm', '175-183cm', '>183cm']
    },
    {
      id: 'build',
      name: 'Físico / Build',
      desc: 'Muscularidade, proporções e ombro-cintura ratio.',
      weight: 'high',
      weightVal: 1.2,
      info: 'Shoulder-to-Waist ratio ideal: 1.6 para homens. Físico atlético sem excesso de gordura é o objetivo do "gymmaxxing".',
      labels: ['Skinny/Obeso', 'Abaixo Média', 'Médio', 'Atlético', 'Elite Physique']
    },
    {
      id: 'frame',
      name: 'Frame Ósseo',
      desc: 'Largura de ombros, cotovelos e estrutura esquelética natural.',
      weight: 'med',
      weightVal: 1.1,
      info: 'Frame ósseo é determinado geneticamente. Wide frame = ombros naturalmente largos. Cotovelos >7 polegadas = wide frame.',
      labels: ['Muito Estreito', 'Estreito', 'Médio', 'Largo', 'Elite Wide']
    },
    {
      id: 'voice',
      name: 'Voz (Aura)',
      desc: 'Tom de voz, profundidade e confiança na comunicação.',
      weight: 'low',
      weightVal: 0.8,
      info: 'Voz grave é associada a testosterona e dominância. Voice training e postura podem ajudar. Impacta perceção de atratividade em ~0.5pts.',
      labels: ['Muito Aguda', 'Aguda', 'Neutra', 'Grave', 'Muito Grave']
    },
  ]
};

const TIERS = [
  { min: 9.5, label: 'GOD TIER', desc: 'Fenótipo de nível top 0.1%. Características faciais excepcionais em todos os critérios. Considera modelagem.', cls: 'tier-god', pct: 99 },
  { min: 9.0, label: 'CHAD TIER', desc: 'Top 1% de atratividade. Traços excelentes na maioria dos critérios. "Looksmatch" com 9s e 10s.', cls: 'tier-god', pct: 97 },
  { min: 8.0, label: 'HIGH TIER', desc: 'Claramente acima da média. Traços faciais fortes. Beneficia de poucos soft-maxes para atingir o potencial máximo.', cls: 'tier-high', pct: 90 },
  { min: 7.0, label: 'ABOVE AVERAGE', desc: 'Visivelmente mais atraente que a maioria. Bons traços base com minor flaws. Looksmaxing pode elevar para High Tier.', cls: 'tier-above', pct: 75 },
  { min: 6.0, label: 'NORMIE PLUS', desc: 'Ligeiramente acima da média. Bons traços com room for improvement. Gymmax + skincare + grooming fazem diferença significativa.', cls: 'tier-above', pct: 60 },
  { min: 5.0, label: 'AVERAGE', desc: 'A média da população. Traços normais sem grandes destaques. Soft-maxing é essencial — bónus de 1-2 pontos é realista.', cls: 'tier-average', pct: 50 },
  { min: 4.0, label: 'BELOW AVERAGE', desc: 'Alguns flaws notáveis. Looksmaxing consistente pode trazer a Normie+. Foco em grooming, gym, skin e style como prioridade.', cls: 'tier-below', pct: 30 },
  { min: 3.0, label: 'LOW TIER', desc: 'Vários flaws significativos. Soft-maxing ainda tem ROI elevado. Considerar intervenções médicas não cirúrgicas (rinomodelação, botox jaw).', cls: 'tier-low', pct: 15 },
  { min: 0,   label: 'SUBHUMAN', desc: 'Score muito baixo. Procurar consulta médica e facial. Hard looksmaxing cirúrgico pode ser considerado.', cls: 'tier-low', pct: 5 },
];

const TIPS = [
  { type: 'soft', name: 'MEWING', desc: 'Postura correta da língua no palato. A longo prazo melhora maxila, zigomáticos e mandíbula. Começa já.', impact: '+0.5–1.5', condition: () => true },
  { type: 'soft', name: 'SKINCARE ROTINA', desc: 'Retinol noite, Vitamina C manhã, SPF diário. 3 meses para resultados visíveis. ROI máximo.', impact: '+0.5–1.0', condition: (s) => s.skin < 7 },
  { type: 'soft', name: 'GYMMAXXING', desc: 'Bulk limpo para aumentar massa muscular. Shoulder-to-waist ratio é o target. Progressive overload.', impact: '+0.5–1.5', condition: (s) => s.build < 7 },
  { type: 'soft', name: 'CUT / DEFIN', desc: 'Reduzir body fat para 10-15% (homens). Define mandíbula e zigomáticos naturalmente.', impact: '+0.5–2.0', condition: (s) => s.bodyfat < 6 },
  { type: 'soft', name: 'MASTIC GUM', desc: 'Mascar mastic gum ou falim regularmente para desenvolver mandíbula. Efeito real a longo prazo.', impact: '+0.2–0.8', condition: (s) => s.jaw < 7 },
  { type: 'soft', name: 'TEETH WHITENING', desc: 'Branqueamento dentário + alinhadores (Invisalign) = um dos soft-maxes com maior impacto visual.', impact: '+0.3–0.8', condition: (s) => s.teeth < 7 },
  { type: 'soft', name: 'HAIR MAXX', desc: 'Finasterida (preventivo, consultar médico) + minoxidil + dermaroller. Estilo adaptado ao fenótipo.', impact: '+0.3–0.7', condition: (s) => s.hair < 7 },
  { type: 'soft', name: 'STYLE MAXX', desc: 'Roupa adequada ao body type. Cores que complementam o tom de pele. Minimalismo > hype.', impact: '+0.3–0.5', condition: () => true },
  { type: 'hard', name: 'RINOMODELAÇÃO', desc: 'Correção não cirúrgica do nariz com ácido hialurónico. Reversível, rápido e com boa relação custo-benefício.', impact: '+0.3–0.8', condition: (s) => s.nose < 6 },
  { type: 'hard', name: 'BOTOX MASSETER', desc: 'Relaxa o músculo masséter para afinar o maxilar inferior. Popularíssimo no TikTok.', impact: '+0.2–0.6', condition: (s) => s.jaw < 6 },
  { type: 'hard', name: 'FILLERS MALAR', desc: 'Preenchimento dos zigomáticos com ácido hialurónico para projeção de cheekbones.', impact: '+0.3–0.8', condition: (s) => s.cheekbones < 6 },
  { type: 'hard', name: 'BICHECTOMIA', desc: 'Remoção das bolas de Bichat para definir o rosto. Cuidado — pode envelhecer a longo prazo.', impact: '+0.3–0.6', condition: (s) => s.bodyfat < 5 },
  { type: 'lyle', name: 'CIRURGIA JAW', desc: 'Genioplastia / implante de mento. Muda completamente a estrutura facial inferior. Recovery: 3-6 meses.', impact: '+1.0–2.5', condition: (s) => s.jaw < 4 },
  { type: 'lyle', name: 'RINOPLASTIA', desc: 'Cirurgia de nariz. Um dos procedimentos mais realizados a nível mundial. Muda o perfil facial radicalmente.', impact: '+0.5–1.5', condition: (s) => s.nose < 5 },
  { type: 'lyle', name: 'IMPLANTES MALAR', desc: 'Implantes nos zigomáticos para estrutura permanente. Hard maxx para quem tem cheekbones flat.', impact: '+0.5–1.5', condition: (s) => s.cheekbones < 4 },
];

// ═══════════════════════════════════════════════════
//  STATE
// ═══════════════════════════════════════════════════
let gender = 'male';
const scores = {};

// Init all to 5
Object.values(CRITERIA).flat().forEach(c => scores[c.id] = 5);

// ═══════════════════════════════════════════════════
//  RENDER CRITERIA
// ═══════════════════════════════════════════════════
function renderGrid(criteria, gridId) {
  const grid = document.getElementById(gridId);
  grid.innerHTML = '';
  criteria.forEach(c => {
    const val = scores[c.id];
    const pct = ((val - 1) / 9) * 100;
    const card = document.createElement('div');
    card.className = 'criterion-card';
    card.innerHTML = `
      <div class="crit-header">
        <div style="display:flex;align-items:center;gap:8px;">
          <div class="crit-name">${c.name}</div>
          <span class="info-icon" data-tip="${c.info}">i</span>
        </div>
        <div class="crit-score" id="score-${c.id}">${val.toFixed(1)}</div>
      </div>
      <div class="weight-tag weight-${c.weight}">${c.weight === 'high' ? 'HIGH' : c.weight === 'med' ? 'MED' : 'LOW'} WEIGHT</div>
      <div class="crit-desc">${c.desc}</div>
      <div class="slider-wrap">
        <input type="range" min="1" max="10" step="0.1" value="${val}"
          id="slider-${c.id}"
          style="--val: ${pct}%"
          oninput="onSlider('${c.id}', this.value)">
        <div class="slider-labels">
          <span>${c.labels[0]}</span>
          <span>${c.labels[2]}</span>
          <span>${c.labels[4]}</span>
        </div>
      </div>
    `;
    grid.appendChild(card);
  });
}

// ═══════════════════════════════════════════════════
//  SLIDER HANDLER
// ═══════════════════════════════════════════════════
function onSlider(id, val) {
  val = parseFloat(val);
  scores[id] = val;
  const pct = ((val - 1) / 9) * 100;
  const slider = document.getElementById('slider-' + id);
  slider.style.setProperty('--val', pct + '%');
  const scoreEl = document.getElementById('score-' + id);
  scoreEl.textContent = val.toFixed(1);
  // Color
  if (val >= 8) scoreEl.style.color = '#ffd700';
  else if (val >= 7) scoreEl.style.color = '#d4ff00';
  else if (val >= 5) scoreEl.style.color = '#00d4ff';
  else if (val >= 3) scoreEl.style.color = '#ff9500';
  else scoreEl.style.color = '#ff3c5f';
  updateResult();
}

// ═══════════════════════════════════════════════════
//  CALCULATE SCORE
// ═══════════════════════════════════════════════════
function calcScore() {
  let totalWeight = 0;
  let weightedSum = 0;
  Object.values(CRITERIA).flat().forEach(c => {
    weightedSum += scores[c.id] * c.weightVal;
    totalWeight += c.weightVal;
  });
  const raw = weightedSum / totalWeight;
  return Math.round(raw * 10) / 10;
}

function calcCategory(catKey) {
  const criteria = CRITERIA[catKey];
  let tw = 0, ws = 0;
  criteria.forEach(c => { ws += scores[c.id] * c.weightVal; tw += c.weightVal; });
  return Math.round((ws / tw) * 10) / 10;
}

// ═══════════════════════════════════════════════════
//  UPDATE RESULT PANEL
// ═══════════════════════════════════════════════════
function updateResult() {
  const score = calcScore();

  // Score number
  document.getElementById('score-number').textContent = score.toFixed(1);
  document.getElementById('share-score').textContent = score.toFixed(1);

  // Tier
  const tier = TIERS.find(t => score >= t.min) || TIERS[TIERS.length - 1];
  const tierEl = document.getElementById('tier-label');
  tierEl.textContent = tier.label;
  tierEl.className = 'tier-label ' + tier.cls;
  document.getElementById('tier-desc').textContent = tier.desc;

  // Percentile
  const pct = tier.pct;
  document.getElementById('percentile-fill').style.width = pct + '%';
  document.getElementById('percentile-marker').style.left = pct + '%';
  document.getElementById('percentile-text').textContent = 'Top ' + (100 - pct) + '%';
  document.getElementById('share-tier').textContent = tier.label + ' — Top ' + (100 - pct) + '%';

  // Category breakdown
  const cats = [
    { key: 'facial', label: 'Estrutura Facial' },
    { key: 'eyes', label: 'Olhos & Pele' },
    { key: 'skin', label: 'Grooming & Hair' },
    { key: 'body', label: 'Corpo & Frame' },
  ];
  const bbEl = document.getElementById('breakdown-bars');
  bbEl.innerHTML = '<div class="breakdown-title">Breakdown por Categoria</div>';
  cats.forEach(cat => {
    const catScore = calcCategory(cat.key);
    const row = document.createElement('div');
    row.className = 'bar-row';
    row.innerHTML = `
      <div class="bar-label">${cat.label}</div>
      <div class="bar-track"><div class="bar-fill" style="width:${(catScore/10)*100}%"></div></div>
      <div class="bar-val">${catScore.toFixed(1)}</div>
    `;
    bbEl.appendChild(row);
  });

  // TikTok Verdict
  updateVerdict(score);

  // Tips
  updateTips(score);
}

// ═══════════════════════════════════════════════════
//  VERDICT
// ═══════════════════════════════════════════════════
function updateVerdict(score) {
  const verdicts = [
    { min: 9.5, text: '🔥 Literalmente tier de modelo. A maioria das pessoas nunca viu ninguém assim em pessoa. "Genetically blessed" ao extremo.' },
    { min: 9.0, text: '👑 Chad máximo. Caras viram-se na rua. Atratividade intuitivamente percebida por todos. Looksmatch com top 2%.' },
    { min: 8.0, text: '💪 High tier sólido. As pessoas notam que és atraente de imediato. Poucos soft-maxes e és imbatível no teu ambiente.' },
    { min: 7.0, text: '📈 Acima da média com clareza. Bons traços base. Com gymmax + skincare + style és facilmente confundido com high tier.' },
    { min: 6.0, text: '✅ Normie plus. Passas como atraente em contextos sociais. Investir em soft-maxing tem ROI excelente agora.' },
    { min: 5.0, text: '😐 Média. A maioria da população. Grooming impecável + gym + skincare podem realistically adicionar 1.5-2 pontos.' },
    { min: 4.0, text: '⚠️ Alguns flaws notáveis. Soft-maxing é urgente. Foco em: corte de peso, skincare, grooming e style primeiro.' },
    { min: 3.0, text: '🔧 Low tier com vários flaws. Intervenções médicas não cirúrgicas podem ter impacto significativo. Consulta especialista.' },
    { min: 0, text: '❌ Score muito baixo. Não desesperes — consulta médico facial, considera tratamentos e foca no que podes controlar agora.' },
  ];
  const v = verdicts.find(v => score >= v.min) || verdicts[verdicts.length - 1];
  document.getElementById('verdict-text').textContent = v.text;
}

// ═══════════════════════════════════════════════════
//  TIPS
// ═══════════════════════════════════════════════════
function updateTips(score) {
  const grid = document.getElementById('tips-grid');
  grid.innerHTML = '';
  const s = scores;
  const applicable = TIPS.filter(t => t.condition(s));
  const show = applicable.slice(0, 9);
  show.forEach(t => {
    const typeLabels = { soft: 'SOFT MAX', hard: 'MED. NÃO CIRÚRGICO', lyle: 'HARD MAX CIRÚRGICO' };
    const card = document.createElement('div');
    card.className = 'tip-card';
    card.innerHTML = `
      <div class="tip-type ${t.type}">${typeLabels[t.type]}</div>
      <div class="tip-name">${t.name}</div>
      <div class="tip-desc">${t.desc}</div>
      <div class="tip-impact">${t.impact}</div>
    `;
    grid.appendChild(card);
  });
}

// ═══════════════════════════════════════════════════
//  GENDER
// ═══════════════════════════════════════════════════
function setGender(g) {
  gender = g;
  document.getElementById('btn-male').classList.toggle('active', g === 'male');
  document.getElementById('btn-female').classList.toggle('active', g === 'female');
  updateResult();
}

// ═══════════════════════════════════════════════════
//  RANDOMIZE
// ═══════════════════════════════════════════════════
function randomize() {
  Object.values(CRITERIA).flat().forEach(c => {
    const v = Math.round((Math.random() * 9 + 1) * 10) / 10;
    scores[c.id] = v;
    const slider = document.getElementById('slider-' + c.id);
    if (slider) {
      slider.value = v;
      const pct = ((v - 1) / 9) * 100;
      slider.style.setProperty('--val', pct + '%');
      const scoreEl = document.getElementById('score-' + c.id);
      if (scoreEl) {
        scoreEl.textContent = v.toFixed(1);
        if (v >= 8) scoreEl.style.color = '#ffd700';
        else if (v >= 7) scoreEl.style.color = '#d4ff00';
        else if (v >= 5) scoreEl.style.color = '#00d4ff';
        else if (v >= 3) scoreEl.style.color = '#ff9500';
        else scoreEl.style.color = '#ff3c5f';
      }
    }
  });
  updateResult();
}

// ═══════════════════════════════════════════════════
//  RESET
// ═══════════════════════════════════════════════════
function resetAll() {
  Object.values(CRITERIA).flat().forEach(c => {
    scores[c.id] = 5;
    const slider = document.getElementById('slider-' + c.id);
    if (slider) {
      slider.value = 5;
      slider.style.setProperty('--val', '44.4%');
      const scoreEl = document.getElementById('score-' + c.id);
      if (scoreEl) {
        scoreEl.textContent = '5.0';
        scoreEl.style.color = '#00d4ff';
      }
    }
  });
  updateResult();
}

// ═══════════════════════════════════════════════════
//  COPY RESULT
// ═══════════════════════════════════════════════════
function copyResult() {
  const score = calcScore();
  const tier = TIERS.find(t => score >= t.min) || TIERS[TIERS.length - 1];
  const pct = 100 - tier.pct;
  const text = `🧬 LOOKSMAX ORACLE — BP Rating\n\nScore: ${score}/10\nTier: ${tier.label}\nPercentil: Top ${pct}%\n\n${tier.desc}`;
  navigator.clipboard.writeText(text).then(() => {
    const btn = document.querySelector('.copy-btn');
    btn.textContent = '✅ COPIADO!';
    setTimeout(() => btn.textContent = '📋 COPIAR RESULTADO', 2000);
  });
}

// ═══════════════════════════════════════════════════
//  INIT
// ═══════════════════════════════════════════════════
renderGrid(CRITERIA.facial, 'facial-grid');
renderGrid(CRITERIA.eyes, 'eyes-grid');
renderGrid(CRITERIA.skin, 'skin-grid');
renderGrid(CRITERIA.body, 'body-grid');
updateResult();
</script>
</body>
</html>
