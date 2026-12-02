# aleksander-wgsz.github.io
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>For You ♥</title>
<style>
:root { color-scheme: dark; }
* { box-sizing: border-box; }
body {
  margin: 0; min-height: 100vh; display: grid; place-items: center;
  background: radial-gradient(ellipse at 50% 42%, #241b2b 0%, #100f19 55%, #090a12 100%);
  color: #f7dce9; font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
  overflow: hidden;
}
main { width: min(100vw, 980px); padding: 14px; text-align: center; }
canvas { display: block; width: 100%; height: min(82vh, 760px); }
.caption { margin-top: -4px; letter-spacing: .12em; font-size: clamp(12px, 2vw, 16px); color: #f5b8d2; }
.hint { margin-top: 9px; font-size: 11px; opacity: .48; }
</style>
</head>
<body>
<main>
<canvas id="art"></canvas>
<div class="caption">for you ♥ my capou</div>
<div class="hint">@alishsharma on tiktok!</div>
</main>
<script>
(() => {
const canvas = document.getElementById('art');
const ctx = canvas.getContext('2d');
const TAU = Math.PI * 2;
const points = [];
const flowers = [];
const rand = (a,b) => a + Math.random()*(b-a);
const pick = a => a[Math.floor(Math.random()*a.length)];

const palettes = [
{petal:['#fff8fb','#ffe5ef','#f6b8d0'], center:['#ffda78','#d9942e'], n:13},
{petal:['#ffd3e4','#f18ab6','#c94c83'], center:['#ffdc83','#d58d28'], n:8},
{petal:['#ffb2b7','#ef637a','#b83259'], center:['#4b273f','#9d5267'], n:6},
{petal:['#d9b8ff','#a978d7','#70449b'], center:['#ffe08a','#c68a35'], n:7},
{petal:['#fff1a7','#ffd44d','#e69b20'], center:['#5b3b26','#b6782e'], n:12},
{petal:['#ffc078','#ff873f','#d94d25'], center:['#56302a','#a45a2e'], n:9}
];
const greens = ['#244b38','#34744c','#5a9a60','#83b96c'];
const chars = ' .:-=+*#%@';

function addPoint(x,y,z,color,ch) { points.push({x,y,z,color,ch}); }

// Stems and bouquet
for (let i=0;i<10;i++) {
const a=i*2.399, el=rand(.65,1.15), rr=rand(.52,.72);
const hx=Math.cos(a)*rr*.82, hz=Math.sin(a)*rr*.82, hy=rand(.72,1.08);
for(let j=0;j<90;j++){
const t=j/89;
addPoint(hx*t, hy*t-.1, hz*t, pick(greens), pick(['|','/','\\',';']));
}
flowers.push({x:hx,y:hy,z:hz,pal:palettes[i%palettes.length],rot:rand(0,TAU),size:rand(.16,.21)});
}
flowers[3].tulip=true; flowers[8].tulip=true;

// Leaves
for(let i=0;i<9;i++){
const a=i*TAU/9, bx=rand(-.12,.12), by=rand(.22,.48), bz=rand(-.12,.12);
const len=rand(.28,.42);
for(let j=0;j<36;j++){
const t=j/35;
for(let w=-3;w<=3;w++){
const side=w/3*.045*Math.sin(Math.PI*t);
const x=bx+Math.cos(a)*len*t-Math.sin(a)*side;
const z=bz+Math.sin(a)*len*t+Math.cos(a)*side;
const y=by+.13*t-.12*t*t+Math.abs(w)*-.004;
addPoint(x,y,z,pick(greens), w===0?'━':pick(['/','\\','~']));
}
}
}

// Bouquet wrapping
for(let j=0;j<43;j++){
const t=j/42, y=-.38+t*.76, r=.14+t*.43;
const count=Math.floor(110*r)+24;
for(let k=0;k<count;k++){
const a=k/count*TAU;
const fold=.035*Math.sin(a*5);
const x=(r+fold)*Math.cos(a), z=(r+fold)*Math.sin(a);
const shade=(Math.sin(a*5)>.25)?'#f5e8e8':'#d7c6d6';
addPoint(x,y,z,shade,pick(['.','·',':','░','▒']));
}
}

// Paper folds and ribbon
for(let i=0;i<9;i++){
const a=i*TAU/9;
for(let j=0;j<28;j++){
const t=j/27;
addPoint(.025*Math.cos(a)*(1+1.4*t),-.38-.30*t,.025*Math.sin(a)*(1+1.4*t),pick(greens),'/');
}
}
for(let j=0;j<150;j++){
const a=j/150*TAU;
for(const dy of [-.012,0,.012]){
addPoint(.30*Math.cos(a),-.19+dy,.30*Math.sin(a),'#d98cae','~');
}
}
for(const side of [-1,1]){
for(let j=0;j<100;j++){
const a=j/100*TAU;
const x=side*(.08+.09*Math.cos(a)), y=-.12+.055*Math.sin(a);
addPoint(x,y,.32,'#e7a5c1',pick(['@','%','*','+']));
}
for(let j=0;j<48;j++){
const t=j/47;
addPoint(side*(.06+.12*t),-.18-.18*t,.32,'#d98cae',t<.5?'/':'\\');
}
}

const hearts=Array.from({length:24},()=>({x:rand(-1,1),y:rand(-.2,1.35),z:rand(-.7,.7),speed:rand(.07,.18),phase:rand(0,TAU),color:pick(['#f3a7cb','#e77cae','#f7c3d9'])}));
const sparkles=Array.from({length:45},()=>({x:rand(-1,1),y:rand(-.1,1.25),z:rand(-.8,.8),phase:rand(0,TAU)}));

function resize(){
const dpr=Math.min(devicePixelRatio||1,2);
const r=canvas.getBoundingClientRect();
canvas.width=Math.floor(r.width*dpr); canvas.height=Math.floor(r.height*dpr);
ctx.setTransform(dpr,0,0,dpr,0,0);
}
new ResizeObserver(resize).observe(canvas); resize();

function frame(ms){
const t=ms/1000, w=canvas.clientWidth, h=canvas.clientHeight;
ctx.clearRect(0,0,w,h);
const cellW=Math.max(7,Math.min(11,w/90));
const cellH=cellW*1.48;
const cols=Math.floor(w/cellW), rows=Math.floor(h/cellH);
const cx=cols/2, cy=rows*.55, scale=Math.min(rows/2.5,cols/3.2);
const ang=t*.58, ca=Math.cos(ang), sa=Math.sin(ang);
const tilt=.28, ct=Math.cos(tilt), st=Math.sin(tilt);
const depth=[];

function project(p){
const xr=p.x*ca-p.z*sa, zr=p.x*sa+p.z*ca;
const yt=p.y*ct-zr*st, zt=p.y*st+zr*ct;
const f=4/(4-zt);
return {x:cx+xr*f*scale*1.8,y:cy-yt*f*scale,z:zt};
}

for(const p of points){
const q=project(p);
if(q.x>=0&&q.x<cols&&q.y>=0&&q.y<rows) depth.push({...q,color:p.color,ch:p.ch});
}

// Flower petals
for(const fl of flowers){
const q=project(fl), size=fl.size*scale*2.0;
const rot=fl.rot+ang*.7;
for(let yy=-size;yy<=size;yy++){
for(let xx=-size*1.7;xx<=size*1.7;xx++){
const dx=xx/(size*1.7), dy=yy/size;
const rr=Math.sqrt(dx*dx+dy*dy);
if(fl.tulip){
const v=(1-dy)/2, half=.66*Math.sin(Math.PI*.5*Math.min(1,v*1.5+.05));
if(v<0||v>1||Math.abs(dx)>half||v>.72+.28*Math.cos(1.5*Math.PI*dx)**2) continue;
const col=fl.pal.petal[Math.min(2,Math.floor((.5+v*.9)*3))];
depth.push({x:q.x+xx,y:q.y+yy,z:q.z+.04,color:col,ch:pick(['*','#','%','+'])});
} else {
if(rr>1) continue;
let col, ch;
if(rr<.27){col=fl.pal.center[Math.min(1,Math.floor(rr*5))];ch=rr<.13?'@':'o';}
else {
const ph=Math.atan2(dy,dx);
const reach=.34+.66*Math.abs(Math.cos(fl.pal.n*(ph+rot)/2))**.7;
if(rr>reach) continue;
col=fl.pal.petal[Math.min(2,Math.floor((.25+rr*.75)*3))];
ch=pick(['+','*','#','%']);
}
depth.push({x:q.x+xx,y:q.y+yy,z:q.z+.05,color:col,ch});
}
}
}
}

// Floating hearts
hearts.forEach(a=>{
const y=((a.y-t*a.speed)%1.55+1.55)%1.55;
const q=project({x:a.x+.018*Math.sin(t+a.phase),y:y-.25,z:a.z});
depth.push({x:q.x,y:q.y,z:-3,color:a.color,ch:'♥'});
});

// Sparkles
sparkles.forEach(a=>{
const q=project(a), tw=Math.sin(t*2+a.phase);
if(tw>.25) depth.push({x:q.x,y:q.y,z:q.z+.2,color:tw>.8?'#fff4bf':'#f4c9df',ch:tw>.8?'*':'·'});
});

depth.sort((a,b)=>a.z-b.z);
const grid=Array.from({length:rows},()=>Array(cols).fill(null));
depth.forEach(p=>{
const x=Math.round(p.x),y=Math.round(p.y);
if(x>=0&&x<cols&&y>=0&&y<rows) grid[y][x]=p;
});
ctx.textBaseline='top';
ctx.font=`${cellH*1.05}px ui-monospace, SFMono-Regular, Menlo, Consolas, monospace`;
for(let y=0;y<rows;y++) for(let x=0;x<cols;x++){
const p=grid[y][x]; if(!p) continue;
ctx.fillStyle=p.color; ctx.fillText(p.ch,x*cellW,y*cellH);
}
requestAnimationFrame(frame);
}
requestAnimationFrame(frame);
})();
</script>
</body>
</html>
