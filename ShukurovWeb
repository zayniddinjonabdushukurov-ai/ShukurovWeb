
<!DOCTYPE html>
<html lang="uz">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#050b08">
<meta name="description" content="Shukurov Web — zamonaviy web dasturlash, kreativ dizayn va raqamli loyihalar portfoliom.">
<meta name="author" content="Shukurov Web">
<title>Shukurov Web | Portfolio</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">

<style>
:root {
  --bg:#07100c;
  --card:#101c14;
  --green:#36e58c;
  --white:#f4fff7;
  --muted:#91a497;
  --border:#244332;
}

* {
  margin:0;
  padding:0;
  box-sizing:border-box;
}

html { scroll-behavior:smooth; }

body {
  background:var(--bg);
  color:var(--white);
  font-family:Inter,sans-serif;
  overflow-x:hidden;
}

a { text-decoration:none; color:inherit; }

.header {
  height:80px;
  padding:0 9%;
  display:flex;
  justify-content:space-between;
  align-items:center;
  background:#07100ceF;
  border-bottom:1px solid var(--border);
  position:sticky;
  top:0;
  z-index:100;
  backdrop-filter:blur(15px);
}

.logo {
  font-size:21px;
  font-weight:900;
  letter-spacing:-1px;
}

.logo span { color:var(--green); }

nav {
  display:flex;
  align-items:center;
  gap:28px;
}

nav a {
  color:var(--muted);
  font-size:12px;
  transition:.3s;
}

nav a:hover { color:var(--green); }

.menu {
  display:none;
  color:var(--green);
  background:none;
  border:0;
  font-size:28px;
  cursor:pointer;
}

.hero {
  min-height:650px;
  padding:90px 10%;
  display:grid;
  grid-template-columns:1.2fr .8fr;
  align-items:center;
  gap:40px;
  background:radial-gradient(ellipse at 80% 45%,#174a2c55,transparent 45%);
}

.badge {
  display:inline-block;
  color:var(--green);
  border:1px solid var(--border);
  background:#102319;
  padding:10px 16px;
  border-radius:30px;
  font-size:10px;
  letter-spacing:2px;
}

.hero h1 {
  font-size:clamp(55px,8vw,100px);
  line-height:.98;
  letter-spacing:-6px;
  margin:30px 0;
  font-weight:900;
}

.hero h1 span { color:var(--green); }

.hero h2 {
  font-size:22px;
  color:#c2d4c7;
  margin-bottom:18px;
}

#typing { color:var(--green); }

.description {
  color:var(--muted);
  font-size:14px;
  line-height:2;
  max-width:490px;
}

.buttons {
  display:flex;
  gap:14px;
  margin-top:30px;
  flex-wrap:wrap;
}

.btn {
  padding:14px 23px;
  border-radius:6px;
  font-size:12px;
  font-weight:700;
  transition:.3s;
}

.green {
  background:var(--green);
  color:#07100c;
}

.green:hover {
  transform:translateY(-4px);
  box-shadow:0 10px 30px #36e58c40;
}

.outline {
  border:1px solid var(--border);
}

.outline:hover {
  border-color:var(--green);
  color:var(--green);
}

.socials {
  display:flex;
  gap:25px;
  margin-top:40px;
}

.socials a {
  color:var(--muted);
  font-size:11px;
}

.profile {
  background:linear-gradient(145deg,#162c1e,#0b150e);
  border:1px solid #36e58c40;
  border-radius:15px;
  padding:35px 25px;
  text-align:center;
  box-shadow:0 20px 80px #0008;
  animation:float 4s ease-in-out infinite;
}

.avatar {
  width:135px;
  height:135px;
  margin:10px auto 25px;
  border-radius:50%;
  border:2px solid var(--green);
  display:grid;
  place-items:center;
  background:#1d402b;
  color:var(--green);
  font-size:45px;
  font-weight:900;
  box-shadow:0 0 35px #36e58c30;
}

.profile h3 { font-size:22px; }

.profile p {
  color:var(--muted);
  font-size:12px;
  margin-top:8px;
}

.profile hr {
  border:0;
  border-top:1px solid var(--border);
  margin:25px 0;
}

.profile-info {
  display:flex;
  justify-content:space-around;
  font-size:10px;
  color:var(--green);
}

.section {
  padding:100px 10%;
  border-top:1px solid #24433280;
}

.label {
  color:var(--green);
  font-size:11px;
  letter-spacing:3px;
}

.section h2 {
  font-size:clamp(30px,5vw,48px);
  margin:17px 0 35px;
  letter-spacing:-2px;
}

.section h2 span { color:var(--green); }

.about {
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:50px;
}

.about h3 {
  font-size:29px;
  line-height:1.5;
}

.about p {
  color:var(--muted);
  font-size:14px;
  line-height:2;
  margin-bottom:18px;
}

.skills,.projects {
  display:grid;
  grid-template-columns:repeat(2,1fr);
  gap:18px;
}

.skill,.project {
  background:var(--card);
  border:1px solid var(--border);
  border-radius:10px;
  padding:25px;
  transition:.3s;
}

.skill:hover,.project:hover {
  transform:translateY(-6px);
  border-color:var(--green);
}

.skill h3 { margin-bottom:8px; }

.skill p,.project p {
  color:var(--muted);
  font-size:12px;
  line-height:1.8;
}

.skill span {
  display:block;
  color:var(--green);
  font-size:10px;
  margin-top:15px;
}

.project-icon {
  font-size:32px;
  margin-bottom:18px;
}

.project h3 { margin-bottom:10px; }

.project-tag {
  display:inline-block;
  background:#1b3826;
  color:var(--green);
  padding:6px 10px;
  font-size:10px;
  border-radius:4px;
  margin-top:17px;
}

.contact {
  text-align:center;
  background:radial-gradient(ellipse at center,#174a2c44,transparent 70%);
}

.contact p {
  color:var(--muted);
  line-height:2;
  margin-bottom:25px;
}

.contact .buttons { justify-content:center; }

footer {
  padding:30px 10%;
  border-top:1px solid var(--border);
  display:flex;
  justify-content:space-between;
  gap:15px;
  color:var(--muted);
  font-size:11px;
}

.reveal {
  opacity:0;
  transform:translateY(25px);
  transition:.8s;
}

.reveal.show {
  opacity:1;
  transform:translateY(0);
}

@keyframes float {
  0%,100% { transform:translateY(0); }
  50% { transform:translateY(-12px); }
}

@media(max-width:750px) {
  .header { padding:0 6%; }

  .menu { display:block; }

  nav {
    display:none;
    position:absolute;
    top:80px;
    left:0;
    width:100%;
    background:#0c1910;
    padding:25px;
    flex-direction:column;
    align-items:flex-start;
  }

  nav.active { display:flex; }

  .hero {
    grid-template-columns:1fr;
    text-align:center;
    padding:75px 7%;
  }

  .hero h1 { letter-spacing:-4px; }

  .description { margin:auto; }

  .buttons,.socials { justify-content:center; }

  .profile { max-width:350px; width:100%; margin:auto; }

  .section { padding:75px 7%; }

  .about { grid-template-columns:1fr; }

  .skills,.projects { grid-template-columns:1fr; }

  footer {
    flex-direction:column;
    text-align:center;
  }
}

/* ===== PREMIUM MOTION UPGRADE ===== */
:root {
  --green:#42f5a1;
  --green-soft:#a1ffd0;
  --card:#0d1b13;
  --border:rgba(90,235,153,.22);
}
body {
  background:
    radial-gradient(circle at 12% 12%, rgba(31,116,68,.16), transparent 28rem),
    radial-gradient(circle at 90% 55%, rgba(34,120,72,.12), transparent 30rem),
    #050b08;
}
body::before {
  content:"";
  position:fixed; inset:0; pointer-events:none; z-index:-1;
  opacity:.16;
  background-image:linear-gradient(rgba(130,255,180,.06) 1px,transparent 1px),
                   linear-gradient(90deg,rgba(130,255,180,.06) 1px,transparent 1px);
  background-size:54px 54px;
  mask-image:linear-gradient(to bottom,black,transparent 85%);
}
.header {
  background:rgba(5,11,8,.78);
  border-bottom-color:rgba(90,235,153,.16);
  box-shadow:0 8px 35px rgba(0,0,0,.12);
}
.logo { letter-spacing:-1.2px; }
.logo span { text-shadow:0 0 22px rgba(66,245,161,.5); }
nav a { position:relative; padding:10px 0; }
nav a::after {
  content:""; position:absolute; left:0; bottom:2px; width:0; height:2px;
  background:var(--green); transition:width .28s ease;
}
nav a:hover::after { width:100%; }
.hero {
  min-height: min(820px, calc(100vh - 80px));
  position:relative; overflow:hidden;
  background:
    radial-gradient(ellipse at 78% 48%,rgba(33,160,86,.20),transparent 38%),
    radial-gradient(ellipse at 18% 90%,rgba(26,99,58,.14),transparent 35%);
}
.hero-content { position:relative; z-index:2; }
.hero h1 {
  font-size:clamp(58px,9vw,112px);
  line-height:.94;
  text-shadow:0 12px 50px rgba(0,0,0,.35);
}
.hero h1 span { text-shadow:0 0 34px rgba(66,245,161,.22); }
.hero h2 { min-height:34px; }
#typing::after {
  content:""; display:inline-block; width:2px; height:1em; margin-left:5px;
  vertical-align:-2px; background:var(--green); animation:blink .8s steps(2) infinite;
}
@keyframes blink { 50% { opacity:0; } }
.badge { box-shadow:0 0 25px rgba(66,245,161,.08); }
.profile {
  position:relative; overflow:hidden;
  background:linear-gradient(145deg,rgba(24,55,36,.94),rgba(7,17,11,.96));
  border-color:rgba(66,245,161,.35);
  box-shadow:0 25px 90px rgba(0,0,0,.48), inset 0 1px rgba(255,255,255,.05);
}
.profile::before {
  content:""; position:absolute; width:230px; height:230px; border-radius:50%;
  background:rgba(66,245,161,.12); filter:blur(55px); top:-120px; right:-90px;
}
.avatar {
  position:relative;
  background:linear-gradient(145deg,#214c32,#0b1b11);
  box-shadow:0 0 0 9px rgba(66,245,161,.06),0 0 45px rgba(66,245,161,.25);
}
.section { position:relative; }
.section h2 { line-height:1.15; }
.skill,.project {
  position:relative; overflow:hidden;
  background:linear-gradient(145deg,rgba(17,34,23,.96),rgba(9,19,13,.96));
  border-color:rgba(90,235,153,.16);
  box-shadow:0 12px 35px rgba(0,0,0,.12);
}
.skill::before,.project::before {
  content:""; position:absolute; inset:0 auto 0 0; width:2px;
  background:linear-gradient(transparent,var(--green),transparent);
  opacity:0; transition:opacity .3s;
}
.skill:hover::before,.project:hover::before { opacity:1; }
.skill:hover,.project:hover {
  transform:translateY(-8px);
  border-color:rgba(66,245,161,.55);
  box-shadow:0 18px 45px rgba(0,0,0,.28),0 0 28px rgba(66,245,161,.06);
}
.btn { position:relative; overflow:hidden; }
.btn::after {
  content:""; position:absolute; top:-80%; left:-35%; width:25%; height:260%;
  background:rgba(255,255,255,.22); transform:rotate(25deg);
  transition:left .55s ease;
}
.btn:hover::after { left:120%; }
.green { box-shadow:0 8px 25px rgba(66,245,161,.13); }
.contact {
  background:radial-gradient(ellipse at center,rgba(23,115,62,.20),transparent 68%);
}
footer { background:rgba(3,8,5,.45); }
.reveal { transition:opacity .85s ease,transform .85s cubic-bezier(.2,.7,.2,1); }
.reveal.show { opacity:1; transform:translateY(0); }
@media (prefers-reduced-motion:reduce) {
  *,*::before,*::after { animation-duration:.01ms !important; transition-duration:.01ms !important; scroll-behavior:auto !important; }
}
@media(max-width:750px) {
  .hero { min-height:auto; }
  .hero h1 { font-size:clamp(52px,15vw,82px); }
  .profile { animation:none; }
}


.back-top {
  position:fixed; right:22px; bottom:22px; z-index:90;
  width:46px; height:46px; border-radius:50%;
  border:1px solid rgba(66,245,161,.45);
  background:rgba(9,25,15,.88); color:var(--green);
  font-size:22px; cursor:pointer; opacity:0; visibility:hidden;
  transform:translateY(12px); transition:.3s;
  backdrop-filter:blur(12px);
}
.back-top.visible { opacity:1; visibility:visible; transform:translateY(0); }
.back-top:hover { background:var(--green); color:#061009; box-shadow:0 0 25px rgba(66,245,161,.28); }


/* ===== ANIMATED GLASS MENU + LIGHT / NIGHT MODE ===== */
.header { position:sticky; }
.menu {
  width:46px; height:46px; display:none; flex-direction:column;
  align-items:center; justify-content:center; gap:6px;
  border:1px solid rgba(66,245,161,.22); border-radius:14px;
  background:rgba(17,38,25,.56); backdrop-filter:blur(14px);
  -webkit-backdrop-filter:blur(14px);
  transition:background .35s ease,border-color .35s ease,transform .35s ease;
}
.menu:hover { background:rgba(66,245,161,.12); border-color:var(--green); }
.menu span {
  display:block; width:19px; height:2px; border-radius:5px;
  background:var(--green);
  transition:transform .42s cubic-bezier(.2,.8,.2,1),opacity .25s ease,width .3s ease;
}
.menu span:nth-child(2) { width:14px; margin-left:5px; }
.menu[aria-expanded="true"] span:nth-child(1) { transform:translateY(8px) rotate(45deg); }
.menu[aria-expanded="true"] span:nth-child(2) { opacity:0; transform:translateX(8px); }
.menu[aria-expanded="true"] span:nth-child(3) { transform:translateY(-8px) rotate(-45deg); }

.menu-theme { display:flex; flex-direction:column; gap:13px; padding-top:21px; margin-top:8px; border-top:1px solid rgba(120,220,160,.18); }
.menu-theme-title { color:var(--muted); font-size:11px; letter-spacing:2px; text-transform:uppercase; }
.theme-switch { display:flex; gap:10px; flex-wrap:wrap; }
.theme-btn {
  flex:1; min-width:120px; padding:13px 15px; border-radius:13px;
  color:var(--white); font:600 12px Inter,sans-serif;
  border:1px solid rgba(120,220,160,.2);
  background:rgba(255,255,255,.045); cursor:pointer;
  transition:transform .28s ease,background .28s ease,border-color .28s ease,box-shadow .28s ease;
}
.theme-btn:hover { transform:translateY(-2px); border-color:var(--green); }
.theme-btn.active {
  color:var(--green); background:rgba(66,245,161,.12);
  border-color:rgba(66,245,161,.55); box-shadow:0 0 22px rgba(66,245,161,.09);
}

/* Smooth light theme */
html[data-theme="light"] {
  --bg:#eef7f0; --card:#ffffff; --green:#087c45; --green-soft:#075f37;
  --white:#10251a; --muted:#587064; --border:rgba(8,124,69,.22);
  color-scheme:light;
}
html[data-theme="light"] body {
  background:
    radial-gradient(circle at 12% 12%,rgba(65,175,108,.16),transparent 28rem),
    radial-gradient(circle at 90% 55%,rgba(65,175,108,.12),transparent 30rem),
    #eef7f0;
  color:var(--white);
}
html[data-theme="light"] body::before { opacity:.08; }
html[data-theme="light"] .header { background:rgba(245,252,247,.82); }
html[data-theme="light"] .hero {
  background:radial-gradient(ellipse at 78% 48%,rgba(65,175,108,.18),transparent 38%);
}
html[data-theme="light"] .profile,
html[data-theme="light"] .skill,
html[data-theme="light"] .project {
  background:linear-gradient(145deg,rgba(255,255,255,.96),rgba(235,247,239,.96));
  box-shadow:0 15px 45px rgba(24,75,43,.09);
}
html[data-theme="light"] .profile h3,
html[data-theme="light"] .skill h3,
html[data-theme="light"] .project h3,
html[data-theme="light"] .about h3 { color:#10251a; }
html[data-theme="light"] .hero h2 { color:#345344; }
html[data-theme="light"] .badge { background:rgba(255,255,255,.72); }
html[data-theme="light"] .outline { border-color:rgba(8,124,69,.3); }
html[data-theme="light"] .contact { background:radial-gradient(ellipse at center,rgba(65,175,108,.16),transparent 68%); }
html[data-theme="light"] footer { background:rgba(255,255,255,.45); }
html[data-theme="light"] .menu { background:rgba(255,255,255,.72); }
html[data-theme="light"] .menu-theme { border-top-color:rgba(8,124,69,.16); }
html[data-theme="light"] .theme-btn { color:#183b28; background:rgba(255,255,255,.72); }
html[data-theme="light"] .theme-btn.active { color:#087c45; background:rgba(8,124,69,.09); }

@media(max-width:750px) {
  .menu { display:flex; }
  nav#nav {
    display:flex; position:absolute; top:calc(100% + 10px); left:5%; right:5%;
    width:90%; max-height:0; overflow:hidden; visibility:hidden;
    opacity:0; transform:translateY(-14px) scale(.985);
    transform-origin:top center;
    padding:0 22px; gap:0; flex-direction:column; align-items:stretch;
    border:1px solid rgba(110,235,160,0);
    border-radius:22px;
    background:rgba(8,22,14,.78);
    backdrop-filter:blur(24px) saturate(155%);
    -webkit-backdrop-filter:blur(24px) saturate(155%);
    box-shadow:0 22px 70px rgba(0,0,0,.35),inset 0 1px rgba(255,255,255,.07);
    transition:max-height .58s cubic-bezier(.2,.8,.2,1),
      opacity .32s ease,transform .48s cubic-bezier(.2,.8,.2,1),
      padding .4s ease,border-color .35s ease,visibility .58s;
  }
  nav#nav.active {
    max-height:560px; visibility:visible; opacity:1;
    transform:translateY(0) scale(1);
    padding:17px 22px 23px;
    border-color:rgba(110,235,160,.25);
  }
  nav#nav a {
    display:flex; align-items:center; min-height:52px; padding:0 5px;
    color:var(--white); font-size:13px; letter-spacing:.2px;
    border-bottom:1px solid rgba(130,220,160,.10);
    opacity:0; transform:translateY(8px);
    transition:opacity .3s ease,transform .38s ease,color .25s ease;
  }
  nav#nav.active a { opacity:1; transform:translateY(0); }
  nav#nav.active a:nth-child(1) { transition-delay:.06s; }
  nav#nav.active a:nth-child(2) { transition-delay:.10s; }
  nav#nav.active a:nth-child(3) { transition-delay:.14s; }
  nav#nav.active a:nth-child(4) { transition-delay:.18s; }
  nav#nav.active a:nth-child(5) { transition-delay:.22s; }
  nav#nav a::after { display:none; }
  nav#nav a:hover { color:var(--green); padding-left:11px; }
  .menu-theme { opacity:0; transform:translateY(10px); transition:opacity .35s ease .18s,transform .4s ease .18s; }
  nav#nav.active .menu-theme { opacity:1; transform:translateY(0); }
  html[data-theme="light"] nav#nav {
    background:rgba(246,253,248,.84);
    box-shadow:0 22px 70px rgba(24,75,43,.16),inset 0 1px rgba(255,255,255,.8);
  }
  html[data-theme="light"] nav#nav a { color:#183b28; border-bottom-color:rgba(8,124,69,.10); }
}
@media(min-width:751px) {
  .menu-theme { display:none; }
}


/* ===== SHUKUROVWEB IDENTITY + PROJECT LINKS ===== */
.logo {
  display:inline-flex; align-items:center; gap:9px;
  font-size:20px; font-weight:850; letter-spacing:-.8px;
  text-transform:none;
}
.logo span:not(.brand-mark) { color:var(--green); }
.brand-mark {
  display:inline-grid; place-items:center; width:31px; height:31px;
  border-radius:10px; color:#061009; font-size:22px; font-weight:950;
  font-style:italic; line-height:1;
  background:linear-gradient(145deg,#a6ffd0,#36e58c 58%,#087c45);
  box-shadow:0 0 20px rgba(66,245,161,.24);
  clip-path:polygon(12% 0,100% 0,88% 100%,0 100%);
}
.brand-heading {
  font-size:clamp(48px,7vw,88px) !important;
  letter-spacing:-4px !important;
  line-height:1.02 !important;
  overflow-wrap:anywhere;
}
.brand-heading span { color:var(--green); }
.logo-avatar {
  display:grid; place-items:center;
}
.logo-avatar svg {
  width:100%; height:100%; padding:22px;
  filter:drop-shadow(0 0 15px rgba(66,245,161,.35));
}
.project-link {
  display:inline-flex; align-items:center; justify-content:center;
  margin-top:20px; padding:10px 14px; border-radius:999px;
  border:1px solid rgba(66,245,161,.45);
  color:var(--green); font-size:11px; font-weight:750;
  transition:background .28s ease,color .28s ease,transform .28s ease,box-shadow .28s ease;
}
.project-link:hover {
  background:var(--green); color:#061009; transform:translateY(-2px);
  box-shadow:0 8px 24px rgba(66,245,161,.18);
}
html[data-theme="light"] .project-link { color:#087c45; border-color:rgba(8,124,69,.38); }
html[data-theme="light"] .project-link:hover { background:#087c45; color:white; }
@media(max-width:750px) {
  .logo { font-size:18px; }
  .brand-heading { letter-spacing:-2.5px !important; }
  .brand-mark { width:28px; height:28px; }
}

</style>
</head>

<body>

<header class="header">
  <a href="#home" class="logo"><span class="brand-mark" aria-hidden="true">S</span>Shukurov<span>Web</span></a>

  <button class="menu" id="menu" aria-label="Menyuni ochish" aria-expanded="false">
      <span></span><span></span><span></span>
    </button>

  <nav id="nav">
    <a href="#home">Bosh sahifa</a>
    <a href="#about">Men haqimda</a>
    <a href="#skills">Ko'nikmalar</a>
    <a href="#projects">Loyihalar</a>
    <a href="#contact">Aloqa ↗</a>
    <div class="menu-theme">
      <span class="menu-theme-title">Ko‘rinish</span>
      <div class="theme-switch" role="group" aria-label="Sayt ko‘rinishini tanlash">
        <button type="button" class="theme-btn" data-theme-choice="light">☀️ Yorug‘</button>
        <button type="button" class="theme-btn active" data-theme-choice="dark">🌙 Tungi</button>
      </div>
    </div>
  </nav>
</header>

<main>

<section class="hero" id="home">

  <div class="hero-content reveal">

    <span class="badge">● CREATIVE WEB DEVELOPER</span>

    <h1 class="brand-heading">Shukurov<span>Web</span></h1>

    <h2>Men <span id="typing"></span></h2>

    <p class="description">
      Zamonaviy texnologiyalar, kreativ g'oyalar va
      professional dizayn orqali raqamli loyihalar
      yaratishga intilaman.
    </p>

    <div class="buttons">
      <a href="#projects" class="btn green">Loyihalarim ↗</a>
      <a href="#contact" class="btn outline">Bog'lanish</a>
    </div>

    <div class="socials">
      <a href="https://t.me/ShukurovVibe" target="_blank" rel="noopener noreferrer">TELEGRAM ↗</a>
      <a href="https://t.me/ZidaneProjects" target="_blank" rel="noopener noreferrer">PROJECTS ↗</a>
    </div>

  </div>

  <div class="profile reveal">
    <div class="avatar logo-avatar" aria-label="ShukurovWeb logotipi">
      <svg viewBox="0 0 120 120" role="img" aria-hidden="true">
        <defs>
          <linearGradient id="logoGradient" x1="0" y1="0" x2="1" y2="1">
            <stop offset="0" stop-color="#8bffc2"/>
            <stop offset=".48" stop-color="#36e58c"/>
            <stop offset="1" stop-color="#087c45"/>
          </linearGradient>
        </defs>
        <path d="M25 22h66L78 39H47l-8 10h38c15 0 21 17 10 28L62 101H18l14-18h27l10-11H32c-15 0-21-17-10-28l3-4z" fill="url(#logoGradient)"/>
        <path d="M77 18l25 0-14 18H63z" fill="#c1ffdc" opacity=".9"/>
        <path d="M17 91l18-23h21L38 91z" fill="#36e58c" opacity=".72"/>
        <circle cx="60" cy="60" r="55" fill="none" stroke="#75ffb5" stroke-opacity=".22" stroke-width="1.5"/>
      </svg>
    </div>
    <h3>Shukurov Web</h3>
    <p>Web Developer & Creative Designer</p>
    <hr>
    <div class="profile-info">
      <span>WEB DEVELOPMENT</span>
      <span>UZBEKISTAN</span>
    </div>
  </div>

</section>

<section class="section" id="about">
  <div class="label">01 / ABOUT ME</div>
  <h2>Men <span>haqimda.</span></h2>

  <div class="about reveal">
    <h3>G'oyalarimni raqamli olamga olib chiqaman.</h3>

    <div>
      <p>
        Men Shukurov Web — web dasturlash va zamonaviy
        texnologiyalarga qiziquvchi ijodkor dasturchiman.
      </p>
      <p>
        HTML, CSS, JavaScript va Python yordamida
        chiroyli va qulay loyihalar yaratishga intilaman.
        Har kuni yangi bilimlarni o'rganaman.
      </p>
    </div>
  </div>
</section>

<section class="section" id="skills">
  <div class="label">02 / EXPERTISE</div>
  <h2>Mening <span>ko'nikmalarim.</span></h2>

  <div class="skills reveal">
    <div class="skill">
      <h3>🌐 HTML5</h3>
      <p>Web sahifalar tuzilishi</p>
      <span>FRONTEND</span>
    </div>

    <div class="skill">
      <h3>🎨 CSS3</h3>
      <p>Professional dizayn va animatsiyalar</p>
      <span>DESIGN</span>
    </div>

    <div class="skill">
      <h3>⚡ JavaScript</h3>
      <p>Interaktiv web imkoniyatlar</p>
      <span>DEVELOPMENT</span>
    </div>

    <div class="skill">
      <h3>🐍 Python</h3>
      <p>Botlar va dasturlash</p>
      <span>PROGRAMMING</span>
    </div>
  </div>
</section>

<section class="section" id="projects">
  <div class="label">03 / MY WORK</div>
  <h2>Tanlangan <span>loyihalar.</span></h2>

  <div class="projects reveal">
    <article class="project">
      <div class="project-icon">🤖</div>
      <h3>SaveByAppBot</h3>
      <p>Telegram uchun bot loyihasi. Bot sahifasini ko‘rish va foydalanish.</p>
      <span class="project-tag">TELEGRAM BOT</span>
      <a class="project-link" href="https://t.me/SaveByAppBot" target="_blank" rel="noopener noreferrer">Telegramda ochish ↗</a>
    </article>

    <article class="project">
      <div class="project-icon">🚀</div>
      <h3>Zidane Projects</h3>
      <p>Turli qiziqarli Telegram loyihalari va yangi ishlanmalar to‘plami.</p>
      <span class="project-tag">PROJECT COLLECTION</span>
      <a class="project-link" href="https://t.me/ZidaneProjects" target="_blank" rel="noopener noreferrer">Loyihalarni ko‘rish ↗</a>
    </article>

    <article class="project">
      <div class="project-icon">🌐</div>
      <h3>Web loyihalar</h3>
      <p>Veb-saytlar, interfeyslar va kreativ raqamli yechimlar.</p>
      <span class="project-tag">WEB DEVELOPMENT</span>
      <a class="project-link" href="https://t.me/ZidaneProjects" target="_blank" rel="noopener noreferrer">Batafsil ko‘rish ↗</a>
    </article>

    <article class="project">
      <div class="project-icon">💡</div>
      <h3>Yangiliklar kanali</h3>
      <p>ShukurovWeb loyihalari va yangiliklarini kuzatib boring.</p>
      <span class="project-tag">NEWS & UPDATES</span>
      <a class="project-link" href="https://t.me/ShukurovAi" target="_blank" rel="noopener noreferrer">Yangiliklarni ko‘rish ↗</a>
    </article>
  </div>
</section>

<section class="section contact" id="contact">
  <div class="label">04 / CONTACT</div>
  <h2>Keling, birgalikda<br><span>nimadir yarataylik.</span></h2>

  <p>Yangi g'oyalar va loyihalar uchun men bilan bog'laning.</p>

  <div class="buttons">
    <a href="https://t.me/ShukurovVibe" target="_blank" rel="noopener noreferrer" class="btn green">
      Telegram orqali yozish ↗
    </a>

    <a href="mailto:zayniddinjonabdushukurov@gmail.com" class="btn outline">
      Email ↗
    </a>
  </div>
</section>

</main>

<button class="back-top" id="backTop" aria-label="Yuqoriga qaytish">↑</button>
<footer>
  <a href="#home" class="logo"><span class="brand-mark" aria-hidden="true">S</span>Shukurov<span>Web</span></a>
  <p>© <span id="year"></span> Shukurov Web. All rights reserved.</p>
  <a href="#home">YUQORIGA ↑</a>
</footer>

<script>
// Yozuv animatsiyasi
const words = [
  "Web Developer",
  "Frontend Developer",
  "Creative Designer",
  "Programmer"
];

let word = 0;
let char = 0;
let deleting = false;

function typing() {
  const el = document.getElementById("typing");
  const current = words[word];

  char += deleting ? -1 : 1;
  el.textContent = current.substring(0, char);

  if (!deleting && char === current.length) {
    deleting = true;
    setTimeout(typing, 1400);
    return;
  }

  if (deleting && char === 0) {
    deleting = false;
    word = (word + 1) % words.length;
  }

  setTimeout(typing, deleting ? 45 : 90);
}

typing();

// Mobil menyu
const menu = document.getElementById("menu");
const nav = document.getElementById("nav");

function closeMenu() {
  nav.classList.remove("active");
  menu.setAttribute("aria-expanded", "false");
  menu.setAttribute("aria-label", "Menyuni ochish");
}

menu.addEventListener("click", () => {
  const isOpen = nav.classList.toggle("active");
  menu.setAttribute("aria-expanded", String(isOpen));
  menu.setAttribute("aria-label", isOpen ? "Menyuni yopish" : "Menyuni ochish");
});

document.querySelectorAll("nav a").forEach(link => {
  link.addEventListener("click", closeMenu);
});

// Yorug‘ va tungi ko‘rinish
const themeButtons = document.querySelectorAll("[data-theme-choice]");
function setTheme(theme) {
  document.documentElement.setAttribute("data-theme", theme);
  themeButtons.forEach(button => {
    button.classList.toggle("active", button.dataset.themeChoice === theme);
  });
  try { localStorage.setItem("shukurov-theme", theme); } catch (error) {}
}
let savedTheme = "dark";
try { savedTheme = localStorage.getItem("shukurov-theme") || "dark"; } catch (error) {}
setTheme(savedTheme);
themeButtons.forEach(button => {
  button.addEventListener("click", () => setTheme(button.dataset.themeChoice));
});

// Menyudan tashqariga bosilganda uni silliq yopish
document.addEventListener("click", event => {
  if (!nav.contains(event.target) && !menu.contains(event.target)) closeMenu();
});
document.addEventListener("keydown", event => {
  if (event.key === "Escape") closeMenu();
});

// Scroll animatsiyasi
const observer = new IntersectionObserver(entries => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add("show");
      observer.unobserve(entry.target);
    }
  });
}, { threshold: 0.12 });

document.querySelectorAll(".reveal").forEach(el => {
  observer.observe(el);
});

// Yil
document.getElementById("year").textContent =
  new Date().getFullYear();

// Yuqoriga qaytish tugmasi
const backTop = document.getElementById("backTop");
window.addEventListener("scroll", () => {
  backTop.classList.toggle("visible", window.scrollY > 500);
}, { passive: true });
backTop.addEventListener("click", () => {
  window.scrollTo({ top: 0, behavior: "smooth" });
});
</script>

</body>
</html>
