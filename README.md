<!DOCTYPE html>
<html lang="ur">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>FacelessEarner — Official Hub</title>
  <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@700;900&family=Outfit:wght@300;400;600;700&display=swap" rel="stylesheet"/>
  <style>
    :root {
      --gold: #ffd700;
      --gold-light: #ffe566;
      --gold-dim: #b8960c;
      --dark: #050505;
      --dark2: #0d0d0d;
      --card: #111111;
      --card2: #161606;
      --border: rgba(255,215,0,0.12);
      --border-hover: rgba(255,215,0,0.5);
      --text: #f0e8cc;
      --muted: #7a7060;
    }

    * { margin: 0; padding: 0; box-sizing: border-box; }

    body {
      background: var(--dark);
      color: var(--text);
      font-family: 'Outfit', sans-serif;
      min-height: 100vh;
      overflow-x: hidden;
    }

    body::before {
      content: '';
      position: fixed;
      inset: 0;
      background:
        radial-gradient(ellipse 60% 40% at 50% 0%, rgba(255,215,0,0.06) 0%, transparent 70%),
        radial-gradient(ellipse 40% 30% at 80% 80%, rgba(255,215,0,0.04) 0%, transparent 60%);
      pointer-events: none;
      z-index: 0;
    }

    body::after {
      content: '';
      position: fixed;
      inset: 0;
      background-image:
        linear-gradient(rgba(255,215,0,0.025) 1px, transparent 1px),
        linear-gradient(90deg, rgba(255,215,0,0.025) 1px, transparent 1px);
      background-size: 60px 60px;
      pointer-events: none;
      z-index: 0;
    }

    /* HEADER */
    header {
      position: relative;
      text-align: center;
      padding: 70px 20px 50px;
      border-bottom: 1px solid var(--border);
      overflow: hidden;
      z-index: 1;
    }

    .crown {
      font-size: 2rem;
      margin-bottom: 4px;
      display: block;
      animation: float 4s ease-in-out infinite;
    }

    @keyframes float {
      0%,100% { transform: translateY(0px); }
      50%      { transform: translateY(-8px); }
    }

    .channel-avatar {
      width: 110px; height: 110px;
      border-radius: 50%;
      background: linear-gradient(135deg, #1a1500, #2d2200);
      display: flex; align-items: center; justify-content: center;
      font-size: 3rem;
      margin: 10px auto 20px;
      border: 2px solid var(--gold);
      box-shadow: 0 0 0 6px rgba(255,215,0,0.08), 0 0 40px rgba(255,215,0,0.25), 0 0 80px rgba(255,215,0,0.1);
      animation: glow 3s ease-in-out infinite;
      position: relative;
      z-index: 1;
    }

    @keyframes glow {
      0%,100% { box-shadow: 0 0 0 6px rgba(255,215,0,0.08), 0 0 40px rgba(255,215,0,0.25), 0 0 80px rgba(255,215,0,0.1); }
      50%      { box-shadow: 0 0 0 8px rgba(255,215,0,0.12), 0 0 60px rgba(255,215,0,0.4), 0 0 100px rgba(255,215,0,0.15); }
    }

    header h1 {
      font-family: 'Cinzel', serif;
      font-size: clamp(2.2rem, 7vw, 4.5rem);
      font-weight: 900;
      letter-spacing: 6px;
      background: linear-gradient(180deg, var(--gold-light) 0%, var(--gold) 50%, var(--gold-dim) 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
      line-height: 1.1;
      position: relative;
      z-index: 1;
      background-size: 200% auto;
      animation: shimmer 5s linear infinite;
    }

    @keyframes shimmer {
      0%   { background-position: -200% center; }
      100% { background-position: 200% center; }
    }

    .header-line {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 12px;
      margin: 14px 0;
    }

    .header-line::before,
    .header-line::after {
      content: '';
      flex: 1;
      max-width: 120px;
      height: 1px;
      background: linear-gradient(90deg, transparent, var(--gold), transparent);
    }

    header p {
      color: var(--muted);
      font-size: 0.85rem;
      font-weight: 300;
      letter-spacing: 4px;
      text-transform: uppercase;
    }

    .sub-badge {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background: rgba(255,215,0,0.08);
      border: 1px solid rgba(255,215,0,0.35);
      padding: 7px 20px;
      border-radius: 100px;
      font-size: 0.82rem;
      color: var(--gold);
      margin-top: 18px;
      font-weight: 600;
      letter-spacing: 1px;
    }

    /* AD BANNER */
    .ad-banner {
      background: linear-gradient(90deg, #0d0d0d, #111100);
      border: 1px dashed rgba(255,215,0,0.2);
      border-radius: 10px;
      margin: 20px auto;
      max-width: 900px;
      padding: 14px;
      text-align: center;
      position: relative;
      z-index: 1;
    }

    .ad-label {
      font-size: 0.62rem;
      color: var(--muted);
      text-transform: uppercase;
      letter-spacing: 2px;
      margin-bottom: 6px;
    }

    .ad-banner-inner {
      min-height: 90px;
      display: flex;
      align-items: center;
      justify-content: center;
      color: rgba(255,215,0,0.35);
      font-size: 0.78rem;
      letter-spacing: 1px;
    }

    /* NAV */
    nav {
      display: flex;
      justify-content: center;
      gap: 8px;
      flex-wrap: wrap;
      padding: 16px 20px;
      position: sticky;
      top: 0;
      background: rgba(5,5,5,0.95);
      backdrop-filter: blur(20px);
      border-bottom: 1px solid var(--border);
      z-index: 100;
    }

    nav::after {
      content: '';
      position: absolute;
      bottom: 0; left: 0; right: 0;
      height: 1px;
      background: linear-gradient(90deg, transparent, rgba(255,215,0,0.3), transparent);
    }

    nav a {
      padding: 8px 22px;
      border-radius: 100px;
      font-size: 0.82rem;
      font-weight: 600;
      text-decoration: none;
      color: var(--muted);
      border: 1px solid rgba(255,215,0,0.1);
      transition: all 0.25s;
      cursor: pointer;
    }

    nav a:hover, nav a.active {
      background: linear-gradient(135deg, #1a1400, #2a1f00);
      color: var(--gold);
      border-color: rgba(255,215,0,0.5);
      box-shadow: 0 0 16px rgba(255,215,0,0.15);
    }

    /* MAIN */
    main {
      max-width: 960px;
      margin: 0 auto;
      padding: 40px 20px 80px;
      position: relative;
      z-index: 1;
    }

    .section { display: none; }
    .section.active { display: block; }

    .section-title {
      font-family: 'Cinzel', serif;
      font-size: 1.9rem;
      font-weight: 700;
      letter-spacing: 4px;
      background: linear-gradient(135deg, var(--gold-light), var(--gold));
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
      margin-bottom: 4px;
    }

    .section-sub {
      color: var(--muted);
      font-size: 0.88rem;
      margin-bottom: 28px;
      font-weight: 300;
      padding-bottom: 20px;
      border-bottom: 1px solid var(--border);
    }

    /* GRID & CARDS */
    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(265px, 1fr));
      gap: 18px;
      margin-bottom: 36px;
    }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 26px;
      transition: all 0.3s ease;
      position: relative;
      overflow: hidden;
    }

    .card::before {
      content: '';
      position: absolute;
      top: 0; left: 0; right: 0;
      height: 1px;
      background: linear-gradient(90deg, transparent, var(--gold), transparent);
      opacity: 0;
      transition: opacity 0.3s;
    }

    .card:hover {
      border-color: var(--border-hover);
      transform: translateY(-5px);
      box-shadow: 0 20px 50px rgba(0,0,0,0.6), 0 0 30px rgba(255,215,0,0.06);
      background: var(--card2);
    }

    .card:hover::before { opacity: 1; }

    .card-icon { font-size: 2.2rem; margin-bottom: 14px; display: block; }
    .card h3 { font-size: 1.05rem; font-weight: 700; margin-bottom: 8px; color: var(--text); }
    .card p { font-size: 0.84rem; color: var(--muted); line-height: 1.65; margin-bottom: 18px; }

    .tag {
      display: inline-block;
      padding: 3px 12px;
      border-radius: 100px;
      font-size: 0.68rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 1.5px;
      margin-bottom: 14px;
    }

    .tag.free {
      background: rgba(0,200,100,0.1);
      border: 1px solid rgba(0,200,100,0.3);
      color: #00c864;
    }

    .tag.premium {
      background: rgba(255,215,0,0.1);
      border: 1px solid rgba(255,215,0,0.4);
      color: var(--gold);
    }

    /* BUTTONS */
    .btn {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 10px 22px;
      border-radius: 100px;
      border: none;
      cursor: pointer;
      font-family: 'Outfit', sans-serif;
      font-weight: 700;
      font-size: 0.82rem;
      text-decoration: none;
      transition: all 0.25s;
    }

    .btn-gold {
      background: linear-gradient(135deg, #ffd700, #b8960c);
      color: #000;
    }

    .btn-gold:hover {
      background: linear-gradient(135deg, #ffe566, #ffd700);
      transform: scale(1.04);
      box-shadow: 0 6px 20px rgba(255,215,0,0.3);
    }

    /* LAYOUT WITH AD SIDEBAR */
    .layout-with-ad {
      display: grid;
      grid-template-columns: 1fr 160px;
      gap: 24px;
      align-items: start;
    }

    .ad-sidebar {
      background: var(--card);
      border: 1px dashed rgba(255,215,0,0.18);
      border-radius: 12px;
      padding: 12px;
      text-align: center;
      position: sticky;
      top: 80px;
    }

    .ad-sidebar-inner {
      min-height: 300px;
      display: flex;
      align-items: center;
      justify-content: center;
      color: rgba(255,215,0,0.3);
      font-size: 0.72rem;
      border-radius: 8px;
      background: rgba(255,215,0,0.02);
      letter-spacing: 1px;
    }

    /* HERO CARD */
    .hero-card {
      background: linear-gradient(135deg, #0d0d00, #111100, #0a0a0a);
      border: 1px solid rgba(255,215,0,0.2);
      border-radius: 20px;
      padding: 48px 40px;
      text-align: center;
      margin-bottom: 36px;
      position: relative;
      overflow: hidden;
    }

    .hero-card::before {
      content: '';
      position: absolute;
      top: -80px; left: 50%;
      transform: translateX(-50%);
      width: 300px; height: 300px;
      background: radial-gradient(circle, rgba(255,215,0,0.08), transparent);
      pointer-events: none;
    }

    .hero-card h2 {
      font-family: 'Cinzel', serif;
      font-size: clamp(1.4rem, 3.5vw, 2.2rem);
      font-weight: 900;
      letter-spacing: 3px;
      background: linear-gradient(135deg, var(--gold-light), var(--gold));
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
      margin-bottom: 14px;
      position: relative;
      z-index: 1;
    }

    .hero-card p {
      color: var(--muted);
      max-width: 480px;
      margin: 0 auto 28px;
      line-height: 1.75;
      font-size: 0.95rem;
      position: relative;
      z-index: 1;
    }

    .divider {
      width: 60px;
      height: 1px;
      background: linear-gradient(90deg, transparent, var(--gold), transparent);
      margin: 16px auto;
    }

    .stats-row {
      display: flex;
      justify-content: center;
      gap: 50px;
      flex-wrap: wrap;
      margin-top: 30px;
      padding-top: 30px;
      border-top: 1px solid var(--border);
      position: relative;
      z-index: 1;
    }

    .stat { text-align: center; }

    .stat-num {
      font-family: 'Cinzel', serif;
      font-size: 2rem;
      font-weight: 900;
      background: linear-gradient(135deg, var(--gold-light), var(--gold));
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
    }

    .stat-label {
      font-size: 0.7rem;
      color: var(--muted);
      text-transform: uppercase;
      letter-spacing: 2px;
      margin-top: 5px;
    }

    /* FOOTER */
    footer {
      text-align: center;
      padding: 30px;
      border-top: 1px solid var(--border);
      color: var(--muted);
      font-size: 0.78rem;
      position: relative;
      z-index: 1;
    }

    footer::before {
      content: '';
      position: absolute;
      top: 0; left: 50%; transform: translateX(-50%);
      width: 200px; height: 1px;
      background: linear-gradient(90deg, transparent, var(--gold), transparent);
    }

    footer a { color: var(--gold); text-decoration: none; }

    /* RESPONSIVE */
    @media (max-width: 640px) {
      .layout-with-ad { grid-template-columns: 1fr; }
      .ad-sidebar { display: none; }
      .hero-card { padding: 30px 20px; }
      .stats-row { gap: 28px; }
    }

    /* ANIMATIONS */
    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(24px); }
      to   { opacity: 1; transform: translateY(0); }
    }

    .section.active .hero-card { animation: fadeUp 0.4s ease both; }
    .section.active .grid .card:nth-child(1) { animation: fadeUp 0.4s ease both; }
    .section.active .grid .card:nth-child(2) { animation: fadeUp 0.4s 0.06s ease both; }
    .section.active .grid .card:nth-child(3) { animation: fadeUp 0.4s 0.12s ease both; }
    .section.active .grid .card:nth-child(4) { animation: fadeUp 0.4s 0.18s ease both; }
    .section.active .grid .card:nth-child(5) { animation: fadeUp 0.4s 0.22s ease both; }
    .section.active .grid .card:nth-child(6) { animation: fadeUp 0.4s 0.26s ease both; }
  </style>
</head>
<body>

<!-- HEADER -->
<header>
  <span class="crown">👑</span>
  <div class="channel-avatar">🎭</div>
  <h1>FACELESSEARNER</h1>
  <div class="header-line">
    <p>Editing Packs &nbsp;·&nbsp; Apps &nbsp;·&nbsp; Resources</p>
  </div>
  <div class="sub-badge">✦ Official YouTube Channel Hub ✦</div>
</header>

<!-- TOP AD BANNER -->
<div style="padding:0 20px; position:relative; z-index:1;">
  <div class="ad-banner">
    <div class="ad-label">Advertisement</div>
    <!-- Google AdSense code paste karein:
    <script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-XXXXXXXX" crossorigin="anonymous"></script>
    <ins class="adsbygoogle" style="display:block" data-ad-client="ca-pub-XXXXXXXX" data-ad-slot="XXXXXXXX" data-ad-format="auto" data-full-width-responsive="true"></ins>
    <script>(adsbygoogle = window.adsbygoogle || []).push({});</script>
    -->
    <div class="ad-banner-inner">⬛ Google AdSense Banner (728×90) — Approve ke baad yahan chalega 🟡</div>
  </div>
</div>

<!-- NAV -->
<nav>
  <a class="active" onclick="showSection('home',this)">✦ Home</a>
  <a onclick="showSection('packs',this)">🎨 Editing Packs</a>
  <a onclick="showSection('apps',this)">📱 Apps</a>
  <a onclick="showSection('links',this)">🔗 Links</a>
  <a onclick="showSection('contact',this)">📩 Contact</a>
</nav>

<!-- MAIN -->
<main>

  <!-- HOME -->
  <section id="home" class="section active">
    <div class="hero-card">
      <h2>FACELESSEARNER KI DUNIYA MEIN KHUSH AAMDEED</h2>
      <div class="divider"></div>
      <p>Yahan milenge meri best Editing Packs, top Apps aur tamam zaruri Links — bilkul free. Creator bano, Earn karo!</p>
      <a href="#" onclick="showSection('packs',document.querySelectorAll('nav a')[1]);return false;" class="btn btn-gold">Editing Packs Dekho →</a>
      <div class="stats-row">
        <div class="stat">
          <div class="stat-num">50+</div>
          <div class="stat-label">Free Packs</div>
        </div>
        <div class="stat">
          <div class="stat-num">10+</div>
          <div class="stat-label">Best Apps</div>
        </div>
        <div class="stat">
          <div class="stat-num">100%</div>
          <div class="stat-label">Free Content</div>
        </div>
      </div>
    </div>

    <div class="ad-banner">
      <div class="ad-label">Sponsored</div>
      <div class="ad-banner-inner">⬛ AdSense In-page Ad 🟡</div>
    </div>
