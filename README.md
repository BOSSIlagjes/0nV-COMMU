<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>0nV #COMMU – Serveur Discord cyber</title>
<meta name="claude:search" content="Site vitrine du serveur Discord 0nV #COMMU, une petite communauté autour de la cybersécurité. Thème noir et argenté façon terminal, pluie de caractères animée, présentation du serveur et bouton pour rejoindre. Aussi appelé landing page ou page d’accueil Discord.">
<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@700;900&family=JetBrains+Mono:wght@400;700&display=swap" rel="stylesheet">
<style>
:root{--bg:#050506;--panel:#0c0d0f;--text:#dfe2e6;--muted:#8a9099;--silver:#c9ced6;--line:rgba(201,206,214,.14);color-scheme:dark;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*,*::before,*::after{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--text);font:15px/1.65 "JetBrains Mono",ui-monospace,Menlo,Consolas,monospace;overflow-x:hidden}
#rain{position:fixed;inset:0;width:100%;height:100%;opacity:.3;z-index:0;pointer-events:none}
.veil{position:fixed;inset:0;z-index:0;pointer-events:none;background:radial-gradient(ellipse at 50% 35%,rgba(5,5,6,.2),var(--bg) 78%),repeating-linear-gradient(0deg,rgba(255,255,255,.015) 0 1px,transparent 1px 3px)}
main{position:relative;z-index:1;max-width:820px;margin:0 auto;padding:0 20px}
.hero{padding:64px 0 40px;text-align:center}
.shield{width:72px;height:72px;filter:drop-shadow(0 0 18px rgba(201,206,214,.35))}
.badge{display:inline-block;margin:18px 0 6px;padding:4px 12px;border:1px solid var(--line);border-radius:99px;color:var(--muted);font-size:.72rem;letter-spacing:.18em}
h1{font:900 clamp(2.4rem,11vw,4.6rem)/1.05 Orbitron,"JetBrains Mono",sans-serif;margin:.15em 0 .25em;letter-spacing:.02em;
background:linear-gradient(100deg,#6c727a 20%,#fff 45%,#aab0b8 55%,#6c727a 80%);background-size:250% 100%;-webkit-background-clip:text;background-clip:text;color:transparent;animation:sheen 6s linear infinite}
@keyframes sheen{to{background-position:-250% 0}}
.lead{color:var(--muted);max-width:48ch;margin:0 auto 28px}
.btn{display:inline-block;color:#050506;font-weight:700;text-decoration:none;padding:15px 32px;border-radius:8px;letter-spacing:.04em;
background:linear-gradient(180deg,#fff,#b4bac3 60%,#8f959e);box-shadow:0 0 0 1px rgba(255,255,255,.4) inset,0 10px 40px rgba(201,206,214,.18);transition:transform .2s,box-shadow .2s}
.btn:hover{transform:translateY(-2px);box-shadow:0 0 0 1px #fff inset,0 14px 50px rgba(201,206,214,.35)}
.term{margin:40px auto 0;max-width:560px;text-align:left;background:var(--panel);border:1px solid var(--line);border-radius:12px;box-shadow:0 30px 80px rgba(0,0,0,.7)}
.bar{display:flex;gap:7px;padding:11px 14px;border-bottom:1px solid var(--line)}
.bar i{width:10px;height:10px;border-radius:50%;background:#2b2e33}
.term pre{margin:0;padding:16px 18px;min-height:128px;font:inherit;font-size:.88rem;white-space:pre-wrap;color:var(--silver)}
.term .o{color:var(--muted)}
.cur::after{content:"▌";animation:bl 1s steps(1) infinite}
@keyframes bl{50%{opacity:0}}
.tick{overflow:hidden;margin:44px -20px 0;border-block:1px solid var(--line);padding:10px 0;color:var(--muted);font-size:.78rem;letter-spacing:.25em;white-space:nowrap}
.tick div{display:inline-block;padding-left:100%;animation:mq 28s linear infinite}
@keyframes mq{to{transform:translateX(-100%)}}
h2{font:700 1.05rem Orbitron,"JetBrains Mono",sans-serif;letter-spacing:.14em;text-transform:uppercase;margin:56px 0 18px;color:var(--silver)}
h2::before{content:"// ";color:var(--muted)}
.grid{display:grid;gap:14px;grid-template-columns:repeat(auto-fit,minmax(220px,1fr))}
.card{position:relative;padding:22px;background:linear-gradient(160deg,#111214,#08090a);border:1px solid var(--line);border-radius:12px;transition:border-color .25s,transform .25s,box-shadow .25s}
.card:hover{border-color:rgba(201,206,214,.5);transform:translateY(-3px);box-shadow:0 0 30px rgba(201,206,214,.08)}
.card b{font:700 .75rem Orbitron,sans-serif;color:var(--muted);letter-spacing:.2em}
.card h3{margin:8px 0 6px;font-size:1.02rem;color:#fff}
.card p{margin:0;color:var(--muted);font-size:.88rem}
.steps{counter-reset:s;list-style:none;padding:0;margin:0;display:grid;gap:10px}
.steps li{counter-increment:s;padding:14px 16px 14px 56px;position:relative;border:1px solid var(--line);border-radius:10px;background:var(--panel);color:var(--muted)}
.steps li::before{content:"0" counter(s);position:absolute;left:16px;top:13px;font:700 .95rem Orbitron,sans-serif;color:var(--silver)}
.steps b{color:var(--text)}
.cta{text-align:center;margin:60px 0 36px;padding:40px 20px;border:1px solid var(--line);border-radius:16px;background:radial-gradient(ellipse at 50% 0,rgba(201,206,214,.1),transparent 70%),var(--panel)}
.cta p{margin:0 0 20px;font:700 1.15rem Orbitron,sans-serif;letter-spacing:.06em;color:#fff}
footer{position:relative;z-index:1;text-align:center;color:#555a62;font-size:.75rem;letter-spacing:.12em;padding:0 20px 36px}
@media (prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
</style>
</head>
<body>
<canvas id="rain"></canvas><div class="veil"></div>
<main>
  <section class="hero">
    <svg class="shield" viewBox="0 0 64 64" fill="none" aria-hidden="true"><defs><linearGradient id="g" x1="0" y1="0" x2="0" y2="1"><stop stop-color="#fff"/><stop offset="1" stop-color="#6c727a"/></linearGradient></defs><path d="M32 4 56 14v18c0 14-10 24-24 28C18 56 8 46 8 32V14z" stroke="url(#g)" stroke-width="2.5"/><circle cx="32" cy="29" r="6" stroke="url(#g)" stroke-width="2.5"/><path d="M32 35v10" stroke="url(#g)" stroke-width="2.5" stroke-linecap="round"/></svg>
    <div><span class="badge">COMMUNAUTÉ CYBER</span></div>
    <h1>0nV #COMMU</h1>
    <p class="lead">Un p’tit serv sur la cyber. Viens discuter, apprendre et partager avec la commu.</p>
    <a class="btn" href="https://discord.gg/SZctwMxGd" target="_blank" rel="noopener">REJOINDRE LE DISCORD</a>
    <div class="term"><div class="bar"><i></i><i></i><i></i></div><pre id="term" class="cur"></pre></div>
  </section>

  <div class="tick"><div>CYBERSÉCURITÉ &nbsp;·&nbsp; SÉCURITÉ &nbsp;·&nbsp; HACKING ÉTHIQUE &nbsp;·&nbsp; VEILLE &nbsp;·&nbsp; ENTRAIDE &nbsp;·&nbsp; PARTAGE &nbsp;·&nbsp; COMMU &nbsp;·&nbsp; CYBERSÉCURITÉ &nbsp;·&nbsp; SÉCURITÉ &nbsp;·&nbsp; HACKING ÉTHIQUE &nbsp;·&nbsp; VEILLE &nbsp;·&nbsp; ENTRAIDE &nbsp;·&nbsp; PARTAGE &nbsp;·&nbsp; COMMU</div></div>

  <h2>Ce qui t’attend</h2>
  <div class="grid">
    <div class="card"><b>01</b><h3>Cybersécurité</h3><p>Des discussions autour de la sécu, du hacking éthique et de la veille.</p></div>
    <div class="card"><b>02</b><h3>Entraide</h3><p>Une question ? Quelqu’un de la commu sera là pour te donner un coup de main.</p></div>
    <div class="card"><b>03</b><h3>Partage</h3><p>Outils, ressources, projets : on partage ce qu’on trouve et ce qu’on fait.</p></div>
  </div>

  <h2>Comment rejoindre</h2>
  <ol class="steps">
    <li>Clique sur <b>Rejoindre le Discord</b>.</li>
    <li>Accepte l’invitation avec ton compte Discord.</li>
    <li>Présente-toi et lance-toi dans la discussion.</li>
  </ol>

  <div class="cta">
    <p>PRÊT À NOUS REJOINDRE ?</p>
    <a class="btn" href="https://discord.gg/SZctwMxGd" target="_blank" rel="noopener">discord.gg/SZctwMxGd</a>
  </div>
</main>
<footer>© 0NV #COMMU &nbsp;·&nbsp; STAY SECURE</footer>
<script>
(()=>{
const calm=matchMedia('(prefers-reduced-motion: reduce)').matches;
const c=document.getElementById('rain'),x=c.getContext('2d');
if(!calm){
let w,h,n,d;const ch='01{}[]<>/\\$#%&*+=:;'.split('');
const size=()=>{w=c.width=innerWidth;h=c.height=innerHeight;n=Math.ceil(w/16);d=Array.from({length:n},()=>Math.random()*h/16)};
size();addEventListener('resize',size);
setInterval(()=>{if(document.hidden)return;x.fillStyle='rgba(5,5,6,.13)';x.fillRect(0,0,w,h);x.fillStyle='rgba(201,206,214,.8)';x.font='14px monospace';
d.forEach((v,i)=>{x.fillText(ch[Math.random()*ch.length|0],i*16,v*16);if(v*16>h&&Math.random()>.975)d[i]=0;d[i]++})},65);
}
const el=document.getElementById('term');
const L=[['$ whoami','0nV #COMMU'],['$ cat about.txt','P’tit serv sur la cyber.'],['$ ./rejoindre --discord','connexion prête.']];
const sleep=t=>new Promise(r=>setTimeout(r,t));
(async()=>{
if(calm){el.textContent=L.map(l=>l[0]+'\n'+l[1]).join('\n');return}
let out='';
for(const [cmd,res] of L){
for(const k of cmd){out+=k;el.textContent=out;await sleep(45)}
await sleep(250);out+='\n'+res+'\n';el.textContent=out;await sleep(500)}
})();
})();
</script>
</body>
</html>
