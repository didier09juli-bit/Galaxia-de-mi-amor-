[galaxia_interactiva.html](https://github.com/user-attachments/files/23558386/galaxia_interactiva.html)
<!doctype html>
<html lang="es">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no"/>
<title>Galaxia Interactiva - 100 razones</title>
<style>
  html,body{height:100%;margin:0;background:#021026;touch-action:none;-webkit-user-select:none;user-select:none;font-family:system-ui,Arial}
  canvas{display:block;width:100%;height:100%}
  #hint{position:fixed;left:12px;bottom:12px;z-index:50;background:rgba(0,0,0,0.45);color:#fff;padding:8px 10px;border-radius:10px;font-size:13px;backdrop-filter:blur(6px)}
</style>
</head>
<body>
<canvas id="c"></canvas>
<div id="hint">Arrastra para rotar • Pellizca para zoom • Dos dedos para pan • Doble tap para centrar</div>

<script>
/* User data */
const WORDS = ["Por qué te amo", "por qué eres mi lugar seguro", "por qué te quiero", "por qué te adoro", "por qué te quiamodoro", "por qué eres mi hogar", "por qué eres todo lo que siempre soñé", "por qué eres mi deseo", "por qué eres mi cielo", "por qué eres todo mi mundo", "por qué eres mi universo", "por qué conectamos desde el primer momento", "por qué me enamoraste con tu ternura", "por qué eres mi niña", "por qué eres mi bebé consentida", "por qué eres mi princesa", "tod contigo vale la pena", "por que quiero pasar cada segundo de mi vida contigo", "por qu me quiero casar contigo", "por que quiero tener un hijo contigo", "por qué amo jugar contigo", "por qué me gustas", "por qué me encanta", "por qué me fascinas", "por qué me encanta todo de ti", "por qué tú eres el amor de mi vida", "por qué cada espacio de ti me encanta", "por qué tú sonrisa es lo más hermoso que tengo", "por qué tú iluminas mi vida con tu sonrisa", "por qué tú pintas mi mundo de colores", "por qué besarte se siente como estar en las nubes", "por qué sin ti que soy yo ?", "por qué siempre quiero que seas mi “pasajero”", "Por que tú eres mi novia", "por que quiero un futuro contigo", "por que quiero salir adelante contigo", "por que quiero cumplir mis sueños contigo", "por que quiero que cumplas tus sueños", "por qu contigo mi vos es bonita", "por que contigo todo es más fácil", "por que quiero dormir contigo", "por que quiero besarte siempre", "por que quiero consentirte siempre", "por que quiero abrazarte siempre", "por que tus brazos son mi espacio para tranquilizarme", "por que tu mal es mi mejor apoyo", "por que caminar de tu mano es estar en el “paraíso”", "por qu eres mi media luna", "por qu eres mi razón de ser", "por qu eres mi fuerte de felicidad", "por que eres el motor de mi barco", "por qué contigo siempre serán “1xxx razones”", "por que tú eres mi Feid", "por que tus ojos son los luceros de mi vida", "por que tu cuerpo es mi templo sagrado", "por que fuiste mi elección", "por qué serás mi elección", " por qué eres mi elección", "por qué tus buenos días son mi mejor despertar", "por qué tus buenas noches son lo que me hace descansar", "por qué tus te amo son los que me hacen seguir", "por qué tu amor es el que más me da vida", "por cada regalo que me haces", "por cada cariño que me das", "por cada palabra que me dedicas", "por cada canción que me dedicas", "por cada película que deseas ver conmigo", "por cada segundo que me das", "por La Paz que me das", "por la tranquilidad que me das", "por cada lugar que visitamo", "por cada lugar que conocemos", "por cada palabra que inventamos", "por qué quiero una magnificarne para toda la vida", "por tu tolerancia", "por tu paciencia", "por tu respeto", "por tus consejos", "por tu apoyo", "por qu quiero hacerte reír toda la vida", "por que quiero hacerte cosquillas siempre", "por que quiero que me hables consentido siempre", "por que tu lado consentido es lo que más amo en el mundo", "por cada 3 de cada mes", "por el 3 de septiembre", "por el 26 de octubre", "por qué me cuidas más a mí que a ti", "por nuestros recuerdos", "por nuestras fotos", "por nuestras citas improvisadas", "por cada llamada cada día", "por cada mensaje", "por todas las películas y series que vemos juntos", "por qué conoces a toda mi familia", "por qué somos un equipo y nada nos puede separar", "por que cada día aprendemos más del otro", "por qué somos reales y no perfectos", "por qué eres mi persona favorita", "por qué contigo hasta el infierno", "Por qué eres mi maentina :("];
const CENTER_TEXT = "100 razones porque quiero estar contigo";
const SPIRAL_ARMS = 5;
const PARTICLES = Math.max(WORDS.length, 420);

/* canvas & sizing */
const canvas = document.getElementById('c');
const ctx = canvas.getContext('2d', { alpha: true });
let W=0,H=0,cx=0,cy=0;
function resize(){ W = canvas.width = Math.max(300, Math.floor(window.innerWidth)); H = canvas.height = Math.max(300, Math.floor(window.innerHeight)); cx = W/2; cy = H/2; }
resize(); window.addEventListener('resize', resize);

/* Camera */
let camera = { distance: 520, yaw: 0.0, pitch: 0.25, panX:0, panY:0, fov: 800 };
let target = { distance: camera.distance, yaw: camera.yaw, pitch: camera.pitch, panX:0, panY:0 };

function lerp(a,b,t){return a + (b-a)*t;}

/* Build particles on spiral */
const particles = [];
for(let i=0;i<PARTICLES;i++){
  const word = WORDS[i % WORDS.length];
  const arm = i % SPIRAL_ARMS;
  const rnorm = Math.pow(Math.random(), 0.6);
  const radius = 60 + rnorm * (Math.min(window.innerWidth,window.innerHeight)*0.46);
  const twist = 2.6 + Math.random()*0.8;
  const baseAngle = (arm / SPIRAL_ARMS) * Math.PI*2;
  const angle = baseAngle + rnorm * twist * Math.PI * (0.9 + Math.random()*0.5);
  const offset = (Math.random()-0.5) * (1.0 - rnorm) * 0.9 * Math.PI/10;
  const finalAngle = angle + offset;
  const z = (Math.random()-0.5) * 260 * (1 - rnorm*0.85);
  const x = Math.cos(finalAngle) * radius;
  const y = Math.sin(finalAngle) * radius * 0.28 * (Math.random()*0.9 + 0.55);
  particles.push({word, pos:{x,y,z}, sizeBase: 20*(1.6 - rnorm), speed: 0.0005 + Math.random()*0.0014, ang: Math.random()*Math.PI*2, color: pickColor(rnorm)});
}

/* Color picker (blue palette emphasis) */
function pickColor(t){
  const palettes = [
    [90,170,255],
    [120,200,255],
    [180,220,255],
    [100,160,255]
  ];
  const a = palettes[Math.floor(Math.random()*palettes.length)];
  const r = Math.floor(a[0]*(0.7 + 0.3*Math.random()));
  const g = Math.floor(a[1]*(0.7 + 0.3*Math.random()));
  const b = Math.floor(a[2]*(0.7 + 0.3*Math.random()));
  return `rgb(${r},${g},${b})`;
}

/* texture cache */
const textureCache = new Map();
function makeTextTexture(word,color,size){
  const key = word + '|' + size;
  if(textureCache.has(key)) return textureCache.get(key);
  const pad = 18;
  const fontSize = Math.round(size);
  const tmp = document.createElement('canvas');
  const ctx2 = tmp.getContext('2d');
  ctx2.font = `bold ${fontSize}px system-ui, Arial`;
  const w = Math.ceil(ctx2.measureText(word).width) + pad*2;
  const h = Math.ceil(fontSize*1.2) + pad*2;
  tmp.width = w; tmp.height = h;
  const g = tmp.getContext('2d');
  g.clearRect(0,0,w,h);
  g.font = `bold ${fontSize}px system-ui, Arial`;
  g.textAlign = 'center'; g.textBaseline = 'middle';
  g.shadowColor = color; g.shadowBlur = Math.max(12, Math.round(fontSize*0.6));
  g.fillStyle = '#ffffff';
  g.fillText(word, w/2, h/2);
  g.lineWidth = Math.max(2, Math.round(fontSize*0.08));
  g.strokeStyle = color; g.strokeText(word, w/2, h/2);
  const img = new Image(); img.src = tmp.toDataURL();
  textureCache.set(key, img);
  return img;
}

/* project 3D -> 2D */
function project(pt){
  const yaw = camera.yaw, pitch = camera.pitch;
  const cy = Math.cos(yaw), sy = Math.sin(yaw);
  let x = pt.x*cy - pt.z*sy;
  let z = pt.x*sy + pt.z*cy;
  const cp = Math.cos(pitch), sp = Math.sin(pitch);
  let y = pt.y*cp - z*sp;
  z = pt.y*sp + z*cp;
  x += camera.panX; y += camera.panY;
  const depth = camera.distance - z;
  const f = camera.fov;
  const scale = f / Math.max(1, depth);
  return { screenX: cx + x * scale, screenY: cy + y * scale, scale, depth };
}

/* draw center and nebula (blue) */
function drawCenter(t){
  const tPulse = 1 + 0.06 * Math.sin(t*3.2);
  const coreR = Math.min(W,H) * 0.12 * tPulse;
  const g = ctx.createRadialGradient(cx, cy, 0, cx, cy, coreR*2.6);
  g.addColorStop(0, 'rgba(160,220,255,0.95)');
  g.addColorStop(0.12, 'rgba(110,180,255,0.28)');
  g.addColorStop(0.28, 'rgba(60,120,220,0.12)');
  g.addColorStop(1, 'rgba(0,0,0,0)');
  ctx.globalCompositeOperation = 'lighter';
  ctx.fillStyle = g;
  ctx.beginPath(); ctx.arc(cx, cy, coreR*2.6, 0, Math.PI*2); ctx.fill();
  ctx.save();
  const ringR = coreR * 1.4;
  ctx.translate(cx, cy);
  ctx.rotate(t * 0.18);
  const rg = ctx.createLinearGradient(-ringR,0,ringR,0);
  rg.addColorStop(0, 'rgba(160,220,255,0.6)');
  rg.addColorStop(0.5, 'rgba(120,180,255,0.5)');
  rg.addColorStop(1, 'rgba(60,140,220,0.35)');
  ctx.strokeStyle = rg;
  ctx.lineWidth = Math.max(6, Math.round(coreR*0.45));
  ctx.beginPath(); ctx.arc(0,0,ringR,0,Math.PI*2); ctx.stroke();
  ctx.restore();
  ctx.globalCompositeOperation = 'source-over';
  ctx.beginPath();
  ctx.fillStyle = '#02182b';
  ctx.arc(cx,cy, coreR*0.6,0,Math.PI*2); ctx.fill();
  if(CENTER_TEXT && CENTER_TEXT.trim()){
    const fs = Math.round(coreR*0.4);
    ctx.font = `bold ${fs}px system-ui, Arial`;
    ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
    ctx.fillStyle = '#eaf6ff';
    ctx.shadowColor = 'rgba(120,200,255,0.95)';
    ctx.shadowBlur = 40;
    ctx.fillText(CENTER_TEXT, cx, cy);
    ctx.shadowBlur = 0;
  }
}

/* side lights */
function drawSideLights(t){
  const spread = Math.max(W,H)*0.9;
  const leftX = cx - Math.min(W, H)*0.62;
  const rightX = cx + Math.min(W, H)*0.62;
  const y = cy - Math.min(W,H)*0.02;
  let g = ctx.createRadialGradient(leftX, y, 0, leftX, y, spread*0.6);
  g.addColorStop(0, 'rgba(120,200,255,0.16)');
  g.addColorStop(0.5, 'rgba(120,200,255,0.05)');
  g.addColorStop(1, 'rgba(0,0,0,0)');
  ctx.globalCompositeOperation = 'lighter';
  ctx.fillStyle = g; ctx.fillRect(0,0,W,H);
  g = ctx.createRadialGradient(rightX, y, 0, rightX, y, spread*0.6);
  g.addColorStop(0, 'rgba(90,170,255,0.12)');
  g.addColorStop(0.5, 'rgba(90,170,255,0.04)');
  g.addColorStop(1, 'rgba(0,0,0,0)');
  ctx.fillStyle = g; ctx.fillRect(0,0,W,H);
  ctx.globalCompositeOperation = 'source-over';
}

/* animation */
let lastTime = performance.now();
let acc = 0;
function animate(now){
  const dt = (now - lastTime) / 1000; lastTime = now; acc += dt;
  camera.yaw = lerp(camera.yaw, target.yaw, 0.12);
  camera.pitch = lerp(camera.pitch, target.pitch, 0.12);
  camera.distance = lerp(camera.distance, target.distance, 0.06);
  camera.panX = lerp(camera.panX, target.panX, 0.12);
  camera.panY = lerp(camera.panY, target.panY, 0.12);
  ctx.fillStyle = 'rgba(2,16,38,0.15)'; ctx.fillRect(0,0,W,H);
  const neb = ctx.createRadialGradient(cx, cy, 0, cx, cy, Math.max(W,H)*0.7);
  neb.addColorStop(0,'rgba(120,200,255,0.03)'); neb.addColorStop(0.3,'rgba(110,170,255,0.02)');
  neb.addColorStop(0.55,'rgba(60,120,220,0.015)'); neb.addColorStop(1,'rgba(0,0,0,0)');
  ctx.fillStyle = neb; ctx.fillRect(0,0,W,H);
  drawSideLights(acc);
  drawCenter(acc);
  for(const p of particles){ p.ang += p.speed * (1 + Math.sin(acc*0.8)*0.3); const qx = p.pos.x * Math.cos(p.ang) - p.pos.z * Math.sin(p.ang); const qz = p.pos.x * Math.sin(p.ang) + p.pos.z * Math.cos(p.ang); p._world = { x: qx, y: p.pos.y, z: qz }; const rScale = 1 + 0.02*Math.sin(acc*1.6 + p.ang*3); p._world.x *= rScale; p._world.z *= rScale; }
  const drawList = [];
  for(const p of particles){ const pr = project(p._world); if(pr.depth <= 60) continue; const scale = pr.scale; const size = Math.max(10, p.sizeBase * scale * 0.9); const alpha = Math.max(0.08, Math.min(1, 1.6 * (1 / (pr.depth*0.0033)))); drawList.push({p, pr, size, alpha, z: pr.depth}); }
  drawList.sort((a,b)=>a.z - b.z);
  for(const item of drawList){ const p=item.p, pr=item.pr, size=item.size, alpha=item.alpha; const tex = makeTextTexture(p.word, p.color, Math.max(14, Math.round(size))); const w = tex.width, h = tex.height; const dx = pr.screenX - (w/2) * 0.5; const dy = pr.screenY - (h/2) * 0.5; ctx.globalAlpha = Math.min(1, alpha * (0.6 + 0.6*Math.sin(acc*2 + p.ang*4))); const parx = (p._world.x / (camera.distance)) * 18; const distCenter = Math.hypot(pr.screenX - cx, pr.screenY - cy); const nearBoost = Math.max(1, 1.0 + (140 - Math.min(140, distCenter))/220); ctx.drawImage(tex, dx + parx, dy, w*0.5*nearBoost, h*0.5*nearBoost); }
  const vig = ctx.createRadialGradient(cx, cy, Math.min(W,H)*0.15, cx, cy, Math.max(W,H)*0.6); vig.addColorStop(0, 'rgba(0,0,0,0)'); vig.addColorStop(0.6, 'rgba(0,0,0,0.12)'); vig.addColorStop(1, 'rgba(0,0,0,0.52)'); ctx.globalAlpha = 1; ctx.fillStyle = vig; ctx.fillRect(0,0,W,H);
  requestAnimationFrame(animate);
}
requestAnimationFrame(animate);

/* interaction */
let isDown=false,lastX=0,lastY=0,lastTapTime=0;
canvas.addEventListener('mousedown',(e)=>{ isDown=true; lastX=e.clientX; lastY=e.clientY; });
window.addEventListener('mouseup',()=>isDown=false);
window.addEventListener('mousemove',(e)=>{ if(!isDown) return; const dx=(e.clientX-lastX)/W; const dy=(e.clientY-lastY)/H; if(e.shiftKey){ target.panX += dx * camera.distance * 0.8; target.panY -= dy * camera.distance * 0.8; } else { target.yaw -= dx * 3.0; target.pitch = Math.max(-1.2, Math.min(1.2, target.pitch - dy * 1.8)); } lastX=e.clientX; lastY=e.clientY; });
window.addEventListener('wheel',(e)=>{ e.preventDefault(); target.distance += e.deltaY * 0.45; target.distance = Math.max(160, Math.min(2500, target.distance)); },{passive:false});

/* touch */
let ongoingTouches=[];
function getTouchById(id){ return ongoingTouches.find(t=>t.id===id); }
canvas.addEventListener('touchstart',(e)=>{ e.preventDefault(); for(const t of e.changedTouches) ongoingTouches.push({id:t.identifier,x:t.clientX,y:t.clientY}); if(e.touches.length===1){ const now=Date.now(); if(now-lastTapTime<320){ target.yaw=0; target.pitch=0.18; target.panX=0; target.panY=0; target.distance = Math.max(240, target.distance * 0.9); } lastTapTime = now; } },{passive:false});
canvas.addEventListener('touchmove',(e)=>{ e.preventDefault(); if(e.touches.length===1){ const t=e.touches[0]; const prev=getTouchById(t.identifier); if(!prev) return; const dx=(t.clientX-prev.x)/W; const dy=(t.clientY-prev.y)/H; target.yaw -= dx * 3.0; target.pitch = Math.max(-1.2, Math.min(1.2, target.pitch - dy * 1.8)); prev.x = t.clientX; prev.y = t.clientY; } else if(e.touches.length===2){ const a=e.touches[0], b=e.touches[1]; const midX=(a.clientX+b.clientX)/2, midY=(a.clientY+b.clientY)/2; const t0=ongoingTouches[0], t1=ongoingTouches[1]; if(t0 && t1){ const prevMidX=(t0.x+t1.x)/2, prevMidY=(t0.y+t1.y)/2; const pdx=(midX-prevMidX)/W, pdy=(midY-prevMidY)/H; target.panX += pdx * camera.distance * 0.8; target.panY -= pdy * camera.distance * 0.8; } const distNow=Math.hypot(a.clientX-b.clientX,a.clientY-b.clientY); const distPrev=Math.hypot(t0.x-t1.x,t0.y-t1.y); if(distPrev){ const delta = distPrev - distNow; target.distance += delta * 0.6; target.distance = Math.max(160, Math.min(2500, target.distance)); } for(const t of e.changedTouches){ const st=getTouchById(t.identifier); if(st){ st.x=t.clientX; st.y=t.clientY; } } } },{passive:false});
canvas.addEventListener('touchend',(e)=>{ e.preventDefault(); for(const t of e.changedTouches){ const idx = ongoingTouches.findIndex(o=>o.id===t.identifier); if(idx>=0) ongoingTouches.splice(idx,1); } },{passive:false});
canvas.addEventListener('touchcancel',(e)=>{ for(const t of e.changedTouches){ const idx = ongoingTouches.findIndex(o=>o.id===t.identifier); if(idx>=0) ongoingTouches.splice(idx,1); } },{passive:false});

canvas.addEventListener('dblclick',()=>{ target.yaw=0; target.pitch=0.18; target.panX=0; target.panY=0; target.distance=520; });

canvas.addEventListener('click',(e)=>{ const mx=e.clientX, my=e.clientY; let best=null, bestD=9999; for(const p of particles){ const pr=project(p._world || p.pos); const dx=pr.screenX-mx, dy=pr.screenY-my; const d=Math.hypot(dx,dy); if(d<bestD && d<70){ bestD=d; best=p; } } if(best){ const pr=project(best._world || best.pos); const offX = (pr.screenX - cx) / camera.fov * camera.distance; const offY = (pr.screenY - cy) / camera.fov * camera.distance; target.panX += offX; target.panY += offY; target.distance = Math.max(200, target.distance * 0.65); } });

</script>
</body>
</html>
