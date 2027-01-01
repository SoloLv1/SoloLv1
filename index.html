<!doctype html>
<html lang="ja">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#111318">
<title>VALORANT OMikuji | YOUR FATE. YOUR ROUND.</title>
<style>
:root{--red:#ff4655;--bg:#0c0e12;--panel:#171a21;--muted:#a5aab4;--line:#303540}
*{box-sizing:border-box}body{margin:0;background:radial-gradient(ellipse at 50% 0,#29202a 0,#111318 42%,#090a0d 100%);color:#f5f5f5;font-family:Arial,"Noto Sans JP",sans-serif;min-height:100vh}
.wrap{width:min(720px,100%);margin:auto;padding:22px 18px 42px}.top{display:flex;justify-content:space-between;align-items:center;letter-spacing:.16em;font-weight:900}.logo{font-size:18px}.tag{font-size:10px;color:var(--red);border:1px solid #71313a;padding:7px 10px}
.hero{margin:36px 0 22px;text-align:center}.eyebrow{color:var(--red);font-size:11px;letter-spacing:.28em;font-weight:800}.hero h1{font-size:clamp(38px,10vw,72px);letter-spacing:-.06em;line-height:.95;margin:14px 0 10px}.hero h1 span{color:var(--red)}.sub{font-size:12px;color:var(--muted);letter-spacing:.12em}
.panel{position:relative;overflow:hidden;background:linear-gradient(145deg,#1d2028,#12151b 65%);border:1px solid #343944;padding:clamp(18px,5vw,34px);box-shadow:0 24px 70px #0008}
.panel:before,.panel:after{content:"";position:absolute;background:var(--red);opacity:.8;transform:skewX(-35deg)}.panel:before{width:3px;height:140px;top:-35px;right:35px}.panel:after{width:90px;height:2px;bottom:25px;left:-25px}
.cross{font-size:26px;color:var(--red);text-align:center}.intro{text-align:center;margin:12px 0 24px}.intro strong{display:block;font-size:20px;letter-spacing:.08em}.intro small{display:block;color:var(--muted);margin-top:8px}
button{font:inherit;cursor:pointer}.draw{display:block;width:100%;border:0;background:var(--red);color:white;padding:18px 12px;font-weight:900;letter-spacing:.16em;font-size:15px;clip-path:polygon(0 0,96% 0,100% 25%,100% 100%,4% 100%,0 75%);transition:.2s}.draw:hover{background:#ff6571;transform:translateY(-2px)}.draw:disabled{opacity:.6;cursor:wait}
.status{text-align:center;color:#818894;font-size:10px;letter-spacing:.18em;margin:16px 0 0;min-height:14px}
.result{display:none;margin-top:22px;border:1px solid var(--line);background:#101319;padding:22px;animation:reveal .65s ease both}.result.show{display:block}.result .en{text-align:center;color:var(--accent);font-size:10px;letter-spacing:.24em;font-weight:bold}.rank{text-align:center;color:var(--accent);font-size:clamp(42px,12vw,64px);font-weight:900;margin:8px 0 18px}.stats{display:grid;grid-template-columns:1fr 1fr;gap:10px}.stat{background:#1b1f27;padding:12px}.stat b{display:block;color:#89919e;font-size:9px;letter-spacing:.15em;margin-bottom:7px}.stat span{font-size:14px}.message{margin:16px 0 0;background:#252a34;padding:15px;text-align:center;font-size:14px;line-height:1.7}.share{display:flex;gap:9px;margin-top:14px}.share button{flex:1;background:transparent;color:#e8eaf0;border:1px solid #454b57;padding:12px;font-size:12px}.share button:hover{border-color:var(--red)}.foot{text-align:center;color:#68707c;font-size:9px;letter-spacing:.1em;margin-top:26px;line-height:1.8}
@keyframes reveal{0%{opacity:0;transform:translateY(12px) scale(.97);filter:blur(8px)}55%{opacity:1;filter:blur(0)}100%{transform:none}}
@keyframes pulse{0%,100%{opacity:.35}50%{opacity:1}}
body.drawing .cross{animation:pulse .22s infinite}body.drawing .status{color:var(--red)}
@media(max-width:430px){.stats{grid-template-columns:1fr 1fr}.share{flex-direction:column}}
</style>
</head>
<body>
<main class="wrap">
  <header class="top"><div class="logo">VALORANT<span style="color:var(--red)">.</span></div><div class="tag">DAILY FORTUNE / 2027</div></header>
  <section class="hero"><div class="eyebrow">PROTOCOL // FORTUNE SYSTEM</div><h1>YOUR FATE.<br><span>YOUR ROUND.</span></h1><div class="sub">今日の戦場で、あなたを待つ運命は？</div></section>
  <section class="panel">
    <div class="cross">⌖</div>
    <div class="intro"><strong id="prompt">READY TO DRAW?</strong><small id="hint">運命を決める、今日の1ドロー。</small></div>
    <button class="draw" id="draw">▶　DRAW OMikuji</button>
    <div class="status" id="status" aria-live="polite">AWAITING YOUR INPUT</div>
    <section class="result" id="result" aria-live="polite">
      <div class="en" id="en"></div><div class="rank" id="rank"></div>
      <div class="stats">
        <div class="stat"><b>AIM</b><span id="aim"></span></div>
        <div class="stat"><b>TEAM</b><span id="team"></span></div>
        <div class="stat"><b>DUO</b><span id="duo"></span></div>
        <div class="stat"><b>AGENT</b><span id="agent"></span></div>
        <div class="stat"><b>WEAPON</b><span id="weapon"></span></div>
      </div>
      <div class="message" id="message"></div>
      <div class="share"><button id="again">もう一度引く</button><button id="share">結果をシェア</button></div>
    </section>
  </section>
  <footer class="foot">UNOFFICIAL FAN-MADE PROJECT<br>NOT AFFILIATED WITH OR ENDORSED BY RIOT GAMES.</footer>
</main>
<script>
const fortunes=[
{rank:"大吉",en:"PERFECT ROUND",color:"#ff5966",aim:"ヘッドショット連発",team:"最高の連携が生まれる",duo:"息ぴったり。以心伝心！",agent:"ジェット",weapon:"Vandal",message:"今日のあなた、止められる人はいません。ACEを狙え！"},
{rank:"中吉",en:"CLUTCH MASTER",color:"#e9b95e",aim:"エイムが冴える",team:"頼れる味方に恵まれる",duo:"ナイスカバーの予感",agent:"レイナ",weapon:"Phantom",message:"焦らず撃てば勝てる。自信を持って前へ！"},
{rank:"小吉",en:"GOOD POSITION",color:"#83b9e8",aim:"ウォーミングアップ推奨",team:"連携を意識すると吉",duo:"声かけが幸運の鍵",agent:"キルジョイ",weapon:"Ghost",message:"無理は禁物。堅実なプレイが勝利を呼ぶ！"},
{rank:"末吉",en:"ONE MORE ROUND",color:"#b5a3d9",aim:"後半から調子上昇",team:"意思疎通が大切",duo:"ちょっとしたすれ違いに注意",agent:"セージ",weapon:"Spectre",message:"最初の失敗は気にしない。次のラウンドが本番！"},
{rank:"凶",en:"ECO ROUND",color:"#e78c75",aim:"弾が敵を避けていく",team:"味方との距離感に注意",duo:"落ち着いて連携しよう",agent:"ブリムストーン",weapon:"Shorty",message:"今日は無理に勝とうとしないこと。生存こそ正義！"},
{rank:"大凶",en:"SERVER ERROR",color:"#ff4655",aim:"壁に吸われる日",team:"全員別方向を向いている",duo:"同時にフラッシュを食らう予感",agent:"ヨル",weapon:"ナイフ",message:"敵より先に自分のフラッシュに倒されないでwww 今日は笑って帰ろう！"}
];
const $=id=>document.getElementById(id);let current=null,busy=false;
function draw(){if(busy)return;busy=true;document.body.classList.add("drawing");$("draw").disabled=true;$("result").classList.remove("show");$("prompt").textContent="SCANNING YOUR FATE...";$("hint").textContent="PLEASE WAIT";$("status").textContent="CONNECTING TO FORTUNE SYSTEM";
let steps=["CALIBRATING AIM...","SEARCHING FOR YOUR LUCK...","LOCKING TARGET...","REVEALING RESULT..."],i=0;
const timer=setInterval(()=>{$("status").textContent=steps[Math.min(i++,steps.length-1)]},420);
setTimeout(()=>{clearInterval(timer);current=fortunes[Math.floor(Math.random()*fortunes.length)];$("result").style.setProperty("--accent",current.color);$("en").textContent=current.en;$("rank").textContent=current.rank;["aim","team","duo","agent","weapon","message"].forEach(k=>$(k).textContent=current[k]);$("result").classList.remove("show");void $("result").offsetWidth;$("result").classList.add("show");$("prompt").textContent="YOUR FORTUNE IS LOCKED."; $("hint").textContent="今日のあなたの運勢はこちら。";$("status").textContent="RESULT CONFIRMED // GOOD LUCK";document.body.classList.remove("drawing");$("draw").disabled=false;busy=false;},1900)}
$("draw").addEventListener("click",draw);$("again").addEventListener("click",draw);
$("share").addEventListener("click",async()=>{if(!current)return;const t=`VALORANTおみくじ結果：${current.rank} / ${current.en}\nエイム運：${current.aim}\n味方運：${current.team}\nデュオ運：${current.duo}\nラッキーエージェント：${current.agent}\nラッキー武器：${current.weapon}\n${current.message}`;if(navigator.share){try{await navigator.share({title:"VALORANT OMikuji",text:t,url:location.href})}catch(e){}}else if(navigator.clipboard){await navigator.clipboard.writeText(t+"\n"+location.href);$("status").textContent="RESULT COPIED TO CLIPBOARD"}else{prompt("結果をコピーしてね",t)}});
</script>
</body></html>
