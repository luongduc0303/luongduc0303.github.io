<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Xin chào</title>
<meta name="claude:search" content="Trang bio cá nhân bằng tiếng Việt, giao diện kính mờ (glassmorphism) tông xanh tím trên nền tối, có quả cầu và tinh thể 3D nổi, thanh tab kính ở dưới, menu trượt, âm thanh khi chạm, thông báo hoạt hình, tuyết rơi và bảng giới thiệu khi lướt xuống.">
<style>
:root{color-scheme:dark;--bg:#070b1c;--text:#f2f5ff;--muted:#a9b4d6;--line:rgba(255,255,255,.18);--grad:linear-gradient(135deg,#4f7bff,#8a5cff);--glass:linear-gradient(145deg,rgba(255,255,255,.14),rgba(255,255,255,.04));box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
body{margin:0;min-height:100%;background:var(--bg);color:var(--text);font-family:system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;overflow-x:hidden}
#bg{position:fixed;inset:0;z-index:0;background:radial-gradient(70% 50% at 20% 10%,rgba(60,90,230,.35),transparent 70%),radial-gradient(60% 50% at 90% 70%,rgba(130,70,230,.3),transparent 70%),linear-gradient(#0a1030,#070b1c) center/cover no-repeat}
.orb,.swirl,.gem,.bub{position:fixed;z-index:0;pointer-events:none}
.orb{left:-50px;top:10%;width:190px;height:190px;border-radius:50%;background:radial-gradient(circle at 30% 25%,rgba(255,255,255,.5),rgba(120,160,255,.25) 40%,rgba(40,60,160,.1) 72%);border:1px solid rgba(255,255,255,.22);animation:float 7s ease-in-out infinite}
.swirl{right:-140px;top:-120px;width:440px;height:440px;border-radius:50%;border:48px solid transparent;border-top-color:rgba(90,110,255,.45);border-right-color:rgba(150,90,255,.3);filter:blur(2px);animation:spin 40s linear infinite}
.gem{right:6%;bottom:130px;width:110px;height:120px;clip-path:polygon(50% 0,100% 28%,100% 72%,50% 100%,0 72%,0 28%);background:linear-gradient(135deg,rgba(255,255,255,.55),rgba(120,150,255,.25) 50%,rgba(255,255,255,.12));animation:float 6s ease-in-out infinite 1s}
.bub{width:34px;height:34px;border-radius:50%;left:12%;bottom:26%;background:radial-gradient(circle at 30% 30%,rgba(255,255,255,.5),rgba(120,160,255,.15));border:1px solid rgba(255,255,255,.3);animation:float 5s ease-in-out infinite .5s}
@keyframes float{50%{transform:translateY(-18px)}}
@keyframes spin{to{transform:rotate(360deg)}}
canvas{position:fixed;inset:0;width:100%;height:100%;z-index:1;pointer-events:none}
button{font:inherit;color:inherit;border:0;background:none;cursor:pointer;position:relative;overflow:hidden}
.g{background:var(--glass);border:1px solid var(--line);backdrop-filter:blur(18px);-webkit-backdrop-filter:blur(18px);box-shadow:0 20px 50px rgba(0,0,10,.5),inset 0 1px 0 rgba(255,255,255,.25)}
.top{position:fixed;z-index:9;top:env(safe-area-inset-top,0px);left:0;right:0;display:flex;justify-content:space-between;padding:12px 16px}
.ib{width:46px;height:46px;border-radius:16px;font-size:20px;transition:transform .15s}
.ib:active{transform:scale(.86)}
.hero{position:relative;z-index:2;min-height:100vh;min-height:100svh;display:flex;align-items:center;justify-content:center;padding:70px 16px 110px}
.win{width:min(100%,540px);border-radius:30px;overflow:hidden;text-align:center;padding-bottom:22px}
.banner{height:120px;position:relative;overflow:hidden;background:linear-gradient(135deg,#1c2f8f,#5a3ad0 60%,#d06ad0)}
.banner svg{position:absolute;left:0;bottom:0;width:200%;height:100%;animation:wv 9s linear infinite}
.banner svg+svg{animation-duration:14s;opacity:.7}
@keyframes wv{to{transform:translateX(-50%)}}
.ring{width:124px;height:124px;border-radius:50%;padding:5px;margin:-62px auto 0;position:relative;background:conic-gradient(#6aa4ff,#a06bff,#ff6fae,#a06bff,#6aa4ff);animation:spin 4s linear infinite;box-shadow:0 0 30px rgba(130,100,255,.7)}
.ring>div{width:100%;height:100%;border-radius:50%;background:#10142c center/cover;display:grid;place-items:center;font-size:52px;animation:spin 4s linear infinite reverse}
h1{margin:14px 0 0;font-size:38px;letter-spacing:1px;text-shadow:0 0 22px rgba(150,170,255,.7)}
.sub{font-size:19px;margin:2px 0 0}
.loc{color:var(--muted);margin:6px 0 14px}
.soc{display:flex;gap:10px;flex-wrap:wrap;justify-content:center;padding:0 14px}
.chip{padding:10px 16px;border-radius:14px;background:var(--grad);font-weight:600;box-shadow:0 6px 20px rgba(100,100,255,.55),inset 0 1px 0 rgba(255,255,255,.35);transition:transform .15s;color:inherit;text-decoration:none;display:inline-block;position:relative;overflow:hidden}
.chip:active{transform:scale(.9)}
.views{margin-top:16px;color:var(--muted);font-size:14px}
.dn,.pl{position:fixed;z-index:2;display:none;pointer-events:none;border-radius:22px;padding:16px;gap:14px;align-items:center}
.dn{right:5%;top:16%;width:230px}.pl{left:5%;bottom:22%;width:250px}
.donut{width:54px;height:54px;border-radius:50%;background:conic-gradient(#4f7bff 0 40%,#a06bff 0 70%,#ff6fae 0 100%);-webkit-mask:radial-gradient(circle,transparent 48%,#000 50%);mask:radial-gradient(circle,transparent 48%,#000 50%)}
.ln{height:7px;border-radius:4px;background:rgba(255,255,255,.25);margin:7px 0}
.pbtn{width:44px;height:44px;border-radius:50%;background:var(--grad);display:grid;place-items:center;flex:none}
@media (min-width:900px){.dn,.pl{display:flex}}
.info{position:relative;z-index:2;padding:10px 16px 150px;display:flex;justify-content:center}
.icard{width:min(100%,540px);border-radius:28px;overflow:hidden;opacity:0;transform:translateY(50px);transition:opacity .8s,transform .8s cubic-bezier(.2,.8,.2,1)}
.icard.in{opacity:1;transform:none}
.ich{display:flex;justify-content:space-between;align-items:center;padding:14px 18px;border-bottom:1px solid var(--line);letter-spacing:2px;font-size:13px;color:#d6defa}
.ich .d{width:10px;height:10px;border-radius:50%;background:#6aa4ff;display:inline-block;margin-right:10px;box-shadow:0 0 10px #6aa4ff}
.pubp{padding:6px 14px;border-radius:99px;background:rgba(40,200,130,.15);border:1px solid rgba(40,200,130,.5);color:#5ff0b0;letter-spacing:0;font-size:13px}
.icb{padding:18px}
.icb small{letter-spacing:2px;font-size:11px;color:var(--muted)}
.nm{font-size:26px;font-weight:700;display:flex;align-items:center;gap:8px;margin:6px 0 10px}
.icb p.t{color:#d5ddf2;line-height:1.7;margin:4px 0 16px}
.tiles{display:grid;grid-template-columns:repeat(3,1fr);gap:10px}
.tile{border-radius:18px;padding:14px 8px;text-align:center;border:1px solid var(--line);transition:transform .2s}
.tile:active{transform:scale(.94)}
.tile b{display:block;font-size:24px;margin:6px 0 2px}
.tile small{letter-spacing:1px}
.t1{background:linear-gradient(160deg,rgba(79,123,255,.5),rgba(79,123,255,.12))}
.t2{background:linear-gradient(160deg,rgba(138,92,255,.5),rgba(138,92,255,.12))}
.t3{background:linear-gradient(160deg,rgba(255,111,174,.5),rgba(255,111,174,.12))}
.mono{font-family:ui-monospace,Menlo,monospace;font-size:13px;color:var(--muted);margin:16px 0 0;line-height:1.7}
.hint{position:fixed;z-index:3;left:50%;transform:translateX(-50%);bottom:calc(env(safe-area-inset-bottom,0px) + 84px);color:var(--muted);font-size:14px;animation:bob 1.6s ease-in-out infinite;transition:opacity .3s;pointer-events:none}
@keyframes bob{50%{transform:translate(-50%,6px)}}
.tabs{position:fixed;z-index:8;left:50%;transform:translateX(-50%);bottom:calc(env(safe-area-inset-bottom,0px) + 14px);display:flex;gap:6px;padding:8px;border-radius:28px}
.tab{width:56px;height:48px;border-radius:18px;font-size:22px;transition:background .2s,transform .15s}
.tab:active{transform:scale(.86)}
.tab.cur{background:rgba(79,123,255,.4);box-shadow:0 0 18px rgba(79,123,255,.7)}
.scrim{position:fixed;inset:0;background:rgba(3,6,20,.55);opacity:0;pointer-events:none;transition:opacity .3s;z-index:20}
.scrim.on{opacity:1;pointer-events:auto}
nav{position:fixed;top:0;bottom:0;right:0;width:78%;max-width:310px;z-index:30;border-radius:28px 0 0 28px;transform:translateX(105%);transition:transform .35s cubic-bezier(.2,.9,.3,1);padding:calc(env(safe-area-inset-top,0px) + 20px) 14px 16px;display:flex;flex-direction:column;gap:4px;overflow-y:auto}
nav.on{transform:none}
nav h3{margin:0 0 8px 8px}
.item{text-align:left;padding:13px 14px;border-radius:14px;font-size:17px;transition:background .2s,transform .15s}
.item:active{transform:translateX(-6px);background:rgba(255,255,255,.12)}
.item.cur{background:rgba(79,123,255,.4)}
hr{border:0;border-top:1px solid var(--line);width:100%;margin:6px 0}
.vol{padding:8px}
.vol label{display:flex;justify-content:space-between;font-size:14px;color:var(--muted)}
.vol input{width:100%;accent-color:#6a8cff}
.panel{position:fixed;z-index:25;left:50%;top:50%;width:min(92%,460px);max-height:78%;overflow-y:auto;transform:translate(-50%,-46%) scale(.96);opacity:0;pointer-events:none;transition:.3s;border-radius:26px;padding:22px}
.panel.on{opacity:1;pointer-events:auto;transform:translate(-50%,-50%)}
.panel h2{margin:0 0 10px}
.panel p{color:var(--muted);line-height:1.6}
.row{display:flex;justify-content:space-between;padding:12px 0;border-top:1px solid var(--line)}
.tags{display:flex;flex-wrap:wrap;gap:8px}
.tag{padding:9px 14px;border-radius:14px;border:1px solid var(--line);background:rgba(255,255,255,.08);transition:transform .15s,background .2s}
.tag:active{transform:scale(.9);background:rgba(79,123,255,.5)}
.x{position:absolute;top:10px;right:10px;width:38px;height:38px;border-radius:50%;background:rgba(255,255,255,.1)}
.toast{position:fixed;z-index:40;left:50%;top:calc(env(safe-area-inset-top,0px) + 70px);width:min(92%,420px);transform:translate(-50%,-190%);opacity:0;pointer-events:none;display:flex;gap:12px;align-items:center;padding:14px 44px 16px 14px;border-radius:20px;overflow:hidden}
.toast.on{pointer-events:auto;animation:drop .7s cubic-bezier(.2,1.4,.4,1) forwards}
@keyframes drop{to{transform:translate(-50%,0);opacity:1}}
.toast .bi{font-size:28px;display:inline-block}
.toast.on .bi{animation:ring2 1s ease .5s 2}
@keyframes ring2{0%,100%{transform:rotate(0)}20%{transform:rotate(18deg)}40%{transform:rotate(-16deg)}60%{transform:rotate(10deg)}80%{transform:rotate(-8deg)}}
.toast b{display:block}
.toast small{color:var(--muted)}
.toast::before{content:"";position:absolute;top:0;bottom:0;width:60px;left:-80px;background:linear-gradient(90deg,transparent,rgba(255,255,255,.25),transparent);transform:skewX(-20deg)}
.toast.on::before{animation:shine 1.4s ease .6s}
@keyframes shine{to{left:110%}}
.toast .pb{position:absolute;left:0;bottom:0;height:3px;width:100%;background:var(--grad);transform-origin:left}
.toast.on .pb{animation:pb 8s linear forwards}
@keyframes pb{to{transform:scaleX(0)}}
.toast .tx{position:absolute;top:8px;right:8px;width:30px;height:30px;border-radius:50%;background:rgba(255,255,255,.1);font-size:14px}
.ripple{position:absolute;border-radius:50%;background:rgba(255,255,255,.4);transform:scale(0);animation:rp .6s linear;pointer-events:none}
@keyframes rp{to{transform:scale(4);opacity:0}}
@media (prefers-reduced-motion:reduce){.ring,.ring>div,.orb,.gem,.bub,.swirl,.banner svg{animation:none}}
</style>
</head>
<body>
<div id="bg"></div>
<div class="swirl"></div><div class="orb"></div><div class="bub"></div><div class="gem"></div>
<canvas id="snow"></canvas>
<div class="top">
  <button class="ib g" id="mute" aria-label="Bật tắt âm thanh">🔊</button>
  <button class="ib g" id="burger" aria-label="Mở menu">☰</button>
</div>

<div class="dn g"><div class="donut"></div><div style="flex:1"><div class="ln"></div><div class="ln" style="background:#8a5cff;width:70%"></div><div class="ln" style="width:85%"></div></div></div>
<div class="pl g"><div class="pbtn">▶</div><div style="flex:1"><div class="ln"></div><div class="ln" style="width:75%"></div></div></div>

<div class="hero">
  <div class="win g">
    <div class="banner">
      <svg viewBox="0 0 800 120" preserveAspectRatio="none"><path d="M0 70 Q100 20 200 70 T400 70 T600 70 T800 70 V120 H0Z" fill="rgba(255,255,255,.2)"/></svg>
      <svg viewBox="0 0 800 120" preserveAspectRatio="none"><path d="M0 90 Q100 50 200 90 T400 90 T600 90 T800 90 V120 H0Z" fill="rgba(160,120,255,.35)"/></svg>
    </div>
    <div class="ring"><div id="av">🐶</div></div>
    <h1>Xin chào</h1>
    <p class="sub">Xin chào!</p>
    <p class="loc">📍 Thanh Hoá</p>
    <div class="soc">
      <a class="chip" href="https://discord.com" target="_blank" rel="noopener">Discord</a><a class="chip" href="https://facebook.com" target="_blank" rel="noopener">Facebook</a><a class="chip" href="https://tiktok.com" target="_blank" rel="noopener">TikTok</a><a class="chip" href="https://instagram.com" target="_blank" rel="noopener">Instagram</a>
    </div>
    <div class="views">👁 <span id="vc">1</span> lượt xem</div>
  </div>
</div>

<section class="info"><div class="icard g" id="icard">
<div class="ich"><span><i class="d"></i>GIỚI THIỆU</span><span class="pubp">● Public</span></div>
<div class="icb"><small>TÊN TRANG</small>
<div class="nm">Xin chào <svg width="24" height="24" viewBox="0 0 24 24"><circle cx="12" cy="12" r="11" fill="#4a90ff"/><path d="M7 12.5l3.2 3.2L17 9" stroke="#fff" stroke-width="2.4" fill="none" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
<p class="t">Đây là trang bio viết bằng mã thuần trong một file duy nhất. Tuyết rơi, vòng sáng, âm thanh khi chạm và thông báo đều do code tạo ra, không dùng thư viện hay file âm thanh nào.</p>
<div class="tiles"><div class="tile t1">🧊<b>HTML</b><small>CẤU TRÚC</small></div><div class="tile t2">🎨<b>CSS</b><small>GIAO DIỆN</small></div><div class="tile t3">⚡<b>JS</b><small>ÂM THANH</small></div></div>
<p class="mono">không cần đăng nhập · không cần app · mở là chạy</p></div></div></section>
<div class="hint" id="hint">↓ Lướt xuống</div>

<div class="tabs g">
  <button class="tab cur" data-p="" aria-label="Trang chủ">🏠</button>
  <button class="tab" data-p="hobby" aria-label="Sở thích">🎮</button>
  <button class="tab" data-p="links" aria-label="Mạng xã hội">🔗</button>
  <button class="tab" data-p="contact" aria-label="Liên hệ">💌</button>
</div>

<div class="toast g" id="toast"><span class="bi">🔔</span><div><b>Chào mừng bạn đến trang của mình!</b><small>Chạm ☰ để xem thêm nhiều mục khác.</small></div><button class="tx" id="tx" aria-label="Đóng thông báo">✕</button><span class="pb"></span></div>
<div class="scrim" id="scrim"></div>

<nav id="nav" class="g">
  <h3>Menu</h3>
  <button class="item cur" data-p="">🏠 Trang chủ</button>
  <button class="item" data-p="about">👤 Giới thiệu</button>
  <button class="item" data-p="hobby">🎮 Sở thích</button>
  <button class="item" data-p="links">🔗 Mạng xã hội</button>
  <button class="item" data-p="contact">💌 Liên hệ</button>
  <hr>
  <button class="item" id="pickbg">🖼️ Đổi ảnh nền</button>
  <button class="item" id="pickav">🐶 Đổi ảnh đại diện</button>
  <div class="vol"><label><span>Âm lượng</span><span id="vv">60%</span></label><input type="range" id="vol" min="0" max="100" value="60"></div>
</nav>

<div class="panel g" id="about"><button class="x" data-p="">✕</button><h2>Giới thiệu</h2><p>Xin chào! Mình là [tên bạn]. Hãy thay đoạn này bằng vài câu về bản thân: bạn thích gì, đang làm gì, muốn nói gì với mọi người.</p><div class="row"><span>Nơi sống</span><span>Thanh Hoá</span></div><div class="row"><span>Tuổi</span><span>[...]</span></div></div>
<div class="panel g" id="hobby"><button class="x" data-p="">✕</button><h2>Sở thích</h2><p>Chạm vào từng mục để nghe âm thanh.</p><div class="tags"><button class="tag">🎮 Chơi game</button><button class="tag">🎧 Nghe nhạc</button><button class="tag">🎬 Xem phim</button><button class="tag">📷 Chụp ảnh</button><button class="tag">🍜 Ăn ngon</button></div></div>
<div class="panel g" id="links"><button class="x" data-p="">✕</button><h2>Mạng xã hội</h2><div class="row"><span>Discord</span><span>[tên]</span></div><div class="row"><span>Facebook</span><span>[tên]</span></div><div class="row"><span>TikTok</span><span>@[tên]</span></div><div class="row"><span>Instagram</span><span>@[tên]</span></div></div>
<div class="panel g" id="contact"><button class="x" data-p="">✕</button><h2>Liên hệ</h2><p>Nhắn mình qua Zalo hoặc email nhé.</p><div class="row"><span>Zalo</span><span>[số điện thoại]</span></div><div class="row"><span>Email</span><span>[email]</span></div></div>
<input type="file" id="file" accept="image/*" hidden>

<script>
var ctx=null,on=true,vol=.6;
function ac(){try{if(!ctx)ctx=new (window.AudioContext||window.webkitAudioContext)();if(ctx.state==="suspended")ctx.resume()}catch(e){}return ctx}
function tone(f,d,t,dl){if(!on)return;var c=ac();if(!c)return;var s=c.currentTime+(dl||0),o=c.createOscillator(),g=c.createGain();o.type=t||"sine";o.frequency.value=f;g.gain.setValueAtTime(.0001,s);g.gain.exponentialRampToValueAtTime(Math.max(vol*.35,.0002),s+.01);g.gain.exponentialRampToValueAtTime(.0001,s+d);o.connect(g);g.connect(c.destination);o.start(s);o.stop(s+d+.02)}
var snd={tap:function(){tone(700,.08,"square")},open:function(){tone(520,.12);tone(780,.18,"sine",.08)},close:function(){tone(780,.12);tone(520,.18,"sine",.08)},go:function(){tone(880,.25,"triangle");tone(1320,.3,"sine",.07)},tag:function(){tone(400+Math.random()*600,.15,"triangle")},bell:function(){tone(1046,.3,"sine");tone(1568,.4,"sine",.12)}};
var nav=document.getElementById("nav"),scrim=document.getElementById("scrim"),cur="";
function show(p){document.querySelectorAll(".panel").forEach(function(e){e.classList.toggle("on",e.id===p)});
  document.querySelectorAll(".item[data-p],.tab[data-p]").forEach(function(b){b.classList.toggle("cur",b.dataset.p===p)});
  nav.classList.remove("on");scrim.classList.toggle("on",!!p);cur=p}
function menu(o){nav.classList.toggle("on",o);scrim.classList.toggle("on",o||!!cur);o?snd.open():snd.close()}
document.getElementById("burger").onclick=function(){menu(!nav.classList.contains("on"))};
scrim.onclick=function(){if(nav.classList.contains("on")){menu(false);if(!cur)scrim.classList.remove("on")}else{show("");snd.close()}};
document.querySelectorAll("[data-p]").forEach(function(b){b.addEventListener("click",function(){show(b.dataset.p);snd.go();if(b.dataset.p===""&&!b.classList.contains("x"))scrollTo({top:0,behavior:"smooth"})})});
document.querySelectorAll(".tag").forEach(function(t){t.addEventListener("click",snd.tag)});
document.querySelectorAll(".chip").forEach(function(t){t.addEventListener("click",snd.tap)});
var mb=document.getElementById("mute");mb.onclick=function(){on=!on;mb.textContent=on?"🔊":"🔇";if(on)snd.tap()};
var vi=document.getElementById("vol");vi.oninput=function(){vol=vi.value/100;document.getElementById("vv").textContent=vi.value+"%"};vi.onchange=snd.tap;
var file=document.getElementById("file"),target="bg";
document.getElementById("pickbg").onclick=function(){target="bg";file.click()};
document.getElementById("pickav").onclick=function(){target="av";file.click()};
file.onchange=function(){var f=file.files[0];if(!f)return;var u=URL.createObjectURL(f);
  if(target==="bg"){document.getElementById("bg").style.backgroundImage="linear-gradient(rgba(5,8,24,.35),rgba(5,8,24,.35)),url("+u+")"}
  else{var a=document.getElementById("av");a.style.backgroundImage="url("+u+")";a.textContent=""}
  nav.classList.remove("on");scrim.classList.toggle("on",!!cur);snd.go();file.value=""};
document.addEventListener("pointerdown",function(e){var b=e.target.closest("button,a.chip");if(!b||b.classList.contains("ib")||b.classList.contains("tx"))return;
  var r=b.getBoundingClientRect(),d=Math.max(r.width,r.height),s=document.createElement("span");s.className="ripple";
  s.style.cssText="width:"+d+"px;height:"+d+"px;left:"+(e.clientX-r.left-d/2)+"px;top:"+(e.clientY-r.top-d/2)+"px";b.appendChild(s);setTimeout(function(){s.remove()},600)});
var tt=document.getElementById("toast"),tm;
function hideToast(){tt.classList.remove("on");clearTimeout(tm);tm=setTimeout(toast,10000)}
function toast(){clearTimeout(tm);tt.classList.remove("on");void tt.offsetWidth;tt.classList.add("on");snd.bell();tm=setTimeout(hideToast,8000)}
document.getElementById("tx").onclick=function(){clearTimeout(tm);hideToast();snd.tap()};
setTimeout(toast,900);
var ic=document.getElementById("icard"),ht=document.getElementById("hint");
if("IntersectionObserver" in window){new IntersectionObserver(function(es){es.forEach(function(e){if(e.isIntersecting){ic.classList.add("in");snd.tag()}})},{threshold:.35}).observe(ic)}else{ic.classList.add("in")}
addEventListener("scroll",function(){ht.style.opacity=scrollY>40?0:1},{passive:true});
try{var n=parseInt(localStorage.getItem("vc")||"0",10)+1;localStorage.setItem("vc",n);document.getElementById("vc").textContent=n}catch(e){}
var cv=document.getElementById("snow"),g=cv.getContext("2d"),P=[];
function rs(){cv.width=innerWidth;cv.height=innerHeight}rs();addEventListener("resize",rs);
for(var i=0;i<60;i++)P.push({x:Math.random()*innerWidth,y:Math.random()*innerHeight,s:1+Math.random()*3,v:.4+Math.random()*1.2,w:Math.random()*6});
(function loop(){g.clearRect(0,0,cv.width,cv.height);g.fillStyle="rgba(200,220,255,.85)";
  P.forEach(function(p){p.y+=p.v;p.w+=.02;p.x+=Math.sin(p.w)*.4;if(p.y>cv.height){p.y=-5;p.x=Math.random()*cv.width}g.fillRect(p.x,p.y,p.s,p.s)});
  requestAnimationFrame(loop)})();
</script>
</body>
</html>
