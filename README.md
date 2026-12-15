# datatest

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Code Census: what the world writes</title>
<link href="https://fonts.googleapis.com/css2?family=Archivo:wght@400;600;900&display=swap" rel="stylesheet">
<style>
:root{--bg:#000;--panel:#0d0d0d;--line:#2a1111;--red:#e10600;--red-hot:#ff3b30;--red-deep:#7a0a06;--text:#f4f0ee;--mute:#9a8f8c}
*{box-sizing:border-box;margin:0}
body{background:var(--bg);color:var(--text);font-family:Archivo,system-ui,sans-serif;line-height:1.5}
main{max-width:980px;margin:0 auto;padding:48px 20px 64px}
h1{font-weight:900;font-size:clamp(2.6rem,9vw,6rem);line-height:.92;letter-spacing:-.03em}
h1 span{color:var(--red)}
.lede{color:var(--mute);max-width:52ch;margin:18px 0 36px}
.tabs{display:flex;gap:0;border-bottom:2px solid var(--red);flex-wrap:wrap}
.tabs button{background:none;border:0;color:var(--mute);font:600 1rem Archivo,sans-serif;padding:12px 20px;cursor:pointer}
.tabs button[aria-selected=true]{background:var(--red);color:#000}
.tabs button:hover:not([aria-selected=true]){color:var(--text)}
button:focus-visible{outline:2px solid var(--red-hot);outline-offset:2px}
.panel{background:rgba(13,13,13,.9);border:1px solid var(--line);border-top:0;padding:28px}
.panel[hidden]{display:none}
.controls{display:flex;gap:8px;margin-bottom:22px;flex-wrap:wrap}
.chip{background:none;border:1px solid var(--red-deep);color:var(--text);font:600 .85rem Archivo,sans-serif;padding:6px 14px;border-radius:99px;cursor:pointer}
.chip[aria-pressed=true]{background:var(--red);border-color:var(--red);color:#000}
.chip.off{opacity:.35}
.readout{min-height:3.2em;margin-top:18px;color:var(--mute)}
.readout b{color:var(--text);font-size:1.4rem;font-weight:900;margin-right:8px}
/* bars */
.row{display:grid;grid-template-columns:96px 1fr 52px;gap:12px;align-items:center;padding:5px 0;cursor:pointer}
.row .track{height:22px;background:#1a0a0a}
.row .bar{height:100%;width:0;background:var(--red-deep);transition:width .7s cubic-bezier(.2,.8,.2,1),background .2s}
.row:hover .bar,.row:focus-visible .bar,.row.on .bar{background:var(--red-hot)}
.row .v{text-align:right;font-variant-numeric:tabular-nums;font-weight:600}
.row:focus-visible{outline:2px solid var(--red-hot)}
/* charts */
svg{display:block;width:100%;height:auto}
.axis text{fill:var(--mute);font:12px Archivo,sans-serif}
.donut-wrap{display:grid;grid-template-columns:minmax(0,320px) 1fr;gap:32px;align-items:center}
.seg{cursor:pointer;transition:opacity .2s,stroke-width .2s;fill:none}
.legend{list-style:none;padding:0}
.legend li{display:flex;gap:12px;align-items:baseline;padding:10px 0;border-bottom:1px solid var(--line);cursor:pointer}
.legend li.on{color:var(--red-hot)}
.legend i{width:14px;height:14px;flex:none;align-self:center}
.legend small{display:block;color:var(--mute)}
.legend li.on small{color:var(--text)}
footer{margin-top:28px;color:var(--mute);font-size:.85rem;max-width:70ch}
#bg{position:fixed;inset:0;width:100%;height:100%;z-index:-1;pointer-events:none}
@media(max-width:640px){.donut-wrap{grid-template-columns:1fr}.row{grid-template-columns:78px 1fr 44px}.panel{padding:18px}}
@media(prefers-reduced-motion:reduce){*{transition:none!important}}
</style>
</head>
<body>
<canvas id="bg" aria-hidden="true"></canvas>
<main>
<h1>Code<br><span>Census</span></h1>
<p class="lede">Which languages do developers use, and how has that changed? Pick a view and explore the numbers.</p>

<div class="tabs" role="tablist" aria-label="Data views">
  <button role="tab" id="t0" aria-selected="true" aria-controls="p0">Ranking</button>
  <button role="tab" id="t1" aria-selected="false" aria-controls="p1">Over time</button>
  <button role="tab" id="t2" aria-selected="false" aria-controls="p2">By category</button>
</div>

<section class="panel" id="p0" role="tabpanel" aria-labelledby="t0">
  <div class="controls" id="metric"></div>
  <div id="bars"></div>
  <p class="readout" id="barRead" aria-live="polite">Hover or focus a language.</p>
</section>

<section class="panel" id="p1" role="tabpanel" aria-labelledby="t1" hidden>
  <div class="controls" id="seriesToggle"></div>
  <svg id="line" viewBox="0 0 720 340" role="img" aria-label="Share of new repositories by language, 2014 to 2024"></svg>
  <p class="readout" id="lineRead" aria-live="polite">Move across the chart to compare years.</p>
</section>

<section class="panel" id="p2" role="tabpanel" aria-labelledby="t2" hidden>
  <div class="donut-wrap">
    <svg id="donut" viewBox="0 0 240 240" role="img" aria-label="Share of code by category"></svg>
    <ul class="legend" id="legend"></ul>
  </div>
</section>

<footer>Sample data for illustration, rounded and approximate. Edit the <code>DATA</code> object at the top of the script in this file to use your own numbers.</footer>
</main>

<script>
const DATA = {
  languages: [
    {n:"JavaScript",repos:21,devs:62},{n:"Python",repos:19,devs:51},{n:"TypeScript",repos:14,devs:38},
    {n:"Java",repos:10,devs:30},{n:"C#",repos:6,devs:27},{n:"C++",repos:5,devs:22},
    {n:"PHP",repos:4,devs:18},{n:"Go",repos:4,devs:14},{n:"Rust",repos:3,devs:12},
    {n:"Kotlin",repos:2,devs:9},{n:"Swift",repos:2,devs:6},{n:"Ruby",repos:2,devs:6}
  ],
  years: [2014,2015,2016,2017,2018,2019,2020,2021,2022,2023,2024],
  trend: {
    "JavaScript":[26,26,25,25,24,23,23,22,22,21,21],
    "Python":[9,10,11,13,15,16,17,18,18,19,19],
    "TypeScript":[1,1,2,3,5,7,9,11,12,13,14],
    "Java":[18,17,16,15,14,13,12,11,11,10,10],
    "Rust":[0,0,0,1,1,1,2,2,3,3,3]
  },
  categories: [
    {n:"Web",v:38,c:"#e10600",l:"JavaScript, TypeScript, PHP, Ruby"},
    {n:"Data and AI",v:22,c:"#ff5a4f",l:"Python, R, Julia"},
    {n:"Systems",v:16,c:"#9c0f08",l:"C++, Rust, Go, C"},
    {n:"Mobile",v:10,c:"#ffb3ad",l:"Kotlin, Swift, Dart"},
    {n:"Scripting and ops",v:14,c:"#5c0a06",l:"Shell, PowerShell, Lua"}
  ]
};
const $ = s => document.querySelector(s);

/* tabs */
const tabs=[...document.querySelectorAll('[role=tab]')];
tabs.forEach((t,i)=>t.onclick=()=>{
  tabs.forEach((x,j)=>{x.setAttribute('aria-selected',i===j);$('#p'+j).hidden=i!==j});
  if(i===0)drawBars();
});

/* ranking */
let metric='repos';
const metrics={repos:"Share of repositories",devs:"Share of developers"};
$('#metric').innerHTML=Object.entries(metrics).map(([k,v])=>`<button class="chip" data-k="${k}" aria-pressed="${k===metric}">${v}</button>`).join('');
$('#metric').onclick=e=>{const k=e.target.dataset.k;if(!k)return;metric=k;
  document.querySelectorAll('#metric .chip').forEach(c=>c.setAttribute('aria-pressed',c.dataset.k===k));drawBars()};
function drawBars(){
  const rows=[...DATA.languages].sort((a,b)=>b[metric]-a[metric]);
  const max=Math.max(...rows.map(r=>r[metric]));
  $('#bars').innerHTML=rows.map(r=>`<div class="row" tabindex="0" data-n="${r.n}"><span>${r.n}</span><div class="track"><div class="bar"></div></div><span class="v">${r[metric]}%</span></div>`).join('');
  const els=[...document.querySelectorAll('.row')];
  requestAnimationFrame(()=>requestAnimationFrame(()=>els.forEach((el,i)=>el.querySelector('.bar').style.width=(rows[i][metric]/max*100)+'%')));
  els.forEach((el,i)=>{const r=rows[i];
    const show=()=>{els.forEach(x=>x.classList.remove('on'));el.classList.add('on');
      $('#barRead').innerHTML=`<b>${r.n}</b> ranks #${i+1} by ${metrics[metric].toLowerCase()} at ${r[metric]}%. Compare: ${r.repos}% of repositories, ${r.devs}% of developers.`};
    el.onmouseenter=el.onfocus=el.onclick=show});
}

/* trend */
const SC={"JavaScript":"#e10600","Python":"#f4f0ee","TypeScript":"#ff8a80","Java":"#9c0f08","Rust":"#8a8a8a"};
const active=new Set(Object.keys(DATA.trend));
$('#seriesToggle').innerHTML=Object.keys(DATA.trend).map(k=>`<button class="chip" data-k="${k}" aria-pressed="true" style="border-color:${SC[k]}">${k}</button>`).join('');
$('#seriesToggle').onclick=e=>{const k=e.target.dataset.k;if(!k)return;
  active.has(k)?active.delete(k):active.add(k);e.target.setAttribute('aria-pressed',active.has(k));e.target.classList.toggle('off',!active.has(k));drawLine()};
const W=720,H=340,P={l:44,r:16,t:16,b:32};
const X=i=>P.l+i*(W-P.l-P.r)/(DATA.years.length-1);
const Y=v=>H-P.b-v/30*(H-P.t-P.b);
let hi=null;
function drawLine(){
  let s='<g class="axis">';
  for(let v=0;v<=30;v+=10)s+=`<line x1="${P.l}" x2="${W-P.r}" y1="${Y(v)}" y2="${Y(v)}" stroke="#2a1111"/><text x="${P.l-8}" y="${Y(v)+4}" text-anchor="end">${v}%</text>`;
  DATA.years.forEach((y,i)=>{if(i%2===0)s+=`<text x="${X(i)}" y="${H-8}" text-anchor="middle">${y}</text>`});
  s+='</g>';
  for(const k of active){const d=DATA.trend[k];
    s+=`<polyline fill="none" stroke="${SC[k]}" stroke-width="3" stroke-linejoin="round" points="${d.map((v,i)=>X(i)+','+Y(v)).join(' ')}"/>`;
    if(hi!==null)s+=`<circle cx="${X(hi)}" cy="${Y(d[hi])}" r="5" fill="${SC[k]}"/>`;}
  if(hi!==null)s+=`<line x1="${X(hi)}" x2="${X(hi)}" y1="${P.t}" y2="${H-P.b}" stroke="#e10600" stroke-dasharray="4 4"/>`;
  s+=`<rect id="hit" x="${P.l}" y="0" width="${W-P.l-P.r}" height="${H}" fill="transparent"/>`;
  $('#line').innerHTML=s;
  const hit=$('#hit'),move=e=>{const r=$('#line').getBoundingClientRect();
    const x=(e.clientX-r.left)/r.width*W;hi=Math.max(0,Math.min(DATA.years.length-1,Math.round((x-P.l)/((W-P.l-P.r)/(DATA.years.length-1)))));
    const rows=[...active].sort((a,b)=>DATA.trend[b][hi]-DATA.trend[a][hi]).map(k=>`${k} ${DATA.trend[k][hi]}%`).join(', ');
    $('#lineRead').innerHTML=`<b>${DATA.years[hi]}</b>${rows||'Turn a language back on.'}`;drawLine()};
  hit.onmousemove=move;hit.ontouchmove=e=>move(e.touches[0]);
}

/* donut */
const R=90,C=2*Math.PI*R;let sel=0;
function drawDonut(){
  const tot=DATA.categories.reduce((a,c)=>a+c.v,0);let off=0,s='';
  DATA.categories.forEach((c,i)=>{const len=c.v/tot*C;
    s+=`<circle class="seg" data-i="${i}" cx="120" cy="120" r="${R}" stroke="${c.c}" stroke-width="${i===sel?44:30}" stroke-dasharray="${len-2} ${C-len+2}" stroke-dashoffset="${-off}" transform="rotate(-90 120 120)" opacity="${i===sel?1:.7}"/>`;off+=len});
  const c=DATA.categories[sel];
  s+=`<text x="120" y="118" text-anchor="middle" fill="#f4f0ee" font-size="34" font-weight="900" font-family="Archivo,sans-serif">${c.v}%</text><text x="120" y="140" text-anchor="middle" fill="#9a8f8c" font-size="12" font-family="Archivo,sans-serif">${c.n}</text>`;
  $('#donut').innerHTML=s;
  $('#legend').innerHTML=DATA.categories.map((c,i)=>`<li data-i="${i}" class="${i===sel?'on':''}" tabindex="0"><i style="background:${c.c}"></i><span><b>${c.n}</b> ${c.v}%<small>${c.l}</small></span></li>`).join('');
  document.querySelectorAll('.seg,#legend li').forEach(el=>{
    const pick=()=>{sel=+el.dataset.i;drawDonut()};
    el.onmouseenter=el.onclick=pick;el.onkeydown=e=>{if(e.key==='Enter'||e.key===' ')pick()}});
}

/* background: a grid of code characters that ripples around the cursor */
(()=>{
const cv=$('#bg'),ctx=cv.getContext('2d'),G=22,CH='{}[]()<>/;=+*&|01$#!?'.split('');
const still=matchMedia('(prefers-reduced-motion:reduce)').matches;
let w,h,cols,rows,mx=0,my=0,sx=0,sy=0,hasPtr=false,rip=[];
function size(){const dpr=devicePixelRatio||1;w=innerWidth;h=innerHeight;cv.width=w*dpr;cv.height=h*dpr;
  ctx.setTransform(dpr,0,0,dpr,0,0);cols=Math.ceil(w/G)+1;rows=Math.ceil(h/G)+1;
  ctx.font='14px ui-monospace,Menlo,Consolas,monospace';ctx.textAlign='center';ctx.textBaseline='middle'}
addEventListener('resize',size);size();
addEventListener('pointermove',e=>{mx=e.clientX;my=e.clientY;hasPtr=true});
addEventListener('pointerdown',e=>rip.push({x:e.clientX,y:e.clientY,t:performance.now()}));
function frame(t){
  if(!hasPtr){mx=w*(.5+.35*Math.sin(t*.0003));my=h*(.5+.3*Math.sin(t*.00041+1))}
  sx+=(mx-sx)*.12;sy+=(my-sy)*.12;
  rip=rip.filter(r=>t-r.t<1800);
  ctx.clearRect(0,0,w,h);ctx.fillStyle='#e10600';
  for(let j=0;j<rows;j++)for(let i=0;i<cols;i++){
    const x=i*G,y=j*G,dx=x-sx,dy=y-sy,d=Math.sqrt(dx*dx+dy*dy);
    let k=Math.sin(d*.05-t*.004)*Math.exp(-d/240);
    for(const r of rip){const a=(t-r.t)/1800,rd=Math.hypot(x-r.x,y-r.y)-a*Math.max(w,h)*.6;k+=1.2*(1-a)*Math.exp(-rd*rd/1800)}
    ctx.globalAlpha=Math.min(.07+Math.max(0,k)*.55,.9);
    ctx.fillText(CH[(i*7+j*13+(k>.5?Math.floor(t/90):0))%CH.length],x,y+k*5);
  }
  ctx.globalAlpha=1;
  if(!still)requestAnimationFrame(frame);
}
requestAnimationFrame(frame);
})();

drawBars();drawLine();drawDonut();
</script>
</body>
</html>
