<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Happy Birthday, Sneha</title>
<meta name="claude:search" content="A three-scene birthday surprise with a 3D bunny in a garden, cake with candles, fireworks, balloons, floating hearts and birthday music. Tap through the scenes, tickle the bunny and blow out the candles. A birthday greeting card or e-card.">
<link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@500;700&family=Pacifico&display=swap" rel="stylesheet">
<style>
:root{--bg:#0b0a2a;--ink:#3c2060;--card:#fffffff0;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
*{box-sizing:border-box;margin:0}
html,body{height:100%;overflow:hidden}
body{background:var(--bg);color:var(--ink);font:500 1.1rem Fredoka,system-ui,sans-serif;text-align:center}
main{position:relative;z-index:2;height:100%;overflow:hidden auto;display:flex;flex-direction:column;align-items:center;justify-content:safe center;gap:12px;padding:56px 16px 24px}
main{pointer-events:none}main>*{flex:none;pointer-events:auto}
.hide{display:none!important}
#bubble{position:relative;background:var(--card);border-radius:30px;padding:14px 24px;max-width:520px;font-size:clamp(1.1rem,4.6vw,1.6rem);box-shadow:0 8px 0 #c9a7f055}
#bubble:after{content:"";position:absolute;left:50%;bottom:-13px;margin-left:-13px;border:13px solid transparent;border-bottom:0;border-top-color:var(--card)}
.pop{animation:pop .5s cubic-bezier(.3,1.8,.5,1) both}
@keyframes pop{from{transform:scale(.3);opacity:0}}
#actor{width:min(72vw,300px);cursor:pointer;-webkit-tap-highlight-color:transparent}
button{font:700 1.3rem Fredoka,system-ui,sans-serif;border:0;border-radius:99px;cursor:pointer;color:#fff;background:linear-gradient(90deg,#f0529c,#9b6cf0);padding:15px 34px;box-shadow:0 7px 0 #7443b8}
button:active{translate:0 5px;box-shadow:0 2px 0 #7443b8}
button:focus-visible{outline:4px solid #3aa0ff}
#go{animation:pop .5s both,beat 1.2s .6s infinite}
@keyframes beat{50%{scale:1.08}}
#mute{position:fixed;z-index:8;right:12px;top:calc(10px + env(safe-area-inset-top,0px));font-size:1rem;padding:9px 16px}
h1{font-size:clamp(1.9rem,9vw,4.2rem);line-height:1.15;color:#e83e8c;text-shadow:0 3px 0 #fff,0 6px 14px #7b3fa066}
h1 .w{display:inline-block;white-space:nowrap;margin:0 .14em}
h1 i{display:inline-block;font-style:normal;animation:hop 1.2s infinite}
h1 i:nth-child(3n){color:#8a4fe0}h1 i:nth-child(3n+1){color:#1f8fd6}
@keyframes hop{40%{transform:translateY(-12px) rotate(6deg)}}
#who{font:2rem Pacifico,cursive;color:#fff;text-shadow:0 2px 8px #7b3fa0aa}
#sign{font:clamp(1.4rem,5.5vw,2.1rem)/1.7 Pacifico,cursive;background:var(--card);padding:10px 26px;border-radius:24px;animation:write 3s both}
@keyframes write{from{clip-path:inset(0 100% 0 0)}to{clip-path:inset(0)}}
#sky,#fx{position:fixed;inset:0;pointer-events:none}
#sky{z-index:4}
#fx{z-index:5;width:100%;height:100%}

/* natural helium balloons */
.f{position:absolute;bottom:-140px;z-index:4;pointer-events:auto;cursor:pointer;will-change:transform;animation:rise linear infinite,drift ease-in-out infinite}
.b{width:48px;height:60px;border-radius:50% 50% 50% 50% / 42% 42% 58% 58%;position:relative;pointer-events:auto;
  background:radial-gradient(circle at 32% 28%, #ffffffcc 0%, #ffffff44 16%, transparent 34%),
             radial-gradient(circle at 70% 80%, rgba(0,0,0,.22) 0%, transparent 45%),
             var(--c,#ff5c9d);
  box-shadow:inset -8px -10px 18px rgba(0,0,0,.18), 0 8px 18px rgba(0,0,0,.12)}
.b::before{content:"";position:absolute;left:50%;bottom:-5px;width:9px;height:7px;margin-left:-4.5px;
  background:var(--c,#ff5c9d);clip-path:polygon(20% 0,80% 0,100% 100%,0 100%);filter:brightness(.82)}
.b svg{position:absolute;left:50%;top:100%;margin-left:-10px;width:20px;height:62px;overflow:visible;pointer-events:none}
@keyframes rise{from{transform:translateY(0)}to{transform:translateY(-130vh)}}
@keyframes drift{
  0%,100%{margin-left:0;rotate:-4deg}
  25%{margin-left:18px;rotate:3deg}
  50%{margin-left:-8px;rotate:5deg}
  75%{margin-left:-20px;rotate:-3deg}
}

#wipe{position:fixed;inset:0;z-index:7;background:#ff9fc8;display:grid;place-items:center;font-size:6rem;clip-path:circle(0);transition:clip-path .6s;pointer-events:none}
#wipe.on{clip-path:circle(150%)}
#bg{position:fixed;inset:0;width:100%;height:100%}
#actor{width:min(94vw,460px);height:44vh}[data-s="3"] #actor{height:37vh}#actor canvas{display:block}
main{padding-bottom:7vh}
</style>
</head>
<body data-s="1">
<canvas id="bg"></canvas>
<div id="sky"></div>
<canvas id="fx"></canvas>
<button id="mute">🎵 Music</button>
<main>
<h1 id="title" class="hide"></h1>
<div id="who" class="hide"></div>
<div id="bubble" aria-live="polite">👋</div>
<div id="actor" role="button" tabindex="0" aria-label="Tickle the bunny"></div>
<i id="cake" class="hide" hidden></i><i id="arms" hidden></i><i id="hat" class="hide" hidden></i>
<div id="sign" class="hide">With lots of love,<br>From Your Best Friend, Surya ❤️</div>
<button id="go" class="hide"></button>
</main>
<div id="wipe">🎁</div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
const NAME = "Sneha";

const $=id=>document.getElementById(id), R=(a,b)=>a+Math.random()*(b-a), pick=a=>a[Math.random()*a.length|0];
const body=document.body, bubble=$("bubble"), actor=$("actor"), go=$("go"), COL=["#ff5c9d","#b388ff","#6ec6ff","#ffb38a","#ffd54f"];
let scene=1, run=0;

/* sound: everything is synthesized, no files */
let AC, out, muted=false;
function tone(f,t,d,type="triangle",v=.12,to){
  if(!AC)return; const o=AC.createOscillator(), g=AC.createGain(), s=AC.currentTime+t;
  o.type=type; o.frequency.setValueAtTime(f,s); if(to)o.frequency.exponentialRampToValueAtTime(to,s+d);
  g.gain.setValueAtTime(v,s); g.gain.exponentialRampToValueAtTime(.001,s+d);
  o.connect(g).connect(out); o.start(s); o.stop(s+d);
}
const boing=()=>tone(160,0,.45,"sine",.3,720), ding=()=>{tone(880,0,.15);tone(1320,.09,.25)}, popS=()=>tone(600,0,.12,"square",.1,90);
function song(){
  const n=[392,392,440,392,523,494, 392,392,440,392,587,523, 392,392,784,659,523,494,440, 698,698,659,523,587,523],
        l=[.75,.25,1,1,1,2, .75,.25,1,1,1,2, .75,.25,1,1,1,1,2, .75,.25,1,1,1,2];
  let t=0; n.forEach((f,i)=>{const d=l[i]*.48; tone(f,t,d*1.1,"triangle",.07); tone(f/2,t,d,"sine",.035); t+=d});
  setTimeout(song,(t+1.2)*1000);
}
function startAudio(){
  if(AC){AC.resume();return}
  const C=window.AudioContext||window.webkitAudioContext; if(!C)return;
  AC=new C(); out=AC.createGain(); out.connect(AC.destination); song(); $("mute").textContent="🔊 Sound on";
}
$("mute").onclick=()=>{
  if(!AC)return startAudio();
  muted=!muted; out.gain.value=muted?0:1; $("mute").textContent=muted?"🔇 Muted":"🔊 Sound on";
};
addEventListener("click",e=>{if(e.target.id!=="mute")startAudio()},true);

/* pre-rendered lightweight flower sprites for smooth 60fps bursts */
const flowerPalettes=[
  ["#ff6fa5","#ffc2d9","#ffe066"],
  ["#ff9f43","#ffd3a5","#fff1c1"],
  ["#b388ff","#e0c9ff","#ffe066"],
  ["#ff5c8a","#ff9ebb","#ffea70"],
  ["#fff6f0","#ffd6e7","#ffb703"]
];
const flowerSprites=flowerPalettes.map(([petal,inner,center])=>{
  const c=document.createElement("canvas");
  c.width=c.height=48;
  const g=c.getContext("2d");
  g.translate(24,24);
  const petals=5;
  for(let i=0;i<petals;i++){
    g.save();
    g.rotate(i/petals*Math.PI*2);
    g.fillStyle=petal;
    g.beginPath();
    g.ellipse(0,-10,6.5,10,0,0,Math.PI*2);
    g.fill();
    g.fillStyle=inner;
    g.beginPath();
    g.ellipse(0,-8,3,5,0,0,Math.PI*2);
    g.fill();
    g.restore();
  }
  g.fillStyle=center;
  g.beginPath();
  g.arc(0,0,5.5,0,Math.PI*2);
  g.fill();
  return c;
});

/* confetti, fireworks, hearts, and smooth flowers */
const cv=$("fx"), cx=cv.getContext("2d"); let P=[];
const size=()=>{cv.width=innerWidth;cv.height=innerHeight}; size(); addEventListener("resize",size);
function burst(x,y,n,k="c"){
  const color=pick(COL);
  for(let i=0;i<n;i++){
    if(k=="fl"){
      const a=R(-Math.PI*0.95,-Math.PI*0.05)+R(-.8,.8);
      const s=R(4,12);
      P.push({
        k:"fl",x,y,
        vx:Math.cos(a)*s,
        vy:Math.sin(a)*s-R(1,4),
        life:Math.round(R(110,180)),
        maxLife:180,
        r:R(0,6.28),
        rv:R(-.09,.09),
        sway:R(0,6.28),
        swaySpeed:R(.04,.08),
        sz:R(20,34),
        img:pick(flowerSprites)
      });
    } else {
      const a=R(0,6.28), s=k=="f"?R(2,6):R(1,9);
      P.push({k,x,y,vx:Math.cos(a)*s,vy:Math.sin(a)*s-(k=="c"?4:0),life:k=="c"?130:70,c:k=="f"?color:pick(COL),r:R(0,6)});
    }
  }
}
(function draw(){
  cx.clearRect(0,0,cv.width,cv.height);
  P=P.filter(p=>--p.life>0);
  for(const p of P){
    if(p.k=="fl"){
      p.sway+=p.swaySpeed;
      p.vx*=.98;
      p.vy=Math.min(p.vy+.14,3.8);
      p.x+=p.vx+Math.sin(p.sway)*1.1;
      p.y+=p.vy;
      p.r+=p.rv;
      const alpha=p.life<35?p.life/35:1;
      cx.save();
      cx.globalAlpha=alpha;
      cx.translate(p.x,p.y);
      cx.rotate(p.r);
      cx.drawImage(p.img,-p.sz/2,-p.sz/2,p.sz,p.sz);
      cx.restore();
    } else {
      p.x+=p.vx;p.y+=p.vy;p.vx*=.97;
      p.vy=p.vy*.97+(p.k=="h"?-.08:p.k=="f"?.05:.22);
      p.r+=.15;
      cx.save();cx.translate(p.x,p.y);cx.globalAlpha=Math.min(1,p.life/35);cx.fillStyle=p.c;
      if(p.k=="c"){cx.rotate(p.r);cx.fillRect(-5,-3,10,6*Math.cos(p.r))}
      else if(p.k=="h"){cx.font="22px serif";cx.fillText("♥",0,0)}
      else{cx.shadowColor=p.c;cx.shadowBlur=10;cx.beginPath();cx.arc(0,0,3,0,7);cx.fill()}
      cx.restore();
    }
  }
  requestAnimationFrame(draw);
})();
const party=()=>{[.15,.5,.85].forEach(x=>burst(innerWidth*x,innerHeight*.6,45))};

/* daylight sky, evening for the finale */
const SKY=[["#74b9ee","#c4e6fb","#fff1da"],["#5aaeea","#b5e0fa","#f4f9e8"],["#3a4180","#c77a92","#ffcf9a"]];
const bg=$("bg"),b=bg.getContext("2d"),CL=Array.from({length:9},()=>[Math.random(),R(.05,.32),R(50,110)]);
let painted="";
(function back(){
 const w=innerWidth,h=innerHeight,key=[w,h,scene].join();
 if(key!=painted){painted=key;bg.width=w;bg.height=h;
  const g=b.createLinearGradient(0,0,0,h*.55);SKY[scene-1].forEach((c,i)=>g.addColorStop(i/2,c));b.fillStyle=g;b.fillRect(0,0,w,h);
  for(const[x,y,r]of CL)for(let i=0;i<14;i++){const u=Math.sin(i/13*Math.PI),px=x*w+(i-7)*r*.2,py=y*h-u*r*.3+(i%3)*7,q=r*(.25+.3*u),c=b.createRadialGradient(px,py,0,px,py,q);
   c.addColorStop(0,scene==3?"#ffd9d055":"#ffffffa0");c.addColorStop(1,"#ffffff00");b.fillStyle=c;b.fillRect(px-q,py-q,q*2,q*2)}}
 requestAnimationFrame(back);
})();

/* natural floating balloons with curved strings — pop into smooth flowers! */
const bCol=["#f472b6","#a78bfa","#60a5fa","#fb923c","#facc15","#f87171","#34d399"];
for(let i=0;i<10;i++){
  const wrap=document.createElement("div");
  const bl=document.createElement("div");
  const scale=R(.72,1.12);
  wrap.className="f";
  bl.className="b";
  bl.style.setProperty("--c",pick(bCol));
  bl.style.opacity=R(.82,.96).toFixed(2);
  bl.style.transform=`scale(${scale.toFixed(2)})`;
  bl.innerHTML=`<svg viewBox="0 0 20 62"><path d="M10,0 Q${Math.round(R(2,8))},20 10,36 T10,62" fill="none" stroke="rgba(255,255,255,0.65)" stroke-width="1.4" stroke-linecap="round"/></svg>`;
  wrap.append(bl);
  wrap.style.left=R(2,92)+"%";
  const d=R(14,26), dd=R(5,9);
  wrap.style.animationDuration=`${d}s, ${dd}s`;
  wrap.style.animationDelay=`-${R(0,d)}s, -${R(0,dd)}s`;
  bl.onclick=(e)=>{
    e.stopPropagation();
    const r=bl.getBoundingClientRect();
    burst(r.x+r.width/2,r.y+r.height/2,26,"fl");
    popS();
    wrap.style.visibility="hidden";
    setTimeout(()=>wrap.style.visibility="",4500);
  };
  $("sky").append(wrap);
}

/* the bunny */
let mode="smile",talk=0,mx=0,my=0,poke=-1e4,moved=-1e4;
function mouthFill(m){mode=m;talk=performance.now()+1600}
function anim(c){actor.classList.remove("jump","enter","dance","shake","happy");void actor.offsetWidth;if(c)actor.classList.add(...c.split(" "))}
addEventListener("pointermove",e=>{mx=e.clientX/innerWidth-.5;my=e.clientY/innerHeight-.5;moved=performance.now()});
try{(()=>{
const T=THREE,ren=new T.WebGLRenderer({antialias:true,alpha:true});
ren.setPixelRatio(Math.min(devicePixelRatio,1.75));ren.shadowMap.enabled=true;ren.shadowMap.type=T.PCFSoftShadowMap;
ren.outputEncoding=T.sRGBEncoding;ren.toneMapping=T.ACESFilmicToneMapping;ren.toneMappingExposure=1.08;
ren.domElement.style.cssText="position:fixed;left:0;top:0;pointer-events:none";
document.body.insertBefore(ren.domElement,$("sky"));
const W=new T.Scene(),cam=new T.PerspectiveCamera(30,1,.1,60);

const mat=(c,r=.75,o={})=>new T.MeshStandardMaterial({color:new T.Color(c).convertSRGBToLinear(),roughness:r,metalness:0,...o});
const plush=(c,r=.96)=>new T.MeshPhysicalMaterial({color:new T.Color(c).convertSRGBToLinear(),roughness:r,metalness:0,sheen:new T.Color("#fff5ee").convertSRGBToLinear(),clearcoat:0});
const ball=new T.SphereGeometry(1,40,28),cyl=(a,b,h)=>new T.CylinderGeometry(a,b,h,36),arc=r=>new T.TorusGeometry(r,.028,10,30,Math.PI);
function add(p,g,m,x=0,y=0,z=0,a=1,b=a,c=a){const o=new T.Mesh(g,m);o.position.set(x,y,z);o.scale.set(a,b,c);o.castShadow=o.receiveShadow=true;p.add(o);return o}
const grp=(p,x=0,y=0,z=0)=>{const g=new T.Group();g.position.set(x,y,z);p.add(g);return g};

const fur=plush("#e8be98",.96),white=plush("#fbf4ec",.95),pink=mat("#f38ca6",.65),dark=mat("#1c1118",.25),lip=mat("#9c3352",.55),gold=mat("#f7ca57",.32,{metalness:.55}),violet=mat("#8e64e6",.45,{metalness:.1}),eyeW=mat("#fff",.25),iris=mat("#623d96",.2),blush=mat("#f57c98",.8,{transparent:true,opacity:.45}),glint=new T.MeshBasicMaterial({color:0xffffff});

W.fog=new T.Fog(0xfff1da,16,42);
const hemi=new T.HemisphereLight(0xe4f3ff,0x5f8540,.95);
const sun=new T.DirectionalLight(0xfff1d6,1.45);
sun.position.set(4,7.5,5.5);sun.castShadow=true;sun.shadow.mapSize.set(1024,1024);sun.shadow.radius=4;
const rim=new T.DirectionalLight(0xffe6d0,.45);rim.position.set(-4,3,-4);
W.add(hemi,sun,rim);

const bun=grp(W);
add(bun,ball,fur,0,-.8,0,.69,.8,.62);
const chest=add(bun,ball,white,0,-.85,.44,.47,.57,.23),tail=add(bun,ball,white,0,-1.2,-.66,.31);
const feet=[-1,1].map(s=>{const f=grp(bun,s*.4,-1.75,.15);add(f,ball,fur,0,0,0,.3,.21,.52);add(f,ball,pink,0,0,.48,.13,.1,.06);for(const x of[-.12,0,.12])add(f,ball,pink,x,.13,.43,.045);return f});
for(const s of[-1,1])add(bun,ball,violet,s*.19,-.2,.57,.2,.13,.08).rotation.z=s*.25;
add(bun,ball,gold,0,-.2,.63,.09);
const[AL,AR]=[-1,1].map(s=>{const a=grp(bun,s*.56,-.38);add(a,ball,fur,0,-.34,0,.2,.44,.2);add(a,ball,white,0,-.72,0,.21);return a});
const head=grp(bun,0,-.1);
add(head,ball,fur,0,.75,0,.88,.77,.79);
const nose=add(head,ball,pink,0,.66,.87,.115,.085,.075),eyes=grp(head,0,.92),joy=grp(head,0,.9,.8),pupils=[];
for(const s of[-1,1]){const x=s*.31;
 add(head,ball,white,s*.22,.5,.66,.3,.23,.2);
 add(head,new T.BoxGeometry(1,1,1),eyeW,s*.052,.33,.81,.095,.14,.05);
 for(const k of[-1,1])add(head,cyl(.006,.006,.4),white,s*.66,.5+k*.07,.7).rotation.z=Math.PI/2+s*k*.18;
 add(eyes,ball,eyeW,x,0,.67,.2,.23,.11);
 const p=grp(eyes,x);pupils.push(p);
 add(p,ball,iris,0,0,.75,.135,.155,.06);add(p,ball,dark,0,0,.795,.085,.1,.035);add(p,ball,glint,.05,.06,.84,.036);add(p,ball,glint,-.04,-.05,.835,.018);
 add(joy,arc(.14),dark,x);
 add(head,ball,mat("#9c6e53"),x,1.24,.61,.14,.026,.045).rotation.z=-s*.2;
 add(head,ball,blush,s*.61,.62,.55,.15,.09,.06).rotation.y=s*.7}
const smile=add(head,arc(.13),lip,0,.3,.76);smile.rotation.z=Math.PI;
const open=add(head,ball,lip,0,.19,.7);
const ears=[-1,1].map(s=>{const e=grp(head,s*.4,1.35,-.05);add(e,ball,fur,0,.38,0,.22,.49,.13);add(e,ball,pink,0,.4,.095,.11,.36,.06);const tip=grp(e,0,.7);add(tip,ball,fur,0,.24,0,.21,.42,.12);add(tip,ball,pink,0,.2,.09,.1,.28,.05);return{e,tip,s}});
const hat=grp(head,0,1.72,.12);add(hat,new T.ConeGeometry(.28,.62,36),violet);add(hat,ball,gold,0,.36,0,.09);

const cake=grp(bun,0,-1.1,1),flames=grp(cake),glow=new T.PointLight(0xff9a30,2,4);
cake.scale.setScalar(.85);glow.position.set(0,.95,.2);cake.add(glow);
add(cake,cyl(.74,.74,.06),gold,0,-.04);add(cake,cyl(.6,.6,.4),mat("#ff9cc4",.55),0,.19);add(cake,cyl(.62,.62,.1),mat("#fff2e0",.5),0,.42);
for(let i=0;i<14;i++){const a=i/14*6.283;add(cake,ball,white,Math.cos(a)*.56,.47,Math.sin(a)*.56,.07)}
const wax=mat("#8fe0ff",.45),fire=new T.MeshBasicMaterial({color:0xffc24a});
for(const x of[-.25,0,.25]){add(cake,cyl(.035,.035,.3),wax,x,.6);add(flames,ball,fire,x,.85,0,.06,.12,.06)}

/* softer natural garden */
const GY=-1.96,dummy=new T.Object3D(),wind={value:0};
const many3=(g,m,n,set,color)=>{const I=new T.InstancedMesh(g,m,n);for(let i=0;i<n;i++){dummy.rotation.set(0,0,0);dummy.scale.set(1,1,1);set(dummy,i);dummy.updateMatrix();I.setMatrixAt(i,dummy.matrix);if(color)I.setColorAt(i,new T.Color(color(i)).convertSRGBToLinear())}I.receiveShadow=true;W.add(I);return I};

const gc=document.createElement("canvas");gc.width=gc.height=256;const gx2=gc.getContext("2d");
const grd=gx2.createRadialGradient(128,128,15,128,128,128);
grd.addColorStop(0,"#74ad4a");grd.addColorStop(.55,"#5a913a");grd.addColorStop(1,"#3f702b");
gx2.fillStyle=grd;gx2.fillRect(0,0,256,256);
const groundTex=new T.CanvasTexture(gc);groundTex.encoding=T.sRGBEncoding;
add(W,new T.CircleGeometry(40,64),new T.MeshStandardMaterial({map:groundTex,roughness:.98}),0,GY).rotation.x=-Math.PI/2;

const grassM=mat("#fff",.92,{side:T.DoubleSide});
grassM.onBeforeCompile=s=>{
  s.uniforms.wind=wind;
  s.vertexShader="uniform float wind;\n"+s.vertexShader.replace("#include <begin_vertex>",
    "#include <begin_vertex>\nfloat sway=sin(wind*1.5+instanceMatrix[3].x*.6+instanceMatrix[3].z*.5)*position.y*position.y;\ntransformed.x+=sway*1.2;\ntransformed.z+=sway*.45;");
};
const bladeGeo=new T.PlaneGeometry(.055,.32,1,3);
const bp=bladeGeo.attributes.position;
for(let i=0;i<bp.count;i++){
  const y=bp.getY(i)+.16;
  const frac=y/.32;
  bp.setY(i,y);
  bp.setX(i,bp.getX(i)*(1-frac*.88));
  bp.setZ(i,frac*frac*.09);
}
bladeGeo.computeVertexNormals();
many3(bladeGeo,grassM,8500,d=>{
  d.position.set(R(-14,14),GY,R(-9,6.5));
  d.rotation.set(R(-.15,.15),R(0,6.283),R(-.15,.15));
  const sc=R(.6,1.35);d.scale.set(R(.7,1.2),sc,1);
},()=>pick(["#6aa340","#78b049","#588f35","#86ba52","#4e8230"]));

const leafy=mat("#fff",.88,{side:T.DoubleSide});
const sh=new T.Shape();for(let i=0;i<=60;i++){const a=i/60*6.283,r=.045+.045*Math.abs(Math.cos(a*2.5));sh[i?"lineTo":"moveTo"](Math.cos(a)*r,Math.sin(a)*r)}
const spots=[];for(let k=0;k<70;k++){const px=R(-12,12),pz=R(-7,5),hue=pick(["#ff7ca8","#fff6f0","#ffd95e","#bfa0ff","#ff9f5c"]);for(let i=0;i<9;i++){const x=px+R(-.7,.7),z=pz+R(-.6,.6);if(Math.abs(x)>1.6||z<-1.6)spots.push([x,GY+R(.16,.38),z,hue,R(.8,1.3)])}}
many3(new T.ShapeGeometry(sh),leafy,spots.length,(d,i)=>{const[x,y,z,,s]=spots[i];d.position.set(x,y,z);d.rotation.set(-.8,0,R(0,6));d.scale.setScalar(s)},i=>spots[i][3]);
many3(new T.SphereGeometry(.026,6,5),mat("#f5c242",.75),spots.length,(d,i)=>{const[x,y,z]=spots[i];d.position.set(x,y+.01,z+.015)});
many3(new T.CylinderGeometry(.007,.007,1,4),mat("#4a7d31",.95),spots.length,(d,i)=>{const[x,y,z]=spots[i];d.position.set(x,(y+GY)/2,z-.01);d.scale.y=y-GY});

const puffGeo=new T.SphereGeometry(1,16,12);
const puffMat=mat("#fff",.95);
const treePuffs=[];
for(let x=-18;x<=18;x+=1.8){
  treePuffs.push([x,GY+.55,-9+R(-.5,.5),R(.85,1.25),pick(["#3d7533","#4a853c","#33662c"])]);
  treePuffs.push([x+R(-.4,.4),GY+.95,-9.3+R(-.4,.4),R(.6,.95),pick(["#4f8f3f","#5c9e48","#437d35"])]);
}
for(let x=-15;x<=15;x+=3.8){
  const h=R(2.2,3.4),z=R(-14,-11.2);
  add(W,new T.CylinderGeometry(.15,.26,h,10),mat("#6e4c34",.98),x,GY+h/2,z);
  const cx2=x,cy2=GY+h+.3;
  treePuffs.push([cx2,cy2,z,R(1.3,1.65),"#3a7030"]);
  for(let k=0;k<6;k++){
    const ang=k/6*6.283+R(-.3,.3);
    treePuffs.push([cx2+Math.cos(ang)*R(.65,1.05),cy2+R(-.1,.65),z+Math.sin(ang)*R(.55,.85),R(.85,1.2),pick(["#4a873a","#5b9c46","#3e7833","#6aa850"])]);
  }
  treePuffs.push([cx2,cy2+R(.85,1.15),z+R(-.2,.2),R(.9,1.15),pick(["#66a84c","#74b556"])]);
}
const treeMesh=many3(puffGeo,puffMat,treePuffs.length,(d,i)=>{
  const[x,y,z,r]=treePuffs[i];
  d.position.set(x,y,z);
  d.scale.set(r*R(.95,1.15),r*R(.82,1.0),r*R(.9,1.1));
},i=>treePuffs[i][4]);
treeMesh.castShadow=true;

/* decorations + Happy Birthday poster on the center sticks */
const party3=["#ff6fa5","#ffd23f","#5ec8f2","#b98cff","#ff8a4c"].map(c=>mat(c,.45,{side:T.DoubleSide}));
const tri=new T.Shape();tri.moveTo(-.17,0);tri.lineTo(.17,0);tri.lineTo(0,-.36);
const flag=new T.ShapeGeometry(tri),flags=[],loons=[];
for(const x of[-9,-3,3,9])add(W,new T.CylinderGeometry(.06,.08,4.6,10),mat("#8f6342",.95),x,GY+2.3,-2.2);
for(const x0 of[-9,-3,3]){const sag=p=>new T.Vector3(x0+p*6,2.6-Math.sin(p*Math.PI)*.6,-2.2);
 W.add(new T.Line(new T.BufferGeometry().setFromPoints(Array.from({length:21},(_,i)=>sag(i/20))),new T.LineBasicMaterial({color:0xffffff})));
 for(let i=0;i<14;i++){const v=sag((i+.5)/14);flags.push(add(W,flag,party3[i%5],v.x,v.y,v.z))}}

/* Happy Birthday banner poster tied between the two center sticks (-3 and 3) */
const pc=document.createElement("canvas");pc.width=1024;pc.height=340;const px=pc.getContext("2d");
const pg=px.createLinearGradient(0,0,1024,340);
pg.addColorStop(0,"#fff5f9");pg.addColorStop(.5,"#fffbe8");pg.addColorStop(1,"#f2ecff");
px.fillStyle=pg;px.fillRect(0,0,1024,340);
px.strokeStyle="#ff6fa5";px.lineWidth=18;px.strokeRect(12,12,1000,316);
px.strokeStyle="#ffd23f";px.lineWidth=6;px.strokeRect(28,28,968,284);
for(let i=0;i<26;i++){px.fillStyle=["#ff6fa5","#ffd23f","#5ec8f2","#b98cff","#ff8a4c"][i%5];px.beginPath();px.arc(60+Math.random()*904,52+Math.random()*236,5+Math.random()*7,0,7);px.fill()}
px.textAlign="center";px.textBaseline="middle";
px.font="700 112px Fredoka,system-ui,sans-serif";
px.fillStyle="#e83e8c";px.shadowColor="rgba(123,63,160,0.28)";px.shadowBlur=12;px.shadowOffsetY=6;
px.fillText("HAPPY",512,126);
px.fillStyle="#7c4dff";
px.fillText("BIRTHDAY!",512,238);
const pTex=new T.CanvasTexture(pc);pTex.encoding=T.sRGBEncoding;
const posterMat=new T.MeshStandardMaterial({map:pTex,roughness:.75,side:T.DoubleSide});
const poster=add(W,new T.PlaneGeometry(5.6,1.86),posterMat,0,1.65,-2.16);
poster.castShadow=false;

for(const x of[-3,3])[[0,3.05,0],[-.36,2.65,.15],[.37,2.7,.1]].forEach(([dx,y,dz],i)=>loons.push([add(W,ball,party3[(i+(x>0?2:0))%5],x+dx,y,-2.1+dz,.32,.4,.32),x+dx,y]));
const cube=new T.BoxGeometry(1,1,1),ribbon=mat("#fff4d6",.45);
for(const[x,z,s,n]of[[-2.1,.3,.6,0],[2.1,0,.75,2],[2.65,.8,.45,3]]){const y=GY+s/2;add(W,cube,party3[n],x,y,z,s);add(W,cube,ribbon,x,y,z,s*1.03,s*1.03,s*.16);add(W,cube,ribbon,x,y,z,s*.16,s*1.03,s*1.03);for(const k of[-1,1])add(W,ball,ribbon,x+k*s*.14,GY+s*1.08,z,s*.16,s*.09,s*.09).rotation.z=k*.5}
const flies=[0,1,2,3,4,5].map(i=>{const g=grp(W);return{g,wings:[-1,1].map(s=>{const p=grp(g);add(p,new T.CircleGeometry(.1,10),party3[i%5],s*.1,0,0,1,.8,1).rotation.x=-Math.PI/2;return p})}});
const hs=new T.Shape();hs.moveTo(0,-.9);hs.bezierCurveTo(-1.6,.1,-.8,1.3,0,.45);hs.bezierCurveTo(.8,1.3,1.6,.1,0,-.9);
const hg=new T.ExtrudeGeometry(hs,{depth:.3,bevelSize:.16,bevelThickness:.16,bevelSegments:4});hg.center();
const hearts=Array.from({length:12},(_,i)=>{const m=mat(i%2?"#ff4f93":"#a96bff",.35);m.emissive.copy(m.color).multiplyScalar(.25);const o=add(W,hg,m,(i%2?1:-1)*R(1.5,3.8),0,R(-1.6,.6),R(.13,.24));o.castShadow=false;return o});

/* lifelike motion */
let last,since=0,prev=0,dt=0,outAt=null,jumpAt=null,inAt=null,sized,box,nextBlink=2,blinkAt=-9,nextGaze=3,gx=0,gy=0,py=0;
const S={},spr=(k,to,f=120,d=15)=>{const s=S[k]??={x:to,v:0};s.v+=((to-s.x)*f-s.v*d)*dt;s.x+=s.v*dt;return s.x},ease=x=>x*x*(3-2*x);
(function frame(ms){
 const t=ms/1000,has=c=>actor.classList.contains(c),on=id=>!$(id).classList.contains("hide");
 dt=Math.min((ms-prev)/1000,.033);prev=ms;wind.value=t;
 const vw=innerWidth,vh=innerHeight,main=actor.parentElement;
 if(vw+","+vh!=sized){sized=vw+","+vh;ren.setSize(vw,vh)}
 const now=[actor.offsetLeft+main.offsetLeft,actor.offsetTop+main.offsetTop-main.scrollTop,actor.clientWidth,actor.clientHeight];
 box=box?box.map((v,i)=>v+(now[i]-v)*(1-Math.exp(-dt*7))):now;
 cam.setViewOffset(box[2],box[3],-box[0],-box[1],vw,vh);
 if(last!=scene){last=scene;since=t;const eve=scene==3;W.fog.color.set(["#fff1da","#f4f9e8","#e6a592"][scene-1]);sun.color.set(eve?"#ffb380":"#fff1d6");sun.intensity=eve?1:1.45;hemi.intensity=eve?.6:.95}
 cam.position.set(Math.sin(t*.35)*.35,1.5+Math.sin(t*.23)*.08,10.8+2.5*Math.exp(-(t-since)*1.6));cam.lookAt(0,.35,0);
 if(!has("out"))outAt=null;else outAt??=ms;
 if(!has("jump"))jumpAt=null;else jumpAt??=ms;
 if(!has("enter"))inAt=null;else inAt??=ms;
 const holding=on("cake"),dance=has("dance"),poked=ms-poke<900,blow=outAt!==null&&ms-outAt<700,happy=has("happy")||poked;
 const j=jumpAt===null?1:Math.min((ms-jumpAt)/1200,1),en=inAt===null?1:Math.min((ms-inAt)/1800,1);
 const u=Math.min(Math.max((j-.18)/.67,0),1),air=Math.sin(u*Math.PI),crouch=j<.18?Math.sin(j/.18*Math.PI):j>.85?Math.sin((j-.85)/.15*Math.PI):0;
 const hop=dance||poked?Math.abs(Math.sin(t*6))*.18:en<1?Math.abs(Math.sin(en*Math.PI*4))*.45*(1-en*.5):0;
 const y=hop+air*1.1,vy=dt?(y-py)/dt:0;py=y;
 const breath=Math.sin(t*2.2)*.012;
 const sq=spr("sq",1-crouch*.2+(y>.01?Math.min(Math.abs(vy)*.025,.08):0)+breath,300,20);
 bun.position.set(-7*(1-en)**2,y+(sq-1)*1.9,0);bun.scale.set(2-sq,sq,2-sq);
 const c=(t-since)%8,tw=holding&&!blow&&c>6.5?(c-6.5)/1.5:0;
 bun.rotation.y=spr("ry",mx*.5+(holding?Math.sin(t*1.1)*.2:0)+(en<1?.6:0),50,12)+(ease(u<1?u:0)+ease(tw))*6.283;
 bun.rotation.z=spr("rz",dance?Math.sin(t*4.5)*.14:Math.sin(t*.8)*.015);
 if(t>nextGaze){nextGaze=t+R(1.5,4);gx=R(-.4,.4);gy=R(-.2,.2)}
 const idle=ms-moved>2500,lx=idle?gx:mx,ly=idle?gy:my;
 const ex=spr("ex",lx*.08,220,24),ey=spr("ey",-ly*.06,220,24);
 pupils.forEach((p,i)=>p.position.set((i?.31:-.31)+ex,ey,0));
 head.rotation.set(spr("hx",ly*.25+(blow?.35:0)+crouch*.2),spr("hy",has("shake")?Math.sin(t*13)*.6:lx*.45,140,16),spr("hz",Math.sin(t*1.5)*.07+(poked?Math.sin(t*20)*.14:0)+(dance?Math.sin(t*4.5+1)*.12:0),140,14));
 if(t>nextBlink){blinkAt=t;nextBlink=t+(Math.random()<.2?.28:R(2,5))}
 const bk=(t-blinkAt)/.18;
 eyes.visible=!happy||blow;joy.visible=!eyes.visible;eyes.scale.y=blow?.1:bk<1?1-Math.sin(bk*Math.PI)*.92:1;
 nose.scale.y=.085+(Math.sin(t*.9)>.7?Math.sin(t*16)*.012:0);
 chest.scale.set(.47+breath,.57+breath,.23+breath*2);
 tail.position.x=Math.sin(t*9)*(happy||dance?.1:.015);
 smile.visible=mode=="smile"&&!blow&&!poked;open.visible=!smile.visible;
 const yap=ms<talk?Math.abs(Math.sin(t*13)*Math.sin(t*7.3))*.09:0;
 open.scale.set(mode=="o"||blow?.08:.15,blow?.09:.05+yap,.07);
 for(const{e,tip,s}of ears){
  const flap=spr("ear"+s,Math.max(-.5,Math.min(.5,-vy*.12))+Math.sin(t*1.7+s)*.03,90,7);
  e.rotation.set(flap,0,-s*spr("ez"+s,.18+(dance?Math.sin(t*9)*.15:Math.sin(t*1.7+s)*.04),90,9));
  const twitch=Math.sin(t*1.3+s*2)>.97?Math.sin(t*30)*.2:0;
  tip.rotation.z=spr("tip"+s,(s>0?-(happy||dance?.2:.95):.05)+twitch,100,9);tip.rotation.x=flap*1.4}
 const d=dance?Math.sin(t*9)*.35:0,up=dance||poked||air>.2;
 AL.rotation.set(spr("ax",holding?-1:0),0,spr("al",holding?.1:up?-2.3+d:-.4));
 AR.rotation.set(S.ax.x,0,spr("ar",holding?-.1:up?2.3+d:2.35+Math.sin(t*7)*.3));
 feet.forEach((f,i)=>f.position.y=-1.75+(dance?Math.max(0,Math.sin(t*9+i*3.14))*.2:0));
 cake.visible=holding;hat.visible=on("hat");flames.visible=outAt===null||ms-outAt<450;
 glow.intensity=flames.visible?1.8+Math.sin(t*17)*.2+Math.random()*.2:0;
 flames.children.forEach((f,i)=>{f.scale.y=.12+Math.sin(t*20+i*2)*.02;f.position.x=(i-1)*.25+(blow?.06:Math.sin(t*7+i)*.008)});
 flags.forEach((f,i)=>f.rotation.x=Math.sin(t*2.4+i*.5)*.3);
 poster.rotation.x=Math.sin(t*1.6)*.04;
 loons.forEach(([o,x,h],i)=>{o.position.x=x+Math.sin(t*.9+i)*.08;o.position.y=h+Math.sin(t*1.4+i*2)*.07});
 flies.forEach(({g,wings},i)=>{const a=t*.3+i*2;g.position.set(Math.sin(a)*(2+i*.5),.3+Math.sin(t*.9+i)*.6+Math.sin(t*5+i)*.04,Math.cos(t*.4+i)*1.2-1);g.rotation.set(.6,0,-Math.cos(a)*.3);
  wings.forEach((p,k)=>p.rotation.z=(k?-1:1)*Math.sin(t*14+i)*(.6+.35*Math.sin(t*1.3+i)))});
 hearts.forEach((o,i)=>{o.position.y=-1+(t*(.3+i%3*.12)+i*.7)%7;o.rotation.set(0,Math.sin(t*1.2+i)*.9,Math.sin(t*.8+i)*.2)});
 ren.render(W,cam);requestAnimationFrame(frame);
})(0);
})()}catch(e){actor.textContent="🐰";actor.style.fontSize="9rem"}

function say(t,m="open"){bubble.textContent=t;bubble.classList.remove("pop");void bubble.offsetWidth;bubble.classList.add("pop");mouthFill(m);ding()}
const wait=ms=>new Promise(r=>setTimeout(r,ms));
function button(t){go.textContent=t;go.classList.remove("hide")}

async function scene1(){
  const me=++run; mouthFill("smile"); anim("enter"); boing();
  await wait(500); if(me!=run)return; say("Heyyyy! Wait a minute! 👀","o");
  await wait(2200); if(me!=run)return; say("I have something SUPER SPECIAL for you!"); button("Let's Go! 🚀");
}
async function scene2(){
  const me=++run; anim("enter"); boing(); say("Ta-daaa! 🐰");
  const lines=[["Are you ready? 🤔","o","dance"],["No no... Not that ready!","smile","shake"],["Someone special is waiting for a birthday surprise! 🎉","open","dance happy"],["And guess what? IT'S YOUUU! 😍","open","dance happy"]];
  for(let i=0;i<lines.length;i++){
    await wait(2600); if(me!=run)return;
    const [t,m,a]=lines[i]; say(t,m); anim(a); if(i==1)boing(); if(i>1)party();
  }
  button("Open Your Surprise 💗");
}
async function scene3(){
  const me=++run; anim("happy"); bubble.classList.add("hide");
  $("cake").classList.remove("hide"); $("arms").classList.add("hide"); $("title").classList.remove("hide");
  if(NAME){$("who").textContent=NAME+" 💖";$("who").classList.remove("hide")}
  mouthFill("open"); party();
  (function fire(){if(me!=run)return;burst(R(.1,.9)*innerWidth,R(.08,.45)*innerHeight,60,"f");tone(R(80,140),0,.3,"sine",.12,40);setTimeout(fire,R(600,1300))})();
  await wait(2200); if(me!=run)return; bubble.classList.remove("hide");
  say("Wishing you endless happiness, laughter, success and all the beautiful things in the world!");
  await wait(3500); if(me!=run)return; $("sign").classList.remove("hide"); button("Watch again 🔁");
  await wait(600); $("sign").scrollIntoView({behavior:"smooth",block:"nearest"});
  await wait(3000); if(me==run)say("Psst! Tap the cake to blow out the candles 🕯️","smile");
}

go.onclick=async()=>{
  go.classList.add("hide"); run++; boing(); tone(95,0,1.4,"sine",.35,30);
  if(scene==1){anim("jump happy");burst(innerWidth/2,innerHeight*.65,80);await wait(1200)}
  $("wipe").textContent=["🎈","🎂","💗"][scene-1]; $("wipe").classList.add("on"); await wait(700);
  scene=scene%3+1; body.dataset.s=scene; anim(); actor.classList.remove("out");
  ["title","who","sign","cake"].forEach(i=>$(i).classList.add("hide"));
  bubble.classList.remove("hide"); $("arms").classList.remove("hide"); $("hat").classList.toggle("hide",scene==1);
  bubble.textContent="✨"; document.querySelector("main").scrollTop=0;
  $("wipe").classList.remove("on"); [scene1,scene2,scene3][scene-1]();
};

let taps=0;
function tickle(e){
  if(scene==3&&(e.clientY>actor.getBoundingClientRect().top+actor.clientHeight*.58||e.type=="keydown")){
    const off=actor.classList.toggle("out");
    if(off){tone(900,0,.5,"sawtooth",.05,100);party();say("Yayyy! Now make a wish! 🌠")}else say("Candles lit again! ✨");
    return;
  }
  boing(); poke=performance.now(); actor.animate([{rotate:"-12deg"},{rotate:"12deg"},{rotate:"0deg"}],{duration:350,iterations:2});
  burst(e.clientX||innerWidth/2,e.clientY||innerHeight/2,12,"h");
  if(++taps%5==0){party();say("OK OK, TICKLE OVERLOAD!! 🤣")}else say(pick(["Hehehe, that tickles! 🤭","Hey! My ears! 😤","Boop! 👉","I practised this dance ALL night 😎"]));
}
actor.onclick=tickle;
actor.onkeydown=e=>{if(e.key=="Enter")tickle(e)};

$("title").innerHTML="HAPPIEST BIRTHDAYYYYY!".split(" ").map((w,j)=>'<span class="w">'+[...w].map((c,i)=>`<i style="animation-delay:${(i+j*9)*.07}s">${c}</i>`).join("")+"</span>").join(" ")+'<br><span class="w">🎂🥳❤️</span>';
scene1();
</script>
</body>
</html>
