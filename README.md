# Jersey-mockup-
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>KITFORGE - Jersey Mockup Studio</title>
<style>
:root{--bg:#080d18;--panel:#111a2b;--line:#25334b;--muted:#91a0b8;--blue:#69a7ff;--white:#f4f7fc}
*{box-sizing:border-box}
body{margin:0;background:radial-gradient(circle at 50% -10%,#1b3152 0,#080d18 48%);color:var(--white);font:15px/1.5 Arial,sans-serif}
header{height:70px;padding:0 5%;display:flex;align-items:center;justify-content:space-between;border-bottom:1px solid #ffffff14}
.logo{font-weight:900;letter-spacing:2px;font-size:20px}.logo span{color:var(--blue)}
main{max-width:1200px;margin:auto;padding:28px 20px 60px}
.intro{margin-bottom:22px}.eyebrow{color:var(--blue);font-size:11px;font-weight:800;letter-spacing:2px}
h1{font-size:clamp(27px,5vw,42px);margin:7px 0}.intro p,.note{color:var(--muted)}
.studio{display:grid;grid-template-columns:1.5fr .8fr;gap:18px}
.preview,.controls{background:linear-gradient(145deg,#131e31,#0e1625);border:1px solid var(--line);border-radius:22px;overflow:hidden}
.preview-head{padding:17px 20px;display:flex;justify-content:space-between;align-items:center;border-bottom:1px solid var(--line)}
button{border:1px solid var(--line);background:#17243a;color:var(--white);padding:9px 13px;border-radius:10px;font-weight:700;cursor:pointer}
button.active,button.primary{background:var(--blue);color:#071222}
.stage{min-height:470px;display:grid;place-items:center;padding:25px;background:radial-gradient(ellipse at center,#263b5b,#0d1727)}
#jersey{width:min(82%,390px);height:auto;filter:drop-shadow(0 24px 20px #0007)}
.preview-foot{padding:13px 20px;border-top:1px solid var(--line);display:flex;justify-content:space-between;color:var(--muted);font-size:12px}
.controls{padding:20px}.controls h2{font-size:16px}
.group{margin-bottom:19px}.group label{display:block;color:#b9c6d9;font-size:12px;font-weight:700;margin-bottom:8px}
input,select{width:100%;background:#0b1423;border:1px solid var(--line);border-radius:10px;padding:11px 12px;color:var(--white)}
.colors{display:flex;gap:9px;flex-wrap:wrap}
.swatch{width:30px;height:30px;border-radius:50%;border:2px solid #ffffff50;padding:0}
.swatch.chosen{outline:2px solid var(--blue);outline-offset:3px}
.two{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.actions{display:grid;grid-template-columns:1fr 1fr;gap:9px;margin-top:20px}
.actions button{padding:12px 8px}.note{font-size:11px;margin-top:15px}
footer{text-align:center;color:#71819b;font-size:12px;padding:22px}
@media(max-width:760px){header{padding:0 18px}.studio{grid-template-columns:1fr}.stage{min-height:390px}.controls{padding:17px}}
</style>
</head>
<body>
<header><div class="logo">KIT<span>FORGE</span></div><div>3D-INSPIRED JERSEY MOCKUP STUDIO</div></header>
<main>
<section class="intro">
<div class="eyebrow">DESIGN YOUR KIT</div>
<h1>Your jersey. Your style.</h1>
<p>Create a custom football or futsal jersey mockup.</p>
</section>
<section class="studio">
<div class="preview">
<div class="preview-head">
<strong>Live preview</strong>
<div><button id="frontBtn" class="active" onclick="setSide('front')">Front</button> <button id="backBtn" onclick="setSide('back')">Back</button></div>
</div>
<div class="stage">
<svg id="jersey" viewBox="0 0 420 470">
<defs>
<linearGradient id="fabric" x1="0" x2="1" y1="0" y2="1"><stop offset="0" stop-color="#2784f5"/><stop offset=".5" stop-color="#1762c4"/><stop offset="1" stop-color="#0b347c"/></linearGradient>
<linearGradient id="shade" x1="0" x2="1"><stop stop-color="#fff" stop-opacity=".18"/><stop offset="1" stop-color="#000" stop-opacity=".2"/></linearGradient>
</defs>
<path id="shirt" d="M142 48 L184 28 Q210 48 236 28 L278 48 L365 104 L325 190 L285 168 L285 420 Q210 445 135 420 L135 168 L95 190 L55 104 Z" fill="url(#fabric)" stroke="#ffffff80" stroke-width="3"/>
<path d="M142 48 L184 28 Q210 80 236 28 L278 48 L365 104 L325 190 L285 168 L285 420 Q210 445 135 420 L135 168 L95 190 L55 104 Z" fill="url(#shade)"/>
<path d="M184 29 Q210 78 236 29" fill="none" stroke="#dceaff" stroke-width="8"/>
<g id="frontDesign">
<path d="M110 110 L310 300 M70 145 L270 345" stroke="#ffffff20" stroke-width="25"/>
<text x="210" y="145" text-anchor="middle" fill="#fff" font-size="15" font-weight="800" id="clubFront">YOUR CLUB</text>
<text x="210" y="245" text-anchor="middle" fill="#fff" font-size="42" font-weight="900" id="frontNumber">10</text>
<text x="210" y="275" text-anchor="middle" fill="#fff" font-size="11">KITFORGE</text>
</g>
<g id="backDesign" style="display:none">
<text x="210" y="145" text-anchor="middle" fill="#fff" font-size="17" font-weight="800" id="backName">PLAYER</text>
<text x="210" y="285" text-anchor="middle" fill="#fff" font-size="105" font-weight="900" id="backNumber">10</text>
</g>
</svg>
</div>
<div class="preview-foot"><span id="sideLabel">FRONT VIEW</span><span>MOCKUP PREVIEW</span></div>
</div>
<aside class="controls">
<h2>Customize your jersey</h2>
<div class="group"><label>Jersey type</label><select id="type"><option>Football jersey</option><option>Futsal jersey</option></select></div>
<div class="group"><label>Base color</label><div class="colors">
<button class="swatch chosen" style="background:#1762c4" onclick="setColor('#1762c4','#2784f5',this)"></button>
<button class="swatch" style="background:#d92338" onclick="setColor('#a90e26','#f04455',this)"></button>
<button class="swatch" style="background:#111827" onclick="setColor('#111827','#39465c',this)"></button>
<button class="swatch" style="background:#f4f4f4" onclick="setColor('#cbd5e1','#ffffff',this)"></button>
<button class="swatch" style="background:#13a66b" onclick="setColor('#08794d','#22bd80',this)"></button>
<button class="swatch" style="background:#f2c230" onclick="setColor('#c18a08','#f6d34f',this)"></button>
</div></div>
<div class="group"><label>Club / team name</label><input id="club" maxlength="18" value="YOUR CLUB" oninput="updateText()"></div>
<div class="two">
<div class="group"><label>Player name</label><input id="player" maxlength="14" value="PLAYER" oninput="updateText()"></div>
<div class="group"><label>Number</label><input id="number" type="number" min="0" max="99" value="10" oninput="updateText()"></div>
</div>
<div class="actions"><button class="primary" onclick="downloadPNG()">Export PNG</button><button onclick="resetDesign()">Reset design</button></div>
<p class="note">This starter studio runs in your browser. The preview is a 2D mockup. Accounts, cloud saving, payments and admin features need a backend.</p>
</aside>
</section>
</main>
<footer>© 2026 KITFORGE · CUSTOM JERSEY DESIGN STUDIO</footer>
<script>
let side='front';
function setSide(s){
side=s;
document.getElementById('frontDesign').style.display=s==='front'?'':'none';
document.getElementById('backDesign').style.display=s==='back'?'':'none';
document.getElementById('frontBtn').classList.toggle('active',s==='front');
document.getElementById('backBtn').classList.toggle('active',s==='back');
document.getElementById('sideLabel').textContent=s.toUpperCase()+' VIEW';
}
function setColor(dark,light,el){
document.getElementById('shirt').setAttribute('fill',dark);
document.querySelector('#fabric stop:first-child').setAttribute('stop-color',light);
document.querySelectorAll('.swatch').forEach(x=>x.classList.remove('chosen'));
el.classList.add('chosen');
}
function updateText(){
let club=document.getElementById('club').value||'YOUR CLUB';
let player=document.getElementById('player').value||'PLAYER';
let num=document.getElementById('number').value||'10';
document.getElementById('clubFront').textContent=club.toUpperCase();
document.getElementById('backName').textContent=player.toUpperCase();
document.getElementById('frontNumber').textContent=num;
document.getElementById('backNumber').textContent=num;
}
function resetDesign(){
document.getElementById('club').value='YOUR CLUB';
document.getElementById('player').value='PLAYER';
document.getElementById('number').value='10';
updateText();setSide('front');
setColor('#1762c4','#2784f5',document.querySelector('.swatch'));
}
function downloadPNG(){
const svg=document.getElementById('jersey').cloneNode(true);
svg.setAttribute('xmlns','http://www.w3.org/2000/svg');
const data=new XMLSerializer().serializeToString(svg);
const url=URL.createObjectURL(new Blob([data],{type:'image/svg+xml;charset=utf-8'}));
const img=new Image();
img.onload=()=>{
const c=document.createElement('canvas');c.width=840;c.height=940;
c.getContext('2d').drawImage(img,0,0,840,940);URL.revokeObjectURL(url);
c.toBlob(blob=>{
const a=document.createElement('a');a.href=URL.createObjectURL(blob);
a.download='my-jersey-mockup.png';a.click();URL.revokeObjectURL(a.href);
},'image/png');
};
img.src=url;
}
</script>
</body>
</html>
