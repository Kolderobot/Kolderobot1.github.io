<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Gemchain — Where blockchain ideas get discovered</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@500;600;700&family=Manrope:wght@400;500;600;700;800&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
  :root{
    --deep:        #12131C;   /* base background, indigo-black, never pure black */
    --panel:       #1A1C2A;   /* card / panel surface */
    --panel-raised:#202233;   /* hover / raised surface */
    --hairline:    #2E3148;   /* borders */
    --text:        #EDEEF5;   /* primary text */
    --muted:       #9195B0;   /* secondary text */
    --faint:       #676B87;   /* tertiary text */

    --emerald:     #2FE6A0;
    --sapphire:    #5B8CFF;
    --amethyst:    #B983FF;
    --citrine:     #F5C453;

    --display: 'Space Grotesk', sans-serif;
    --body:    'Manrope', sans-serif;
    --mono:    'JetBrains Mono', monospace;

    --cut: 18px; /* facet-cut corner size, the page's signature notch */
  }

  *{ box-sizing:border-box; margin:0; padding:0; }
  html{ scroll-behavior:smooth; }

  body{
    background:
      radial-gradient(ellipse 900px 500px at 15% -10%, rgba(91,140,255,0.10), transparent 60%),
      radial-gradient(ellipse 800px 500px at 100% 10%, rgba(185,131,255,0.08), transparent 55%),
      var(--deep);
    color:var(--text);
    font-family:var(--body);
    line-height:1.6;
    -webkit-font-smoothing:antialiased;
  }

  a{ color:inherit; text-decoration:none; }
  ul{ list-style:none; }
  img,svg{ display:block; max-width:100%; }

  :focus-visible{
    outline:2px solid var(--citrine);
    outline-offset:3px;
    border-radius:2px;
  }

  .wrap{ max-width:1220px; margin:0 auto; padding:0 32px; }

  h1,h2,h3,h4{
    font-family:var(--display);
    font-weight:600;
    letter-spacing:-0.01em;
    color:var(--text);
  }

  .eyebrow{
    font-family:var(--mono);
    font-size:12px;
    letter-spacing:0.14em;
    text-transform:uppercase;
    color:var(--emerald);
    display:flex;
    align-items:center;
    gap:10px;
  }
  .eyebrow::before{
    content:"";
    width:16px; height:1px;
    background:var(--emerald);
  }

  /* ---------- facet-cut shape, the page's signature motif ---------- */
  .faceted{
    clip-path: polygon(
      var(--cut) 0, 100% 0, 100% calc(100% - var(--cut)),
      calc(100% - var(--cut)) 100%, 0 100%, 0 var(--cut)
    );
  }
  .faceted-sm{
    --cut: 10px;
  }

  /* ================= TOP BAR ================= */
  header.topbar{
    position:sticky; top:0; z-index:50;
    background:rgba(18,19,28,0.86);
    backdrop-filter: blur(14px);
    border-bottom:1px solid var(--hairline);
  }
  .topbar-inner{
    display:flex; align-items:center; gap:28px;
    padding:16px 32px;
  }
  .brand{ display:flex; align-items:center; gap:10px; flex-shrink:0; }
  .brand-mark{ width:30px; height:30px; }
  .brand-word{
    font-family:var(--display);
    font-weight:700;
    font-size:19px;
    letter-spacing:-0.01em;
  }
  .brand-word span{ color:var(--emerald); }

  .search-form{
    flex:1;
    max-width:460px;
    display:flex;
    align-items:center;
    background:var(--panel);
    border:1px solid var(--hairline);
    border-radius:9px;
    padding:0 6px 0 14px;
    transition:border-color .15s ease;
  }
  .search-form:focus-within{ border-color:var(--sapphire); }
  .search-form input{
    flex:1;
    background:none; border:none; outline:none;
    color:var(--text);
    font-family:var(--body);
    font-size:14px;
    padding:10px 8px 10px 0;
  }
  .search-form input::placeholder{ color:var(--faint); }
  .search-form button{
    background:var(--emerald);
    color:#0B2A20;
    border:none;
    border-radius:6px;
    font-family:var(--body);
    font-weight:700;
    font-size:13px;
    padding:8px 14px;
    cursor:pointer;
    transition:filter .15s ease;
  }
  .search-form button:hover{ filter:brightness(1.1); }

  nav.primary-nav{
    display:flex; align-items:center; gap:22px;
    margin-left:auto;
    flex-shrink:0;
  }
  nav.primary-nav a{
    font-size:14px; font-weight:600; color:var(--muted);
    transition:color .15s ease;
    white-space:nowrap;
  }
  nav.primary-nav a:hover{ color:var(--text); }

  .btn-list{
    background:var(--text);
    color:var(--deep);
    font-weight:700;
    font-size:14px;
    padding:9px 16px;
    border-radius:8px;
    white-space:nowrap;
    transition:transform .15s ease, background .15s ease;
  }
  .btn-list:hover{ background:var(--citrine); transform:translateY(-1px); }

  .nav-toggle{ display:none; }

  /* ================= HERO ================= */
  .hero{
    padding:88px 0 64px;
    border-bottom:1px solid var(--hairline);
  }
  .hero-inner{
    display:grid;
    grid-template-columns:1.15fr 0.85fr;
    gap:56px;
    align-items:center;
  }
  .hero h1{
    font-size:48px;
    line-height:1.08;
    margin:18px 0 20px;
  }
  .hero h1 em{
    font-style:normal;
    background:linear-gradient(100deg, var(--emerald), var(--sapphire) 60%, var(--amethyst));
    -webkit-background-clip:text;
    background-clip:text;
    color:transparent;
  }
  .hero p.lede{
    color:var(--muted);
    font-size:17px;
    max-width:490px;
    margin-bottom:32px;
  }
  .hero-ctas{ display:flex; gap:14px; margin-bottom:44px; flex-wrap:wrap; }
  .btn-primary{
    background:var(--emerald);
    color:#0B2A20;
    font-weight:700;
    font-size:15px;
    padding:13px 22px;
    transition:transform .15s ease, filter .15s ease;
  }
  .btn-primary:hover{ transform:translateY(-2px); filter:brightness(1.08); }
  .btn-secondary{
    background:transparent;
    border:1px solid var(--hairline);
    color:var(--text);
    font-weight:700;
    font-size:15px;
    padding:13px 22px;
    border-radius:9px;
    transition:border-color .15s ease, transform .15s ease;
  }
  .btn-secondary:hover{ border-color:var(--sapphire); transform:translateY(-2px); }

  .stat-strip{
    display:flex; gap:38px; flex-wrap:wrap;
  }
  .stat{ display:flex; flex-direction:column; gap:4px; }
  .stat .num{
    font-family:var(--mono);
    font-size:24px;
    color:var(--text);
  }
  .stat .label{ font-size:12.5px; color:var(--faint); }

  /* hero gem visual */
  .gem-stage{
    position:relative;
    display:flex; align-items:center; justify-content:center;
    aspect-ratio:1/1;
  }
  .gem-stage svg{ width:100%; max-width:340px; filter:drop-shadow(0 30px 60px rgba(91,140,255,0.18)); }
  .gem-stage .ring{
    position:absolute;
    inset:0;
    border:1px solid var(--hairline);
    border-radius:50%;
    animation:spin 40s linear infinite;
  }
  .gem-stage .ring::before{
    content:"";
    position:absolute;
    width:8px; height:8px;
    border-radius:50%;
    background:var(--citrine);
    top:-4px; left:50%;
    box-shadow:0 0 16px 2px var(--citrine);
  }
  @keyframes spin{ to{ transform:rotate(360deg); } }
  @media (prefers-reduced-motion: reduce){
    .gem-stage .ring{ animation:none; }
    html{ scroll-behavior:auto; }
  }

  /* ================= SECTION HEADERS ================= */
  section{ padding:80px 0; }
  .section-head{ max-width:620px; margin-bottom:44px; }
  .section-head h2{ font-size:32px; margin-top:14px; }
  .section-head p{ color:var(--muted); margin-top:12px; font-size:15.5px; }

  /* ================= DASHBOARD (5 directions, bento) ================= */
  .dashboard{ border-bottom:1px solid var(--hairline); }
  .bento{
    display:grid;
    grid-template-columns:repeat(6, 1fr);
    grid-auto-rows:minmax(180px, auto);
    gap:18px;
  }
  .card{
    background:var(--panel);
    border:1px solid var(--hairline);
    padding:28px;
    display:flex;
    flex-direction:column;
    transition:background .18s ease, transform .18s ease, border-color .18s ease;
  }
  .card:hover{
    background:var(--panel-raised);
    border-color:var(--sapphire);
    transform:translateY(-3px);
  }
  .card .icon{
    width:42px; height:42px;
    border-radius:9px;
    display:flex; align-items:center; justify-content:center;
    margin-bottom:20px;
  }
  .card h3{ font-size:19px; margin-bottom:8px; }
  .card p{ color:var(--muted); font-size:14px; flex:1; }
  .card .go{
    margin-top:18px;
    font-size:13px;
    font-weight:700;
    display:inline-flex;
    align-items:center;
    gap:6px;
  }
  .card .go svg{ width:14px; height:14px; transition:transform .15s ease; }
  .card:hover .go svg{ transform:translateX(3px); }

  /* card placement across the bento grid */
  .card--about   { grid-column:span 3; background:linear-gradient(160deg, rgba(185,131,255,0.10), var(--panel) 55%); }
  .card--about .icon{ background:rgba(185,131,255,0.16); }
  .card--about .go{ color:var(--amethyst); }

  .card--projects{ grid-column:span 3; }
  .card--projects .icon{ background:rgba(91,140,255,0.16); }
  .card--projects .go{ color:var(--sapphire); }

  .card--list    { grid-column:span 2; background:linear-gradient(160deg, rgba(47,230,160,0.10), var(--panel) 55%); }
  .card--list .icon{ background:rgba(47,230,160,0.16); }
  .card--list .go{ color:var(--emerald); }

  .card--invest  { grid-column:span 2; }
  .card--invest .icon{ background:rgba(245,196,83,0.16); }
  .card--invest .go{ color:var(--citrine); }

  .card--contact { grid-column:span 2; }
  .card--contact .icon{ background:rgba(237,238,245,0.10); }
  .card--contact .go{ color:var(--text); }

  .steps{ display:flex; gap:16px; margin-top:16px; flex-wrap:wrap; }
  .steps li{
    font-family:var(--mono);
    font-size:12px;
    color:var(--faint);
    display:flex;
    gap:6px;
  }
  .steps li b{ color:var(--emerald); }

  /* ================= FEATURED PROJECTS ================= */
  .projects-grid{
    display:grid;
    grid-template-columns:repeat(4, 1fr);
    gap:18px;
  }
  .p-card{
    background:var(--panel);
    border:1px solid var(--hairline);
    padding:22px;
    transition:transform .18s ease, border-color .18s ease;
  }
  .p-card:hover{ transform:translateY(-3px); border-color:var(--amethyst); }
  .p-logo{ width:44px; height:44px; margin-bottom:16px; }
  .p-card h4{ font-size:16px; margin-bottom:6px; }
  .p-card .tag{
    display:inline-block;
    font-family:var(--mono);
    font-size:11px;
    color:var(--muted);
    background:var(--panel-raised);
    border:1px solid var(--hairline);
    border-radius:5px;
    padding:2px 8px;
    margin-bottom:12px;
  }
  .p-card p{ color:var(--muted); font-size:13.5px; margin-bottom:16px; }
  .p-card .raise{
    display:flex; justify-content:space-between; align-items:center;
    font-family:var(--mono); font-size:12px;
    border-top:1px solid var(--hairline);
    padding-top:12px;
    color:var(--faint);
  }
  .p-card .raise b{ color:var(--emerald); font-weight:500; }

  /* ================= FOOTER ================= */
  footer{ padding:64px 0 32px; }
  .footer-top{
    display:grid;
    grid-template-columns:1.4fr repeat(3, 1fr);
    gap:40px;
    padding-bottom:44px;
    border-bottom:1px solid var(--hairline);
  }
  .footer-brand p{ color:var(--muted); font-size:14px; margin-top:14px; max-width:280px; }
  .footer-col h5{
    font-family:var(--mono);
    font-size:12px;
    letter-spacing:0.1em;
    text-transform:uppercase;
    color:var(--faint);
    margin-bottom:16px;
  }
  .footer-col a{
    display:block;
    color:var(--muted);
    font-size:14px;
    margin-bottom:11px;
    transition:color .15s ease;
  }
  .footer-col a:hover{ color:var(--emerald); }
  .footer-bottom{
    display:flex; justify-content:space-between; align-items:center;
    padding-top:26px;
    flex-wrap:wrap;
    gap:12px;
  }
  .footer-bottom p{ color:var(--faint); font-size:13px; }
  .socials{ display:flex; gap:14px; }
  .socials a{
    width:32px; height:32px;
    border:1px solid var(--hairline);
    border-radius:8px;
    display:flex; align-items:center; justify-content:center;
    color:var(--muted);
    transition:border-color .15s ease, color .15s ease;
  }
  .socials a:hover{ border-color:var(--sapphire); color:var(--text); }

  /* ================= RESPONSIVE ================= */
  @media (max-width:980px){
    .hero-inner{ grid-template-columns:1fr; }
    .gem-stage{ order:-1; max-width:260px; margin:0 auto; }
    .bento{ grid-template-columns:repeat(2, 1fr); }
    .card--about,.card--projects{ grid-column:span 2; }
    .card--list,.card--invest,.card--contact{ grid-column:span 1; }
    .projects-grid{ grid-template-columns:repeat(2, 1fr); }
    .footer-top{ grid-template-columns:1fr 1fr; }
  }

  @media (max-width:760px){
    .wrap{ padding:0 20px; }
    .topbar-inner{ flex-wrap:wrap; padding:14px 20px; }
    .search-form{ order:3; max-width:100%; width:100%; }
    nav.primary-nav{ display:none; }
    .hero{ padding:56px 0 44px; }
    .hero h1{ font-size:33px; }
    section{ padding:56px 0; }
    .bento{ grid-template-columns:1fr; }
    .card--about,.card--projects,.card--list,.card--invest,.card--contact{ grid-column:span 1; }
    .projects-grid{ grid-template-columns:1fr; }
    .footer-top{ grid-template-columns:1fr; gap:32px; }
  }
</style>
</head>
<body>

<!-- ================= TOP BAR ================= -->
<header class="topbar">
  <div class="topbar-inner">
    <a href="#top" class="brand">
      <svg class="brand-mark" viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
        <polygon points="50,8 30,26 70,26" fill="#B983FF"/>
        <polygon points="30,26 50,8 15,40" fill="#5B8CFF"/>
        <polygon points="70,26 50,8 85,40" fill="#2FE6A0"/>
        <polygon points="30,26 70,26 62,50 38,50" fill="#F5C453"/>
        <polygon points="15,40 30,26 38,50 20,62" fill="#4A73D6"/>
        <polygon points="85,40 70,26 62,50 80,62" fill="#27C488"/>
        <polygon points="20,62 38,50 50,88" fill="#9A6BDE"/>
        <polygon points="80,62 62,50 50,88" fill="#7F5BC4"/>
      </svg>
      <span class="brand-word">Gem<span>chain</span></span>
    </a>

    <form class="search-form" role="search" onsubmit="return false;">
      <input type="search" placeholder="Search projects, categories, or teams" aria-label="Search projects">
      <button type="submit">Search</button>
    </form>

    <nav class="primary-nav" aria-label="Primary">
      <a href="#about">About Us</a>
      <a href="#projects">Project List</a>
      <a href="#invest">Investor Hub</a>
      <a href="#contact">Contact / Support</a>
    </nav>
    <a href="#list" class="btn-list">List a Project</a>
  </div>
</header>

<!-- ================= HERO ================= -->
<div id="top" class="hero">
  <div class="wrap hero-inner">
    <div>
      <p class="eyebrow">Blockchain launch &amp; discovery platform</p>
      <h1>Every great chain starts as <em>a rough stone.</em></h1>
      <p class="lede">Gemchain is where blockchain startups pitch their projects and where investors and early users come to find the next one worth backing. One clear, verifiable listing at a time.</p>
      <div class="hero-ctas">
        <a href="#projects" class="btn-primary faceted">Browse Projects</a>
        <a href="#list" class="btn-secondary">List Your Project</a>
      </div>
      <div class="stat-strip">
        <div class="stat"><span class="num">612</span><span class="label">Projects listed</span></div>
        <div class="stat"><span class="num">48</span><span class="label">Countries represented</span></div>
        <div class="stat"><span class="num">3.2 days</span><span class="label">Avg. time to first investor reply</span></div>
      </div>
    </div>

    <div class="gem-stage">
      <div class="ring"></div>
      <svg viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
        <polygon points="50,8 30,26 70,26" fill="#B983FF"/>
        <polygon points="30,26 50,8 15,40" fill="#5B8CFF"/>
        <polygon points="70,26 50,8 85,40" fill="#2FE6A0"/>
        <polygon points="30,26 70,26 62,50 38,50" fill="#F5C453"/>
        <polygon points="15,40 30,26 38,50 20,62" fill="#4A73D6"/>
        <polygon points="85,40 70,26 62,50 80,62" fill="#27C488"/>
        <polygon points="20,62 38,50 50,88" fill="#9A6BDE"/>
        <polygon points="80,62 62,50 50,88" fill="#7F5BC4"/>
      </svg>
    </div>
  </div>
</div>

<!-- ================= DASHBOARD: five directions ================= -->
<section class="dashboard">
  <div class="wrap">
    <div class="section-head">
      <p class="eyebrow">Find your way in</p>
      <h2>One dashboard, five directions</h2>
      <p>Whether you're evaluating a project, backing one, or bringing your own to Gemchain, everything starts here.</p>
    </div>

    <div class="bento">

      <div class="card card--about faceted" id="about">
        <div class="icon">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none"><path d="M12 2 3 6.5v6C3 17.5 6.9 21.5 12 23c5.1-1.5 9-5.5 9-10.5v-6L12 2Z" stroke="#B983FF" stroke-width="1.6" stroke-linejoin="round"/></svg>
        </div>
        <h3>About Us</h3>
        <p>Gemchain exists to close the gap between blockchain builders and the people ready to fund or use what they're building. We review every listing for basic transparency, which include team identity, roadmap, and token structure before it goes live, so browsing here means browsing with a baseline of trust.</p>
        <span class="go">Read our story <svg viewBox="0 0 24 24" fill="none"><path d="M5 12h14m-6-6 6 6-6 6" stroke="currentColor" stroke-width="2" stroke-linecap="round"/></svg></span>
      </div>

      <div class="card card--projects faceted" id="projects">
        <div class="icon">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none"><rect x="3" y="3" width="8" height="8" rx="1.5" stroke="#5B8CFF" stroke-width="1.6"/><rect x="13" y="3" width="8" height="8" rx="1.5" stroke="#5B8CFF" stroke-width="1.6"/><rect x="3" y="13" width="8" height="8" rx="1.5" stroke="#5B8CFF" stroke-width="1.6"/><rect x="13" y="13" width="8" height="8" rx="1.5" stroke="#5B8CFF" stroke-width="1.6"/></svg>
        </div>
        <h3>Project List</h3>
        <p>Filter by chain, sector, and funding stage across every active listing from DeFi rails to RWA tokenization. Each entry links to the team's docs, audit status, and current raise, so you can go from browsing to due diligence in one click.</p>
        <span class="go">Explore all projects <svg viewBox="0 0 24 24" fill="none"><path d="M5 12h14m-6-6 6 6-6 6" stroke="currentColor" stroke-width="2" stroke-linecap="round"/></svg></span>
      </div>

      <div class="card card--list faceted" id="list">
        <div class="icon">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none"><path d="M12 5v14M5 12h14" stroke="#2FE6A0" stroke-width="1.8" stroke-linecap="round"/></svg>
        </div>
        <h3>List Your Project on Gemchain</h3>
        <p>Put your project in front of investors and early users actively looking for one to join.</p>
        <ul class="steps">
          <li><b>01</b> Submit</li>
          <li><b>02</b> Review</li>
          <li><b>03</b> Go live</li>
        </ul>
        <span class="go">Start your listing <svg viewBox="0 0 24 24" fill="none"><path d="M5 12h14m-6-6 6 6-6 6" stroke="currentColor" stroke-width="2" stroke-linecap="round"/></svg></span>
      </div>

      <div class="card card--invest faceted" id="invest">
        <div class="icon">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none"><path d="M3 17 9 11l4 4 8-8" stroke="#F5C453" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"/></svg>
        </div>
        <h3>Investor Hub</h3>
        <p>Save projects, set alerts by sector or stage, and reach founders directly through one inbox.</p>
        <span class="go">Open investor tools <svg viewBox="0 0 24 24" fill="none"><path d="M5 12h14m-6-6 6 6-6 6" stroke="currentColor" stroke-width="2" stroke-linecap="round"/></svg></span>
      </div>

      <div class="card card--contact faceted" id="contact">
        <div class="icon">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none"><path d="M4 5h16v11H7l-3 3V5Z" stroke="#EDEEF5" stroke-width="1.6" stroke-linejoin="round"/></svg>
        </div>
        <h3>Contact Us / Support</h3>
        <p>Question about a listing, a payment, or your account? Our support desk replies within one business day.</p>
        <span class="go">Get help <svg viewBox="0 0 24 24" fill="none"><path d="M5 12h14m-6-6 6 6-6 6" stroke="currentColor" stroke-width="2" stroke-linecap="round"/></svg></span>
      </div>

    </div>
  </div>
</section>

<!-- ================= FEATURED PROJECTS ================= -->
<section class="featured">
  <div class="wrap">
    <div class="section-head">
      <p class="eyebrow">Currently raising</p>
      <h2>Featured on Gemchain</h2>
      <p>A snapshot of projects taking pitches to investors and early users this month.</p>
    </div>

    <div class="projects-grid">

      <div class="p-card faceted-sm faceted">
        <svg class="p-logo" viewBox="0 0 100 100"><polygon points="50,10 90,35 75,85 25,85 10,35" fill="#5B8CFF" opacity="0.9"/><polygon points="50,10 50,55 10,35" fill="#4A73D6"/><polygon points="50,10 50,55 90,35" fill="#7BA3FF"/></svg>
        <span class="tag">Layer-2 scaling</span>
        <h4>Nebula Ledger</h4>
        <p>Rollup network cutting settlement costs for high-frequency trading apps.</p>
        <div class="raise"><span>Raising</span><b>Seed · $2.4M</b></div>
      </div>

      <div class="p-card faceted-sm faceted">
        <svg class="p-logo" viewBox="0 0 100 100"><circle cx="50" cy="50" r="42" fill="#27C488" opacity="0.9"/><polygon points="50,15 78,50 50,85 22,50" fill="#2FE6A0"/></svg>
        <span class="tag">Real-world assets</span>
        <h4>TerraVault</h4>
        <p>Tokenizes commercial property titles for fractional, on-chain ownership.</p>
        <div class="raise"><span>Raising</span><b>Series A · $6.1M</b></div>
      </div>

      <div class="p-card faceted-sm faceted">
        <svg class="p-logo" viewBox="0 0 100 100"><rect x="15" y="15" width="70" height="70" rx="14" fill="#9A6BDE" opacity="0.9"/><polygon points="50,30 68,50 50,70 32,50" fill="#D9BFFF"/></svg>
        <span class="tag">DePIN</span>
        <h4>PulseNet</h4>
        <p>Rewards households for renting out spare bandwidth to a mesh network.</p>
        <div class="raise"><span>Raising</span><b>Seed · $1.1M</b></div>
      </div>

      <div class="p-card faceted-sm faceted">
        <svg class="p-logo" viewBox="0 0 100 100"><polygon points="50,12 88,50 50,88 12,50" fill="#F5C453" opacity="0.9"/><circle cx="50" cy="50" r="18" fill="#FFE2A0"/></svg>
        <span class="tag">Payments</span>
        <h4>Kavara Pay</h4>
        <p>Settles cross-border remittances in under six seconds, stablecoin-backed.</p>
        <div class="raise"><span>Raising</span><b>Pre-seed · $650K</b></div>
      </div>

    </div>
  </div>
</section>

<!-- ================= FOOTER ================= -->
<footer>
  <div class="wrap">
    <div class="footer-top">
      <div class="footer-brand">
        <a href="#top" class="brand">
          <svg class="brand-mark" viewBox="0 0 100 100"><polygon points="50,8 30,26 70,26" fill="#B983FF"/><polygon points="30,26 50,8 15,40" fill="#5B8CFF"/><polygon points="70,26 50,8 85,40" fill="#2FE6A0"/><polygon points="30,26 70,26 62,50 38,50" fill="#F5C453"/><polygon points="15,40 30,26 38,50 20,62" fill="#4A73D6"/><polygon points="85,40 70,26 62,50 80,62" fill="#27C488"/><polygon points="20,62 38,50 50,88" fill="#9A6BDE"/><polygon points="80,62 62,50 50,88" fill="#7F5BC4"/></svg>
          <span class="brand-word">Gem<span>chain</span></span>
        </a>
        <p>A pitch and discovery platform for blockchain startups, investors, and the people who'll use what gets built.</p>
      </div>

      <div class="footer-col">
        <h5>Platform</h5>
        <a href="#projects">Project List</a>
        <a href="#list">List Your Project</a>
        <a href="#invest">Investor Hub</a>
      </div>

      <div class="footer-col">
        <h5>Company</h5>
        <a href="#about">About Us</a>
        <a href="#contact">Contact / Support</a>
        <a href="#">Careers</a>
      </div>

      <div class="footer-col">
        <h5>Legal</h5>
        <a href="#">Terms of Use</a>
        <a href="#">Privacy Policy</a>
        <a href="#">Listing Standards</a>
      </div>
    </div>

    <div class="footer-bottom">
      <p>© 2026 Gemchain. All projects are listed by their teams and reviewed for basic transparency, not endorsed as investments.</p>
      <div class="socials">
        <a href="#" aria-label="X / Twitter"><svg width="15" height="15" viewBox="0 0 24 24" fill="none"><path d="M4 4l16 16M20 4 4 20" stroke="currentColor" stroke-width="1.8"/></svg></a>
        <a href="#" aria-label="Discord"><svg width="15" height="15" viewBox="0 0 24 24" fill="none"><circle cx="12" cy="12" r="9" stroke="currentColor" stroke-width="1.8"/></svg></a>
        <a href="#" aria-label="GitHub"><svg width="15" height="15" viewBox="0 0 24 24" fill="none"><rect x="4" y="4" width="16" height="16" rx="3" stroke="currentColor" stroke-width="1.8"/></svg></a>
      </div>
    </div>
  </div>
</footer>

</body>
</html>
