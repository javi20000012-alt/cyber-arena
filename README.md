<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8"><title>Cyber Arena — Admin Edition</title>
<style>
*{box-sizing:border-box;margin:0;padding:0;user-select:none}
body{background:#060913;color:#fff;font-family:sans-serif;display:flex;align-items:center;justify-content:center;gap:10px;height:100vh}
#w{position:relative}
canvas{background:#0b1121;border:3px solid #f43f5e;display:block;cursor:crosshair}
#o,#adm{position:absolute;inset:3px;background:rgba(6,9,19,.95);display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;padding:12px;gap:8px}
#adm{display:none;border:2px solid #facc15;z-index:20}
.row{display:flex;gap:6px;flex-wrap:wrap;justify-content:center;align-items:center}
button{background:#1e293b;color:#fff;border:2px solid #38bdf8;padding:7px 11px;font-weight:900;border-radius:6px;cursor:pointer;font-size:11px}
button:hover{background:#facc15;color:#060913;border-color:#facc15}
input{width:75px;padding:5px;border-radius:4px;border:1px solid #38bdf8;background:#0f172a;color:#facc15;font-weight:bold;text-align:center}
#d{width:210px;background:#111827;border:2px solid #f43f5e;border-radius:8px;padding:10px;font-size:11px;line-height:1.42}
h2{color:#facc15;font-size:13.5px;margin-bottom:4px;border-bottom:1px solid #334155;padding-bottom:3px}
b{color:#38bdf8}
</style>
</head>
<body>
<div id="w">
<canvas id="c" width="680" height="480"></canvas>
<div id="o">
<h1 id="t" style="color:#f43f5e;font-size:28px">CYBER ARENA</h1>
<div id="s" style="color:#cbd5e1;font-size:12.5px">Survive waves, collect crystals &amp; upgrade your hover-tank!</div>
<div class="row" id="shop" style="display:none">
<button onclick="buy('multi')">+1 SPREAD (15💎)</button>
<button onclick="buy('rate')">FASTER FIRE (15💎)</button>
<button onclick="buy('shield')">+1 SHIELD (20💎)</button>
<button onclick="buy('heal')">+50 HP (10💎)</button>
<button style="background:#22c55e;color:#060913;border:none" onclick="nextWave()">NEXT WAVE &gt;&gt;</button>
</div>
<button id="play" style="background:#f43f5e;color:#fff;border:none;padding:11px 26px;font-size:14px" onclick="init()">ENTER ARENA</button>
</div>
<div id="adm">
<h1 style="color:#facc15;font-size:22px">ADMIN PANEL (UNLOCKED)</h1>
<div class="row">
<button style="background:#22c55e;color:#060913;border:none" onclick="p.hp=p.maxHp=999999;p.god=1">MAX HEALTH + GOD MODE</button>
<button onclick="gemsCnt+=500">+500 💎</button>
<button onclick="p.multi=Math.min(12,p.multi+2)">+2 SPREAD</button>
</div>
<div class="row"><span>Fire Delay (ms, lower=faster):</span><input id="inRate" type="number" value="40"><button onclick="p.rate=Math.max(10,+$('inRate').value)">SET</button></div>
<div class="row"><span>Move Speed (default 3.8):</span><input id="inSpd" type="number" step="0.5" value="7"><button onclick="p.spd=Math.max(1,+$('inSpd').value)">SET</button></div>
<div class="row"><span>Bullet Damage (default 12):</span><input id="inDmg" type="number" value="100"><button onclick="p.dmg=Math.max(1,+$('inDmg').value)">SET</button></div>
<button style="background:#f43f5e;border:none;margin-top:4px" onclick="$('adm').style.display='none'">CLOSE ADMIN PANEL</button>
</div>
</div>
<div id="d">
<h2>CONTROLS &amp; SYSTEMS</h2>
<div><b>WASD / Arrows:</b> Thrust &amp; Move</div>
<div><b>Mouse + Hold Click:</b> Aim &amp; Fire</div>
<div><b>Space:</b> Shockwave Dash</div>
<div><b>[P] Key:</b> Open Admin Panel</div>
<hr style="border-color:#334155;margin:5px 0">
<div><b>💎 Crystals:</b> Spend in Shop after every wave!</div>
<div><b>🛡️ Orbit Shields:</b> Block &amp; crush drones.</div>
<div><b>👾 Enemies:</b> Red Hunters, Purple Brutes &amp; Yellow Splitters.</div>
<button style="margin-top:8px;width:100%;border-color:#facc15;color:#facc15" onclick="openAdmin()">ADMIN PANEL [P]</button>
</div>
<script>
const $=id=>document.getElementById(id),c=$('c'),x=c.getContext('2d');
let p,ens,buls,gems,parts,wave,gemsCnt,k={},m={x:340,y:240,dn:0},st='menu',last=0,dashCd=0,authed=0;
function openAdmin(){
  if(!p)return alert('Click ENTER ARENA first!');
  if(!authed){let code=prompt('Enter Admin Passcode:');if(code!=='0613')return alert('Wrong Passcode!');authed=1}
  $('inRate').value=p.rate;$('inSpd').value=p.spd;$('inDmg').value=p.dmg;$('adm').style.display='flex';
}
function init(){
  p={x:340,y:240,hp:100,maxHp:100,spd:3.8,multi:1,rate:210,dmg:12,sh:1,ang:0,shAng:0,god:0};
  wave=0;gemsCnt=0;ens=[];buls=[];gems=[];parts=[];$('play').style.display='none';nextWave();
}
function nextWave(){
  wave++;ens=[];buls=[];$('o').style.display='none';$('shop').style.display='none';st='play';
  let cnt=5+wave*3;
  for(let i=0;i<cnt;i++){
    let side=i%4,ex=side===0?20:(side===1?660:Math.random()*640+20),ey=side===2?20:(side===3?460:Math.random()*440+20);
    let type=wave>2&&i%5===0?'brute':(wave>1&&i%4===0?'split':'hunt');
    ens.push({x:ex,y:ey,t:type,hp:type==='brute'?75:(type==='split'?35:22),r:type==='brute'?19:(type==='split'?14:11),spd:type==='brute'?1.1:(type==='split'?1.8:2.1+wave*.06)});
  }
}
function buy(u){
  if(u==='multi'&&gemsCnt>=15){gemsCnt-=15;p.multi++}
  else if(u==='rate'&&gemsCnt>=15&&p.rate>70){gemsCnt-=15;p.rate-=28}
  else if(u==='shield'&&gemsCnt>=20&&p.sh<6){gemsCnt-=20;p.sh++}
  else if(u==='heal'&&gemsCnt>=10&&p.hp<p.maxHp){gemsCnt-=10;p.hp=Math.min(p.maxHp,p.hp+50)}
  $('s').textContent='Wave '+wave+' Cleared! | Crystals: '+gemsCnt+'💎 | HP: '+Math.ceil(p.hp);
}
function boom(bx,by,col,n){for(let i=0;i<n;i++){let a=Math.random()*6.28,s=Math.random()*3+1;parts.push({x:bx,y:by,vx:Math.cos(a)*s,vy:Math.sin(a)*s,l:22,c:col})}}
function dash(){
  if(st!=='play'||dashCd>0)return;dashCd=90;
  p.x=Math.max(20,Math.min(660,p.x+Math.cos(p.ang)*85));p.y=Math.max(20,Math.min(460,p.y+Math.sin(p.ang)*85));
  boom(p.x,p.y,'#38bdf8',16);
  ens.forEach(e=>{if(Math.hypot(e.x-p.x,e.y-p.y)<110){let a=Math.atan2(e.y-p.y,e.x-p.x);e.x+=Math.cos(a)*55;e.y+=Math.sin(a)*55;e.hp-=15}});
}
function loop(){
  requestAnimationFrame(loop);x.clearRect(0,0,680,480);
  x.strokeStyle='rgba(56,189,248,.07)';x.lineWidth=1;
  for(let gx=0;gx<680;gx+=40){x.beginPath();x.moveTo(gx,0);x.lineTo(gx,480);x.stroke()}
  for(let gy=0;gy<480;gy+=40){x.beginPath();x.moveTo(0,gy);x.lineTo(680,gy);x.stroke()}
  if(st!=='play'||$('adm').style.display==='flex')return;
  if(dashCd>0)dashCd--;p.shAng+=.07;
  let dx=(k.d||k.ArrowRight?1:0)-(k.a||k.ArrowLeft?1:0),dy=(k.s||k.ArrowDown?1:0)-(k.w||k.ArrowUp?1:0);
  if(dx||dy){let l=Math.hypot(dx,dy);p.x=Math.max(18,Math.min(662,p.x+dx/l*p.spd));p.y=Math.max(18,Math.min(462,p.y+dy/l*p.spd))}
  p.ang=Math.atan2(m.y-p.y,m.x-p.x);
  if(m.dn&&Date.now()-last>p.rate){
    last=Date.now();
    for(let i=0;i<p.multi;i++){let a=p.ang+(i-(p.multi-1)/2)*.14;buls.push({x:p.x+Math.cos(a)*16,y:p.y+Math.sin(a)*16,vx:Math.cos(a)*10,vy:Math.sin(a)*10,l:55})}
  }
  for(let i=buls.length-1;i>=0;i--){
    let b=buls[i];b.x+=b.vx;b.y+=b.vy;b.l--;let hit=0;
    for(let j=ens.length-1;j>=0;j--){
      let e=ens[j];if(Math.hypot(b.x-e.x,b.y-e.y)<e.r+4){e.hp-=p.dmg;hit=1;boom(b.x,b.y,'#facc15',4);if(e.hp<=0){boom(e.x,e.y,'#f43f5e',12);gems.push({x:e.x,y:e.y,v:e.t==='brute'?4:2});if(e.t==='split')for(let s=0;s<2;s++)ens.push({x:e.x+(s?12:-12),y:e.y,t:'mini',hp:12,r:8,spd:2.7});ens.splice(j,1)}break}
    }
    if(hit||b.l<=0)buls.splice(i,1);
  }
  for(let i=ens.length-1;i>=0;i--){
    let e=ens[i],a=Math.atan2(p.y-e.y,p.x-e.x);e.x+=Math.cos(a)*e.spd;e.y+=Math.sin(a)*e.spd;
    for(let s=0;s<p.sh;s++){let sa=p.shAng+(6.28/p.sh)*s,sx=p.x+Math.cos(sa)*34,sy=p.y+Math.sin(sa)*34;if(Math.hypot(sx-e.x,sy-e.y)<e.r+7){e.hp-=1.5;if(e.hp<=0){boom(e.x,e.y,'#38bdf8',10);gems.push({x:e.x,y:e.y,v:2});ens.splice(i,1);break}}}
    if(ens[i]&&Math.hypot(p.x-e.x,p.y-e.y)<e.r+14){if(!p.god)p.hp-=.45;if(p.hp<=0){st='over';$('t').textContent='ARENA DEFEAT!';$('t').style.color='#f43f5e';$('s').textContent='Reached Wave '+wave+' | Crystals: '+gemsCnt;$('play').textContent='PLAY AGAIN';$('play').style.display='inline-block';$('o').style.display='flex'}}
  }
  for(let i=gems.length-1;i>=0;i--){let g=gems[i],d=Math.hypot(p.x-g.x,p.y-g.y);if(d<110){g.x+=(p.x-g.x)*.1;g.y+=(p.y-g.y)*.1}if(d<22){gemsCnt+=g.v;gems.splice(i,1)}}
  for(let i=parts.length-1;i>=0;i--){let pt=parts[i];pt.x+=pt.vx;pt.y+=pt.vy;if(--pt.l<=0)parts.splice(i,1)}

  gems.forEach(g=>{x.fillStyle='#22c55e';x.beginPath();x.arc(g.x,g.y,5,0,6.28);x.fill()});
  ens.forEach(e=>{x.fillStyle=e.t==='brute'?'#a855f7':(e.t==='split'?'#facc15':'#f43f5e');x.beginPath();x.arc(e.x,e.y,e.r,0,6.28);x.fill();x.strokeStyle='#fff';x.lineWidth=1.5;x.stroke()});
  buls.forEach(b=>{x.fillStyle='#38bdf8';x.beginPath();x.arc(b.x,b.y,4,0,6.28);x.fill()});
  parts.forEach(pt=>{x.fillStyle=pt.c;x.fillRect(pt.x,pt.y,3,3)});
  for(let s=0;s<p.sh;s++){let sa=p.shAng+(6.28/p.sh)*s;x.fillStyle='#38bdf8';x.beginPath();x.arc(p.x+Math.cos(sa)*34,p.y+Math.sin(sa)*34,6,0,6.28);x.fill()}
  x.save();x.translate(p.x,p.y);x.rotate(p.ang);x.fillStyle='#94a3b8';x.fillRect(6,-4,16,8);x.fillStyle=p.god?'#facc15':'#38bdf8';x.beginPath();x.arc(0,0,14,0,6.28);x.fill();x.strokeStyle='#fff';x.lineWidth=2;x.stroke();x.restore();
  x.fillStyle='rgba(15,23,42,.85)';x.fillRect(10,10,300,34);x.fillStyle='#fff';x.font='bold 12px sans-serif';x.textAlign='left';
  x.fillText('WAVE '+wave+' | HP: '+(p.god?'GOD':Math.ceil(p.hp))+' | 💎 '+gemsCnt+' | DMG: '+p.dmg,18,31);
  if(!ens.length&&st==='play'){st='shop';$('t').textContent='WAVE '+wave+' CLEARED!';$('t').style.color='#22c55e';$('s').textContent='Spend your '+gemsCnt+'💎 Crystals on upgrades:';$('shop').style.display='flex';$('o').style.display='flex'}
}
window.onkeydown=e=>{k[e.key]=k[e.key.toLowerCase()]=1;if(e.code==='Space'){e.preventDefault();dash()}if(e.key.toLowerCase()==='p')openAdmin()};
window.onkeyup=e=>k[e.key]=k[e.key.toLowerCase()]=0;
c.onmousemove=e=>{let r=c.getBoundingClientRect();m.x=e.clientX-r.left;m.y=e.clientY-r.top};
c.onmousedown=()=>m.dn=1;window.onmouseup=()=>m.dn=0;loop();
</script>
</body>
</html>
