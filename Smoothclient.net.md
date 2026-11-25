
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#050b16">
<title>Smooth Client | Official Website</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap');

:root {
  --bg:#050b16;
  --panel:#0c192b;
  --cyan:#39dfff;
  --blue:#267bff;
  --text:#f2f8ff;
  --muted:#91a6bd;
}
*{margin:0;padding:0;box-sizing:border-box}
html{scroll-behavior:smooth;scroll-padding-top:85px}
body{
  background:var(--bg);
  color:var(--text);
  font-family:Inter,Arial,sans-serif;
  overflow-x:hidden;
}
a{text-decoration:none;color:inherit}
button{font:inherit}
.container{width:min(1120px,90%);margin:auto}

/* NAVBAR */
header{
  position:sticky;top:0;z-index:100;
  background:rgba(5,11,22,.88);
  backdrop-filter:blur(18px);
  border-bottom:1px solid #172a40;
}
.nav{
  min-height:76px;display:flex;
  align-items:center;justify-content:space-between;
}
.logo{font-size:22px;font-weight:900;letter-spacing:-1px}
.logo span{color:var(--cyan)}
.links{display:flex;align-items:center;gap:28px}
.links a{font-size:13px;color:#b8c9dc;transition:.2s}
.links a:hover{color:var(--cyan)}
.nav-btn{
  background:linear-gradient(100deg,var(--blue),var(--cyan));
  color:#00111e!important;padding:11px 17px;
  border-radius:9px;font-weight:800!important;
}
.menu{
  display:none;background:none;border:0;
  color:white;font-size:27px;cursor:pointer;
}

/* HERO */
.hero{
  min-height:650px;display:flex;align-items:center;
  text-align:center;position:relative;overflow:hidden;
  background:
  radial-gradient(ellipse at 50% 0%,#123b69 0%,transparent 65%),
  linear-gradient(180deg,#071426,#050b16);
}
.hero-content{position:relative;z-index:2;padding:100px 0}
.pill{
  display:inline-block;border:1px solid #245b7c;
  color:var(--cyan);background:#102a43;
  padding:8px 16px;border-radius:50px;
  font-size:12px;font-weight:700;letter-spacing:1px;
}
.hero h1{
  font-size:clamp(44px,8vw,86px);
  line-height:1.04;letter-spacing:-4px;
  margin:27px 0 20px;
}
.gradient{
  background:linear-gradient(90deg,#fff,#39dfff,#368bff);
  -webkit-background-clip:text;background-clip:text;
  color:transparent;
}
.hero p{
  color:var(--muted);max-width:620px;
  margin:0 auto 30px;line-height:1.8;font-size:15px;
}
.actions{display:flex;justify-content:center;gap:13px;flex-wrap:wrap}
.btn{
  display:inline-block;padding:14px 23px;
  border-radius:10px;font-size:13px;font-weight:800;
  transition:.25s;border:1px solid #286b91;
}
.btn.primary{
  background:linear-gradient(100deg,#267bff,#39dfff);
  color:#04111c;border:0;
}
.btn.secondary{color:#d9f7ff;background:#0d1d30}
.btn:hover{transform:translateY(-4px);box-shadow:0 8px 30px #1d9cff30}
.hero-note{font-size:11px!important;margin-top:22px!important}

/* GENERAL */
section{padding:95px 0}
.section-head{text-align:center;margin-bottom:45px}
.eyebrow{color:var(--cyan);font-size:11px;font-weight:800;letter-spacing:3px}
.section-head h2{font-size:clamp(29px,5vw,43px);margin:12px 0}
.section-head p{color:var(--muted);font-size:14px}
.grid{
  display:grid;grid-template-columns:repeat(3,1fr);gap:18px;
}
.card{
  padding:27px;border:1px solid #1b3550;
  background:linear-gradient(145deg,#10233a,#091525);
  border-radius:17px;transition:.3s;
}
.card:hover{transform:translateY(-7px);border-color:#39bde9}
.icon{
  width:48px;height:48px;display:grid;
  place-items:center;border-radius:13px;
  background:#123956;color:var(--cyan);
  font-size:23px;margin-bottom:22px;
}
.card h3{font-size:17px;margin-bottom:10px}
.card p{font-size:13px;line-height:1.8;color:var(--muted)}

/* DEVICES */
.devices{background:#081424;border-top:1px solid #172d45;border-bottom:1px solid #172d45}
.device{
  text-align:center;padding:32px 20px;
}
.device .icon{margin:0 auto 20px}
.device h3{margin-bottom:10px}
.device p{color:var(--muted);font-size:13px;line-height:1.7}
.status{
  display:inline-block;margin-top:17px;
  color:#8eeac8;background:#12362f;
  border:1px solid #246c56;
  padding:5px 11px;border-radius:30px;font-size:10px;
}

/* DOWNLOAD */
.download-box{
  text-align:center;padding:55px 25px;
  border:1px solid #22628b;border-radius:22px;
  background:radial-gradient(ellipse at top,#12385b,#0a1728 70%);
}
.download-box h2{font-size:clamp(28px,5vw,42px);margin:12px 0}
.download-box p{color:var(--muted);font-size:14px;margin-bottom:25px}

/* FAQ */
.faq{max-width:760px;margin:auto}
details{
  background:#0c1b2d;border:1px solid #1c3852;
  border-radius:12px;padding:18px 20px;margin:12px 0;
}
summary{cursor:pointer;font-size:14px;font-weight:700}
details p{color:var(--muted);font-size:13px;line-height:1.8;padding-top:15px}

/* FOOTER */
footer{border-top:1px solid #193149;padding:40px 0 25px}
.footer-top{display:flex;justify-content:space-between;gap:25px;flex-wrap:wrap}
.footer-top p{color:var(--muted);font-size:12px;margin-top:10px}
.footer-links{display:flex;gap:18px;flex-wrap:wrap}
.footer-links a{color:#a8bfd3;font-size:12px}
.copyright{
  text-align:center;color:#6f8499;
  font-size:11px;margin-top:35px;
  border-top:1px solid #192c40;padding-top:22px;
}

/* REVEAL */
.reveal{opacity:0;transform:translateY(22px);transition:opacity .7s,transform .7s}
.reveal.show{opacity:1;transform:translateY(0)}

@media(max-width:760px){
  .menu{display:block}
  .links{
    display:none;position:absolute;top:76px;left:0;
    width:100%;padding:25px 5%;
    background:#081424;border-bottom:1px solid #1c3852;
    flex-direction:column;align-items:stretch;gap:22px;
  }
  .links.open{display:flex}
  .links a{font-size:15px}
  .nav-btn{text-align:center}
  .hero{min-height:570px}
  .hero h1{letter-spacing:-2px}
  section{padding:70px 0}
  .grid{grid-template-columns:1fr}
  .footer-top{flex-direction:column}
}
@media(prefers-reduced-motion:reduce){
  *,*::before,*::after{scroll-behavior:auto!important;transition:none!important}
}
</style>
</head>
<body>

<header>
  <div class="container nav">
    <a href="#" class="logo">SMOOTH<span>CLIENT.</span></a>
    <button class="menu" id="menu" aria-label="Toggle navigation">☰</button>
    <nav class="links" id="links">
      <a href="#features">Features</a>
      <a href="#platforms">Platforms</a>
      <a href="#download">Download</a>
      <a href="#faq">FAQ</a>
      <a href="#download" class="nav-btn">Coming Soon ↗</a>
    </nav>
  </div>
</header>

<main>
<section class="hero">
  <div class="container hero-content">
    <span class="pill">✦ THE NEXT GAMING EXPERIENCE</span>
    <h1>PLAY <span class="gradient">SMOOTHER.</span><br>PLAY BETTER.</h1>
    <p>
      Meet Smooth Client — a Minecraft client project
      focused on performance, simplicity and a clean
      gaming experience for low-end devices.
    </p>
    <div class="actions">
      <a class="btn primary" href="#features">Explore Features ↗</a>
      <a class="btn secondary" href="#about">Discover Smooth Client</a>
    </div>
    <p class="hero-note">✦ INDEPENDENT MINECRAFT CLIENT PROJECT · IN DEVELOPMENT</p>
  </div>
</section>

<section id="features">
  <div class="container">
    <div class="section-head reveal">
      <span class="eyebrow">WHAT WE'RE BUILDING</span>
      <h2>Features built around you.</h2>
      <p>Our goals for a simple and smooth Minecraft experience.</p>
    </div>
    <div class="grid">
      <article class="card reveal">
        <div class="icon">⚡</div>
        <h3>Performance Focus</h3>
        <p>Optimisation options and performance-focused tools for supported devices.</p>
      </article>
      <article class="card reveal">
        <div class="icon">🎨</div>
        <h3>Custom Cosmetics</h3>
        <p>Customisation ideas including skins and other cosmetic options. Planned features.</p>
      </article>
      <article class="card reveal">
        <div class="icon">🧩</div>
        <h3>Mods & Texture Packs</h3>
        <p>Discover useful Minecraft mods, resource packs and visual customisations.</p>
      </article>
      <article class="card reveal">
        <div class="icon">⚙️</div>
        <h3>Easy Settings</h3>
        <p>A clean setup experience with simple settings and helpful explanations.</p>
      </article>
      <article class="card reveal">
        <div class="icon">🖥️</div>
        <h3>Clean Interface</h3>
        <p>A modern interface designed to make navigation easier.</p>
      </article>
      <article class="card reveal">
        <div class="icon">🚀</div>
        <h3>Future Updates</h3>
        <p>More features and improvements are planned as development continues.</p>
      </article>
    </div>
  </div>
</section>

<section class="devices" id="platforms">
  <div class="container">
    <div class="section-head reveal">
      <span class="eyebrow">SUPPORTED PLATFORM GOALS</span>
      <h2>One project. Multiple platforms.</h2>
      <p>Separate development plans for different Minecraft editions.</p>
    </div>
    <div class="grid">
      <article class="card device reveal">
        <div class="icon">💻</div>
        <h3>Windows PC</h3>
        <p>Minecraft Java Edition client project with a focus on low-end PCs.</p>
        <span class="status">IN DEVELOPMENT</span>
      </article>
      <article class="card device reveal">
        <div class="icon">📱</div>
        <h3>Android</h3>
        <p>Bedrock Edition companion project for mobile players.</p>
        <span class="status">PLANNED</span>
      </article>
      <article class="card device reveal">
        <div class="icon">🍎</div>
        <h3>iOS</h3>
        <p>Bedrock Edition companion project for Apple mobile devices.</p>
        <span class="status">PLANNED</span>
      </article>
    </div>
  </div>
</section>

<section id="download">
  <div class="container">
    <div class="download-box reveal">
      <span class="pill">COMING SOON</span>
      <h2>Ready for a smoother experience?</h2>
      <p>Smooth Client is still in development. Official downloads will be announced here when available.</p>
      <span class="btn secondary">DOWNLOAD NOT AVAILABLE YET</span>
    </div>
  </div>
</section>

<section id="about">
  <div class="container">
    <div class="section-head reveal">
      <span class="eyebrow">OUR MISSION</span>
      <h2>About Smooth Client.</h2>
      <p>
        Smooth Client is an independent project created
        with the goal of making Minecraft more accessible
        and enjoyable through a simple, performance-focused experience.
      </p>
    </div>
  </div>
</section>

<section id="faq">
  <div class="container">
    <div class="section-head reveal">
      <span class="eyebrow">NEED TO KNOW</span>
      <h2>Frequently asked questions.</h2>
    </div>
    <div class="faq reveal">
      <details>
        <summary>Is Smooth Client available now?</summary>
        <p>No. Smooth Client is currently in development. Official release information will be posted here.</p>
      </details>
      <details>
        <summary>Will it support low-end PCs?</summary>
        <p>Low-end PC performance is one of the main goals of this project. Actual performance will depend on the device and final implementation.</p>
      </details>
      <details>
        <summary>Will there be a mobile version?</summary>
        <p>Android and iOS companion projects are planned separately for Minecraft Bedrock Edition.</p>
      </details>
      <details>
        <summary>Will Smooth Client reduce my ping?</summary>
        <p>A client cannot guarantee lower internet latency. Ping depends mainly on your connection and the game server.</p>
      </details>
      <details>
        <summary>Is Smooth Client an official Minecraft product?</summary>
        <p>No. Smooth Client is an independent project and is not affiliated with Mojang or Microsoft.</p>
      </details>
    </div>
  </div>
</section>
</main>

<footer>
  <div class="container">
    <div class="footer-top">
      <div>
        <a href="#" class="logo">SMOOTH<span>CLIENT.</span></a>
        <p>Play smoother. Play better.</p>
      </div>
      <div class="footer-links">
        <a href="#features">Features</a>
        <a href="#platforms">Platforms</a>
        <a href="#about">About</a>
        <a href="#faq">FAQ</a>
      </div>
    </div>
    <div class="copyright">
      © 2026 Smooth Client Project. All rights reserved.<br>
      Minecraft is a trademark of Mojang Studios.
    </div>
  </div>
</footer>

<script>
const menu = document.getElementById("menu");
const links = document.getElementById("links");

menu.addEventListener("click", () => {
  links.classList.toggle("open");
  menu.textContent = links.classList.contains("open") ? "✕" : "☰";
});

document.querySelectorAll("#links a").forEach(link => {
  link.addEventListener("click", () => {
    links.classList.remove("open");
    menu.textContent = "☰";
  });
});

const observer = new IntersectionObserver(entries => {
  entries.forEach(entry => {
    if(entry.isIntersecting){
      entry.target.classList.add("show");
      observer.unobserve(entry.target);
    }
  });
},{threshold:0.12});

document.querySelectorAll(".reveal").forEach(item => observer.observe(item));
</script>

</body>
</html>
