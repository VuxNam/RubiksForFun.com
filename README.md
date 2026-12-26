[index.html](https://github.com/user-attachments/files/36854057/index.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="RubiksForFun — a colorful speedcubing timer for practicing, tracking solves, and having fun.">
<title>RubiksForFun.com | Speedcubing Timer</title>
<style>
:root{--bg:#111318;--panel:#1c1f27;--panel2:#262a34;--border:#363c49;--text:#fff;--muted:#999eaa;--button:#292d36}
body.light{--bg:#f1f2f5;--panel:#fff;--panel2:#f1f2f5;--border:#dedfe5;--text:#20232b;--muted:#737783;--button:#e6e8ed}
*{box-sizing:border-box;margin:0}
body{min-height:100vh;background:var(--bg);color:var(--text);font-family:Arial,sans-serif;transition:background .25s,color .25s}
button{font-family:inherit;cursor:pointer}
nav{min-height:75px;padding:12px 6%;display:flex;align-items:center;justify-content:space-between;border-bottom:1px solid var(--border);background:var(--panel)}
.brand{font-size:23px;font-weight:900;letter-spacing:-1px}
.brand .r{color:#ef4444}.brand .u{color:#f97316}.brand .b{color:#facc15}.brand .i{color:#22c55e}.brand .k{color:#3b82f6}.brand .s{color:#fff}
body.light .brand .s{color:#20232b}
.nav-right{display:flex;align-items:center;gap:20px}
.nav-link{color:var(--muted);text-decoration:none;font-size:14px}.nav-link:hover{color:var(--text)}
.theme-button,.small-button{background:var(--button);color:var(--text);border:1px solid var(--border);border-radius:10px;padding:10px 13px}
.hero{text-align:center;padding:48px 15px 28px}
.hero h1{font-size:clamp(28px,5vw,42px);margin-bottom:12px}.hero h1 span{color:#22c55e}
.hero p{color:var(--muted);font-size:15px}
main{max-width:900px;margin:0 auto;padding:15px 20px 60px}
.panel{background:var(--panel);border:1px solid var(--border);border-radius:18px;padding:28px;box-shadow:0 12px 35px #00000012}
.scramble-title{color:#e6ae19;font-size:11px;letter-spacing:3px;margin-bottom:14px;font-weight:bold}
#scramble{font-size:19px;line-height:1.8;word-spacing:5px;min-height:55px}
.timer-section{text-align:center;padding:65px 5px}
#timer{font-size:clamp(75px,16vw,145px);font-weight:800;letter-spacing:-7px;font-variant-numeric:tabular-nums;user-select:none}
#timer.green{color:#22c55e}
#instruction{color:var(--muted);margin-top:18px;font-size:14px}
.cube-colors{display:flex;gap:6px;margin-top:15px}.cube-colors div{height:7px;flex:1;border-radius:5px}
.shortcut{text-align:center;color:var(--muted);font-size:12px;margin-top:20px}
kbd{background:var(--panel2);border:1px solid var(--border);border-radius:5px;padding:4px 8px;color:var(--text)}
.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:13px;margin:20px 0}
.stat{background:var(--panel);border:1px solid var(--border);border-top:4px solid var(--accent);border-radius:13px;padding:22px 10px;text-align:center}
.stat label{display:block;font-size:11px;color:var(--muted);letter-spacing:2px;margin-bottom:10px}.stat strong{font-size:25px}
.history-heading{display:flex;justify-content:space-between;align-items:center;margin-bottom:18px}.history-heading h2{font-size:18px}
.small-button{padding:9px 15px}
#times{display:grid;gap:8px}
.time{display:grid;grid-template-columns:1fr 1fr auto;align-items:center;background:var(--panel2);border:1px solid var(--border);padding:14px 17px;border-radius:9px}
.time-number{color:var(--muted);font-size:13px}.time-value{font-size:19px;font-weight:bold}
.delete{background:none;border:none;color:#ef4444;font-size:16px}
.empty{color:var(--muted);text-align:center;padding:30px}
.about{margin-top:35px;text-align:center;padding:25px}.about h2{margin-bottom:12px}
.about p{color:var(--muted);line-height:1.7;max-width:550px;margin:auto}
footer{text-align:center;padding:25px;color:var(--muted);border-top:1px solid var(--border);font-size:12px}
@media(max-width:550px){nav{padding:12px 15px}.brand{font-size:19px}.nav-right{gap:10px}.nav-link{display:none}main{padding:10px 12px 40px}.panel{padding:19px}.timer-section{padding:60px 0}.stat{padding:16px 5px}.stat strong{font-size:19px}#scramble{font-size:15px}}
</style>
</head>
<body>
<nav>
  <div class="brand"><span class="r">R</span><span class="u">U</span><span class="b">B</span><span class="i">I</span><span class="k">K</span><span class="s">S</span>FORFUN</div>
  <div class="nav-right">
    <a href="#timer-area" class="nav-link">Timer</a>
    <a href="#about" class="nav-link">About</a>
    <button class="theme-button" id="themeButton" type="button" aria-label="Toggle color theme">🌙</button>
  </div>
</nav>
<section class="hero">
  <h1>Welcome to <span>RubiksForFun!</span></h1>
  <p>Scramble. Solve. Improve. Have fun.</p>
</section>
<main>
  <section class="panel" id="timer-area">
    <div class="scramble-title">CURRENT SCRAMBLE</div>
    <div id="scramble">Loading scramble...</div>
    <div class="timer-section">
      <div id="timer">0.00</div>
      <div id="instruction">Press SPACE to start</div>
    </div>
    <div class="cube-colors">
      <div style="background:#fff"></div><div style="background:#facc15"></div>
      <div style="background:#ef4444"></div><div style="background:#f97316"></div>
      <div style="background:#3b82f6"></div><div style="background:#22c55e"></div>
    </div>
    <div class="shortcut">Press <kbd>SPACE</kbd> to start and stop</div>
  </section>
  <section class="stats">
    <div class="stat" style="--accent:#facc15"><label>PERSONAL BEST</label><strong id="best">--</strong></div>
    <div class="stat" style="--accent:#22c55e"><label>AVERAGE OF 5</label><strong id="ao5">--</strong></div>
    <div class="stat" style="--accent:#3b82f6"><label>AVERAGE OF 12</label><strong id="ao12">--</strong></div>
  </section>
  <section class="panel">
    <div class="history-heading"><h2>🏆 Solve History</h2><button class="small-button" id="clearButton" type="button">Clear All</button></div>
    <div id="times"><div class="empty">No solves yet. Start cubing!</div></div>
  </section>
  <section class="about" id="about">
    <h2>About RubiksForFun</h2>
    <p>A place for Rubik's Cube enthusiasts to practice, track their times and improve their solving skills. Whether you're a beginner or an experienced speedcuber, have fun and keep solving!</p>
  </section>
</main>
<footer>RubiksForFun.com · Made for Cubers ❤️</footer>
<script>
"use strict";
let running=false,preparing=false,startTime=0,elapsed=0,animation=null;
let times=[];
try{const stored=JSON.parse(localStorage.getItem("rffTimes")||"[]");if(Array.isArray(stored))times=stored.filter(x=>Number.isFinite(x)&&x>=0)}catch{}
const timer=document.getElementById("timer");
const instruction=document.getElementById("instruction");
function setTheme(theme){
  document.body.classList.toggle("light",theme==="light");
  document.getElementById("themeButton").textContent=theme==="light"?"☀️":"🌙";
  try{localStorage.setItem("rffTheme",theme)}catch{}
}
function toggleTheme(){setTheme(document.body.classList.contains("light")?"dark":"light")}
document.getElementById("themeButton").addEventListener("click",toggleTheme);
let initialTheme="dark";try{initialTheme=localStorage.getItem("rffTheme")||"dark"}catch{}setTheme(initialTheme);
function format(ms){return (ms/1000).toFixed(2)}
function newScramble(){
  const faces=["R","L","U","D","F","B"],suffix=["","'","2"],result=[];
  let previousFace="";
  while(result.length<20){
    const face=faces[Math.floor(Math.random()*faces.length)];
    if(face===previousFace)continue;
    result.push(face+suffix[Math.floor(Math.random()*suffix.length)]);
    previousFace=face;
  }
  document.getElementById("scramble").textContent=result.join("  ");
}
function updateTimer(){
  if(!running)return;
  elapsed=performance.now()-startTime;
  timer.textContent=format(elapsed);
  animation=requestAnimationFrame(updateTimer);
}
function startTimer(){
  running=true;preparing=false;timer.classList.remove("green");
  instruction.textContent="Press SPACE to stop";
  startTime=performance.now();updateTimer();
}
function stopTimer(){
  running=false;if(animation!==null)cancelAnimationFrame(animation);
  elapsed=performance.now()-startTime;times.unshift(elapsed);
  timer.textContent=format(elapsed);instruction.textContent="Press SPACE to start";
  saveTimes();newScramble();updateStats();renderTimes();
}
document.addEventListener("keydown",e=>{
  if(e.code!=="Space"||e.repeat)return;
  if(e.target.closest("button,a,input,textarea,select"))return;
  e.preventDefault();
  if(running)stopTimer();
  else if(!preparing){preparing=true;timer.classList.add("green");instruction.textContent="Release SPACE to start"}
});
document.addEventListener("keyup",e=>{
  if(e.code!=="Space")return;
  e.preventDefault();
  if(preparing&&!running)startTimer();
});
function average(count){
  if(times.length<count)return "--";
  const sorted=times.slice(0,count).sort((a,b)=>a-b);
  const middle=sorted.slice(1,-1);
  return format(middle.reduce((a,b)=>a+b,0)/middle.length);
}
function updateStats(){
  document.getElementById("best").textContent=times.length?format(Math.min(...times))+"s":"--";
  document.getElementById("ao5").textContent=average(5)+(times.length>=5?"s":"");
  document.getElementById("ao12").textContent=average(12)+(times.length>=12?"s":"");
}
function saveTimes(){try{localStorage.setItem("rffTimes",JSON.stringify(times))}catch{}}
function renderTimes(){
  const container=document.getElementById("times");container.replaceChildren();
  if(!times.length){const empty=document.createElement("div");empty.className="empty";empty.textContent="No solves yet. Start cubing!";container.append(empty);return}
  times.forEach((time,index)=>{
    const row=document.createElement("div");row.className="time";
    const number=document.createElement("span");number.className="time-number";number.textContent="#"+(index+1);
    const value=document.createElement("strong");value.className="time-value";value.textContent=format(time)+"s";
    const del=document.createElement("button");del.className="delete";del.type="button";del.textContent="✕";del.setAttribute("aria-label","Delete solve "+(index+1));
    del.addEventListener("click",()=>{times.splice(index,1);saveTimes();updateStats();renderTimes()});
    row.append(number,value,del);container.append(row);
  });
}
function resetTimes(){
  if(!confirm("Delete all your solves?"))return;
  times=[];saveTimes();timer.textContent="0.00";updateStats();renderTimes();
}
document.getElementById("clearButton").addEventListener("click",resetTimes);
newScramble();updateStats();renderTimes();
</script>
</body>
</html>
