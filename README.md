# Pequenos Momentos
<!DOCTYPE html>
<html lang="pt-BR"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="theme-color" content="#FFF4DF"><meta name="color-scheme" content="light">
<title>Para você ♡</title>
<style>:root{--cream:#FFF4DF;--pink:#F4C9C8;--yel:#F5D77D;--grn:#C9DCC6;--car:#B97865;--ink:#6b4a3f;--serif:"Iowan Old Style","Palatino Linotype",Georgia,serif;--script:"Snell Roundhand","Segoe Script","Brush Script MT",cursive}
*{box-sizing:border-box;margin:0;-webkit-tap-highlight-color:transparent}
html,body{height:100%;overflow:hidden;background:radial-gradient(circle at 50% 30%,#fffaf0,var(--cream) 70%);color:var(--ink);font-family:var(--serif)}
#app{position:fixed;inset:0;padding:env(safe-area-inset-top) env(safe-area-inset-right) env(safe-area-inset-bottom) env(safe-area-inset-left)}
.scene{position:absolute;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;padding:24px;text-align:center;opacity:0;visibility:hidden;transition:opacity 1.2s ease,visibility 1.2s}
.scene.on{opacity:1;visibility:visible}
.gone{opacity:0!important;pointer-events:none}
button{font:inherit;color:inherit;border:0;background:none}
#snow{position:fixed;inset:0;pointer-events:none;overflow:hidden}
#snow i{position:absolute;top:-10px;width:6px;height:6px;border-radius:50%;background:#fff;box-shadow:0 0 0 1px #f1e3c8;opacity:.8;animation:fall linear infinite}
@keyframes fall{to{transform:translate(20px,105vh)}}
.zoom{transition:transform 1.8s cubic-bezier(.3,.7,.2,1),opacity 1s;margin-bottom:28px}
.gift{--w:min(66vw,270px);position:relative;width:var(--w);height:calc(var(--w)*1.05);animation:float 4s ease-in-out infinite}
@keyframes float{50%{transform:translateY(-8px)}}
.gift>*{position:absolute}
.hit{inset:0;z-index:9;cursor:pointer;border-radius:12px}
.hit:focus-visible,.env:focus-visible{outline:3px solid var(--car);outline-offset:4px}
.body{left:0;bottom:0;width:100%;z-index:2;transition:opacity 1.4s}
.lid{left:-4%;width:108%;bottom:49.5%;z-index:3;transition:transform 1s cubic-bezier(.4,0,.2,1),opacity .8s .5s}
.bow{left:25%;width:50%;bottom:58%;z-index:4}
.body,.lid,.bow{filter:drop-shadow(0 5px 6px rgba(185,120,101,.25))}
.untie .bow{animation:untie 1.5s ease-in forwards}
@keyframes untie{15%{transform:rotate(-7deg)}30%{transform:rotate(7deg) scale(1.06)}50%{transform:rotate(-4deg) scale(1.1)}100%{transform:translate(70px,-50px) rotate(40deg) scale(.7);opacity:0}}
.open .lid{transform:translate(-14%,-140%) rotate(-16deg);opacity:0}
.env{left:14%;right:14%;bottom:20%;height:46%;z-index:1;background:#fffaf0;border:2px solid var(--car);border-radius:6px;box-shadow:0 4px 10px rgba(185,120,101,.25);transition:transform 2s cubic-bezier(.3,.7,.2,1);cursor:pointer;display:flex;align-items:center;justify-content:center;padding-top:22%;font:italic 15px/1.3 var(--serif)}
.flap{position:absolute;left:0;right:0;top:0;height:60%;background:var(--pink);clip-path:polygon(0 0,100% 0,50% 100%)}
.seal{position:absolute;left:calc(50% - 10px);top:36%;width:20px;height:20px;border-radius:50%;background:var(--yel);border:2px solid #D9B24F}
.env span{position:relative}
.rise .env{transform:translateY(-85%)}
.zoomed{transform:translateY(14%) scale(1.22)}
.zoomed .body{opacity:.25}
.zoomed .env{animation:pulse 2.4s ease-in-out infinite}
@keyframes pulse{50%{box-shadow:0 0 0 8px rgba(245,215,125,.45)}}
.go{transform:translateY(14%) scale(3);opacity:0}
.st{position:fixed;width:14px;height:14px;background:var(--yel);clip-path:polygon(50% 0,62% 38%,100% 38%,70% 60%,82% 100%,50% 75%,18% 100%,30% 60%,0 38%,38% 38%);animation:burst 1.6s ease-out forwards;pointer-events:none;z-index:20}
@keyframes burst{to{transform:translate(var(--dx),var(--dy)) rotate(200deg) scale(.4);opacity:0}}
.msg{font-size:19px;line-height:1.5;max-width:300px;transition:opacity .8s}
.hint{margin-top:18px;font:italic 14px var(--serif);color:var(--car);transition:opacity .8s;animation:blink 2.6s ease-in-out infinite}
@keyframes blink{50%{opacity:.45}}
.sheet{width:min(88vw,380px);padding:56px 24px;background:#fffaf0;border:2px dashed rgba(185,120,101,.45);border-radius:4px;box-shadow:0 10px 30px rgba(185,120,101,.2);background-image:repeating-linear-gradient(transparent 0 31px,rgba(201,220,198,.5) 31px 32px)}
.big{font-size:clamp(24px,7.4vw,32px);line-height:1.5;letter-spacing:.07em;color:var(--car)}
.big .w{display:inline-block;opacity:0;filter:blur(5px);transform:translateY(8px);transition:opacity 1s,filter 1s,transform 1s;margin:0 .13em}
.big .w.in{opacity:1;filter:none;transform:none}
.paper{position:relative;width:min(90vw,400px);max-height:78dvh;max-height:78vh;overflow-y:auto;padding:36px 28px 26px;text-align:left;background:#fffaf0;border:2px solid rgba(185,120,101,.4);outline:6px solid var(--cream);box-shadow:0 0 0 7px rgba(185,120,101,.25),0 12px 30px rgba(185,120,101,.2);border-radius:4px;scroll-behavior:smooth;-webkit-overflow-scrolling:touch}
.b{font-size:17.5px;line-height:1.7;margin-bottom:1.1em;opacity:0;transform:translateY(10px);transition:opacity 1.4s,transform 1.4s}
.b.show{opacity:1;transform:none}
.deco{position:absolute;width:34px;opacity:.9}.deco.l{left:-6px;top:-14px;transform:rotate(-20deg)}.deco.r{right:-8px;top:-12px;transform:rotate(15deg);width:38px}
.cativas{font-size:clamp(30px,10vw,46px);letter-spacing:.1em;color:var(--car);font-weight:600;opacity:0;transform:scale(.96);transition:opacity 2.2s,transform 2.2s}
.cativas.in{opacity:1;transform:none}
.fox{width:150px;margin-top:30px;opacity:0;transition:opacity 2.5s 1.8s}
.cativas.in~.fox{opacity:1}
@media(prefers-reduced-motion:reduce){.gift,.hint,#snow i{animation:none}.zoom,.lid,.env{transition-duration:.01s}}
.stkrow{display:flex;justify-content:space-between;align-items:flex-end;padding:6px 6px 0}.stk{opacity:.95}.stk.g{width:40px}.stk.m{width:28px;transform:rotate(6deg)}
.gift>svg{pointer-events:none}
.cred{margin-top:24px;font:italic 15px var(--serif);color:var(--car);opacity:0;transition:opacity 1.8s}.cred.in{opacity:.9}
</style></head>
<body>
<div id="snow" aria-hidden="true"></div>
<main id="app">

<section id="s1" class="scene on">
 <div id="zoom" class="zoom"><div class="gift">
  <button class="env" id="env" disabled aria-label="Abrir a carta"><i class="flap"></i><i class="seal"></i><span>Uma cartinha<br>para você.</span></button>
  <svg class="body" viewBox="0 0 200 110" aria-hidden="true"><rect x="3" y="2" width="194" height="106" rx="7" fill="#F4C9C8" stroke="#B97865" stroke-width="3"/><rect x="88" y="2" width="24" height="106" fill="#F5D77D" stroke="#D9B24F" stroke-width="2"/>
   <g transform="translate(28 52)"><path d="M0 8c0-9 26-9 26 0v15c0 9-26 9-26 0z" fill="#F5D77D" stroke="#B97865" stroke-width="2.5"/><rect x="-2" y="2" width="30" height="7" rx="3.5" fill="#FFF4DF" stroke="#B97865" stroke-width="2.5"/><path d="M9 17q4 4 8 0" stroke="#B97865" stroke-width="2" fill="none" stroke-linecap="round"/></g>
   <path d="M152 56l4 9 10 1-8 6 3 10-9-6-9 6 3-10-8-6 10-1z" fill="#C9DCC6" stroke="#B97865" stroke-width="2" stroke-linejoin="round"/></svg>
  <svg class="lid" viewBox="0 0 220 44" aria-hidden="true"><rect x="3" y="6" width="214" height="36" rx="7" fill="#EDB5B4" stroke="#B97865" stroke-width="3"/><rect x="98" y="6" width="24" height="36" fill="#F5D77D" stroke="#D9B24F" stroke-width="2"/></svg>
  <svg class="bow" viewBox="0 0 120 80" aria-hidden="true"><g fill="#F5D77D" stroke="#D9B24F" stroke-width="3" stroke-linejoin="round"><path d="M60 46C40 10 6 8 8 34c2 22 36 18 52 12z"/><path d="M60 46C80 10 114 8 112 34c-2 22-36 18-52 12z"/><path d="M56 52L38 76l16-6 6-14zM64 52l18 24-16-6-6-14z"/><circle cx="60" cy="46" r="10"/></g><path d="M30 28q8-8 18 0M90 28q-8-8-18 0" stroke="#fff6d8" stroke-width="3" fill="none" stroke-linecap="round"/></svg>
  <button class="hit" id="hit" aria-label="Abrir o presente"></button>
 </div></div>
 <p class="msg" id="msg1">Preparei uma pequena surpresa para você.<br><br>Espero que goste. ♡</p>
 <p class="hint" id="hint">toque na caixa</p>
 <p class="hint gone" id="hint2">toque no envelope</p>
</section>

<section id="s3" class="scene">
 <div class="sheet"><p id="phrase" class="big">TALVEZ NÃO SEJA NESSA VIDA AINDA…</p>
  <p class="cred" id="cred">Armandinho, “Outra Vida”</p></div>
</section>

<section id="s4" class="scene">
 <article class="paper" id="paper">
  <svg class="deco l" viewBox="0 0 40 60" aria-hidden="true"><path d="M20 55V30M20 32c-12-2-16-12-14-20 10 2 16 8 14 20zM20 32c12-2 16-12 14-20-10 2-16 8-14 20z" fill="#C9DCC6" stroke="#8fae8b" stroke-width="2"/><circle cx="20" cy="30" r="3.5" fill="#E58C8A"/></svg>
  <svg class="deco r" viewBox="0 0 40 40" aria-hidden="true"><ellipse cx="9" cy="12" rx="8" ry="4" fill="#fff" stroke="#B97865" transform="rotate(-30 9 12)"/><ellipse cx="31" cy="12" rx="8" ry="4" fill="#fff" stroke="#B97865" transform="rotate(30 31 12)"/><circle cx="20" cy="22" r="8" fill="#F5D77D" stroke="#B97865" stroke-width="2"/></svg>
  <p class="b">Eu fiquei pensando em algumas formas de começar esse texto, mas algumas coisas não são possíveis de serem colocadas em palavras.</p>
  <p class="b">Existem pessoas que passam pelas nossas vidas e, mesmo que algumas sejam somente carência, deixam pequenos momentos especiais.</p>
  <p class="b">Talvez você não tenha percebido, mas foram pequenos detalhes que foram suficientes para mudar o meu dia: um carinho no cabelo, um simples segurar de mão, sua beleza.</p>
  <p class="b">Acho que isso acontece quando alguém nos cativa. A pessoa deixa de ser alguém de quem gostamos e passa a ser tela de bloqueio.</p>
  <p class="b">Talvez não seja nessa vida ainda. Talvez a vida não queira cruzar certos caminhos. Mas tem uma pequena coisa que eu queria te dizer:</p>
  <div class="stkrow">
  <svg class="stk g" viewBox="0 0 44 44" aria-hidden="true"><path d="M7 20L5 4l13 8zM37 20l2-16-13 8z" fill="#E8913F"/><circle cx="22" cy="25" r="16" fill="#F2A65A"/><path d="M14 11l2 6M22 9v6M30 11l-2 6" stroke="#B5651D" stroke-width="2.5" stroke-linecap="round"/><ellipse cx="15" cy="25" rx="5" ry="4.5" fill="#fff"/><ellipse cx="29" cy="25" rx="5" ry="4.5" fill="#fff"/><path d="M9.5 23h11M23.5 23h11" stroke="#6b4a3f" stroke-width="2.2"/><circle cx="17" cy="26" r="1.6" fill="#6b4a3f"/><circle cx="27" cy="26" r="1.6" fill="#6b4a3f"/><ellipse cx="22" cy="33" rx="7" ry="4" fill="#FFF4DF"/><path d="M20 31h4l-2 2z" fill="#6b4a3f"/></svg>
  <svg class="stk m" viewBox="0 0 34 48" aria-hidden="true"><rect x="5" y="2" width="24" height="40" rx="12" fill="#F5D77D" stroke="#D9B24F" stroke-width="2"/><path d="M5 17h24" stroke="#555" stroke-width="5"/><circle cx="17" cy="17" r="7" fill="#fff" stroke="#888" stroke-width="2.5"/><circle cx="17" cy="17" r="2.8" fill="#6b4a3f"/><path d="M12 28q5 5 10 0" stroke="#6b4a3f" stroke-width="2" fill="none" stroke-linecap="round"/><path d="M5 34h24v3a12 12 0 0 1-24 0z" fill="#6f95c2"/></svg>
  </div>
 </article>
</section>

<section id="s4b" class="scene">
 <p class="cativas" id="cativas">TU ME CATIVAS.</p>
 <svg class="fox" viewBox="0 0 130 100" aria-hidden="true"><defs><filter id="wc" x="-10%" y="-10%" width="120%" height="120%"><feTurbulence type="fractalNoise" baseFrequency=".05" numOctaves="3" seed="4" result="n"/><feDisplacementMap in="SourceGraphic" in2="n" scale="5"/><feGaussianBlur stdDeviation=".5"/></filter><filter id="wash"><feGaussianBlur stdDeviation="7"/></filter></defs><ellipse cx="62" cy="62" rx="52" ry="30" fill="#C9DCC6" opacity=".5" filter="url(#wash)"/><g filter="url(#wc)"><path d="M104 74c26-4 28-40 6-48-6 18-18 30-40 34z" fill="#E8A06A" opacity=".85"/><path d="M110 26c-4 4-6 10-5 16 6-2 9-9 5-16z" fill="#fff" opacity=".9"/><ellipse cx="58" cy="68" rx="30" ry="20" fill="#E8A06A" opacity=".9"/><circle cx="44" cy="46" r="19" fill="#EDAE7C"/><path d="M28 36l-4-22 18 12zM60 36l4-22-18 12z" fill="#D98B58"/><path d="M34 52q10 14 20 0q-6 4-10 4t-10-4z" fill="#fff"/><circle cx="37" cy="45" r="2" fill="#6b4a3f"/><circle cx="51" cy="45" r="2" fill="#6b4a3f"/><circle cx="44" cy="52" r="2.2" fill="#6b4a3f"/><path d="M96 14l3 7 8 1-6 5 2 8-7-4-7 4 2-8-6-5 8-1z" fill="#F5D77D" stroke="#D9B24F" stroke-width="1.5" stroke-linejoin="round"/></g></svg>
</section>

</main>
<script>
/* ===== CONFIGURAÇÃO ===== */
const CFG = {
  PHRASE_DELAY_MS: 300,    // atraso antes da 1ª palavra da frase central
  WORD_MS: 420,            // intervalo entre palavras da frase central
  PHRASE_HOLD_MS: 5500,    // tempo de leitura da frase antes da carta
  BLOCK_INTERVAL_MS: 1500, // intervalo entre um bloco da carta e o próximo
  FINAL_PAUSE_MS: 20000    // tempo para ler a carta inteira antes de "Tu me cativas."
};
const $ = s => document.querySelector(s), sleep = ms => new Promise(r => setTimeout(r, ms));
for (let i = 0; i < 14; i++) { const d = document.createElement('i'); d.style.cssText = `left:${Math.random()*100}%;animation-duration:${9+Math.random()*9}s;animation-delay:-${Math.random()*12}s;opacity:${.4+Math.random()*.5}`; $('#snow').appendChild(d); }

let started = false;
const show = id => document.querySelectorAll('.scene').forEach(e => e.classList.toggle('on', e.id === id));

function stars() {
  const r = $('.gift').getBoundingClientRect();
  for (let i = 0; i < 12; i++) {
    const s = document.createElement('span'); s.className = 'st';
    s.style.left = r.left + r.width / 2 + 'px'; s.style.top = r.top + r.height * .35 + 'px';
    s.style.setProperty('--dx', (Math.random() * 220 - 110) + 'px'); s.style.setProperty('--dy', (-40 - Math.random() * 130) + 'px');
    document.body.appendChild(s); setTimeout(() => s.remove(), 1700);
  }
}

async function openGift() {
  if (started) return; started = true;
  $('#hit').hidden = true;
  $('#msg1').classList.add('gone'); $('#hint').classList.add('gone');
  const z = $('#zoom');
  z.classList.add('untie'); await sleep(1500);         // laço se solta
  z.classList.add('open'); stars(); await sleep(1100); // tampa sobe + estrelas
  z.classList.add('rise'); await sleep(2300);          // envelope emerge
  z.classList.add('zoomed');                           // aproxima
  const env = $('#env'); env.disabled = false; $('#hint2').classList.remove('gone');
}

async function openLetter() {
  const env = $('#env'); if (env.disabled || env.dataset.d) return; env.dataset.d = 1;
  $('#hint2').classList.add('gone');
  $('#zoom').classList.add('go'); await sleep(500);
  show('s3');
  await sleep(CFG.PHRASE_DELAY_MS);
  const p = $('#phrase');
  const words = p.textContent.trim().split(/\s+/); p.textContent = '';
  const spans = words.map(w => { const s = document.createElement('span'); s.className = 'w'; s.textContent = w; p.append(s, ' '); return s; });
  for (const s of spans) { s.classList.add('in'); await sleep(CFG.WORD_MS); }
  $('#cred').classList.add('in');
  await sleep(CFG.PHRASE_HOLD_MS);
  show('s4'); await sleep(1200);
  const paper = $('#paper');
  const blocks = [...paper.querySelectorAll('.b')];
  for (const [i, b] of blocks.entries()) {
    b.classList.add('show'); b.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
    if (i < blocks.length - 1) await sleep(CFG.BLOCK_INTERVAL_MS);
  }
  await sleep(CFG.FINAL_PAUSE_MS);
  show('s4b'); await sleep(900); $('#cativas').classList.add('in');
}
$('#hit').onclick = openGift;
$('#env').onclick = openLetter;
</script>
</body></html>