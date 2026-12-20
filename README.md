[Uploading index.html…]()
<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="default">
<meta name="apple-mobile-web-app-title" content="ทรัพย์สินของฉัน">
<meta name="theme-color" content="#fbfbf2" media="(prefers-color-scheme: light)">
<meta name="theme-color" content="#0d1c24" media="(prefers-color-scheme: dark)">
<link rel="manifest" href="manifest.json">
<link rel="apple-touch-icon" href="icon-180.png">
<link rel="icon" type="image/png" href="icon-192.png">
<title>ทรัพย์สินของฉัน</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Sans+Thai:wght@400;500;600;700&display=swap" rel="stylesheet">
<script>try{var t=localStorage.getItem('my-assets-theme');if(t==='light'||t==='dark')document.documentElement.dataset.theme=t}catch(e){}</script>
<style>
:root{color-scheme:light dark;--bg:light-dark(#fbfbf2,#0d1c24);--sea:light-dark(#bfe3ee,#123441);--ink:light-dark(#13242e,#e8f1f3);--mute:light-dark(#4d6470,#9db4bd);--line:light-dark(#d9dccb,#24404c);--card:light-dark(#ffffff,#13262f);--brown:light-dark(#a8551b,#e08a4c);--acc:light-dark(#d6127e,#ff5fb0);--red:light-dark(#b8321f,#ff7a66);--up:light-dark(#15803d,#4ade80);--lv1:light-dark(#D9694A,#F29A7E);--lv2:light-dark(#B8860B,#F5C451);--lv3:light-dark(#2A7FA3,#4FB3D9);--lv4:light-dark(#5E9E1A,#B5E26B);--lv5:light-dark(#15803D,#4ADE80)}
:root[data-theme=light]{color-scheme:light}:root[data-theme=dark]{color-scheme:dark}
*{box-sizing:border-box;min-width:0}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.6 "IBM Plex Sans Thai",system-ui,sans-serif;overflow-x:clip}
.num{font-variant-numeric:tabular-nums;letter-spacing:-.01em}
.wrap{max-width:1240px;margin:0 auto;padding:0 16px}
h1,h2{line-height:1.1;margin:0}
button,input,select,textarea{font:inherit;font-size:16px;color:inherit}
button{cursor:pointer;min-height:44px;border-radius:10px;border:1px solid var(--line);background:var(--card);padding:0 16px}
button.pri{background:var(--acc);border-color:var(--acc);color:#fff;font-weight:700}
button:focus-visible,input:focus-visible,select:focus-visible,textarea:focus-visible{outline:3px solid var(--acc);outline-offset:2px}
@media (prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important}}
</style>
</head>
<body>

<style>
.hero{background:var(--sea);padding:14px 0 16px;border-bottom:2px solid var(--brown)}
.top{display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap}
.topb{display:flex;gap:8px;align-items:center;margin-left:auto}
#thBtn{display:inline-flex;align-items:center;justify-content:center;gap:6px;min-width:44px;height:44px;padding:0 12px;border-radius:999px;font-size:14px;font-weight:600}#thBtn svg{flex:none}@media(max-width:520px){#thBtn span{display:none}#thBtn{padding:0}}
#lockBtn{display:inline-flex;align-items:center;gap:6px;font-weight:700;font-size:14px;padding:0 12px;border-radius:999px}
#lockBtn[aria-pressed=true]{background:var(--ink);color:var(--bg);border-color:var(--ink)}
#addBtn[hidden]{display:none}
.top h1{font-size:clamp(22px,5vw,30px);font-weight:700}
.mode{font-size:13px;color:var(--mute)}
.mig{display:flex;gap:10px;align-items:center;flex-wrap:wrap;margin-top:10px;padding:10px 12px;border:2px solid var(--acc);border-radius:12px;background:var(--bg);font-size:15px}
.mig[hidden]{display:none}
.net{margin-top:10px}
@media(max-width:760px){.net{grid-template-columns:minmax(0,1fr)}}
.net .lbl{font-size:14px;color:var(--mute)}
.big{font-size:clamp(32px,8.5vw,50px);font-weight:700;line-height:1.05}
.split{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:10px;margin-top:6px;max-width:620px}
.split .lbl{font-size:13px;display:block;line-height:1.3}
.split b{display:block;font-size:clamp(16px,4.6vw,22px);white-space:nowrap}
.pie{position:relative;width:min(260px,72vw);margin:0 auto}
.pie svg{display:block;width:100%;transform:rotate(-90deg)}
.pie circle{fill:none;stroke-width:7}
.pc{position:absolute;inset:0;display:grid;place-content:center;text-align:center;font-size:13px;color:var(--mute)}
.pc b{font-size:clamp(18px,5vw,22px);color:var(--ink)}
.tabs{display:flex;gap:6px;margin-top:10px;border-bottom:2px solid var(--brown)}
.tabs button{border:0;border-radius:10px 10px 0 0;background:transparent;font-weight:700;color:var(--mute);padding:0 16px}
.tabs button[aria-pressed=true]{background:var(--bg);color:var(--ink)}
.hero.items .tabs{margin-bottom:-16px}
[data-v][hidden]{display:none!important}
</style>
<header class="hero">
 <div class="wrap">
  <div class="top">
   <h1>ทรัพย์สินของฉัน</h1>
   <div class="topb">
    <button id="thBtn" type="button" aria-label="ธีม: อัตโนมัติ" title="เปลี่ยนธีม"></button>
    <button id="lockBtn" aria-pressed="true" title="ล็อก/ปลดล็อกการแก้ไข"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" aria-hidden="true"><rect x="4" y="10.5" width="16" height="10.5" rx="2.5"/><path id="lockArc" d="M8 10.5V7.5a4 4 0 0 1 8 0v3"/></svg><span id="lockTxt">ล็อกอยู่</span></button>
    <button class="pri" id="addBtn">+ เพิ่มรายการ</button>
   </div>
  </div>
  <div class="mode" id="mode">กำลังโหลดข้อมูล…</div>
  <div class="mig" id="mig" hidden><span id="migTxt"></span><button class="pri" id="migBtn">ย้ายข้อมูลขึ้นบัญชี</button></div>
  <nav class="tabs" id="tabs" aria-label="หน้า">
   <button data-t="overview" aria-pressed="true">ภาพรวม</button>
   <button data-t="items" aria-pressed="false">รายการ / กรอกข้อมูล</button>
   <button data-t="goals" aria-pressed="false">เป้าหมาย</button>
   <button data-t="retire" aria-pressed="false">วางแผน</button>
  </nav>
  <div class="net" data-v="overview">
   <div>
    <div class="nrow"><span class="lbl">มูลค่าสุทธิ (ทรัพย์สิน − หนี้สิน)</span><span class="ccyT" id="ovCcy" role="group" aria-label="สกุลเงินที่แสดง"><button type="button" data-c="thb">฿ บาท</button><button type="button" data-c="usd">$ USD</button></span></div>
    <div class="big num" id="netV">฿0</div>
    <div class="fxn" id="fxN">&nbsp;</div>
    <div class="split">
     <div><span class="lbl">ทรัพย์สินรวม</span><b class="num" id="aV">฿0</b></div>
     <div><span class="lbl">หนี้สินรวม</span><b class="num" id="dV" style="color:var(--red)">฿0</b></div>
     <div><span class="lbl">กำไร/ขาดทุนรวม</span><b class="num" id="gV">฿0</b></div>
    </div>
   </div>
  </div>
 </div>
</header>

<style>
.alerts{margin:12px 0 0}
.alert{background:var(--card);border:1px solid var(--brown);border-radius:10px;padding:7px 12px;font-size:14px;margin-bottom:6px}
.tools{display:flex;gap:10px;flex-wrap:wrap;margin:18px 0 12px}
.tools input{flex:1 1 200px;min-height:44px;padding:0 12px;border:1px solid var(--line);border-radius:10px;background:var(--card)}
.tools select{min-height:44px;padding:0 10px;border:1px solid var(--line);border-radius:10px;background:var(--card)}
.chips{display:flex;gap:8px;overflow-x:auto;padding-bottom:6px}
.chips button{flex:none;min-height:38px;font-size:14px;border-radius:999px;padding:0 14px}
.chips button[aria-pressed=true]{background:var(--ink);color:var(--bg);border-color:var(--ink)}
.list{margin:8px 0 28px}
.grp{margin-top:14px}
.gh{display:flex;align-items:center;gap:8px;font-size:16px;margin:0 0 8px;padding:0 15px 6px 19px;border-bottom:1px solid var(--line)}
.gh .small{font-weight:400}
.gh{cursor:pointer;user-select:none}
.gh .gtog{font-size:12px;font-weight:400;color:var(--mute);border:1px solid var(--line);border-radius:999px;padding:1px 9px;white-space:nowrap}
.gh:hover .gtog{color:var(--ink)}
.grp.closed .lbox{display:none}
.pbar{display:flex;justify-content:space-between;align-items:center;gap:8px;padding:10px 14px 2px;flex-wrap:wrap}
.psl{display:inline-flex;align-items:center;gap:2px;border:1px solid var(--line);border-radius:999px;padding:0 4px 0 12px;font-size:13px;color:var(--mute);background:var(--card)}
.psort{border:0;background:none;font:inherit;font-size:13px;color:var(--ink);padding:6px 4px;min-height:34px}
.pccy{border:1px solid var(--line);border-radius:999px;padding:6px 12px;font-size:13px;background:var(--card);min-height:34px}
.pcols,.sr{display:grid;grid-template-columns:minmax(0,1.5fr) minmax(0,1fr) minmax(0,.95fr);gap:6px;align-items:center}@media(min-width:700px){.pcols,.sr{grid-template-columns:minmax(0,2fr) minmax(0,1fr) minmax(0,1fr);gap:16px}}
.pcols{padding:8px 12px 6px;font-size:11.5px;color:var(--mute)}.pcols span:not(:first-child){text-align:end}
.sr{width:100%;padding:11px 12px;border:0;border-top:1px solid var(--line);background:none;text-align:start;color:inherit;font-family:inherit;cursor:pointer;min-height:60px}
.sr:hover{background:color-mix(in srgb,var(--ink) 4%,transparent)}
.sr b{display:block;font-size:15.5px;font-weight:700;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.sr span>span,.sr-l>span,.sr-m>span,.sr-r>span{display:block;font-size:12px;color:var(--mute);margin-top:2px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.sr-m,.sr-r{text-align:end}.sr-m b{font-weight:600}.sr-r b{font-size:14.5px}
.sr-r.up b,.sr-r.up>span{color:var(--up)}.sr-r.dn b,.sr-r.dn>span{color:var(--red)}.sr .na{color:var(--mute);font-weight:400}
i.pie{--pc:light-dark(var(--c),color-mix(in srgb,var(--c) 55%,#fff));display:inline-block;width:13px;height:13px;border-radius:50%;margin-right:5px;vertical-align:-2px;background:conic-gradient(var(--pc) calc(var(--p)*1%),color-mix(in srgb,var(--pc) 20%,transparent) 0);box-shadow:inset 0 0 0 1.5px var(--pc)}
.psum{display:flex;justify-content:space-between;align-items:center;gap:10px;padding:10px 14px;border-top:1px solid var(--line);background:color-mix(in srgb,var(--ink) 4%,transparent);font-size:13px;color:var(--mute)}
.pbox{border-left:4px solid var(--c)}
.nrow{display:flex;align-items:center;justify-content:space-between;gap:10px;flex-wrap:wrap}
.ccyT{display:inline-flex;border:1px solid color-mix(in srgb,currentColor 30%,transparent);border-radius:999px;padding:2px;gap:2px}
.ccyT button{border:0;background:none;color:inherit;font:inherit;font-size:12.5px;font-weight:600;padding:4px 11px;border-radius:999px;min-height:30px;opacity:.75;cursor:pointer}
.ccyT button[aria-pressed=true]{background:var(--card);color:var(--ink);opacity:1}
.fxn{font-size:12.5px;opacity:.85;margin-top:2px;min-height:1.5em}
.fxn{display:flex;align-items:center;gap:14px;flex-wrap:wrap;margin-bottom:10px}.fxb{border:0;background:none;color:inherit;font:inherit;font-size:12.5px;padding:2px 0;opacity:.8;cursor:pointer;min-height:28px}.fxb .pen{vertical-align:-1px;margin-left:2px}.fxb:hover{opacity:1;text-decoration:underline;text-underline-offset:3px}
.xrow{display:flex;align-items:center;gap:10px;margin:10px 0 4px;flex-wrap:wrap}
.ccyT button{transition:background-color .2s,color .2s,opacity .2s}
@keyframes ccyf{from{opacity:.25}to{opacity:1}}.ccyf{animation:ccyf .28s ease-out}
@media(prefers-reduced-motion:reduce){.ccyf{animation:none}}
.sr.tg,.ln.tg{position:relative}.sr.tg{padding-bottom:15px}.ln.tg{padding-bottom:13px}
.tbar{position:absolute;left:0;right:0;bottom:0;height:5px;background:color-mix(in srgb,var(--mute) 18%,transparent);pointer-events:none}
.tbar::before{content:'';position:absolute;left:0;top:0;bottom:0;width:var(--w);background:color-mix(in srgb,var(--c) 75%,var(--card));border-radius:0 3px 3px 0}
.hit .tbar::before{background:var(--up);border-radius:0}
.sr.hit,.ln.hit,.gc.hit{background-color:color-mix(in srgb,var(--up) 9%,transparent);background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='120' height='70'%3E%3Cg opacity='.42'%3E%3Crect x='8' y='10' width='3' height='9' rx='1' fill='%235b47c9' transform='rotate(25 9 14)'/%3E%3Crect x='40' y='48' width='3' height='9' rx='1' fill='%2322c55e' transform='rotate(-30 41 52)'/%3E%3Crect x='70' y='14' width='3' height='8' rx='1' fill='%23f59e0b' transform='rotate(60 71 18)'/%3E%3Crect x='100' y='40' width='3' height='9' rx='1' fill='%23d6127e' transform='rotate(-15 101 44)'/%3E%3Crect x='24' y='56' width='3' height='7' rx='1' fill='%2338bdf8' transform='rotate(45 25 59)'/%3E%3Crect x='90' y='6' width='3' height='7' rx='1' fill='%2322c55e' transform='rotate(-50 91 9)'/%3E%3Ccircle cx='56' cy='30' r='1.8' fill='%23f59e0b'/%3E%3Ccircle cx='112' cy='62' r='1.6' fill='%235b47c9'/%3E%3Ccircle cx='4' cy='38' r='1.6' fill='%23d6127e'/%3E%3C/g%3E%3C/svg%3E");background-size:120px 70px}
.sr .sr-l .tsh{display:inline;margin:0;font-size:12px;color:var(--ink);font-weight:600}.psh{padding:6px 14px 0;font-size:12.5px;color:var(--mute)}.psh b{color:var(--ink);font-weight:600}.psh.over,.psh.over b{color:var(--red)}
.tbadge{position:absolute;top:6px;right:10px;font-size:10.5px;font-weight:700;color:var(--up);background:color-mix(in srgb,var(--up) 15%,var(--card));border-radius:999px;padding:0 7px;line-height:17px;pointer-events:none}
.sr.hit .sr-r,.sr.hit .sr-m{padding-top:6px}.psum b{white-space:nowrap;font-size:13.5px}.psum b.up{color:var(--up)}.psum b.dn{color:var(--red)}
.grp.closed .gh{margin-bottom:0}
.gh .gt{margin-left:auto;font-size:16px}
.dt{flex:none;width:10px;height:10px;border-radius:50%;background:var(--c);display:inline-block}
.lbox{background:var(--card);border:1px solid var(--line);border-radius:12px;overflow:hidden}
.ln{display:grid;grid-template-columns:minmax(0,1.3fr) minmax(0,1.6fr) minmax(0,1.6fr) 7.5em;gap:14px;align-items:center;width:100%;min-height:52px;padding:8px 14px;border:0;border-top:1px solid var(--line);border-left:4px solid var(--c);border-radius:0;background:none;text-align:start;font-size:14px}
.ln:first-child{border-top:0}
.ln:hover{background:color-mix(in srgb,var(--c) 7%,transparent)}
.ln-n{display:flex;align-items:center;gap:8px;min-width:0}
.ln-n b{overflow:hidden;text-overflow:ellipsis;white-space:nowrap;font-size:15px}
.ln-d,.ln-p{font-size:13px;color:var(--mute);overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.ln-v{text-align:end;font-size:16px;white-space:nowrap}
@media(max-width:760px){.gh{padding:0 13px 6px 17px}.ln{grid-template-columns:minmax(0,1fr) auto;grid-template-areas:"n v" "d d" "p p";gap:2px 10px;padding:9px 12px}.ln-n{grid-area:n}.ln-v{grid-area:v}.ln-d{grid-area:d}.ln-p{grid-area:p}.ln-d:empty,.ln-p:empty{display:none}}
.pp{background:var(--card);border:1px solid var(--line);border-radius:12px;padding:12px 14px;margin-top:16px}
.pp summary{cursor:pointer;font-weight:700;min-height:28px}
.fxr{display:flex;align-items:center;gap:8px;flex-wrap:wrap;margin:10px 0;font-size:15px}
.pp input{min-height:44px;padding:0 10px;border:1px solid var(--line);border-radius:10px;background:var(--bg);width:9em}
.prow{display:grid;grid-template-columns:minmax(0,1fr) 9em;gap:4px 10px;align-items:center;padding:8px 0;border-top:1px solid var(--line)}
.prow .m{font-size:13px;color:var(--mute)}
.fetch{display:grid;gap:6px;margin:0 0 10px;padding:10px;border:1px dashed var(--line);border-radius:10px}
.fetch button{justify-self:start}
.card{margin:12px 0 0;padding:12px 14px;background:var(--card);border:1px solid var(--line);border-radius:14px}
.card h2{font-size:19px;line-height:1.2}
.ov2{display:grid;grid-template-columns:minmax(0,1fr);gap:0 12px;align-items:start;margin-bottom:20px}
@media(min-width:900px){.ov2{grid-template-columns:minmax(0,1fr) minmax(0,1fr)}.hist-card{grid-column:1/-1}}
.seg{display:inline-flex;margin:12px 0;border:1px solid var(--line);border-radius:999px;padding:3px;gap:3px}
.seg button{border:0;border-radius:999px;min-height:38px;font-size:14px;background:transparent}
.seg button[aria-pressed=true]{background:var(--ink);color:var(--bg)}
.invg{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1.1fr);gap:28px;align-items:center}
@media(max-width:560px){.invg{grid-template-columns:minmax(0,1fr);gap:8px}}
.pie2{position:relative;width:min(300px,62vw);margin:2px auto 0}
@media(min-width:561px){.pie2{width:min(380px,100%)}}
.pie2 svg{display:block;width:100%;overflow:visible}
.pie2 .ct{fill:var(--ink);stroke:none}
.pie2 text{font:600 8.5px "IBM Plex Sans Thai",sans-serif;fill:#fff;text-anchor:middle;paint-order:stroke;stroke:rgba(0,0,0,.35);stroke-width:2px}
.ir{display:grid;grid-template-columns:minmax(0,1fr) auto auto;gap:0 12px;align-items:center;padding:7px 0;border-top:1px solid var(--line);font-size:15px}
.ir{width:100%;text-align:start;background:none;border-left:0;border-right:0;border-bottom:0;border-radius:0;min-height:0;cursor:pointer}
.ir.back{border:2px solid var(--c);border-radius:12px;padding:7px 10px;margin-bottom:2px}
.ir .ar{font-size:20px;margin-right:8px}
.pie2 svg [data-k]{cursor:pointer}
.pie2 text{pointer-events:none}
.tgf{display:grid;gap:8px;margin:12px 0}
.tgf label{display:grid;grid-template-columns:minmax(0,1fr) 7em auto;align-items:center;gap:10px;font-size:15px}
.tgf input{min-height:44px;padding:0 10px;border:1px solid var(--line);border-radius:10px;background:var(--card);text-align:end}
.tgf .s{font-size:12px;color:var(--mute)}
.tgsum{text-align:end;font-size:15px}
.ih{display:flex;justify-content:space-between;align-items:center;gap:8px}
.ih button{min-height:32px;font-size:13px;padding:0 12px;font-weight:600}
.ir .tl{grid-column:1/-1;margin-top:6px;display:grid;grid-template-columns:minmax(0,1fr) 13.5em;gap:10px;align-items:center}
.ir .tl .ts{display:flex;justify-content:flex-end;gap:6px;font-size:12px;white-space:nowrap;order:2}
@media(max-width:560px){.ir .tl{grid-template-columns:minmax(0,1fr);gap:3px}.ir .tl .ts{order:0}}
.ir .tl .tb{position:relative;height:8px;border-radius:4px;background:var(--line)}
.ir .tl .tb i{position:absolute;left:0;top:0;bottom:0;border-radius:4px;background:var(--c)}
.ir .tl .tb b{position:absolute;top:-4px;bottom:-4px;width:3px;margin-left:-1.5px;background:var(--ink);border-radius:2px}
.ir .d{display:inline-block;width:11px;height:11px;border-radius:50%;margin-right:8px;background:var(--c)}
.ir .s{font-size:12px;color:var(--mute);line-height:1.35}
.ir .r{text-align:end}

#inv[hidden],#debt[hidden]{display:none}
.dsum{list-style:none;cursor:pointer;display:flex;align-items:baseline;gap:10px;min-height:32px}
.dsum::-webkit-details-marker{display:none}
.dsum #dSum{color:var(--red);font-weight:700;font-size:15px;margin-left:auto}
#debtD[open] #dSum{display:none}
.chev::after{content:"ซ่อน ▴";font-size:13px;color:var(--mute);white-space:nowrap}
.fold[open] .chev,#topD .chev,#histD .chev{margin-left:auto}
.fold:not([open]) .chev::after{content:"แสดง ▾"}
.dtop{display:flex;align-items:baseline;gap:12px;margin:4px 0 6px}
.dtop b{font-size:24px;color:var(--red)}
.dbar{height:14px;border-radius:7px;background:var(--line);overflow:hidden}
.dbar i{display:block;height:100%;background:var(--red);border-radius:7px}
.dlab{display:flex;justify-content:space-between;gap:10px;flex-wrap:wrap;margin:6px 0 4px;font-weight:700}
#debt .rows{margin-top:14px}

.rows{display:grid;gap:0;margin-top:6px}
.cr{display:grid;grid-template-columns:minmax(0,1fr) auto;gap:2px 12px;padding:6px 0;font-size:15px;border-top:1px solid var(--line);background:none;border-left:0;border-right:0;border-bottom:0;border-radius:0;text-align:start;min-height:0;width:100%}
.cr .bar{grid-column:1/-1;height:5px;border-radius:3px;background:var(--line)}
.cr .bar i{display:block;height:100%;border-radius:3px;background:var(--c)}
.cr .s{font-size:12px;color:var(--mute)}
.empty{padding:30px 16px;text-align:center;color:var(--mute);border:1px dashed var(--line);border-radius:12px}
</style>
<main class="wrap">
 <div data-v="overview">
  <div class="alerts" id="alerts"></div>
  <section class="card" id="inv">
   <h2 class="ih">สัดส่วนทรัพย์สิน <button id="tgBtn2" type="button">ตั้งเป้า</button></h2>
   <div class="small" id="invHint">แตะที่กราฟหรือรายการเพื่อดูรายละเอียดในกลุ่ม</div>
   <div class="invg">
    <div class="pie2"><svg id="invPie" viewBox="0 0 200 200" role="img" aria-label="กราฟวงกลมสัดส่วนทรัพย์สิน"></svg></div>
    <div><div id="invRows"></div></div>
   </div>
  </section>
  <div class="ov2">
  <section class="card" id="debt" hidden>
   <details id="debtD" class="fold" open>
    <summary class="dsum"><h2>หนี้สิน</h2><span class="num" id="dSum"></span><span class="chev" aria-hidden="true"></span></summary>
    <div class="dtop"><b class="num" id="dTot">฿0</b><span class="small" id="dCnt"></span></div>
    <div class="dbar"><i id="dBarI"></i></div>
    <div class="dlab"><span id="dRatio"></span><span class="small" id="dLevel"></span></div>
    <div class="small">เกณฑ์คร่าว ๆ: &lt;30% ดี · 30–50% ระวัง · &gt;50% สูง</div>
    <div id="dRows" class="rows"></div>
   </details>
  </section>
  <section class="card">
   <details id="topD" class="fold" open>
    <summary class="dsum"><h2>ทรัพย์สินมูลค่าสูงสุด</h2><span class="chev" aria-hidden="true"></span></summary>
    <div class="small">5 อันดับแรก แตะเพื่อแก้ไข</div>
    <div id="topRows" class="rows"></div>
   </details>
  </section>
  <section class="card hist-card">
   <details id="histD" class="fold" open>
   <summary class="dsum"><h2>มูลค่าสุทธิรายเดือน</h2><span class="chev" aria-hidden="true"></span></summary>
   <div class="small">กดบันทึกเดือนละครั้ง (กดซ้ำในเดือนเดียวกันจะทับค่าเดิม)</div>
   <div id="hSum" class="hsum"></div>
   <div class="hgrid">
    <div id="hTop" hidden>
     <div class="seg hseg" id="hSeg" role="group" aria-label="มุมมองกราฟ"><button type="button" data-m="net">แนวโน้ม</button><button type="button" data-m="ad">ทรัพย์/หนี้</button><button type="button" data-m="ch">เพิ่ม/ลด</button></div>
     <div id="hChart" class="hchart"></div>
     <div id="hFt" class="hft"></div>
    </div>
    <div>
     <div class="hdv"><span>รายเดือน</span><span class="small">แตะเพื่อแก้ไข</span></div>
     <div class="hist" id="hist"></div>
     <div class="hax" id="hAx"></div>
    </div>
   </div>
   <div class="btns hbtns"><button id="snapBtn">บันทึกยอดเดือนนี้</button><button id="backBtn" type="button">+ เพิ่มเดือนย้อนหลัง</button></div>
   </details>
  </section>
  </div>
 </div>
 <div data-v="items" hidden>
 <details class="pp" id="pp" hidden>
  <summary>อัปเดตราคาหุ้น / กองทุน / ทอง <span class="small" id="ppInfo"></span></summary>
  <label class="fxr">อัตราแลกเปลี่ยน 1 USD = <input id="fx" type="number" inputmode="decimal" step="any" min="0"> บาท</label>
  <div class="fetch">
   <button id="ppFetch">ดึงราคาหุ้น US + ค่าเงินล่าสุด</button>
   <div class="small">ใช้ Alpha Vantage แบบฟรี: ได้ราคาปิดวันทำการล่าสุดของหุ้นสหรัฐฯ และค่าเงิน USD/THB ทุกครั้งที่กดจะใช้โควตา 1 ครั้งต่อหุ้น 1 ตัว และอีก 1 ครั้งสำหรับค่าเงิน จากโควตาฟรีวันละ 25 ครั้ง หุ้นไทยและกองทุนยังต้องกรอกเอง</div>
  </div>
  <div id="ppRows"></div>
  <button class="pri" id="ppSave">บันทึกราคาทั้งหมด</button>
  <div class="small" id="ppMsg" style="margin-top:6px"></div>
 </details>
 <div class="tools">
  <input id="q" type="search" placeholder="ค้นหา ชื่อ หุ้น หมวด ธนาคาร หมายเหตุ" aria-label="ค้นหา">
  <select id="sort" aria-label="เรียงตาม">
   <option value="value">มูลค่ามาก → น้อย</option>
   <option value="name">ชื่อ ก → ฮ</option>
   <option value="date">ซื้อล่าสุดก่อน</option>
   <option value="gain">กำไรมากสุดก่อน</option>
  </select>
 </div>
 <div class="chips" id="chips"></div>
 <div class="list" id="list"></div>
 </div>
<div data-v="goals" hidden>
  <section class="card">
   <h2 class="ih">เป้าหมาย <button id="gAdd" type="button">+ เพิ่มเป้าหมาย</button></h2>
   <div class="small">ตั้งเป้า เช่น ดาวน์รถ ซื้อบ้าน ท่องเที่ยว แล้วเลือกว่าใช้เงินก้อนไหนเก็บ แอปจะบอกความคืบหน้าและยอดที่ต้องเก็บต่อเดือน</div>
   <div id="gList" class="glist"></div>
  </section>
 </div>
 <div data-v="retire" hidden>
  <section class="card">
   <h2>วางแผนเกษียณ</h2>
   <div class="small">ใส่ข้อมูลของคุณ แอปจะประมาณว่าต้องมีเงินเท่าไหร่ตอนเกษียณ และทรัพย์สินตอนนี้พาไปได้ถึงไหน ตัวเลขผลตอบแทนกับเงินเฟ้อเป็นสมมติฐานที่คุณปรับเองได้ ผลเป็นการประมาณเพื่อวางแผน ไม่ใช่คำแนะนำการลงทุน</div>
   <div class="rgrid">
    <div class="rin" id="rIn">
     <label>อายุตอนนี้<input id="rAge" type="number" inputmode="numeric" min="15" max="90" placeholder="เช่น 30"></label>
     <label>อายุที่จะเกษียณ<input id="rRet" type="number" inputmode="numeric" min="30" max="90" value="60"></label>
     <label>ใช้เงินถึงอายุ<input id="rLife" type="number" inputmode="numeric" min="50" max="110" value="85"></label>
     <label>ค่าใช้จ่ายต่อเดือนหลังเกษียณ (ค่าเงินวันนี้)<input id="rExp" type="number" inputmode="numeric" min="0" placeholder="เช่น 25000"></label>
     <label>เงินเฟ้อต่อปี (%)<input id="rInf" type="number" inputmode="decimal" step="0.1" min="0" max="15" value="3"></label>
     <label>ผลตอบแทนก่อนเกษียณ (%/ปี)<input id="rPre" type="number" inputmode="decimal" step="0.1" min="0" max="20" value="6"></label>
     <label>ผลตอบแทนหลังเกษียณ (%/ปี)<input id="rPost" type="number" inputmode="decimal" step="0.1" min="0" max="15" value="4"></label>
     <label>ลงทุนเพิ่มอยู่แล้วต่อเดือน (บาท)<input id="rAdd" type="number" inputmode="numeric" min="0" value="0"></label>
     <div class="rinc"><div class="small">นับทรัพย์สินกลุ่มไหนเป็นเงินเกษียณ</div><div id="rGroups" class="rgchips"></div></div>
    </div>
    <div class="rout" id="rOut"></div>
   </div>
  </section>
  <section class="card">
   <h2>ลงทุนเพิ่มทุกเดือน (DCA)</h2>
   <div class="small">ลองดูว่าถ้าลงทุนสม่ำเสมอทุกเดือน เงินจะโตเป็นเท่าไหร่ ผลตอบแทนเป็นสมมติฐาน ตลาดจริงขึ้นลงไม่เท่ากันทุกปี</div>
   <div class="rgrid">
    <div class="rin" id="dIn">
     <label class="span2">เริ่มจากเงินก้อน (บาท)<input id="dStart" type="number" inputmode="numeric" min="0" value="0"></label>
     <div class="span2 qbtn" id="dQuick"></div>
     <label>ลงทุนเดือนละ (บาท)<input id="dMon" type="number" inputmode="numeric" min="0" value="5000"></label>
     <label>ระยะเวลา (ปี)<input id="dYrs" type="number" inputmode="numeric" min="1" max="50" value="10"></label>
     <label class="span2">ผลตอบแทนที่คาดต่อปี (%)<input id="dRet" type="number" inputmode="decimal" step="0.5" min="0" max="20" value="6"></label>
    </div>
    <div class="rout" id="dOut"></div>
   </div>
  </section>
  <section class="card">
   <h2 class="ih">ลองสถานการณ์ (What-if) <button id="wReset" type="button">รีเซ็ต</button></h2>
   <div class="small">เลื่อนแถบเพื่อดูว่าถ้ามูลค่าแต่ละกลุ่มเปลี่ยนไป มูลค่าสุทธิจะเป็นเท่าไหร่ ใช้ดูความเสี่ยง ไม่ใช่การทำนายราคา ไม่บันทึกลงข้อมูลจริง</div>
   <div class="qbtn" id="wPre"><button type="button" data-p="-30">ตลาดลง −30%</button><button type="button" data-p="-10">ปรับฐาน −10%</button><button type="button" data-p="10">ขึ้น +10%</button><button type="button" data-p="30">ขาขึ้น +30%</button></div>
   <div class="rgrid">
    <div id="wIn" class="wsl"></div>
    <div class="rout" id="wOut"></div>
   </div>
  </section>
 </div>
</main>

<style>
.band{background:var(--card);border-top:1px solid var(--line);padding:24px 0 36px}
.band h2{font-size:24px;margin-bottom:6px}
.hist{display:grid;gap:2px;margin:4px 0 0}
.hr{display:grid;grid-template-columns:4.2em minmax(0,1fr) auto;gap:10px;align-items:center;font-size:14px;width:calc(100% + 12px);min-height:40px;padding:4px 6px;margin:0 -6px;border:0;border-radius:8px;background:none;text-align:start;color:inherit;font-family:inherit;cursor:pointer}
.hr:hover{background:color-mix(in srgb,var(--brown) 7%,transparent)}
.hb{display:block;height:10px;border-radius:4px;background:color-mix(in srgb,var(--brown) 12%,transparent)}
.hr i{display:block;height:10px;border-radius:4px;background:color-mix(in srgb,var(--brown) 42%,transparent)}
.hr i.neg{background:color-mix(in srgb,var(--red) 55%,transparent)}
.hr.last{background:color-mix(in srgb,var(--brown) 11%,transparent)}.hr.last>span:first-child{font-weight:700}.hr.last i{background:var(--brown)}.hr.last i.neg{background:var(--red)}
.hv{display:flex;align-items:center;justify-content:flex-end;gap:6px;white-space:nowrap}.hv b{font-weight:600}
.pill{font-size:11.5px;font-weight:600;border-radius:999px;padding:1px 7px;color:var(--up);background:color-mix(in srgb,var(--up) 13%,transparent);min-width:4.2em;text-align:center}.pill.dn{color:var(--red);background:color-mix(in srgb,var(--red) 13%,transparent)}.pill.no{visibility:hidden}
.hax{display:grid;grid-template-columns:4.2em minmax(0,1fr) auto;gap:10px;font-size:11px;color:var(--mute)}.hax>span:nth-child(2){display:flex;justify-content:space-between}
.hsum{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:6px;margin:12px 0 4px}.hsum:empty{display:none}
.hsum div{background:color-mix(in srgb,var(--ink) 5%,transparent);border-radius:10px;padding:7px 8px;font-size:12px;color:var(--mute);min-width:0}
.hsum b{display:block;font-size:clamp(12.5px,3.7vw,15.5px);color:var(--ink);white-space:nowrap;letter-spacing:-.01em}.hsum b.up{color:var(--up)}.hsum b.dn{color:var(--red)}
.hseg{display:flex;width:100%;margin:10px 0 6px}.hseg button{flex:1;min-height:36px;font-size:13.5px}
.hchart{height:150px}.hchart svg{display:block;width:100%;height:150px;overflow:visible}
.hchart text{font-size:10.5px;fill:var(--mute);font-family:inherit}.hchart .gl{stroke:var(--line)}.hchart .hl{font-size:12px;font-weight:700;fill:var(--brown)}
.hft{font-size:12px;color:var(--mute);line-height:1.5;min-height:3em;margin:4px 0 0}.hft i{display:inline-block;width:9px;height:9px;border-radius:2px;margin:0 4px 0 0;vertical-align:baseline}
.hdv{display:flex;justify-content:space-between;align-items:baseline;border-top:1px solid var(--line);margin-top:12px;padding-top:10px;font-weight:600;font-size:14px}.hdv .small{font-weight:400;font-size:12px}
@media(min-width:900px){.hgrid{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1fr);gap:28px;align-items:start}.hgrid>div:last-child .hdv{border-top:0;margin-top:6px}}
.hbtns{margin-top:14px}.snet{margin:10px 0 4px;font-size:15px}.snet b{font-size:18px}
.btns{display:flex;gap:8px;flex-wrap:wrap}
textarea{width:100%;min-height:120px;border:1px solid var(--line);border-radius:10px;padding:10px;background:var(--bg);font-size:13px;font-family:ui-monospace,monospace}
.small{font-size:13px;color:var(--mute)}
.bkd summary{cursor:pointer;display:flex;align-items:baseline;gap:12px;flex-wrap:wrap;min-height:44px;list-style:none}
.bkd summary::-webkit-details-marker{display:none}
.bkd summary h2::before{content:"▸ ";color:var(--mute)}
.bkd[open] summary h2::before{content:"▾ "}
.bkd[open] summary .small{display:none}
</style>
<section class="band" data-v="items" hidden>
 <div class="wrap">
  <details class="bkd" id="bkD" style="max-width:720px">
   <summary><h2>สำรอง / ย้ายข้อมูล</h2><span class="small">แตะเพื่อเปิด</span></summary>
   <div class="small">คัดลอกข้อมูลทั้งหมดเก็บไว้ หรือวางข้อมูลที่สำรองไว้แล้วกดนำเข้า ไม่ควรเก็บเลขบัญชี รหัสผ่าน หรือ PIN ไว้ในแอปนี้</div>
   <textarea id="bk" aria-label="ข้อมูลสำรอง JSON" placeholder="วางข้อมูลสำรองที่นี่เพื่อนำเข้า"></textarea>
   <div class="btns" style="margin-top:8px">
    <button id="expBtn">คัดลอกข้อมูลสำรอง</button>
    <button id="csvBtn">คัดลอกเป็น CSV (Excel)</button>
    <button id="impBtn">นำเข้า</button>
   </div>
   <div class="btns" style="margin-top:8px">
    <button id="dlBtn">บันทึกเป็นไฟล์สำรอง</button>
    <button id="ulBtn">นำเข้าจากไฟล์</button>
    <button id="keyBtn">API key ราคาหุ้น</button>
    <input type="file" id="ulFile" accept=".json,application/json,text/plain" hidden>
   </div>
   <div class="small" id="bkMsg" style="margin-top:6px"></div>
  </details>
 </div>
</section>

<style>
.ov{position:fixed;inset:0;background:rgba(5,15,20,.55);display:none;align-items:flex-end;justify-content:center;z-index:20}
.ov.on{display:flex}
@media(min-width:700px){.ov{align-items:center}}
.sheet{background:var(--bg);width:min(560px,100%);max-height:92vh;overflow:auto;border-radius:16px 16px 0 0;padding:18px 16px 22px}
@media(min-width:700px){.sheet{border-radius:16px}}
.sheet h2{font-size:22px;margin-bottom:12px}
.f{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1fr);gap:10px 12px}
.f label{display:grid;gap:4px;font-size:14px;color:var(--mute)}
.f .w{grid-column:1/-1}
.f input,.f select,.f textarea{min-height:44px;padding:8px 10px;border:1px solid var(--line);border-radius:10px;background:var(--card);color:var(--ink);font-family:inherit;font-size:16px}
.f textarea{min-height:70px}
.sheet .btns{margin-top:14px;justify-content:space-between}
.del{color:var(--red)}
.f label[hidden],.f .tgw[hidden]{display:none}
.tgw{display:grid;gap:4px;font-size:14px;color:var(--mute)}.tgrow{display:grid;grid-template-columns:minmax(7.5em,9em) minmax(0,1fr);gap:8px}.tgh{font-size:12.5px;color:var(--mute);min-height:0}.tgh:empty{display:none}
#fHint:empty{display:none}
#fVal[readonly],#fCost[readonly]{background:var(--sea)}
.toast{position:fixed;left:50%;bottom:18px;transform:translateX(-50%);background:var(--ink);color:var(--bg);padding:10px 14px;border-radius:12px;display:none;gap:12px;align-items:center;z-index:30;max-width:calc(100% - 24px)}
.toast.on{display:flex}
.toast button{min-height:36px;background:transparent;color:var(--bg);border-color:var(--bg)}
</style>
<style>
/* comfort pass */
h1,h2,h3{font-weight:600;letter-spacing:-.005em}
.top h1{font-weight:700}
.big{font-weight:700;letter-spacing:-.02em}
.small{font-size:13px;line-height:1.5}
.ir .s,.cr .s{font-size:12.5px}
.card,.lbox,.pp{border-radius:14px}
:root{--line:light-dark(#e2e4d6,#24404c)}
.card,.lbox,.pp{box-shadow:0 1px 2px light-dark(rgba(19,36,46,.06),rgba(0,0,0,0))}
button{border-radius:12px;font-weight:500}
button.pri{font-weight:600}
.chips button{font-weight:500}
.ln{min-height:56px}
.ln-n b{font-weight:600}
.ln-v,.ir .num,.cr .num{font-weight:600}
.ln-d,.ln-p{font-size:13.5px}
.gh{font-weight:600}
.f label{font-size:14px}
.sheet{border-radius:18px 18px 0 0}
@media(min-width:700px){.sheet{border-radius:18px}}
.tabs button{font-weight:600}
.split .lbl{font-size:13px}
.split b{font-weight:600}
.gh{min-width:0}
.gh>.gname{overflow:hidden;text-overflow:ellipsis;white-space:nowrap;min-width:0}
.gh .small,.gh .gtog{flex:none}
.ir>div:first-child>b{display:block;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
@media(max-width:560px){.gh .small{display:none}}

.bnav{display:none}
@media(max-width:700px){
 .tabs{display:none}
 #addBtn{display:none!important}
 body{padding-bottom:calc(74px + env(safe-area-inset-bottom))}
 .bnav{display:grid;grid-template-columns:1fr 1fr 64px 1fr 1fr;align-items:center;position:fixed;left:0;right:0;bottom:0;z-index:15;background:var(--card);border-top:1px solid var(--line);padding:6px 12px calc(6px + env(safe-area-inset-bottom));box-shadow:0 -4px 16px light-dark(rgba(19,36,46,.08),rgba(0,0,0,.35))}
 .bnav button{border:0;background:none;min-height:52px;display:grid;justify-items:center;gap:2px;font-size:12px;font-weight:500;color:var(--mute);padding:0}
 .bnav button[aria-pressed=true]{color:var(--ink)}
 .bnav button[aria-pressed=true] span{font-weight:700}
 .bnav .bplus{width:56px;height:56px;min-height:56px;border-radius:50%;background:var(--acc);color:#fff;justify-self:center;margin-top:-22px;box-shadow:0 4px 12px light-dark(rgba(214,18,126,.35),rgba(0,0,0,.5));place-items:center}
 .bnav .bplus.lk{background:var(--line);color:var(--mute);box-shadow:none}
 .toast{bottom:calc(86px + env(safe-area-inset-bottom))}
 .ov.on{z-index:30}
 .hero{padding-bottom:12px}
 .net{margin-top:4px}
}

.glist{display:grid;grid-template-columns:repeat(auto-fill,minmax(min(100%,340px),1fr));gap:12px;margin-top:12px}
.gc{position:relative;border:1px solid var(--line);border-radius:14px;padding:14px;background:var(--bg);text-align:start;width:100%;min-height:0;display:block;font-weight:400}
.gc .gt1{display:flex;justify-content:space-between;align-items:baseline;gap:10px}
.gc .gt1 b{font-size:16px}
.gc .gpct{font-size:22px;font-weight:700}
.gc .gb{height:10px;border-radius:5px;background:var(--line);margin:8px 0;overflow:hidden}
.gc .gb i{display:block;height:100%;border-radius:5px;background:var(--c)}
.gc.hit{border-color:color-mix(in srgb,var(--up) 45%,var(--line))}
.gc.lv1,.gc.lv2,.gc.lv3,.gc.lv4,.gc.lv5,.gc.hit{border-width:2px}
.gc.lv1{border-color:var(--lv1)}.gc.lv1 .gb i{background:var(--lv1)}
.gc.lv2{border-color:var(--lv2)}.gc.lv2 .gb i{background:var(--lv2)}
.gc.lv3{border-color:var(--lv3)}.gc.lv3 .gb i{background:var(--lv3)}
.gc.lv4{border-color:var(--lv4)}.gc.lv4 .gb i{background:var(--lv4)}
.gc.lv5{border-color:var(--lv5)}.gc.lv5 .gb i{background:var(--lv5)}
.gc.hit{border-color:var(--up)}.gc.hit .gb i{background:var(--up)}
.lvb{position:absolute;top:8px;right:12px;font-size:10.5px;font-weight:700;border-radius:999px;padding:0 8px;line-height:18px}
.gc.lv3,.gc.lv4,.gc.lv5,.gc.ov{padding-top:30px}
.lv3 .lvb{color:light-dark(#1f6585,#4FB3D9);background:color-mix(in srgb,#2A7FA3 14%,var(--card))}
.lv4 .lvb{color:light-dark(#4a7f12,#B5E26B);background:color-mix(in srgb,#5E9E1A 16%,var(--card))}
.lv5 .lvb{color:var(--lv5);background:color-mix(in srgb,#15803D 14%,var(--card))}
.gc.ov .lvb{color:var(--red);background:color-mix(in srgb,var(--red) 14%,var(--card))}
.tg.lv1 .tbar::before{background:var(--lv1)}.tg.lv2 .tbar::before{background:var(--lv2)}.tg.lv3 .tbar::before{background:var(--lv3)}.tg.lv4 .tbar::before{background:var(--lv4)}.tg.lv5 .tbar::before{background:var(--lv5)}.gc.hit{padding-top:30px}.gc.hit .tbadge{top:8px;right:12px}
.gc .gs{font-size:13px;color:var(--mute);display:flex;justify-content:space-between;gap:8px;flex-wrap:wrap}
.gc .gneed{margin-top:6px;font-size:14px;font-weight:600}
.gempty{padding:22px;text-align:center;color:var(--mute);border:1px dashed var(--line);border-radius:14px;grid-column:1/-1}
.rgrid{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1.1fr);gap:24px;margin-top:12px;align-items:start}
@media(max-width:760px){.rgrid{grid-template-columns:minmax(0,1fr)}.rout{order:-1}}
.rin{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1fr);gap:10px 12px}
.rin label{display:grid;gap:4px;font-size:13px;color:var(--mute);align-content:end}
.rin input{min-height:44px;padding:0 10px;border:1px solid var(--line);border-radius:10px;background:var(--bg);color:var(--ink);font-size:16px}
.rinc{grid-column:1/-1}
.rgchips{display:flex;flex-wrap:wrap;gap:6px;margin-top:6px}
.rgchips label{display:inline-flex;align-items:center;gap:6px;border:1px solid var(--line);border-radius:999px;padding:6px 12px;color:var(--ink);font-size:14px;cursor:pointer}
.rgchips input{min-height:0;width:16px;height:16px;accent-color:var(--acc)}
.rout{border:1px solid var(--line);border-radius:14px;padding:16px;background:var(--bg)}
.rout .rk{display:flex;justify-content:space-between;gap:10px;padding:7px 0;border-bottom:1px solid var(--line);font-size:15px}
.rout .rk:last-of-type{border-bottom:0}
.rout .rk span{color:var(--mute)}
.rout .rbig{font-size:26px;font-weight:700;margin:2px 0 8px}
.rbar{display:grid;gap:6px;margin:12px 0}
.rbar>div{display:grid;grid-template-columns:7.5em minmax(0,1fr) auto;gap:8px;align-items:center;font-size:13px}
.rbar i{display:block;height:12px;border-radius:6px}
.rnote{font-size:12.5px;color:var(--mute);margin-top:10px}

.rin .span2{grid-column:1/-1}
.qbtn{display:flex;flex-wrap:wrap;gap:6px;margin-top:8px}
.qbtn button{min-height:34px;font-size:13px;padding:0 12px;border-radius:999px}
.dch{display:flex;align-items:flex-end;gap:2px;height:150px;margin:12px 0 4px;border-bottom:1px solid var(--line)}
.dch>div{flex:1;display:flex;flex-direction:column-reverse;min-width:0;height:100%}
.dch i{display:block;width:100%}
.dch .p{background:var(--mute);opacity:.55;border-radius:0 0 2px 2px}
.dch .g{background:var(--brown);border-radius:2px 2px 0 0}
.dax{display:flex;justify-content:space-between;font-size:11.5px;color:var(--mute)}
.dleg{display:flex;gap:14px;font-size:12.5px;color:var(--mute);margin-top:6px}
.dleg i{display:inline-block;width:10px;height:10px;border-radius:2px;margin-right:5px;vertical-align:-1px}
.wsl{display:grid;gap:12px}
.wr{display:grid;grid-template-columns:minmax(0,1fr) auto;gap:2px 10px;align-items:center;font-size:14px}
.wr input[type=range]{grid-column:1/-1;width:100%;accent-color:var(--c);min-height:28px}
.wr b{font-variant-numeric:tabular-nums}
.wbar{display:flex;height:14px;border-radius:7px;overflow:hidden;margin:4px 0 2px}
.wbar i{display:block;height:100%}

.sheet{max-height:calc(var(--vvh,100vh) * .94);padding-bottom:0}
.sheet>.btns{position:sticky;bottom:0;z-index:2;background:var(--bg);margin:14px -16px 0;padding:10px 16px calc(12px + env(safe-area-inset-bottom));border-top:1px solid var(--line)}
.sheet>.btns button{min-height:48px}
.sheet>.btns .pri{min-width:7.5em}

.shd{position:sticky;top:-18px;z-index:3;background:var(--bg);display:flex;align-items:center;justify-content:space-between;gap:10px;margin:-18px -16px 10px;padding:14px 16px 10px;border-bottom:1px solid var(--line)}
.shd h2{margin:0!important}
.shd .sv{min-height:40px;padding:0 18px;border-radius:999px;font-size:15px}
.ov.kb{align-items:flex-start}
.ov.kb .sheet{border-radius:0 0 18px 18px;max-height:100%;animation:kbIn .22s ease-out}
@keyframes kbIn{from{transform:translateY(18px);opacity:.88}to{transform:none;opacity:1}}
@media(prefers-reduced-motion:reduce){.ov.kb .sheet{animation:none}}
@media(max-width:600px){
#mode.ok{display:none}
.hero{padding:8px 0 10px}
.top h1{font-size:22px}
.top{gap:8px}
#thBtn,#lockBtn{height:38px;min-height:38px}#thBtn{min-width:38px}
.net{margin-top:6px}
.big{font-size:clamp(30px,8.6vw,40px)}
.nrow .lbl{font-size:12.5px}
.fxn{margin-bottom:6px}
.split{margin-top:2px}
}
</style>
<div class="ov" id="ov" role="dialog" aria-modal="true" aria-labelledby="fTitle">
 <form class="sheet" id="form">
  <h2 id="fTitle">เพิ่มรายการ</h2>
  <div class="f">
   <label class="w" data-k="name"><span>ชื่อรายการ (ไม่บังคับ)</span><input id="fName"></label>
   <label class="w" data-k="cat"><span>หมวดหมู่</span><select id="fCat"></select></label>
   <div class="w small" id="fHint"></div>
   <label class="w" data-k="port"><span>เงินก้อนนี้อยู่ที่ไหน</span><select id="fPort"><option value="">เงินสด / เงินฝากทั่วไป</option><option value="emer">เงินสำรองฉุกเฉิน</option><option value="us">เงินสดในพอร์ตหุ้นสหรัฐฯ (USD)</option><option value="th">เงินสดในพอร์ตหุ้นไทย (บาท)</option></select></label>
   <label data-k="cashU"><span>จำนวนเงิน (USD)</span><input id="fCashU" type="number" inputmode="decimal" step="any" min="0"></label>
   <label data-k="fxC"><span>อัตราแลกเปลี่ยน 1 USD (บาท) · แก้ได้ที่หน้าภาพรวม</span><input id="fFxC" type="number" inputmode="decimal" step="any" min="0"></label>
   <label class="w" data-k="cur"><span>ตลาดหุ้น</span><select id="fCur"><option value="">— เลือกตลาด —</option><option value="USD">หุ้นสหรัฐฯ (ราคาเป็น USD)</option><option value="THB">หุ้นไทย (ราคาเป็นบาท)</option></select></label>
   <label data-k="sym"><span>สัญลักษณ์ / ชื่อย่อ</span><input id="fSym"></label>
   <label data-k="units"><span>จำนวนหน่วย</span><input id="fUnits" type="number" inputmode="decimal" step="any" min="0"></label>
   <label data-k="price"><span>ราคาต่อหน่วยล่าสุด</span><input id="fPrice" type="number" inputmode="decimal" step="any" min="0"></label>
   <label data-k="fx"><span>อัตราแลกเปลี่ยน 1 USD (บาท) · แก้ได้ที่หน้าภาพรวม</span><input id="fFx" type="number" inputmode="decimal" step="any" min="0"></label>
   <label data-k="costU"><span>ต้นทุนรวม (USD)</span><input id="fCostU" type="number" inputmode="decimal" step="any" min="0"></label>
   <label data-k="pvdE"><span>เงินสะสม (ส่วนของเรา)</span><input id="fPvdE" type="number" inputmode="decimal" step="any" min="0"></label>
   <label data-k="pvdR"><span>เงินสมทบ (ส่วนนายจ้าง)</span><input id="fPvdR" type="number" inputmode="decimal" step="any" min="0"></label>
   <label data-k="val"><span>มูลค่าปัจจุบัน (บาท)</span><input id="fVal" type="number" inputmode="decimal" step="any" min="0" required></label>
   <label data-k="cost"><span>ราคาที่ซื้อ (บาท)</span><input id="fCost" type="number" inputmode="decimal" step="any" min="0"></label>
   <label data-k="date"><span>วันที่ได้มา</span><input id="fDate" type="date"></label>
   <label data-k="war"><span>วันหมดประกัน / ครบกำหนด</span><input id="fWar" type="date"></label>
   <label class="w" data-k="place"><span>เก็บที่ไหน</span><input id="fPlace"></label>
<div class="w tgw" data-k="tgt"><span>เป้าหมาย — ไม่บังคับ</span><div class="tgrow"><select id="fTgtT" aria-label="ชนิดเป้าหมาย"><option value="">เป็นบาท</option><option value="usd">เป็น USD</option><option value="pct">% กำไร</option><option value="share">% สัดส่วน</option></select><input id="fTgt" type="number" inputmode="decimal" step="any" min="0" aria-label="ค่าเป้าหมาย"></div><small class="tgh" id="fTgH"></small></div>
   <label class="w" data-k="note"><span>หมายเหตุ</span><textarea id="fNote"></textarea></label>
  </div>
  <div class="btns">
   <button type="button" class="del" id="fDel">ลบ</button>
   <span class="btns"><button type="button" id="fCancel">ยกเลิก</button><button class="pri" type="submit">บันทึก</button></span>
  </div>
 </form>
</div>
<div class="ov" id="tgOv" role="dialog" aria-modal="true" aria-labelledby="tgTitle">
 <form class="sheet" id="tgForm">
  <h2 id="tgTitle">ตั้งเป้าสัดส่วนทรัพย์สิน</h2>
  <div class="small">ใส่ % ที่อยากให้แต่ละกลุ่มเป็น รวมกันควรได้ 100% เว้นว่างได้ถ้าไม่ต้องการตั้งเป้ากลุ่มนั้น</div>
  <div id="tgFields" class="tgf"></div>
  <div class="tgsum">รวม <b class="num" id="tgSum">0%</b></div>
  <div class="btns"><button type="button" class="del" id="tgClear">ล้างเป้าทั้งหมด</button><span class="btns"><button type="button" id="tgCancel">ยกเลิก</button><button class="pri" type="submit">บันทึก</button></span></div>
 </form>
</div>
<nav class="bnav" id="bnav" aria-label="เมนูหลัก">
 <button data-t="overview" aria-pressed="true"><svg viewBox="0 0 24 24" width="22" height="22" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" aria-hidden="true"><circle cx="12" cy="12" r="8.5"/><path d="M12 3.5V12l6 6"/></svg><span>ภาพรวม</span></button>
 <button data-t="items" aria-pressed="false"><svg viewBox="0 0 24 24" width="22" height="22" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" aria-hidden="true"><path d="M8 6h12M8 12h12M8 18h12"/><circle cx="4" cy="6" r="1"/><circle cx="4" cy="12" r="1"/><circle cx="4" cy="18" r="1"/></svg><span>รายการ</span></button>
 <button class="bplus" id="bAdd" aria-label="เพิ่มรายการ"><svg viewBox="0 0 24 24" width="26" height="26" fill="none" stroke="currentColor" stroke-width="2.6" stroke-linecap="round" aria-hidden="true"><path d="M12 5v14M5 12h14"/></svg></button>
  <button data-t="goals" aria-pressed="false"><svg viewBox="0 0 24 24" width="22" height="22" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M5 21V4M5 4h11l-2 4 2 4H5"/></svg><span>เป้าหมาย</span></button>
 <button data-t="retire" aria-pressed="false"><svg viewBox="0 0 24 24" width="22" height="22" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M3 17l6-6 4 4 8-8M15 7h6v6"/></svg><span>วางแผน</span></button>
</nav>
<div class="ov" id="gOv" role="dialog" aria-modal="true" aria-labelledby="gTitle">
 <form class="sheet" id="gForm">
  <h2 id="gTitle">เพิ่มเป้าหมาย</h2>
  <div class="f">
   <label class="w"><span>ชื่อเป้าหมาย</span><input id="gName" required placeholder="เช่น ดาวน์รถ, ซื้อบ้าน, เที่ยวญี่ปุ่น"></label>
   <label><span>ยอดเงินที่ต้องการ (บาท)</span><input id="gAmt" type="number" inputmode="numeric" min="1" required></label>
   <label><span>อยากได้ภายใน (เดือน/ปี)</span><input id="gDate" type="month" required></label>
   <label class="w"><span>ใช้เงินก้อนไหนเก็บ</span><select id="gSrc"></select></label>
   <label class="w" id="gManL"><span>เก็บไว้แล้ว (บาท)</span><input id="gMan" type="number" inputmode="numeric" min="0" value="0"></label>
  </div>
  <div class="btns">
   <button type="button" class="del" id="gDel">ลบ</button>
   <span class="btns"><button type="button" id="gCancel">ยกเลิก</button><button class="pri" type="submit">บันทึก</button></span>
  </div>
 </form>
</div>
<div class="ov" id="xOv" role="dialog" aria-modal="true" aria-labelledby="xTitle">
 <form class="sheet" id="xForm">
  <h2 id="xTitle">อัตราแลกเปลี่ยน</h2>
  <div class="small">ค่าเดียวที่ใช้ทั้งแอป: หุ้นสหรัฐฯ, เงินสด USD และการแสดงผลเป็น USD</div>
  <div class="f">
   <label class="w"><span>1 USD = กี่บาท</span><input id="xFx" type="number" inputmode="decimal" step="any" min="0" required></label>
  </div>
  <div class="xrow"><button type="button" id="xFetch">ดึงค่าล่าสุด</button><span class="small" id="xMsg"></span></div>
  <div class="btns"><span></span><span class="btns"><button type="button" id="xCancel">ยกเลิก</button><button class="pri" type="submit">บันทึก</button></span></div>
 </form>
</div>
<div class="ov" id="sOv" role="dialog" aria-modal="true" aria-labelledby="sTitle">
 <form class="sheet" id="sForm">
  <h2 id="sTitle">แก้ไขยอดเดือน</h2>
  <div class="small" id="sAt"></div>
  <div class="f">
   <label class="w" id="sML"><span>เดือน</span><input id="sM" type="month"><span class="small" id="sErr" style="color:var(--red)"></span></label>
   <label><span>ทรัพย์สินรวม (บาท)</span><input id="sA" type="number" inputmode="decimal" step="any" min="0" required></label>
   <label><span>หนี้สินรวม (บาท)</span><input id="sD" type="number" inputmode="decimal" step="any" min="0" value="0"></label>
  </div>
  <div class="snet">มูลค่าสุทธิ <b class="num" id="sNet">0</b></div>
  <div class="btns">
   <button type="button" class="del" id="sDel">ลบเดือนนี้</button>
   <span class="btns"><button type="button" id="sCancel">ยกเลิก</button><button class="pri" type="submit">บันทึก</button></span>
  </div>
 </form>
</div>
<div class="toast" id="toast"><span id="tMsg"></span><button id="tUndo">เลิกทำ</button></div>

<script>
{
const CATS=[
 ['cash','เงินสด / เงินฝาก','#2a7fa3'],
 ['invest','หุ้น / กองทุน / คริปโต','#d6127e'],
 ['pvd','กองทุนสำรองเลี้ยงชีพ (PVD)','#0f7b6c'],
 ['retire','ประกัน / บำนาญ / กองทุนอื่น','#7a4fb5'],
 ['gold','ทอง / เครื่องประดับ','#c9971c'],
 ['property','บ้าน / ที่ดิน / คอนโด','#a8551b'],
 ['vehicle','รถยนต์ / มอเตอร์ไซค์','#3d7a52'],
 ['gadget','อุปกรณ์ / เครื่องใช้ไฟฟ้า','#4a6478'],
 ['other','ของสะสม / อื่น ๆ','#8a7a5c'],
 ['debt','หนี้สิน (ผ่อน / บัตร / กู้)','#b8321f']
];
const CM=Object.fromEntries(CATS.map(c=>[c[0],c]));
const $=i=>document.getElementById(i);
const esc=s=>String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const fmt=n=>(n<0?'−':'')+'฿'+Math.abs(Math.round(n||0)).toLocaleString('th-TH');
const today=()=>{const d=new Date();return d.getFullYear()+'-'+String(d.getMonth()+1).padStart(2,'0')+'-'+String(d.getDate()).padStart(2,'0')};
const thDate=s=>{if(!s)return'';const[y,m,d]=s.split('-').map(Number);return new Date(y,m-1,d).toLocaleDateString('th-TH',{day:'numeric',month:'short',year:'numeric'})};
const uid=()=>(crypto.randomUUID?crypto.randomUUID():Date.now().toString(36)+Math.random().toString(36).slice(2));
const S={items:[],snaps:[],f:'all',edit:null,fx:0,drill:null,tgt:{},col:new Set(),goals:[],ret:{}};
try{S.col=new Set(JSON.parse(localStorage.getItem('my-assets-col')||'[]'))}catch(e){}
const UCATS=['invest','gold','retire','pvd'];
const thb=(price,units,cur)=>(+units||0)*(+price||0)*(cur==='USD'?(+S.fx||0):1);
let store=null,ready=false;

/* ---------- storage ---------- */
const LK='my-assets-v1';
function localStore(note){
 if(store?.db)return;
 let d={items:[],snaps:[]};
 try{d=JSON.parse(localStorage.getItem(LK))||d}catch(e){}
 S.items=d.items||[];S.snaps=d.snaps||[];S.fx=+d.fx||S.fx;S.tgt=d.tgt||S.tgt||{};S.goals=d.goals||S.goals||[];S.ret=d.ret||S.ret||{};
 const put=()=>{try{localStorage.setItem(LK,JSON.stringify({items:S.items,snaps:S.snaps,fx:S.fx,tgt:S.tgt,goals:S.goals,ret:S.ret}))}catch(e){}};
 store={
  save:async it=>{const i=S.items.findIndex(x=>x.id===it.id);i<0?S.items.push(it):S.items[i]=it;put();render()},
  del:async id=>{S.items=S.items.filter(x=>x.id!==id);put();render()},
  snap:async s=>{S.snaps=S.snaps.filter(x=>x.id!==s.id).concat(s);put();render()},
   delSnap:async id=>{S.snaps=S.snaps.filter(x=>x.id!==id);put();render()},
  setFx:async v=>{S.fx=v;put();render()},
  setTgt:async t=>{S.tgt=t;put();render()},
  saveGoal:async g=>{const i=S.goals.findIndex(x=>x.id===g.id);i<0?S.goals.push(g):S.goals[i]=g;put();renderGoals()},
  delGoal:async id=>{S.goals=S.goals.filter(x=>x.id!==id);put();renderGoals()},
  setRet:async v=>{S.ret=v;put()}
 };
 ready=true;
 $('mode').textContent=note||'บันทึกไว้ในเบราว์เซอร์นี้เท่านั้น (ไม่ซิงก์ข้ามเครื่อง) — สำรองข้อมูลไว้เป็นระยะ';$('mode').classList.remove('ok');
 render();
}
async function init(){
 localStore('เก็บไว้ในเครื่องนี้ · สำรองข้อมูลเป็นไฟล์ไว้เป็นระยะ');
 try{navigator.storage?.persist?.()}catch(e){}
 return;
 const t=setTimeout(()=>{if(!ready)localStore()},15000);
 try{
  let c=window.claude;
  if(!c?.use)localStore();
  for(let k=0;!c?.use&&k<40;k++){await new Promise(r=>setTimeout(r,250));c=window.claude}
  if(!c?.use){clearTimeout(t);if(!ready)localStore();return}
  const db=await c.use('db'),user=await c.use('user');
  if(!db||!user){clearTimeout(t);if(!ready)localStore();return}
  const id=await user.id();
  const base='data/users/'+id+'/lists';
  const ic=base+'/items',sc=base+'/snaps',fxDoc=base+'/settings/fx',tgDoc=base+'/settings/targets',gc=base+'/goals',rtDoc=base+'/settings/retire';
  let first=true;
  db.collection(ic).onSnapshot(sn=>{
   clearTimeout(t);ready=true;
   S.items=sn.docs.map(d=>({...d.data(),id:d.id}));
   if(first&&!sn.metadata?.fromCache){first=false;offerMigrate()}
   render();
  },e=>{clearTimeout(t);store=null;localStore('เชื่อมต่อที่เก็บข้อมูลในบัญชีไม่ได้ — ตอนนี้บันทึกไว้ในเบราว์เซอร์นี้แทน')});
  db.collection(gc).onSnapshot(sn=>{if(!store?.db)return;S.goalsDb=true;S.goals=sn.docs.map(d=>({...d.data(),id:d.id}));renderGoals()},()=>{});
  db.doc(rtDoc).onSnapshot(sn=>{if(!store?.db)return;if(sn.exists){S.retDb=true;S.ret=sn.data()||{};fillRet();renderRetire()}},()=>{});
  db.doc(tgDoc).onSnapshot(sn=>{if(!store?.db)return;if(sn.exists){S.tgDb=true;S.tgt=sn.data().t||{};render()}},()=>{});
  db.doc(fxDoc).onSnapshot(sn=>{if(!store?.db)return;if(sn.exists){S.fxDb=true;S.fx=+sn.data().usd||0;render()}},()=>{});
  db.collection(sc).onSnapshot(sn=>{if(!store?.db)return;S.snaps=sn.docs.map(d=>({...d.data(),id:d.id}));render()},()=>{});
  prefDb={doc:db.doc(base+'/settings/ui'),cache:{},t:0};
  {let firstP=true;db.doc(base+'/settings/ui').onSnapshot(sn=>{if(!store?.db)return;
   if(sn.exists)applyPrefs(sn.data()||{});
   else if(firstP&&!sn.metadata?.fromCache){const c={};for(const k of PREFK){try{const v=localStorage.getItem(k);if(v!=null)c[k]=v}catch(e){}}prefDb.cache=c;if(Object.keys(c).length)try{Promise.resolve(prefDb.doc.set(c)).catch(()=>{})}catch(e){}}
   firstP=false},()=>{})}
  store={db:true,
   save:it=>{const{id:k,...rest}=it;return db.doc(ic+'/'+k).set(rest)},
   del:k=>db.doc(ic+'/'+k).delete(),
   snap:sv=>{const{id:k,...rest}=sv;return db.doc(sc+'/'+k).set(rest)},
    delSnap:k=>db.doc(sc+'/'+k).delete(),
   setFx:v=>{S.fx=v;return db.doc(fxDoc).set({usd:v})},
   setTgt:t=>{S.tgt=t;render();return db.doc(tgDoc).set({t})},
   saveGoal:g=>{const{id:k,...rest}=g;return db.doc(gc+'/'+k).set(rest)},
   delGoal:k=>db.doc(gc+'/'+k).delete(),
   setRet:v=>{S.ret=v;return db.doc(rtDoc).set(v)}
  };
  $('mode').textContent='ข้อมูลส่วนตัว ซิงก์กับบัญชี Claude ของคุณ เปิดจากมือถือหรือคอมก็เห็นเหมือนกัน';$('mode').classList.add('ok');
 }catch(e){clearTimeout(t);if(!store?.db)localStore('เชื่อมต่อที่เก็บข้อมูลในบัญชีไม่ได้ — ตอนนี้บันทึกไว้ในเบราว์เซอร์นี้แทน')}
}
function offerMigrate(){
 let d=null;try{d=JSON.parse(localStorage.getItem(LK))}catch(e){}
 const have=new Set(S.items.map(i=>i.id));
 const L=(d?.items||[]).filter(i=>i&&i.id&&!have.has(i.id));
 const box=$('mig');
 if(!L.length){box.hidden=true;return}
 box.hidden=false;
 $('migTxt').textContent='พบข้อมูลที่บันทึกไว้ในเครื่องนี้ '+L.length+' รายการ ซึ่งยังไม่อยู่ในบัญชี';
 $('migBtn').onclick=async()=>{
  $('migBtn').disabled=true;$('migTxt').textContent='กำลังย้ายข้อมูล…';
  let n=0;
  for(const it of L){try{await store.save(it);n++}catch(e){}}
  for(const sv of (d.snaps||[]))if(sv&&sv.id&&!S.snaps.some(x=>x.id===sv.id))try{await store.snap(sv)}catch(e){}
  if(+d.fx&&!S.fxDb)try{await store.setFx(+d.fx)}catch(e){}
  if(d.tgt&&Object.keys(d.tgt).length&&!S.tgDb)try{await store.setTgt(d.tgt)}catch(e){}
  for(const g of (d.goals||[]))if(g&&g.id&&!S.goals.some(x=>x.id===g.id))try{await store.saveGoal(g)}catch(e){}
  if(d.ret&&Object.keys(d.ret).length&&!S.retDb)try{await store.setRet(d.ret)}catch(e){}
  if(n===L.length){try{localStorage.setItem(LK+'-moved',localStorage.getItem(LK));localStorage.removeItem(LK)}catch(e){}box.hidden=true;toast('ย้ายข้อมูลขึ้นบัญชีแล้ว '+n+' รายการ')}
  else{$('migTxt').textContent='ย้ายได้ '+n+' จาก '+L.length+' รายการ ลองกดอีกครั้ง';$('migBtn').disabled=false}
 };
}

/* ---------- render ---------- */
var applyTheme=null;
const PREFK=['my-assets-col','my-assets-debt-open','my-assets-top-open','my-assets-hist-open','my-assets-ccy','my-assets-ovccy','my-assets-theme','my-assets-histtab'];
let prefDb=null;
const prefSet=(k,v)=>{v=String(v);try{localStorage.setItem(k,v)}catch(e){}if(prefDb){prefDb.cache[k]=v;clearTimeout(prefDb.t);prefDb.t=setTimeout(()=>{try{Promise.resolve(prefDb.doc.set({...prefDb.cache})).catch(()=>{})}catch(e){}},400)}};
function applyPrefs(p){if(!p)return;let ch=false;
 for(const k of PREFK){const v=p[k];if(v==null)continue;let cur=null;try{cur=localStorage.getItem(k)}catch(e){}if(prefDb)prefDb.cache[k]=String(v);if(cur===String(v))continue;ch=true;try{localStorage.setItem(k,String(v))}catch(e){}
  try{if(k==='my-assets-col')S.col=new Set(JSON.parse(v));
   else if(k==='my-assets-debt-open')$('debtD').open=v!=='0';else if(k==='my-assets-top-open')$('topD').open=v!=='0';else if(k==='my-assets-hist-open')$('histD').open=v!=='0';
   else if(k==='my-assets-ccy')S.ccy=v;else if(k==='my-assets-ovccy')S.ov=v;else if(k==='my-assets-histtab')hMode=v;else if(k==='my-assets-theme'&&applyTheme)applyTheme(v)}catch(e){}}
 if(ch)render()}
const PG=['us','th'];
const ovU=()=>S.ov==='usd'&&+S.fx>0,fO=v=>ovU()?fU(v/(+S.fx)):fmt(v);
const gTot=k=>S.items.filter(x=>grp(x)===k).reduce((a,x)=>a+(+x.value||0),0);
const tgI=i=>{const t=+i.tgt;if(!(t>0)||i.cat==='debt')return null;const v=+i.value||0;
 if(i.tgtT==='share'){const k=grp(i);if(!PG.includes(k))return null;const T=gTot(k),sh=T?v/T*100:0,f=Math.min(1,sh/t),hit=sh>=t-0.005;
  return{hit,f,t,share:true,txt:hit?'ถึงเป้าสัดส่วน '+t+'% แล้ว (ตอนนี้ '+sh.toFixed(1)+'%)':'สัดส่วนตอนนี้ '+sh.toFixed(1)+'% · เป้า '+t+'%'}}
 if(i.tgtT==='pct'){const c=+i.cost;if(!(c>0))return null;const u=usdOf(i),cu=+i.costUsd;const g=(u!=null&&cu>0)?(u/cu-1)*100:(v/c-1)*100;const f=Math.max(0,Math.min(1,g/t)),hit=g>=t;
  return{hit,f,t,txt:hit?'ถึงเป้ากำไร +'+t+'% แล้ว (ตอนนี้ '+(g>=0?'+':'')+g.toFixed(2)+'%)':'กำไรตอนนี้ '+(g>=0?'+':'')+g.toFixed(2)+'% · เป้า +'+t+'%'}}
 if(i.tgtT==='usd'){const u=usdOf(i);if(u==null)return null;const f=Math.min(1,u/t),hit=u>=t;return{hit,f,t,txt:hit?'ถึงเป้า '+fU(t)+' แล้ว':'ถึง '+Math.floor(f*100)+'% ของเป้า '+fU(t)}}
 const f=Math.min(1,v/t);return{hit:v>=t,f,t,txt:v>=t?'ถึงเป้า '+fmt(t)+' แล้ว':'ถึง '+Math.floor(f*100)+'% ของเป้า '+fmt(t)}};
const pLv=p=>p>=90?5:p>=70?4:p>=50?3:p>=30?2:1;
const tgLv=g=>g.hit?6:pLv(g.f*100);
const tgHtml=g=>g?`<i class="tbar" style="--w:${(g.f*100).toFixed(1)}%" aria-hidden="true"></i>${g.hit?'<span class="tbadge">🎉 ถึงเป้า</span>':''}`:'';
const fU=v=>!Number.isFinite(+v)?'$–':(v<0?'−':'')+'$'+Math.abs(v).toLocaleString('en-US',{minimumFractionDigits:2,maximumFractionDigits:2});
const isU=k=>k==='us'&&S.ccy!=='thb';
function pVals(i){const vT=+i.value||0,fx=+S.fx||0,vU=usdOf(i)??(fx?vT/fx:null);const hasC=i.cost!==''&&i.cost!=null&&+i.cost>0;
 let gT=null,pc=null,gU=null;if(hasC){gT=vT-(+i.cost);pc=gT/(+i.cost)*100;const cU=+i.costUsd||(fx?(+i.cost)/fx:0);if(vU!=null&&cU){gU=vU-cU;if(+i.costUsd)pc=gU/cU*100}}
 return{vT,vU,gT,gU,pc,hasC}}
function portTot(k,M,t){if(!isU(k))return fmt(t);const u=M.map(pVals).map(x=>x.vU);return u.every(x=>x!=null)?fU(u.reduce((a,b)=>a+b,0)):fmt(t)}
function portBox(k,M,t){
 const U=isU(k),gc=(GM[k]||[])[2]||'var(--mute)';
 const opt=[['value','มูลค่า'],['gain','กำไรมากสุด'],['name','ชื่อ'],['date','ซื้อล่าสุด']],so=$('sort').value;
 const GT=gTot(k)||t;
 const rows=M.map(i=>{const pc=gc,v=pVals(i),sh=GT?v.vT/GT*100:0,stock=+i.units&&+i.price,tS=i.tgtT==='share'&&+i.tgt>0?+i.tgt:null;
  const nm=stock&&i.sym?String(i.sym):dname(i);
  const sub=[`<i class="pie" style="--p:${sh.toFixed(1)};--c:${pc}"></i>${sh.toFixed(1)}%${tS?` <span class="tsh">→ ${+tS.toFixed(2)}%</span>`:''}`,stock?(+i.units).toLocaleString('th-TH',{maximumFractionDigits:4})+' '+uLbl(i.cat):esc(i.place||'')].filter(Boolean).join(tS?'<br>':' · ');
  const main=U&&v.vU!=null?fU(v.vU):fmt(v.vT),sec=U?(v.vU!=null?'≈ '+fmt(v.vT):''):(k==='us'&&v.vU!=null?'≈ '+fU(v.vU):stock?'@ ฿'+(+i.price).toLocaleString('th-TH',{maximumFractionDigits:2}):'');
  let r='<span class="sr-r"><b class="na">–</b></span>';
  if(v.hasC){const g=U&&v.gU!=null?v.gU:v.gT,cl=g>0?'up':g<0?'dn':'';r=`<span class="sr-r ${cl}"><b>${g>0?'▲':g<0?'▼':''} ${Math.abs(v.pc).toFixed(2)}%</b><span>(${g>=0?'+':'−'}${U&&v.gU!=null?fU(Math.abs(g)):fmt(Math.abs(g))})</span></span>`}
  const tg=tgI(i);
  return `<button class="sr${tg?' tg lv'+tgLv(tg):''}${tg&&tg.hit?' hit':''}" data-id="${esc(i.id)}" title="${esc(dname(i))}${tg?' · '+esc(tg.txt):''}"><span class="sr-l"><b>${esc(nm)}</b><span>${sub}</span></span><span class="sr-m num"><b>${main}</b><span>${sec}</span></span>${r}${tgHtml(tg)}</button>`}).join('');
 const W=M.filter(i=>+i.units&&+i.price).map(pVals).filter(x=>x.hasC);let foot='';
 if(W.length){const allU=W.every(x=>x.gU!=null),gT=W.reduce((a,x)=>a+x.gT,0),gU=allU?W.reduce((a,x)=>a+x.gU,0):null;
  const useU=U&&allU,g=useU?gU:gT,co=useU?W.reduce((a,x)=>a+(x.vU-x.gU),0):W.reduce((a,x)=>a+(x.vT-x.gT),0);
  const sg=v=>v>=0?'+':'−',main=useU?fU(Math.abs(gU)):fmt(Math.abs(gT)),alt=useU?'≈ '+sg(gT)+fmt(Math.abs(gT)):(k==='us'&&allU?'≈ '+sg(gU)+fU(Math.abs(gU)):'');
  foot=`<div class="psum"><span>กำไร/ขาดทุนรวม</span><span class="sr-r ${g>0?'up':g<0?'dn':''}"><b>${g>0?'▲':g<0?'▼':''} ${co?Math.abs(g/co*100).toFixed(2):'0.00'}% (${sg(g)}${main})</b>${alt?`<span>${alt}</span>`:''}</span></div>`}
 return `<div class="pbar"><label class="psl">เรียงตาม: <select class="psort" aria-label="เรียงตาม">${opt.map(o=>`<option value="${o[0]}"${o[0]===so?' selected':''}>${o[1]}</option>`).join('')}</select></label>${k==='us'?`<button type="button" class="pccy" aria-label="สลับสกุลเงินที่แสดง">แสดง ${U?'$':'฿'} ⇄ ${U?'฿':'$'}</button>`:''}</div>
${(()=>{const A=S.items.filter(x=>grp(x)===k&&x.tgtT==='share'&&+x.tgt>0);if(!A.length)return'';const sm=A.reduce((a,x)=>a+(+x.tgt),0);return `<div class="psh${sm>100.005?' over':''}">ตั้งเป้าสัดส่วนรวม <b>${+sm.toFixed(2)}% / 100%</b>${sm>100.005?' · เกิน 100% ลองปรับเป้าลง':''}</div>`})()}<div class="pcols"><span>${M.length} สินทรัพย์</span><span>มูลค่า (${U?'USD':'THB'})</span><span>กำไร/ขาดทุน</span></div>${rows}${foot}`;
}
function totals(){
 let a=0,d=0,g=0;const by={};
 for(const it of S.items){
  const v=+it.value||0;
  if(it.cat==='debt')d+=v;else{a+=v;by[it.cat]=(by[it.cat]||0)+v;if(it.cost!==''&&it.cost!=null)g+=v-(+it.cost||0)}
 }
 return{a,d,g,by};
}
function render(){
 const T=totals();
 $('netV').textContent=fO(T.a-T.d);
 $('aV').textContent=fO(T.a);$('dV').textContent=fO(T.d);
 document.querySelectorAll('#ovCcy button').forEach(b=>b.setAttribute('aria-pressed',b.dataset.c===(ovU()?'usd':'thb')));
 {const fx=+S.fx,n=T.a-T.d;$('fxN').hidden=false;$('fxN').innerHTML=fx>0?'<span>≈ '+esc(ovU()?fmt(n):fU(n/fx))+'</span><button type="button" class="fxb" id="fxEdit" aria-label="แก้อัตราแลกเปลี่ยน">1$ = ฿'+fx.toFixed(2)+' <svg class="pen" width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M4 20l1-5L16 4l4 4L9 19z"/><path d="M13.5 6.5l4 4"/></svg></button>':'<button type="button" class="fxb" id="fxEdit">ตั้งอัตราแลกเปลี่ยน <svg class="pen" width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M4 20l1-5L16 4l4 4L9 19z"/><path d="M13.5 6.5l4 4"/></svg></button>'}
 const gv=$('gV');gv.textContent=(T.g>0?'+':'')+fO(T.g);gv.style.color=T.g<0?'var(--red)':T.g>0?'var(--up)':'';

 const GL=GT.map(g=>[g[0],g[1],g[2]]).concat([['debt','หนี้สิน','var(--red)']]);
 const gk=i=>i.cat==='debt'?'debt':grp(i);
 if(S.f!=='all'&&!GL.some(g=>g[0]===S.f))S.f='all';
 const cnt={all:S.items.length};S.items.forEach(i=>{const k=gk(i);cnt[k]=(cnt[k]||0)+1});
 $('chips').innerHTML=[['all','ทั้งหมด']].concat(GL).filter(c=>c[0]==='all'||cnt[c[0]]).map(c=>`<button data-f="${c[0]}" aria-pressed="${S.f===c[0]}">${esc(c[1])} (${cnt[c[0]]||0})</button>`).join('');

 const q=$('q').value.trim().toLowerCase(),so=$('sort').value;
 const hay=i=>[dname(i),i.name,i.sym,i.place,i.note,(CM[i.cat]||CM.other)[1],(GL.find(g=>g[0]===gk(i))||[])[1],i.port==='us'?'เงินสดในพอร์ตหุ้นสหรัฐฯ USD':i.port==='th'?'เงินสดในพอร์ตหุ้นไทย':i.port==='emer'?'เงินสำรองฉุกเฉิน':'',i.cur==='USD'?'USD ดอลลาร์':'',i.cat==='pvd'?'PVD กองทุนสำรองเลี้ยงชีพ':''].filter(Boolean).join(' ').toLowerCase();
 const qt=q.split(/\s+/).filter(Boolean);
 let L=S.items.filter(i=>(S.f==='all'||gk(i)===S.f)&&(!qt.length||(h=>qt.every(t=>h.includes(t)))(hay(i))));
 const gain=i=>(i.cost===''||i.cost==null)?-Infinity:(+i.value||0)-(+i.cost||0);
 L.sort(so==='name'?(a,b)=>String(a.name).localeCompare(String(b.name),'th'):so==='date'?(a,b)=>String(b.date||'').localeCompare(String(a.date||'')):so==='gain'?(a,b)=>gain(b)-gain(a):(a,b)=>(+b.value||0)-(+a.value||0));
 const sd=d=>{if(!d)return'';const[y,m,dd]=d.split('-').map(Number);return new Date(y,m-1,dd).toLocaleDateString('th-TH',{day:'numeric',month:'short',year:'2-digit'})};
 const u$=v=>'$'+(+v).toLocaleString('en-US',{minimumFractionDigits:2,maximumFractionDigits:2});
 const pr=i=>(i.cur==='USD'?'$':'฿')+(+i.price).toLocaleString('th-TH',{maximumFractionDigits:4});
 const detail=i=>{
  const un=+i.units&&+i.price?(+i.units).toLocaleString('th-TH',{maximumFractionDigits:4})+' '+uLbl(i.cat)+' × '+pr(i):'';
  if(i.cat==='invest')return[un,i.place];
  if(i.cat==='pvd')return[i.sym,i.date&&'ข้อมูล ณ '+sd(i.date)];
  if(i.cat==='gold'||i.cat==='retire')return[i.cat==='retire'?i.sym:'',un,i.place,i.warranty&&'ครบ '+sd(i.warranty)];
  if(i.cat==='cash')return[i.port==='us'&&i.cashU!==''&&i.cashU!=null?u$(i.cashU)+' ในพอร์ตหุ้นสหรัฐฯ':i.port==='th'?'ในพอร์ตหุ้นไทย':i.port==='emer'?'เงินสำรองฉุกเฉิน':'',i.place,i.warranty&&'ครบ '+sd(i.warranty)];
  if(i.cat==='debt')return[i.place,i.warranty&&'ผ่อนหมด '+sd(i.warranty)];
  return[i.place,i.date&&'ซื้อ '+sd(i.date),i.warranty&&'ประกันถึง '+sd(i.warranty)];
 };
 const card=i=>{
  const c=CM[i.cat]||CM.other,gc=(GM[grp(i)]||[])[2]||c[2],hasC=i.cost!==''&&i.cost!=null&&i.cat!=='debt',g=(+i.value||0)-(+i.cost||0);
  const d1=detail(i).filter(Boolean).map(esc).join(' · ');
  const d2=hasC?`<span style="color:${g<0?'var(--red)':g>0?'var(--up)':'var(--mute)'}">${esc(costLbl(i.cat))} ${fmt(+i.cost)} · ${esc(plTxt(g,i.cost))}</span>`:(i.note?esc(i.note):'');
  const tg=tgI(i);
  return `<button class="ln${tg?' tg lv'+tgLv(tg):''}${tg&&tg.hit?' hit':''}" data-id="${esc(i.id)}" style="--c:${gc}"${tg?` title="${esc(tg.txt)}"`:''}><span class="ln-n"><span class="dt"></span><b>${esc(dname(i))}</b></span><span class="ln-d">${d1}</span><span class="ln-p num">${d2}</span><b class="ln-v num"${i.cat==='debt'?' style="color:var(--red)"':''}>${i.cat==='debt'?'−':''}${fmt(+i.value)}</b>${tgHtml(tg)}</button>`;
 };
 $('list').innerHTML=L.length?GL.map(g=>{const M=L.filter(i=>gk(i)===g[0]);if(!M.length)return'';const t=M.reduce((a,i)=>a+(+i.value||0),0);
  const cl=!qt.length&&S.col.has(g[0]);return `<section class="grp${cl?' closed':''}"><h3 class="gh" style="--c:${g[2]}" data-g="${g[0]}" role="button" tabindex="0" aria-expanded="${!cl}"><span class="dt"></span><span class="gname">${esc(g[1])}</span><span class="small">${M.length} รายการ</span><span class="gtog">${cl?'แสดง ▾':'ซ่อน ▴'}</span><span class="num gt"${g[0]==='debt'?' style="color:var(--red)"':''}>${g[0]==='debt'?'−':''}${PG.includes(g[0])?portTot(g[0],M,t):fmt(t)}</span></h3><div class="lbox${PG.includes(g[0])?' pbox':''}" style="--c:${g[2]}">${PG.includes(g[0])?portBox(g[0],M,t):M.map(card).join('')}</div></section>`}).join(''):`<div class="empty">${S.items.length?'ไม่พบรายการที่ค้นหา':(ready?'ยังไม่มีรายการ — เริ่มจากเงินฝาก ทอง รถ หรือมือถือของคุณก็ได้':'กำลังโหลด…')}</div>`;

 const now=today(),soon=new Date();soon.setDate(soon.getDate()+60);
 const sk=soon.getFullYear()+'-'+String(soon.getMonth()+1).padStart(2,'0')+'-'+String(soon.getDate()).padStart(2,'0');
 const due=S.items.filter(i=>i.warranty&&i.warranty<=sk).sort((a,b)=>a.warranty.localeCompare(b.warranty));
 $('alerts').innerHTML=due.map(i=>`<div class="alert">${i.warranty<now?'หมดแล้ว':'ใกล้ครบกำหนด'}: <b>${esc(dname(i))}</b> — ${esc(thDate(i.warranty))}</div>`).join('');

 const top=S.items.filter(i=>i.cat!=='debt').sort((a,b)=>(+b.value||0)-(+a.value||0)).slice(0,5),tmax=Math.max(1,...top.map(i=>+i.value||0));
 $('topRows').innerHTML=top.length?top.map(i=>{const c=CM[i.cat]||CM.other;return`<button class="cr" data-id="${esc(i.id)}" style="--c:${c[2]}"><b>${esc(dname(i))}${i.sym?` <span class="s">${esc(i.sym)}</span>`:''}</b><b class="num">${fmt(+i.value)}</b><div class="bar"><i style="width:${(+i.value||0)/tmax*100}%"></i></div></button>`}).join(''):'<div class="small">ยังไม่มีข้อมูล</div>';
 renderInv();renderDebt();
 if(typeof renderGoals==='function'&&$('gList')&&!$('gList').closest('[data-v]').hidden)renderGoals();
 if(typeof renderRetire==='function'&&$('rOut')&&!$('rOut').closest('[data-v]').hidden){fillRet();renderRetire();if(typeof renderDca==='function'){fillDca();renderDca();renderWhatIf()}}
 const P=S.items.filter(i=>UCATS.includes(i.cat)&&+i.units).sort((a,b)=>String(a.sym||a.name).localeCompare(String(b.sym||b.name)));
 $('pp').hidden=!P.length;
 const fxEl=$('fx');if(document.activeElement!==fxEl)fxEl.value=S.fx||'';
 $('ppInfo').textContent=P.length?'('+P.length+' รายการ)':'';
 const keep={};document.querySelectorAll('#ppRows input').forEach(e=>{if(e.value!==e.defaultValue)keep[e.dataset.id]=e.value});
 const fc=document.activeElement?.dataset?.id;
 $('ppRows').innerHTML=P.map(i=>`<div class="prow"><div><b>${esc(i.sym||i.name)}</b><div class="m">${esc(i.sym?i.name+' · ':'')}${(+i.units).toLocaleString('th-TH',{maximumFractionDigits:4})} ${uLbl(i.cat)} · ราคาเป็น ${i.cur==='USD'?'USD':'บาท'}${i.priceAt?' · ราคา ณ '+esc(thDate(i.priceAt)):''}</div></div><input type="number" inputmode="decimal" step="any" min="0" data-id="${esc(i.id)}" value="${esc(i.price??'')}" aria-label="ราคาต่อหน่วยของ ${esc(i.sym||i.name)}"></div>`).join('');
 document.querySelectorAll('#ppRows input').forEach(e=>{if(e.dataset.id in keep)e.value=keep[e.dataset.id];if(e.dataset.id===fc)e.focus()});
 renderHist();
}

/* ---------- investment allocation ---------- */
const GT=[['us','พอร์ตหุ้นสหรัฐฯ','#5b47c9','หุ้นสหรัฐฯ'],['th','พอร์ตหุ้นไทย','#d6127e','หุ้นไทย'],['pvd','PVD กองทุนสำรองเลี้ยงชีพ','#0f7b6c','PVD'],['fund','ประกัน / กองทุนอื่น','#7a4fb5','ประกัน'],['gold','ทองคำ','#c9971c'],['cash','เงินสด / เงินฝาก','#3d9a5b'],['property','บ้าน / ที่ดิน','#a8551b'],['vehicle','รถ','#2a7fa3'],['gadget','อุปกรณ์ / เครื่องใช้','#4a6478'],['other','อื่น ๆ','#8a7a5c']];
const GM=Object.fromEntries(GT.map(g=>[g[0],g]));
const PAL=['#5b47c9','#d6127e','#2a9d8f','#c9971c','#3d9a5b','#e07a2e','#2a7fa3','#9b59b6','#7f8c3a','#c0392b','#4a6478','#b5838d'];
const grp=i=>i.cat==='debt'?null:i.cat==='pvd'?'pvd':i.cat==='cash'&&(i.port==='us'||i.port==='th')?i.port:i.cat==='retire'?'fund':i.cat==='invest'?(i.cur==='USD'?'us':'th'):(GM[i.cat]?i.cat:'other');
const dname=i=>String(i.name||'').trim()||String(i.sym||'').trim()||(CM[i.cat]||CM.other)[1];
const uLbl=c=>c==='invest'?'หุ้น':c==='gold'?'บาททอง':'หน่วย';
const costLbl=c=>c==='pvd'?'เงินต้น':c==='retire'?'จ่ายไปแล้ว':(c==='invest'||c==='gold')?'ต้นทุน':'ราคาซื้อ';
const plTxt=(g,cost)=>(g>0?'กำไร ':g<0?'ขาดทุน ':'เท่าทุน ')+(g?fmt(Math.abs(g)):'')+(+cost&&g?` (${g>0?'+':'−'}${Math.abs(g/(+cost)*100).toFixed(1)}%)`:'');
const usdOf=i=>{const v=i.cat==='cash'&&i.port==='us'&&i.cashU!==''&&i.cashU!=null?+i.cashU:i.cur==='USD'&&+i.units&&+i.price?(+i.units)*(+i.price):null;return v!=null&&Number.isFinite(v)?v:null};
const vlen=t=>[...t].filter(c=>!/[\u0E31\u0E34-\u0E3A\u0E47-\u0E4E]/.test(c)).length;
const cutv=(t,n)=>{let o='',k=0;for(const c of t){const m=/[\u0E31\u0E34-\u0E3A\u0E47-\u0E4E]/.test(c);if(!m&&k>=n)return o.trim()+'…';o+=c;if(!m)k++}return o};
const shortL=i=>{if(i.sym)return String(i.sym);const n=String(i.name).trim();if(vlen(n)<=13)return n;const t=n.split(/\s+-\s+/).pop();if(t!==n&&vlen(t)<=13)return t;return cutv(n,12)};
function stats(M){
 const v=M.reduce((a,i)=>a+(+i.value||0),0),W=M.filter(i=>i.cost!==''&&i.cost!=null),co=W.reduce((a,i)=>a+(+i.cost||0),0),g=W.reduce((a,i)=>a+(+i.value||0)-(+i.cost||0),0),U=M.map(usdOf);
 return{v,co,g,usd:U.length&&U.every(u=>u!=null)?U.reduce((a,u)=>a+u,0):null};
}
const gtxt=(g,co)=>co?`${g>=0?'▲':'▼'} ${Math.abs(g/co*100).toFixed(2)}%`:'';
function donut(svg,parts,center){
 const tot=parts.reduce((a,p)=>a+p.v,0),R=70,C=2*Math.PI*R;let acc=0,segs='',labs='';
 for(const p of parts){
  const f=tot?p.v/tot:0,g=parts.length>1?1.2:0,len=Math.max(f*C-g,0.1);
  segs+=`<circle data-k="${esc(p.k)}" cx="100" cy="100" r="${R}" fill="none" stroke="${p.c}" stroke-width="36" stroke-dasharray="${len} ${C-len}" stroke-dashoffset="${-acc*C}"><title>${esc(p.l)} ${(f*100).toFixed(2)}%</title></circle>`;
  if(f>=0.07){const a=(acc+f/2)*2*Math.PI-Math.PI/2,x=100+R*Math.cos(a),y=100+R*Math.sin(a);labs+=`<text x="${x.toFixed(1)}" y="${(y-2).toFixed(1)}">${esc(p.s)}</text><text x="${x.toFixed(1)}" y="${(y+8).toFixed(1)}">${(f*100).toFixed(1)}%</text>`}
  acc+=f;
 }
 if(!parts.length)segs=`<circle cx="100" cy="100" r="${R}" fill="none" stroke="var(--line)" stroke-width="36"/>`;
 svg.innerHTML=`<g transform="rotate(-90 100 100)">${segs}</g>${labs}${center}`;
}
function renderInv(){
 const A=S.items.filter(i=>grp(i)&&(+i.value||0)>0),tot=A.reduce((a,i)=>a+(+i.value||0),0);
 $('inv').hidden=!A.length;if(!A.length)return;
 let parts,center,head='';
 if(S.drill&&!A.some(i=>grp(i)===S.drill))S.drill=null;
 if(!S.drill){
  parts=GT.map(g=>{const M=A.filter(i=>grp(i)===g[0]);return{k:g[0],l:g[1],s:g[3]||g[1].split(' ')[0],c:g[2],M,n:M.length}}).filter(p=>p.n);
  const T=stats(A);
  center=`<text class="ct" x="100" y="88" style="font-size:9px;font-weight:500">ทรัพย์สินรวม</text><text class="ct" x="100" y="106" style="font-size:15px;font-weight:700">${esc((ovU()&&T.usd!=null?fU(T.usd):fO(T.v)))}</text>${T.co?`<text class="ct" x="100" y="121" style="font-size:9px;fill:${T.g<0?'var(--red)':'var(--up)'}">${gtxt(T.g,T.co)}</text>`:''}`;
  $('invHint').textContent='แตะที่กราฟหรือรายการเพื่อดูรายละเอียดในกลุ่ม';
 }else{
  const g=GM[S.drill],M=A.filter(i=>grp(i)===S.drill).sort((a,b)=>(+b.value||0)-(+a.value||0));
  parts=M.map((i,k)=>({k:i.id,l:dname(i),s:shortL(i),c:PAL[k%PAL.length],M:[i],n:1,it:i}));
  const T=stats(M);
  center=`<circle data-k="__up" cx="100" cy="100" r="42" fill="${g[2]}"/><text x="100" y="96" style="font-size:10px">${esc(g[3]||g[1])}</text><text x="100" y="112" style="font-size:14px;font-weight:700">${(T.v/tot*100).toFixed(2)}%</text>`;
  head=`<button class="ir back" data-k="__up" style="--c:${g[2]}"><div><b><span class="ar">←</span>${esc(g[1])}</b><div class="s">${M.length} รายการ${T.co?` · <span class="num" style="color:${T.g<0?'var(--red)':'var(--up)'}">${gtxt(T.g,T.co)}</span>`:''}</div></div><b class="num">${(T.v/tot*100).toFixed(1)}%</b><div class="r"><b class="num">${(ovU()&&T.usd!=null?fU(T.usd):fO(T.v))}</b>${ovU()?`<div class="s num">≈ ${fmt(T.v)}</div>`:T.usd!=null?`<div class="s num">≈ ${fU(T.usd)}</div>`:+S.fx>0?`<div class="s num">≈ ${fU(T.v/(+S.fx))}</div>`:''}</div></button>`;
  $('invHint').textContent='สัดส่วนภายในกลุ่ม แตะวงกลมตรงกลางหรือแถวแรกเพื่อย้อนกลับ แตะรายการเพื่อแก้ไข';
 }
 parts.forEach(p=>Object.assign(p,stats(p.M)));
 parts.sort((a,b)=>b.v-a.v);
 if(S.drill)parts.forEach((p,k)=>p.c=PAL[k%PAL.length]);
 donut($('invPie'),parts,center);
 const base=parts.reduce((a,p)=>a+p.v,0)||1;
 $('invRows').innerHTML=head+parts.map(p=>{
  const sub=!S.drill?p.n+' รายการ':(+p.it.units?(+p.it.units).toLocaleString('th-TH',{maximumFractionDigits:4})+' '+uLbl(p.it.cat):esc((CM[p.it.cat]||CM.other)[1]));
  const gl=p.co?` · <span class="num" style="color:${p.g<0?'var(--red)':'var(--up)'}">${gtxt(p.g,p.co)}</span>`:'';
  return `<button class="ir" data-k="${esc(p.k)}" style="--c:${p.c}"><div><b><span class="d"></span>${esc(p.l)}</b><div class="s">${sub}${gl}</div></div><b class="num">${(p.v/base*100).toFixed(1)}%</b><div class="r"><b class="num">${(ovU()&&p.usd!=null?fU(p.usd):fO(p.v))}</b>${ovU()?`<div class="s num">≈ ${fmt(p.v)}</div>`:p.usd!=null?`<div class="s num">≈ ${fU(p.usd)}</div>`:+S.fx>0?`<div class="s num">≈ ${fU(p.v/(+S.fx))}</div>`:''}</div>${tline(p,base)}</button>`;
 }).join('');
}
function renderDebt(){
 const D=S.items.filter(i=>i.cat==='debt'&&(+i.value||0)>0).sort((a,b)=>(+b.value||0)-(+a.value||0));
 $('debt').hidden=!D.length;if(!D.length)return;
 const td=D.reduce((a,i)=>a+(+i.value||0),0),ta=S.items.filter(i=>i.cat!=='debt').reduce((a,i)=>a+(+i.value||0),0);
 $('dTot').textContent=fmt(td);$('dSum').textContent=fmt(td)+(ta?' · '+(td/ta*100).toFixed(1)+'%':'');$('dCnt').textContent=D.length+' รายการ';
 const ratio=ta?td/ta*100:Infinity;
 $('dBarI').style.width=Math.min(100,ta?ratio:100)+'%';
 $('dRatio').textContent=ta?'หนี้คิดเป็น '+ratio.toFixed(1)+'% ของทรัพย์สิน':'ยังไม่มีทรัพย์สินให้เทียบ';
 const lv=$('dLevel');lv.textContent=!ta?'':ratio<30?'อยู่ในเกณฑ์ดี':ratio<=50?'ควรระวัง':'ภาระหนี้สูง';lv.style.color=!ta||ratio>50?'var(--red)':ratio<30?'var(--brown)':'var(--acc)';
 $('dRows').innerHTML=D.map(i=>`<button class="cr" data-id="${esc(i.id)}" style="--c:var(--red)"><b>${esc(dname(i))}</b><b class="num" style="color:var(--red)">${fmt(+i.value)}</b><div class="bar"><i style="width:${(+i.value||0)/td*100}%"></i></div><span class="s">${[(((+i.value||0)/td*100).toFixed(1))+'% ของหนี้ทั้งหมด',i.place,i.warranty&&'ผ่อนหมด '+thDate(i.warranty)].filter(Boolean).map(esc).join(' · ')}</span><span></span></button>`).join('');
}
for(const[id,key]of[['debtD','my-assets-debt-open'],['topD','my-assets-top-open'],['histD','my-assets-hist-open']]){
 try{if(localStorage.getItem(key)==='0')$(id).open=false}catch(e){}
 $(id).addEventListener('toggle',()=>{prefSet(key,$(id).open?'1':'0')});
}
$('dRows').onclick=e=>{const b=e.target.closest('[data-id]');if(b)openForm(S.items.find(x=>x.id===b.dataset.id))};
function presentGroups(){return GT.filter(g=>S.items.some(i=>grp(i)===g[0]&&(+i.value||0)>0))}
function tline(p,tot){
 if(S.drill)return'';const tg=(S.tgt||{})[p.k];if(tg==null||tg==='')return'';
 const act=p.v/tot*100,diff=act-tg,amt=Math.abs(diff)/100*tot;
 const st=Math.abs(diff)<2?['ใกล้เป้า','var(--mute)']:diff>0?['เกิน ≈'+fO(amt),'var(--acc)']:['ขาด ≈'+fO(amt),'var(--red)'];
 return `<div class="tl"><div class="ts"><span class="s">Target ${(+tg).toLocaleString('th-TH',{maximumFractionDigits:1})}%</span><b style="color:${st[1]}">${st[0]}</b></div><div class="tb"><i style="width:${Math.min(act,100)}%"></i><b style="left:${Math.min(+tg,100)}%"></b></div></div>`;
}
$('tgBtn2').onclick=openTgt;
function tgSum(){let t=0;document.querySelectorAll('#tgFields input').forEach(i=>t+=+i.value||0);const el=$('tgSum');el.textContent=(+t.toFixed(1))+'%';el.style.color=Math.abs(t-100)<0.05?'var(--brown)':'var(--red)'}
function openTgt(){
 if(S.locked){lockedMsg();return}
 const G=presentGroups(),T=S.tgt||{};
 $('tgFields').innerHTML=G.map(g=>`<label><span>${esc(g[1])}</span><input type="number" inputmode="decimal" step="any" min="0" max="100" data-k="${g[0]}" value="${T[g[0]]??''}" aria-label="เป้าของ ${esc(g[1])} (%)"><span class="s">%</span></label>`).join('');
 tgSum();$('tgOv').classList.add('on');
}
$('tgFields').addEventListener('input',tgSum);
$('tgCancel').onclick=()=>$('tgOv').classList.remove('on');
$('tgOv').onclick=e=>{if(e.target.id==='tgOv')$('tgOv').classList.remove('on')};
$('tgClear').onclick=async()=>{const old=S.tgt;$('tgOv').classList.remove('on');try{await store.setTgt({});toast('ล้างเป้าแล้ว',()=>store.setTgt(old))}catch(e){toast('บันทึกไม่สำเร็จ')}};
$('tgForm').onsubmit=async e=>{
 e.preventDefault();if(!store)return;
 const t={...(S.tgt||{})};document.querySelectorAll('#tgFields input').forEach(i=>{if(i.value==='')delete t[i.dataset.k];else t[i.dataset.k]=Math.max(0,Math.min(100,+i.value))});
 $('tgOv').classList.remove('on');
 try{await store.setTgt(t);const sm=Object.values(t).reduce((a,v)=>a+v,0);toast(Math.abs(sm-100)<0.05?'บันทึกเป้าแล้ว':'บันทึกแล้ว (เป้ารวม '+(+sm.toFixed(1))+'% ไม่ครบ 100%)')}catch(er){toast('บันทึกไม่สำเร็จ')}
};
function invTap(k){
 if(!k)return;
 if(k==='__up'){S.drill=null;renderInv();return}
 if(!S.drill){S.drill=k;renderInv();$('inv').scrollIntoView({block:'start',behavior:'smooth'});return}
 const it=S.items.find(x=>x.id===k);if(it)openForm(it);
}
$('invPie').addEventListener('click',e=>invTap(e.target.closest('[data-k]')?.dataset.k));
$('invRows').addEventListener('click',e=>invTap(e.target.closest('[data-k]')?.dataset.k));

/* ---------- form ---------- */
$('fCat').innerHTML=CATS.map(c=>`<option value="${c[0]}">${esc(c[1])}</option>`).join('');
const F=['Name','Cat','Port','CashU','Sym','Cur','Units','Price','CostU','PvdE','PvdR','Val','Cost','Date','War','Place','TgtT','Tgt','Note'],K=['name','cat','port','cashU','sym','cur','units','price','costUsd','pvdE','pvdR','value','cost','date','warranty','place','tgtT','tgt','note'];
const FK={name:'name',port:'port',cashU:'cashU',sym:'sym',cur:'cur',units:'units',price:'price',costU:'costUsd',pvdE:'pvdE',pvdR:'pvdR',date:'date',war:'warranty',place:'place',tgt:'tgt'};
const FC={
 invest:{show:['cur','sym','units','price','val','cost','place','tgt'],ph:'เช่น NVIDIA',hint:'เลือกตลาดก่อน แล้วใส่จำนวนหุ้นกับราคาต่อหุ้น แอปจะคำนวณมูลค่าเป็นบาทให้',lab:{sym:'สัญลักษณ์หุ้น (เช่น NVDA, PTT)',units:'จำนวนหุ้น',price:'ราคาต่อหุ้นล่าสุด',cost:'ต้นทุนรวม (บาท)',place:'โบรกเกอร์ / แอปที่ซื้อ'}},
 pvd:{show:['sym','pvdE','pvdR','val','cost','date','place','tgt'],ph:'เช่น PVD ทิสโก้',hint:'ยอดเงินทั้งหมดในกองทุนตอนนี้ = เงินสะสม + เงินสมทบ + ผลประโยชน์ (ดอกผล) ถ้ายังไม่รู้ยอดรวม เว้นช่องนั้นไว้ได้ แอปจะใช้ยอดเงินต้นแทน',lab:{sym:'แผน / นโยบายการลงทุน',val:'ยอดเงินรวมในกองทุนตอนนี้ (บาท)',cost:'รวมเงินต้น (สะสม + สมทบ)',date:'ข้อมูล ณ วันที่',place:'บริษัทจัดการกองทุน'}},
 retire:{show:['sym','units','price','val','cost','war','place','tgt'],ph:'เช่น ประกันออมทรัพย์ 10/5',hint:'กองทุนรวมใส่จำนวนหน่วยกับ NAV ได้ ประกันใส่มูลค่าเวนคืนตรง ๆ',lab:{sym:'ชื่อย่อกองทุน / เลขกรมธรรม์',units:'จำนวนหน่วย (ถ้ามี)',price:'NAV ต่อหน่วย (ถ้ามี)',val:'มูลค่าปัจจุบัน / เวนคืน (บาท)',cost:'เงินที่จ่ายไปแล้ว (บาท)',war:'วันครบกำหนดสัญญา',place:'บริษัท / บลจ.'}},
 gold:{show:['units','price','val','cost','date','place','tgt'],ph:'เช่น ทองคำแท่ง 96.5%',hint:'ใส่น้ำหนักเป็นบาททองกับราคารับซื้อวันนี้ แอปจะคำนวณมูลค่าให้',lab:{units:'น้ำหนัก (บาททอง)',price:'ราคารับซื้อต่อบาททอง',cost:'ราคาที่ซื้อ (บาท)',date:'วันที่ซื้อ',place:'เก็บที่ไหน'}},
 cash:{show:['port','val','war','place','tgt'],ph:'เช่น เงินสำรองฉุกเฉิน',lab:{val:'ยอดเงิน (บาท)',war:'วันครบกำหนดฝากประจำ (ถ้ามี)',place:'ธนาคาร / แอป'}},
 property:{show:['val','cost','date','place'],ph:'เช่น คอนโด',lab:{val:'มูลค่าประเมินปัจจุบัน (บาท)',cost:'ราคาที่ซื้อ (บาท)',date:'วันที่ซื้อ / โอน',place:'ที่ตั้ง'}},
 vehicle:{show:['val','cost','date','war'],ph:'เช่น Honda City',lab:{val:'มูลค่าขายต่อโดยประมาณ (บาท)',cost:'ราคาที่ซื้อ (บาท)',date:'วันที่ซื้อ',war:'วันหมดประกัน / ต่อภาษี'}},
 gadget:{show:['val','cost','date','war','place'],ph:'เช่น iPhone 15',lab:{cost:'ราคาที่ซื้อ (บาท)',date:'วันที่ซื้อ',war:'วันหมดประกัน'}},
 other:{show:['val','cost','date','war','place'],ph:'เช่น นาฬิกา',lab:{cost:'ราคาที่ซื้อ (บาท)',date:'วันที่ได้มา'}},
 debt:{show:['val','war','place'],ph:'เช่น ผ่อนรถ',lab:{val:'ยอดหนี้คงเหลือ (บาท)',war:'วันผ่อนหมด / ครบกำหนด',place:'เจ้าหนี้ / ธนาคาร'}}
};
const DL={};document.querySelectorAll('#form [data-k]').forEach(l=>DL[l.dataset.k]=l.querySelector('span').textContent);
let SH=new Set();
function syncUnits(){
 const cat=$('fCat').value,cf=FC[cat]||FC.other,sh=new Set(['name','cat','note',...cf.show]);
 const usd=sh.has('cur')&&$('fCur').value==='USD';
 if(usd){sh.add('fx');sh.add('costU');sh.delete('cost')}
 const cu=sh.has('port')&&$('fPort').value==='us';
 if(cu){sh.add('cashU');sh.add('fxC')}
 SH=sh;{const g=+S.fx>0;['fFx','fFxC'].forEach(id=>{$(id).readOnly=g;if(g)$(id).value=S.fx})}
 $('fCur').required=sh.has('cur');$('fVal').required=!sh.has('pvdE');$('fFx').required=sh.has('fx');$('fFxC').required=sh.has('fxC');
 if((sh.has('fx')&&!$('fFx').value)||(sh.has('fxC')&&!$('fFxC').value))autoFx();
 document.querySelectorAll('#form [data-k]').forEach(l=>{const k=l.dataset.k;l.hidden=!sh.has(k);l.querySelector('span').textContent=(cf.lab&&cf.lab[k])||DL[k]});
 $('fHint').textContent=cf.hint||'';$('fName').placeholder=sh.has('sym')?'ว่างไว้ได้ จะแสดงเป็นสัญลักษณ์หุ้น':(cf.ph||'');
 {const fk=cat==='debt'?null:cat==='invest'?($('fCur').value==='USD'?'us':$('fCur').value?'th':null):cat==='cash'&&['us','th'].includes($('fPort').value)?$('fPort').value:null,canS=PG.includes(fk);const canP=sh.has('cost')||sh.has('costU'),canU=usd||cu,T=$('fTgtT');T.querySelector('[value=share]').hidden=T.querySelector('[value=share]').disabled=!canS;if(!canS&&T.value==='share')T.value='';T.querySelector('[value=pct]').hidden=T.querySelector('[value=pct]').disabled=!canP;T.querySelector('[value=usd]').hidden=T.querySelector('[value=usd]').disabled=!canU;
  if((!canP&&T.value==='pct')||(!canU&&T.value==='usd'))T.value='';
  const ty=T.value;$('fTgt').max=ty==='share'?'99.99':'';$('fTgt').placeholder=ty==='share'?'เช่น 40 = 40% ของพอร์ต':ty==='pct'?'เช่น 20 = กำไร +20%':ty==='usd'?'เช่น 600':'เช่น 20000';
  $('fTgH').textContent=ty==='share'?shareHint(fk):ty==='pct'?'ถึงเป้าเมื่อกำไรจากต้นทุนถึง % ที่ตั้งไว้ (ต้องใส่ต้นทุน)':ty==='usd'?'ถึงเป้าเมื่อมูลค่าเป็นดอลลาร์ถึงยอดที่ตั้งไว้ ไม่ขึ้นลงตามค่าเงินบาท':'ถึงเป้าเมื่อมูลค่าเป็นบาทถึงยอดที่ตั้งไว้'+(canP||canU?' · เปลี่ยนชนิดเป้าได้ที่ช่องซ้าย':'')}
 const fx=+$('fFx').value||0,fxc=+$('fFxC').value||0;
 let cro=false;
 if(usd&&$('fCostU').value!==''&&fx>0){cro=true;$('fCost').value=Math.round(+$('fCostU').value*fx*100)/100}
 if(sh.has('pvdE')&&($('fPvdE').value!==''||$('fPvdR').value!=='')){cro=true;$('fCost').value=Math.round(((+$('fPvdE').value||0)+(+$('fPvdR').value||0))*100)/100}
 $('fCost').readOnly=cro;
 const u=$('fUnits').value,p=$('fPrice').value,auto=sh.has('units')&&+u>0&&p!==''&&(!sh.has('cur')||$('fCur').value!=='')&&(!usd||fx>0);
 const cauto=cu&&$('fCashU').value!==''&&fxc>0;
 $('fVal').readOnly=auto||cauto;
 if(auto)$('fVal').value=Math.round((+u)*(+p)*(usd?fx:1)*100)/100;
 if(cauto)$('fVal').value=Math.round(+$('fCashU').value*fxc*100)/100;
 if((usd&&!(fx>0))||(cu&&!(fxc>0))){$('fVal').readOnly=true;$('fVal').value=''}
}
function shareHint(k){
 const v=+$('fVal').value||0,others=S.items.filter(x=>grp(x)===k&&x.id!==S.edit).reduce((a,x)=>a+(+x.value||0),0),T=others+v,now=T?v/T*100:0,t=+$('fTgt').value;
 let h='สัดส่วนตอนนี้ '+now.toFixed(1)+'% ของ'+((GM[k]||[])[1]||'พอร์ต');
 if(t>0&&t<100){const need=(t/100*T-v)/(1-t/100),fx=+S.fx||+$('fFx').value||0;
  h+=need<=0?' · ถึงเป้าแล้ว':' · ต้องซื้อเพิ่มราว '+fmt(need)+(k==='us'&&fx?' ($'+(need/fx).toLocaleString('en-US',{maximumFractionDigits:2})+')':'')+' ถ้าตัวอื่นไม่เปลี่ยน'}
 else if(t>=100)h+=' · เป้าต้องน้อยกว่า 100%';
 return h}
let fxBusy=false;
async function autoFx(){
 if(fxBusy)return;
 if(+S.fx>0){$('fFx').value=$('fFx').value||S.fx;$('fFxC').value=$('fFxC').value||S.fx;syncUnits();return}
 fxBusy=true;let msg='';const h=$('fHint');h.textContent='กำลังดึงอัตราแลกเปลี่ยนล่าสุด…';
 try{
  const mcp=await avMcp(false);
  if(!mcp)throw 0;
  const d=await avCall(mcp,'CURRENCY_EXCHANGE_RATE',{from_currency:'USD',to_currency:'THB',datatype:'json'});
  const rate=+(+d['Realtime Currency Exchange Rate']?.['5. Exchange Rate']).toFixed(4);
  if(!(rate>0))throw 0;
  if(!$('fFx').value)$('fFx').value=rate;if(!$('fFxC').value)$('fFxC').value=rate;
  try{await store?.setFx(rate)}catch(e){}
  msg='ดึงอัตราแลกเปลี่ยนให้แล้ว: 1 USD = '+rate+' บาท';
 }catch(e){msg='ดึงอัตราแลกเปลี่ยนอัตโนมัติไม่ได้ — กรอกเองครั้งเดียว แอปจะจำไว้ใช้ครั้งต่อไป'}
 finally{syncUnits();fxBusy=false;h.textContent=msg}
}
['fCat','fUnits','fPrice','fCur','fFx','fCostU','fPort','fCashU','fFxC','fPvdE','fPvdR','fTgtT','fTgt','fVal'].forEach(i=>$(i).addEventListener('input',syncUnits));
const LOCKK='my-assets-lock';
S.locked=true;try{S.locked=localStorage.getItem(LOCKK)!=='0'}catch(e){}
function applyLock(){
 $('lockBtn').setAttribute('aria-pressed',S.locked);
 $('lockTxt').textContent=S.locked?'ล็อกอยู่':'แก้ไขได้';
 $('lockArc').setAttribute('d',S.locked?'M8 10.5V7.5a4 4 0 0 1 8 0v3':'M8 10.5V7.5a4 4 0 0 1 7.6-1.7');
 $('addBtn').hidden=S.locked;$('bAdd').classList.toggle('lk',S.locked);
 document.body.classList.toggle('locked',S.locked);
}
function lockedMsg(){toast('ล็อกการแก้ไขอยู่ — แตะปุ่ม "ล็อกอยู่" ด้านบนเพื่อปลดล็อก')}
$('lockBtn').onclick=()=>{S.locked=!S.locked;try{localStorage.setItem(LOCKK,S.locked?'1':'0')}catch(e){}applyLock();toast(S.locked?'ล็อกแล้ว แตะดูได้อย่างเดียว':'ปลดล็อกแล้ว แตะรายการเพื่อแก้ไขได้')};
applyLock();
function openForm(it){
 if(S.locked){lockedMsg();return}
 S.edit=it?it.id:null;
 $('fTitle').textContent=it?'แก้ไขรายการ':'เพิ่มรายการ';
 const d=it||{cat:({us:'invest',th:'invest',fund:'retire',pvd:'pvd',debt:'debt'})[S.f]||(CM[S.f]?S.f:'cash'),date:today()};
 F.forEach((f,i)=>$('f'+f).value=d[K[i]]??'');
 if(it&&!it.cur)$('fCur').value='THB';
 $('fFx').value=S.fx||'';$('fFxC').value=S.fx||'';
 syncUnits();
 $('fDel').style.visibility=it?'visible':'hidden';
 $('ov').classList.add('on');if(!matchMedia('(pointer:coarse)').matches)setTimeout(()=>$('fName').focus(),50);
}
const closeForm=()=>{$('ov').classList.remove('on');S.edit=null};
$('addBtn').onclick=()=>openForm();
$('fCancel').onclick=closeForm;
$('ov').onclick=e=>{if(e.target.id==='ov')closeForm()};
addEventListener('keydown',e=>{if(e.key==='Escape'&&$('ov').classList.contains('on'))closeForm()});
$('form').onsubmit=async e=>{
 e.preventDefault();if(!store)return;
 const it={id:S.edit||uid(),updated:Date.now()};
 F.forEach((f,i)=>{let v=$('f'+f).value;if(K[i]==='value')v=+v||0;if(['cost','units','price','costUsd','cashU','pvdE','pvdR','tgt'].includes(K[i]))v=v===''?'':+v;if(typeof v==='string')v=v.trim();it[K[i]]=v});
 for(const k in FK)if(!SH.has(k))it[FK[k]]=k==='cur'?'THB':'';
 if(it.tgt===''||it.tgt==null||!(+it.tgt>0)){it.tgt='';it.tgtT=''}
 if(SH.has('pvdE')&&$('fVal').value===''&&it.cost!=='')it.value=+it.cost||0;
 const nfx=SH.has('fx')?+$('fFx').value||0:SH.has('fxC')?+$('fFxC').value||0:0;
 if(nfx>0&&nfx!==(+S.fx||0))try{await store.setFx(nfx)}catch(er){}
 closeForm();
 try{await store.save(it);toast('บันทึกแล้ว')}catch(err){toast('บันทึกไม่สำเร็จ ลองอีกครั้ง')}
};
let undo=null,tt;
function toast(m,u){$('tMsg').textContent=m;undo=u||null;$('tUndo').style.display=u?'':'none';$('toast').classList.add('on');clearTimeout(tt);tt=setTimeout(()=>$('toast').classList.remove('on'),u?6000:2200)}
$('tUndo').onclick=async()=>{const u=undo;undo=null;$('toast').classList.remove('on');if(u)try{await u()}catch(e){}};
$('fDel').onclick=async()=>{
 const it=S.items.find(x=>x.id===S.edit);if(!it||!store)return;closeForm();
 try{await store.del(it.id);toast('ลบ “'+it.name+'” แล้ว',()=>store.save(it))}catch(e){toast('ลบไม่สำเร็จ')}
};

/* ---------- goals ---------- */
const ym=()=>{const d=new Date();return d.getFullYear()+'-'+String(d.getMonth()+1).padStart(2,'0')};
const monthsTo=t=>{if(!t)return 0;const[y,m]=t.split('-').map(Number),d=new Date();return (y-d.getFullYear())*12+(m-(d.getMonth()+1))};
const thYM=t=>{const[y,m]=t.split('-').map(Number);return new Date(y,m-1,1).toLocaleDateString('th-TH',{month:'short',year:'numeric'})};
function goalSrcOpts(){
 const G=GT.filter(g=>S.items.some(i=>grp(i)===g[0]));
 return [['manual','กรอกยอดเอง (ไม่ผูกกับรายการ)']].concat(G.map(g=>['g:'+g[0],'ทั้งกลุ่ม: '+g[1]])).concat(S.items.filter(i=>i.cat!=='debt').sort((a,b)=>(+b.value||0)-(+a.value||0)).map(i=>['i:'+i.id,'รายการ: '+dname(i)]));
}
function goalCur(g){
 if(!g.src||g.src==='manual')return +g.manual||0;
 if(g.src.startsWith('g:'))return S.items.filter(i=>grp(i)===g.src.slice(2)).reduce((a,i)=>a+(+i.value||0),0);
 const it=S.items.find(i=>i.id===g.src.slice(2));return it?+it.value||0:0;
}
function goalSrcLabel(g){const o=goalSrcOpts().find(x=>x[0]===g.src);return o?o[1].replace(/^(ทั้งกลุ่ม|รายการ): /,''):'กรอกยอดเอง'}
function renderGoals(){
 const el=$('gList');if(!el)return;
 const L=[...(S.goals||[])].sort((a,b)=>String(a.date).localeCompare(String(b.date)));
 if(!L.length){el.innerHTML='<div class="gempty">ยังไม่มีเป้าหมาย — กด “+ เพิ่มเป้าหมาย” เพื่อเริ่ม</div>';return}
 const PALG=['#2a7fa3','#d6127e','#3d9a5b','#c9971c','#5b47c9','#e07a2e'];
 el.innerHTML=L.map((g,k)=>{
  const cur=goalCur(g),tg=+g.amount||0,pct=tg?Math.min(cur/tg*100,100):0,left=Math.max(tg-cur,0),mo=monthsTo(g.date);
  let need;
  const hit=tg>0&&left<=0,ov=!hit&&mo<=0&&tg>0,lv=hit?6:pLv(tg?cur/tg*100:0);
  if(hit)need=`<div class="gneed" style="color:var(--up);font-weight:600">ถึงเป้าแล้ว 🎉</div>`;
  else if(mo<=0)need=`<div class="gneed" style="color:var(--red)">เลยกำหนดแล้ว · ยังขาด ${fmt(left)}</div>`;
  else need=`<div class="gneed">ต้องเก็บเพิ่มเดือนละ ≈ <span class="num">${fmt(left/mo)}</span> <span class="small">(อีก ${mo} เดือน)</span></div>`;
  return `<button class="gc lv${lv}${hit?' hit':''}${ov?' ov':''}" data-id="${esc(g.id)}" style="--c:${hit?'var(--up)':PALG[k%PALG.length]}">${hit?'<span class="tbadge">🎉 ถึงเป้า</span>':((ov?'<span class="lvb">เลยกำหนด</span>':({3:'<span class="lvb">ครึ่งทาง</span>',4:'<span class="lvb">ใกล้ถึงเป้า</span>',5:'<span class="lvb">อีกนิดเดียว</span>'}[lv]||'')))}<div class="gt1"><b>${esc(g.name)}</b><span class="gpct num">${pct.toFixed(0)}%</span></div><div class="gb"><i style="width:${pct}%"></i></div><div class="gs"><span class="num">${fmt(cur)} / ${fmt(tg)}</span><span>ภายใน ${esc(thYM(g.date||ym()))}</span></div><div class="gs"><span>เงินจาก: ${esc(goalSrcLabel(g))}</span></div>${need}</button>`;
 }).join('');
}
let gEdit=null;
function openGoal(g){
 if(S.locked){lockedMsg();return}
 gEdit=g?g.id:null;$('gTitle').textContent=g?'แก้ไขเป้าหมาย':'เพิ่มเป้าหมาย';
 $('gSrc').innerHTML=goalSrcOpts().map(o=>`<option value="${esc(o[0])}">${esc(o[1])}</option>`).join('');
 $('gName').value=g?.name||'';$('gAmt').value=g?.amount||'';
 const d=new Date();$('gDate').value=g?.date||(d.getFullYear()+1)+'-'+String(d.getMonth()+1).padStart(2,'0');
 $('gSrc').value=g?.src||'manual';if(!$('gSrc').value)$('gSrc').value='manual';$('gMan').value=g?.manual??0;
 $('gManL').hidden=$('gSrc').value!=='manual';$('gDel').style.visibility=g?'visible':'hidden';
 $('gOv').classList.add('on');
}
$('gSrc').onchange=()=>{$('gManL').hidden=$('gSrc').value!=='manual'};
$('gAdd').onclick=()=>openGoal();
$('gList').onclick=e=>{const b=e.target.closest('.gc');if(b)openGoal(S.goals.find(x=>x.id===b.dataset.id))};
$('gCancel').onclick=()=>$('gOv').classList.remove('on');
$('gOv').onclick=e=>{if(e.target.id==='gOv')$('gOv').classList.remove('on')};
$('gForm').onsubmit=async e=>{
 e.preventDefault();if(!store)return;
 const g={id:gEdit||uid(),name:$('gName').value.trim(),amount:+$('gAmt').value||0,date:$('gDate').value,src:$('gSrc').value,manual:$('gSrc').value==='manual'?(+$('gMan').value||0):'',updated:Date.now()};
 $('gOv').classList.remove('on');
 try{await store.saveGoal(g);toast('บันทึกเป้าหมายแล้ว')}catch(er){toast('บันทึกไม่สำเร็จ')}
};
$('gDel').onclick=async()=>{const g=S.goals.find(x=>x.id===gEdit);if(!g)return;$('gOv').classList.remove('on');try{await store.delGoal(g.id);toast('ลบเป้าหมายแล้ว',()=>store.saveGoal(g))}catch(e){toast('ลบไม่สำเร็จ')}};

/* ---------- retirement ---------- */
const RF=[['rAge','age'],['rRet','retAge'],['rLife','life'],['rExp','exp'],['rInf','inf'],['rPre','pre'],['rPost','post'],['rAdd','add']];
function fillRet(){const v=S.ret||{};RF.forEach(([id,k])=>{if(v[k]!=null&&v[k]!==''&&document.activeElement!==$(id))$(id).value=v[k]})}
function retGroups(){return S.ret?.groups||['pvd','us','th','fund']}
function renderRetire(){
 const out=$('rOut');if(!out)return;
 const G=GT.filter(g=>S.items.some(i=>grp(i)===g[0]&&(+i.value||0)>0)),sel=retGroups();
 const keep=document.activeElement?.closest?.('#rGroups');
 if(!keep)$('rGroups').innerHTML=G.map(g=>`<label><input type="checkbox" value="${g[0]}" ${sel.includes(g[0])?'checked':''}>${esc(g[1])}</label>`).join('');
 const n=id=>{const v=$(id).value;return v===''?NaN:+v};
 const age=n('rAge'),ra=n('rRet'),life=n('rLife'),exp=n('rExp'),inf=(n('rInf')||0)/100,pre=(n('rPre')||0)/100,post=(n('rPost')||0)/100,add=n('rAdd')||0;
 const have=S.items.filter(i=>sel.includes(grp(i))).reduce((a,i)=>a+(+i.value||0),0);
 if(!(age>0)||!(exp>0)||!(ra>age)||!(life>ra)){out.innerHTML=`<div class="small">ใส่อายุตอนนี้ และค่าใช้จ่ายต่อเดือนหลังเกษียณ เพื่อดูผลคำนวณ (อายุเกษียณต้องมากกว่าอายุตอนนี้)</div><div class="rk"><span>ทรัพย์สินที่นับเป็นเงินเกษียณตอนนี้</span><b class="num">${fmt(have)}</b></div>`;return}
 const y=ra-age,yr=life-ra,m=y*12,i=pre/12;
 const expR=exp*Math.pow(1+inf,y),E=expR*12,rr=(1+post)/(1+inf)-1;
 const need=Math.abs(rr)<1e-9?E*yr:E*(1-Math.pow(1+rr,-yr))/rr*(1+rr);
 const fvHave=have*Math.pow(1+pre,y),fvAdd=i?add*(Math.pow(1+i,m)-1)/i:add*m,proj=fvHave+fvAdd,gap=need-proj;
 const more=gap>0?(i?gap*i/(Math.pow(1+i,m)-1):gap/m):0;
 const mx=Math.max(need,proj,1),pc=proj/need*100;
 out.innerHTML=`<div class="small">ต้องมีเงินตอนเกษียณ (อายุ ${ra}) ประมาณ</div><div class="rbig num">${fmt(need)}</div>
 <div class="rbar"><div><span>ต้องมี</span><i style="width:${need/mx*100}%;background:var(--ink)"></i><b class="num">${fmt(need)}</b></div><div><span>คาดว่าจะมี</span><i style="width:${proj/mx*100}%;background:${gap>0?'var(--red)':'var(--up)'}"></i><b class="num">${fmt(proj)}</b></div></div>
 <div class="rk"><span>ความพร้อม</span><b class="num" style="color:${gap>0?'var(--red)':'var(--up)'}">${Math.min(pc,999).toFixed(0)}%</b></div>
 <div class="rk"><span>${gap>0?'ยังขาด':'เกินเป้า'}</span><b class="num" style="color:${gap>0?'var(--red)':'var(--up)'}">${fmt(Math.abs(gap))}</b></div>
 ${gap>0?`<div class="rk"><span>ต้องลงทุนเพิ่มอีกเดือนละ (นอกจากที่ลงอยู่)</span><b class="num">${fmt(more)}</b></div>`:''}
 <div class="rk"><span>ค่าใช้จ่ายต่อเดือนตอนเกษียณ (รวมเงินเฟ้อ)</span><b class="num">${fmt(expR)}</b></div>
 <div class="rk"><span>ทรัพย์สินที่นับตอนนี้</span><b class="num">${fmt(have)}</b></div>
 <div class="rnote">วิธีคิด: ทรัพย์สินตอนนี้และเงินที่ลงเพิ่มเติบโตที่ ${(pre*100).toFixed(1)}%/ปี อีก ${y} ปี · หลังเกษียณใช้เงินปีละ ${fmt(E)} ปรับตามเงินเฟ้อ ${(inf*100).toFixed(1)}% เป็นเวลา ${yr} ปี โดยเงินที่เหลือยังได้ผลตอบแทน ${(post*100).toFixed(1)}%/ปี · ไม่รวมภาษี ค่าธรรมเนียม หรือรายได้อื่น เช่น ประกันสังคม</div>`;
}
let rT;
const saveRet=()=>{clearTimeout(rT);rT=setTimeout(()=>{if(!store)return;const v={...(S.ret||{})};RF.forEach(([id,k])=>v[k]=$(id).value===''?'':+$(id).value);v.groups=[...document.querySelectorAll('#rGroups input:checked')].map(x=>x.value);try{store.setRet(v)}catch(e){}},700)};
$('rIn').addEventListener('input',()=>{if(document.activeElement?.closest('#rGroups')){S.ret={...(S.ret||{}),groups:[...document.querySelectorAll('#rGroups input:checked')].map(x=>x.value)}}renderRetire();saveRet()});
$('rIn').addEventListener('change',e=>{if(e.target.closest('#rGroups')){S.ret={...(S.ret||{}),groups:[...document.querySelectorAll('#rGroups input:checked')].map(x=>x.value)};renderRetire();saveRet()}});

/* ---------- DCA ---------- */
const DF=[['dStart','dStart'],['dMon','dMon'],['dYrs','dYrs'],['dRet','dRet']];
function fillDca(){const v=S.ret||{};DF.forEach(([id,k])=>{if(v[k]!=null&&v[k]!==''&&document.activeElement!==$(id))$(id).value=v[k]})}
function renderDca(){
 const out=$('dOut');if(!out)return;
 const G=GT.filter(g=>g[0]!=='cash'&&S.items.some(i=>grp(i)===g[0]&&(+i.value||0)>0));
 const tot=k=>S.items.filter(i=>grp(i)===k).reduce((a,i)=>a+(+i.value||0),0);
 const allInv=G.reduce((a,g)=>a+tot(g[0]),0);
 if(!document.activeElement?.closest?.('#dQuick'))$('dQuick').innerHTML=`<button type="button" data-v="0">เริ่มจาก 0</button>`+G.map(g=>`<button type="button" data-v="${Math.round(tot(g[0]))}">${esc(g[3]||g[1])} ${fmt(tot(g[0]))}</button>`).join('')+(G.length>1?`<button type="button" data-v="${Math.round(allInv)}">ลงทุนทั้งหมด ${fmt(allInv)}</button>`:'');
 const st=+$('dStart').value||0,mo=+$('dMon').value||0,yr=Math.max(1,Math.min(50,Math.round(+$('dYrs').value||1))),rt=(+$('dRet').value||0)/100,i=Math.pow(1+rt,1/12)-1;
 const pts=[];let v=st,pr=st;
 for(let y=1;y<=yr;y++){for(let m=0;m<12;m++){v=v*(1+i)+mo;pr+=mo}pts.push([y,pr,v])}
 const last=pts[pts.length-1],gain=last[2]-last[1],mx=Math.max(...pts.map(p=>Math.max(p[1],p[2])),1);
 const step=yr<=10?1:yr<=25?5:10;
 out.innerHTML=`<div class="small">อีก ${yr} ปี คาดว่าจะมีประมาณ</div><div class="rbig num">${fmt(last[2])}</div>
 <div class="rk"><span>เงินต้นที่ใส่ไปทั้งหมด</span><b class="num">${fmt(last[1])}</b></div>
 <div class="rk"><span>ผลตอบแทนที่งอกเงย</span><b class="num" style="color:var(--up)">${gain>=0?'+':''}${fmt(gain)}</b></div>
 <div class="dch">${pts.map(p=>`<div title="ปีที่ ${p[0]}: ${fmt(p[2])}"><i class="p" style="height:${p[1]/mx*100}%"></i><i class="g" style="height:${Math.max(p[2]-p[1],0)/mx*100}%"></i></div>`).join('')}</div>
 <div class="dax">${pts.filter(p=>p[0]===1||p[0]%step===0).map(p=>`<span>ปี ${p[0]}</span>`).join('')}</div>
 <div class="dleg"><span><i style="background:var(--mute);opacity:.55"></i>เงินต้น</span><span><i style="background:var(--brown)"></i>ผลตอบแทน</span></div>
 <div class="rnote">คิดแบบทบต้นรายเดือนที่ ${(rt*100).toFixed(1)}%/ปี ลงเงินทุกสิ้นเดือน ไม่รวมภาษีและค่าธรรมเนียม</div>`;
}
$('dQuick').addEventListener('click',e=>{const b=e.target.closest('button');if(!b)return;$('dStart').value=b.dataset.v;renderDca();saveDca()});
let dT;const saveDca=()=>{clearTimeout(dT);dT=setTimeout(()=>{if(!store)return;const v={...(S.ret||{})};DF.forEach(([id,k])=>v[k]=$(id).value===''?'':+$(id).value);try{store.setRet(v)}catch(e){}},700)};
$('dIn').addEventListener('input',()=>{renderDca();saveDca()});

/* ---------- What-if ---------- */
S.wi={};
function renderWhatIf(){
 const out=$('wOut');if(!out)return;
 const G=GT.filter(g=>S.items.some(i=>grp(i)===g[0]&&(+i.value||0)>0));
 const tot=k=>S.items.filter(i=>grp(i)===k).reduce((a,i)=>a+(+i.value||0),0);
 const debt=S.items.filter(i=>i.cat==='debt').reduce((a,i)=>a+(+i.value||0),0);
 const focus=document.activeElement?.closest?.('#wIn');
 if(!focus)$('wIn').innerHTML=G.map(g=>{const v=S.wi[g[0]]||0,fix=g[0]==='cash';return `<div class="wr" style="--c:${g[2]}"><span><b>${esc(g[3]||g[1])}</b> <span class="small">${fmt(tot(g[0]))}</span></span><b id="wv-${g[0]}" style="color:${v<0?'var(--red)':v>0?'var(--up)':'var(--mute)'}">${v>0?'+':''}${v}%</b><input type="range" min="-50" max="50" step="5" value="${v}" data-g="${g[0]}" aria-label="เปลี่ยนมูลค่า ${esc(g[1])}" ${fix?'':''}></div>`}).join('')||'<div class="small">ยังไม่มีทรัพย์สิน</div>';
 G.forEach(g=>{const e=$('wv-'+g[0]);if(e){const v=S.wi[g[0]]||0;e.textContent=(v>0?'+':'')+v+'%';e.style.color=v<0?'var(--red)':v>0?'var(--up)':'var(--mute)'}});
 const now=G.reduce((a,g)=>a+tot(g[0]),0),aft=G.reduce((a,g)=>a+tot(g[0])*(1+(S.wi[g[0]]||0)/100),0);
 const nw0=now-debt,nw1=aft-debt,d=nw1-nw0;
 const bar=(val)=>{const T=G.reduce((a,g)=>a+val(g),0)||1;return `<div class="wbar">${G.map(g=>`<i style="width:${val(g)/T*100}%;background:${g[2]}" title="${esc(g[1])} ${(val(g)/T*100).toFixed(1)}%"></i>`).join('')}</div>`};
 out.innerHTML=`<div class="small">มูลค่าสุทธิหลังเปลี่ยน</div><div class="rbig num">${fmt(nw1)}</div>
 <div class="rk"><span>ตอนนี้</span><b class="num">${fmt(nw0)}</b></div>
 <div class="rk"><span>เปลี่ยนไป</span><b class="num" style="color:${d<0?'var(--red)':d>0?'var(--up)':'var(--mute)'}">${d>=0?'+':'−'}${fmt(Math.abs(d))} (${nw0?(d>=0?'+':'−')+Math.abs(d/nw0*100).toFixed(1):'0'}%)</b></div>
 <div class="small" style="margin-top:10px">สัดส่วนตอนนี้</div>${bar(g=>tot(g[0]))}
 <div class="small">สัดส่วนหลังเปลี่ยน</div>${bar(g=>tot(g[0])*(1+(S.wi[g[0]]||0)/100))}
 <div class="dleg" style="flex-wrap:wrap">${G.map(g=>`<span><i style="background:${g[2]}"></i>${esc(g[3]||g[1])} ${((tot(g[0])*(1+(S.wi[g[0]]||0)/100))/(aft||1)*100).toFixed(1)}%</span>`).join('')}</div>`;
}
$('wIn').addEventListener('input',e=>{const t=e.target;if(t.dataset.g){S.wi[t.dataset.g]=+t.value;renderWhatIf()}});
$('wPre').addEventListener('click',e=>{const b=e.target.closest('button');if(!b)return;const p=+b.dataset.p;S.wi={};GT.forEach(g=>{if(g[0]!=='cash')S.wi[g[0]]=p});$('wIn').innerHTML='';renderWhatIf()});
$('wReset').onclick=()=>{S.wi={};$('wIn').innerHTML='';renderWhatIf()};

/* ---------- keep form buttons above the keyboard ---------- */
{
 document.querySelectorAll('.ov .sheet').forEach(f=>{const h=f.querySelector('h2');if(!h)return;const d=document.createElement('div');d.className='shd';h.replaceWith(d);d.append(h);const b=document.createElement('button');b.type='submit';b.className='pri sv';b.textContent='บันทึก';d.append(b)});
 const typing=t=>t&&t.closest?.('.sheet')&&(t.tagName==='TEXTAREA'||(t.tagName==='INPUT'&&!/checkbox|radio|range|month|date/.test(t.type)));
 const coarse=matchMedia('(pointer:coarse)').matches;
 const ensureVis=(el,smooth)=>{const sh=el.closest('.sheet');if(!sh)return;const hdr=sh.querySelector('.shd'),ft=sh.querySelector(':scope>.btns');
  const r=el.getBoundingClientRect(),sr=sh.getBoundingClientRect(),hh=(hdr?hdr.offsetHeight:0)+12,fh=(ft?ft.offsetHeight:0)+12;
  const y=r.top-sr.top,yb=r.bottom-sr.top;let d=0;if(y<hh)d=y-hh;else if(yb>sh.clientHeight-fh)d=Math.min(yb-(sh.clientHeight-fh),y-hh);
  if(Math.abs(d)>2)sh.scrollBy({top:d,behavior:smooth?'smooth':'auto'})};
 let kbT=[];
 const settle=()=>{const el=document.activeElement;if(!coarse||!typing(el))return;kbT.forEach(clearTimeout);kbT=[0,150,350,650].map(ms=>setTimeout(()=>{if(document.activeElement===el)ensureVis(el,false)},ms))};
 document.addEventListener('focusin',e=>{if(coarse&&typing(e.target)){const o=e.target.closest('.ov'),el=e.target;setTimeout(()=>{if(document.activeElement!==el||!o.classList.contains('on'))return;if(!o.classList.contains('kb')){o.classList.add('kb');requestAnimationFrame(settle)}else settle()},60)}});
 let downT=null;document.addEventListener('pointerdown',e=>{downT=e.target},true);
 document.addEventListener('click',e=>{if(e.target.classList?.contains('ov')&&downT!==e.target)e.stopImmediatePropagation()},true);
 document.addEventListener('focusout',e=>{if(typing(e.target)){const o=e.target.closest('.ov');setTimeout(()=>{if(!typing(document.activeElement)&&o.classList.contains('kb'))o.classList.remove('kb')},120)}});
 let lockY=null;const bs=document.body.style;
 const pageLock=()=>{const any=!!document.querySelector('.ov.on');
  if(any&&lockY==null){lockY=window.scrollY;bs.position='fixed';bs.top=-lockY+'px';bs.left='0';bs.right='0';bs.width='100%'}
  else if(!any&&lockY!=null){const y=lockY;lockY=null;bs.position=bs.top=bs.left=bs.right=bs.width='';window.scrollTo(0,y)}};
 const obs=new MutationObserver(ms=>{ms.forEach(m=>{if(!m.target.classList.contains('on')&&m.target.classList.contains('kb'))m.target.classList.remove('kb')});pageLock()});
 document.querySelectorAll('.ov').forEach(o=>obs.observe(o,{attributes:true,attributeFilter:['class']}));
 const vv=window.visualViewport;
 const fit=()=>{if(!vv)return;document.documentElement.style.setProperty('--vvh',vv.height+'px');document.querySelectorAll('.ov').forEach(o=>{o.style.top=vv.offsetTop+'px';o.style.height=vv.height+'px';o.style.bottom='auto'})};
 if(vv){vv.addEventListener('resize',()=>{fit();settle()});vv.addEventListener('scroll',fit);fit()}
 document.addEventListener('focusin',e=>{if(coarse)return;const f=e.target.closest?.('.sheet');if(f&&/INPUT|SELECT|TEXTAREA/.test(e.target.tagName))setTimeout(()=>ensureVis(e.target,true),30)});
}

/* ---------- views ---------- */
function show(t){
 if(!['items','goals','retire'].includes(t))t='overview';
 document.querySelectorAll('#bnav [data-t]').forEach(b=>b.setAttribute('aria-pressed',b.dataset.t===t));
 document.querySelectorAll('[data-v]').forEach(e=>e.hidden=e.dataset.v!==t);
 document.querySelectorAll('#tabs button').forEach(b=>b.setAttribute('aria-pressed',b.dataset.t===t));
 document.querySelector('.hero').classList.toggle('items',t!=='overview');
 if(t==='goals')renderGoals();if(t==='retire'){fillRet();renderRetire();fillDca();renderDca();renderWhatIf()}
}
$('bnav').onclick=e=>{const b=e.target.closest('[data-t]');if(b){const t=b.dataset.t;if(location.hash!=='#'+t)location.hash=t;else show(t);scrollTo(0,0)}};
$('bAdd').onclick=()=>openForm();
$('tabs').onclick=e=>{const b=e.target.closest('button');if(!b)return;const t=b.dataset.t;if(location.hash!=='#'+t)location.hash=t;else show(t);scrollTo(0,0)};
addEventListener('hashchange',()=>show(location.hash.slice(1)));
show(location.hash.slice(1));
$('topRows').onclick=e=>{const b=e.target.closest('[data-id]');if(b)openForm(S.items.find(x=>x.id===b.dataset.id))};

/* ---------- list events ---------- */
const colTog=k=>{S.col.has(k)?S.col.delete(k):S.col.add(k);try{prefSet('my-assets-col',JSON.stringify([...S.col]))}catch(e){}render()};
$('list').addEventListener('keydown',e=>{const h=e.target.closest('.gh');if(h&&(e.key==='Enter'||e.key===' ')){e.preventDefault();colTog(h.dataset.g)}});
$('list').onclick=e=>{if(e.target.closest('.pccy')){S.ccy=S.ccy==='thb'?'usd':'thb';try{prefSet('my-assets-ccy',S.ccy)}catch(er){}render();return}if(e.target.closest('.psort'))return;const h=e.target.closest('.gh');if(h)return colTog(h.dataset.g);const b=e.target.closest('.ln,.sr');if(b)openForm(S.items.find(x=>x.id===b.dataset.id))};
$('chips').onclick=e=>{const b=e.target.closest('button');if(b){S.f=b.dataset.f;render()}};
$('q').oninput=render;$('sort').onchange=render;
try{S.ov=localStorage.getItem('my-assets-ovccy')||'thb'}catch(e){S.ov='thb'}
async function applyFx(fx){
 if(!store||!(fx>0))return 0;fx=Math.round(fx*10000)/10000;
 try{await store.setFx(fx)}catch(e){}S.fx=fx;if($('fx'))$('fx').value=fx;let n=0;
 for(const it of S.items){let c=null;
  if(UCATS.includes(it.cat)&&it.cur==='USD'&&+it.units&&it.price!==''&&it.price!=null){c={...it,value:Math.round(thb(+it.price,it.units,'USD')*100)/100};if(it.costUsd!==''&&it.costUsd!=null)c.cost=Math.round(+it.costUsd*fx*100)/100}
  else if(it.cat==='cash'&&it.port==='us'&&it.cashU!==''&&it.cashU!=null)c={...it,value:Math.round(+it.cashU*fx*100)/100};
  if(c&&(c.value!==+it.value||c.cost!==it.cost)){c.updated=Date.now();try{await store.save(c);n++}catch(e){}}}
 render();return n}
$('fxN').onclick=e=>{if(!e.target.closest('#fxEdit'))return;if(S.locked){lockedMsg();return}
 $('xFx').value=+S.fx>0?S.fx:'';$('xMsg').textContent='';$('xOv').classList.add('on')};
$('xCancel').onclick=()=>$('xOv').classList.remove('on');
$('xOv').onclick=e=>{if(e.target.id==='xOv')$('xOv').classList.remove('on')};
$('xFetch').onclick=async()=>{const m=$('xMsg');m.textContent='กำลังดึง…';
 try{const mcp=await avMcp(true);if(!mcp)throw 0;
  const d=await avCall(mcp,'CURRENCY_EXCHANGE_RATE',{from_currency:'USD',to_currency:'THB',datatype:'json'});
  const r=+(+d['Realtime Currency Exchange Rate']?.['5. Exchange Rate']).toFixed(4);if(!(r>0))throw 0;$('xFx').value=r;m.textContent='ได้ค่าล่าสุดแล้ว กดบันทึกเพื่อใช้'}
 catch(er){m.textContent='ดึงไม่ได้ตอนนี้ — กรอกเองได้'}};
$('xForm').onsubmit=async e=>{e.preventDefault();const fx=+$('xFx').value;if(!(fx>0))return;$('xOv').classList.remove('on');
 const n=await applyFx(fx);toast('ใช้ 1 USD = '+fx.toFixed(2)+' บาท แล้ว · คำนวณใหม่ '+n+' รายการ')};
$('ovCcy').onclick=e=>{const b=e.target.closest('button');if(!b||b.getAttribute('aria-pressed')==='true')return;if(b.dataset.c==='usd'&&!(+S.fx>0)){toast('ยังไม่มีอัตราแลกเปลี่ยน — กด "อัปเดตราคา" ในหน้ารายการก่อน');return}
 S.ov=b.dataset.c;try{prefSet('my-assets-ovccy',S.ov)}catch(er){}render();
 document.querySelectorAll('#netV,#fxN,.net .split b,#invRows .r,#invPie text').forEach(el=>{el.classList.remove('ccyf');void el.offsetWidth;el.classList.add('ccyf')})};
{const TH=[['auto','อัตโนมัติ','<circle cx="12" cy="12" r="8.5"/><path d="M12 3.5a8.5 8.5 0 0 1 0 17z" fill="currentColor" stroke="none"/>'],['light','สว่าง','<circle cx="12" cy="12" r="4"/><path d="M12 2.5v2.5M12 19v2.5M2.5 12H5M19 12h2.5M5.3 5.3l1.8 1.8M16.9 16.9l1.8 1.8M5.3 18.7l1.8-1.8M16.9 7.1l1.8-1.8"/>'],['dark','มืด','<path d="M20 14.5A8.5 8.5 0 1 1 9.5 4a7 7 0 0 0 10.5 10.5z"/>']];
 let th='auto';try{th=localStorage.getItem('my-assets-theme')||'auto'}catch(e){}
 const thShow=()=>{const t=TH.find(x=>x[0]===th)||TH[0];$('thBtn').innerHTML=`<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" aria-hidden="true">${t[2]}</svg><span>${t[1]}</span>`;$('thBtn').setAttribute('aria-label','ธีม: '+t[1]+' (แตะเพื่อเปลี่ยน)');
  if(th==='auto')delete document.documentElement.dataset.theme;else document.documentElement.dataset.theme=th};
 thShow();applyTheme=v=>{th=['auto','light','dark'].includes(v)?v:'auto';thShow()};
 $('thBtn').onclick=()=>{th=TH[(TH.findIndex(x=>x[0]===th)+1)%TH.length][0];try{prefSet('my-assets-theme',th)}catch(e){}thShow();toast('ธีม: '+TH.find(x=>x[0]===th)[1]+(th==='auto'?' (ตามการตั้งค่าเครื่อง)':''))}}
$('list').addEventListener('change',e=>{const t=e.target.closest('.psort');if(!t)return;$('sort').value=t.value;render()});
try{S.ccy=localStorage.getItem('my-assets-ccy')||'usd'}catch(e){S.ccy='usd'}

/* ---------- price panel ---------- */
async function savePrices(dates={},extra=''){
 if(!store)return;
 const fx=+$('fx').value||0,fxCh=fx!==(+S.fx||0);
 if(fxCh)try{await store.setFx(fx)}catch(e){}
 S.fx=fx;
 const usdNoFx=S.items.some(i=>UCATS.includes(i.cat)&&+i.units&&i.cur==='USD')&&!fx;
 let n=0;
 for(const e of [...document.querySelectorAll('#ppRows input')]){
  const it=S.items.find(x=>x.id===e.dataset.id);if(!it)continue;
  const p=e.value===''?it.price:+e.value;
  const pa=dates[it.id]||(p!==it.price?today():it.priceAt||'');
  if(p===it.price&&pa===(it.priceAt||'')&&!(fxCh&&it.cur==='USD'))continue;
  if(it.cur==='USD'&&!fx){const c={...it,price:p,priceAt:pa,updated:Date.now()};try{await store.save(c);n++}catch(er){}continue}
  const c={...it,price:p,priceAt:pa,value:Math.round(thb(p,it.units,it.cur)*100)/100,updated:Date.now()};
  if(it.cur==='USD'&&it.costUsd!==''&&it.costUsd!=null)c.cost=Math.round(+it.costUsd*fx*100)/100;
  try{await store.save(c);n++}catch(er){}
 }
 if(fx>0)for(const it of S.items.filter(i=>i.cat==='cash'&&i.port==='us'&&i.cashU!==''&&i.cashU!=null)){
  const v=Math.round(+it.cashU*fx*100)/100;if(v===+it.value)continue;
  try{await store.save({...it,value:v,updated:Date.now()});n++}catch(er){}
 }
 $('ppMsg').textContent=extra+'อัปเดตแล้ว '+n+' รายการ'+(usdNoFx?' — ใส่อัตราแลกเปลี่ยนก่อน หุ้น USD จึงจะคำนวณเป็นบาทได้':'');
 render();
}
$('ppSave').onclick=()=>{if(S.locked)return lockedMsg();savePrices()};

/* ---------- fetch prices (Alpha Vantage connector) ---------- */
const AV='Alpha Vantage MCP Server';
const AVK='my-assets-avkey';
function avKey(){try{return localStorage.getItem(AVK)||''}catch(e){return''}}
function askAvKey(){const k=prompt('ใส่ API key ของ Alpha Vantage\n(สมัครฟรีที่ alphavantage.co/support/#api-key)\nเว้นว่างแล้วกดตกลง = ลบ key',avKey());if(k==null)return null;const v=k.trim();try{v?localStorage.setItem(AVK,v):localStorage.removeItem(AVK)}catch(e){}return v||null}
async function avMcp(ask){let k=avKey();if(!k&&ask)k=askAvKey();if(!k)return null;
 return{callTool:async(_,fn,input)=>{const q=new URLSearchParams({function:fn,...input,apikey:k});const r=await fetch('https://www.alphavantage.co/query?'+q.toString());return{payload:await r.json()}}}}
const sleep=ms=>new Promise(r=>setTimeout(r,ms));
async function avCall(mcp,tool,input){
 const r=await mcp.callTool(AV,tool,input);
 let d=r?.payload;
 if(typeof d==='string'){try{d=JSON.parse(d)}catch(e){}}
 if(!d||typeof d!=='object'){const t=(r?.content||[]).find(c=>c&&c.type==='text');if(t)try{d=JSON.parse(t.text)}catch(e){}}
 if(!d||typeof d!=='object')throw new Error('bad');
 if(d.error||d.Note||d.Information||d['Error Message'])throw new Error(d.error?.type||'limit');
 return d;
}
$('ppFetch').onclick=async()=>{
 if(S.locked)return lockedMsg();
 const btn=$('ppFetch'),msg=$('ppMsg');
 btn.disabled=true;msg.textContent='กำลังเชื่อมต่อ…';
 try{
  const mcp=await avMcp(true);
  if(!mcp){msg.textContent='ยังไม่ได้ใส่ API key ของ Alpha Vantage — กดปุ่มนี้อีกครั้งเพื่อใส่ (กรอกราคาเองได้ตามปกติ)';return}
  const ok=[],bad=[],dates={};
  try{
   msg.textContent='กำลังดึงค่าเงิน USD/THB…';
   const d=await avCall(mcp,'CURRENCY_EXCHANGE_RATE',{from_currency:'USD',to_currency:'THB',datatype:'json'});
   const rate=+d['Realtime Currency Exchange Rate']?.['5. Exchange Rate'];
   if(rate>0){$('fx').value=rate.toFixed(4);ok.push('USD/THB '+rate.toFixed(2))}else bad.push('ค่าเงิน');
  }catch(e){bad.push('ค่าเงิน')}
  const us=S.items.filter(i=>UCATS.includes(i.cat)&&+i.units&&i.cur==='USD'&&i.sym);
  for(const it of us){
   await sleep(1300);
   const sym=String(it.sym).trim().toUpperCase();
   msg.textContent='กำลังดึงราคา '+sym+'…';
   try{
    const d=await avCall(mcp,'TIME_SERIES_DAILY',{symbol:sym,datatype:'json',outputsize:'compact'});
    const ts=d['Time Series (Daily)']||{},k=Object.keys(ts).sort().pop(),c=k&&+ts[k]['4. close'];
    if(!(c>0))throw new Error('none');
    const inp=[...document.querySelectorAll('#ppRows input')].find(x=>x.dataset.id===it.id);
    if(inp)inp.value=c;dates[it.id]=k;ok.push(sym+' $'+c);
   }catch(e){bad.push(sym)}
  }
  await savePrices(dates,(ok.length?'ได้ราคา: '+ok.join(', ')+'. ':'')+(bad.length?'ดึงไม่ได้: '+bad.join(', ')+' (อาจเกินโควตาหรือไม่มีสัญลักษณ์นี้). ':''));
 }catch(e){msg.textContent='ดึงราคาไม่สำเร็จ ลองใหม่ภายหลัง หรือกรอกราคาเอง'}
 finally{btn.disabled=false}
};

/* ---------- monthly history ---------- */
const HTK='my-assets-histtab';let hMode='net';try{hMode=localStorage.getItem(HTK)||'net'}catch(e){}
const kf=v=>{const a=Math.abs(v),sg=v<0?'−':'';return a>=1e6?sg+(a/1e6).toFixed(a>=1e7?1:2).replace(/\.?0+$/,'')+'M':a>=1e3?sg+Math.round(a/1e3)+'k':sg+Math.round(a)};
const mShort=id=>{const[y,m]=String(id).split('-').map(Number);return new Date(y,m-1,1).toLocaleDateString('th-TH',{month:'short'})};
const mLab=id=>{const[y,m]=String(id).split('-').map(Number);return new Date(y,m-1,1).toLocaleDateString('th-TH',{month:'short',year:'2-digit'})};
const sgn=v=>(v>=0?'+':'−')+fmt(Math.abs(v));
function renderHist(){
 const H=[...S.snaps].sort((a,b)=>String(a.id).localeCompare(String(b.id))).slice(-12);
 const N=H.map(h=>+h.net||0),n=H.length;
 if(!n){$('hSum').innerHTML='';$('hTop').hidden=true;$('hAx').innerHTML='';$('hist').innerHTML='<div class="small">ยังไม่มียอดที่บันทึก</div>';return}
 const tot=N[n-1]-N[0];
 $('hSum').innerHTML=n<2?'':`<div>${n} เดือน<b class="${tot<0?'dn':'up'}">${sgn(tot)}</b></div><div>เฉลี่ย/เดือน<b>${sgn(tot/(n-1))}</b></div><div>ล่าสุด<b>${fmt(N[n-1])}</b></div>`;
 $('hTop').hidden=n<2;
 /* list */
 let mn=Math.min(...N),mx=Math.max(...N),lo,hi=mx;
 if(mn<=0)lo=Math.min(0,mn);else{const r=mx-mn;lo=r?Math.max(0,mn-r*0.35):mn*0.9;const st=Math.pow(10,Math.max(0,Math.floor(Math.log10(Math.max(1,mx-lo)))));lo=Math.max(0,Math.floor(lo/st)*st)}
 if(hi<=lo)hi=lo+1;
 $('hist').innerHTML=H.map((h,k)=>{const v=N[k],d=k?v-N[k-1]:null,w=Math.max(3,Math.min(100,(v-lo)/(hi-lo)*100));
  return`<button type="button" class="hr${k===n-1?' last':''}" data-id="${esc(h.id)}" aria-label="แก้ไขยอดเดือน ${esc(sMonth(h.id))}"><span>${esc(mLab(h.id))}</span><span class="hb"><i class="${v<0?'neg':''}" style="width:${w}%"></i></span><span class="hv"><b class="num">${fmt(v)}</b><span class="pill${d==null?' no':d<0?' dn':''}">${d==null?'–':(d<0?'▼ ':'▲ ')+kf(Math.abs(d))}</span></span></button>`}).join('');
 $('hAx').innerHTML=n<2?'<span style="grid-column:1/-1;margin-top:6px">กราฟและสรุปจะแสดงเมื่อบันทึกครบ 2 เดือน</span>':`<span></span><span><span>฿${kf(lo)}</span><span>฿${kf(hi)}</span></span><span></span>`;
 if(n<2)return;
 document.querySelectorAll('#hSeg button').forEach(b=>b.setAttribute('aria-pressed',b.dataset.m===hMode));
 drawHist(H,N);
}
function drawHist(H,N){
 const box=$('hChart'),W=Math.max(260,box.clientWidth||330),Hh=150,n=N.length;
 const bw=Math.max(8,Math.min(30,(W-60)/n*0.55)),pl=hMode==='net'?40:bw/2+6,pr=hMode==='net'?14:bw/2+6,pt=22,pb=20,x=i=>pl+(n===1?0:i*(W-pl-pr)/(n-1)),ih=Hh-pt-pb;
 const lab=H.map((h,i)=>`<text x="${x(i)}" y="${Hh-4}" text-anchor="middle">${esc(mShort(h.id))}</text>`).join('');
 const green='#3d9a5b',brown='var(--up)',red='var(--red)';let svg='',ft='';
 if(hMode==='net'){
  let mn=Math.min(...N),mx=Math.max(...N),r=mx-mn||Math.abs(mx)*0.1||1000;const lo=mn>=0?Math.max(0,mn-r*0.15):mn-r*0.15,hi=mx+r*0.15,y=v=>pt+(hi-v)/(hi-lo)*ih;
  const pts=N.map((v,i)=>x(i).toFixed(1)+','+y(v).toFixed(1)).join(' ');
  const rg=hi-lo,m10=Math.pow(10,Math.floor(Math.log10(rg/3))),st=[1,2,2.5,5,10].map(q=>q*m10).find(q=>rg/q<=4)||m10*10,tk=[];for(let v=Math.ceil(lo/st)*st;v<=hi;v+=st)tk.push(v);
  const g=tk.map(v=>{return`<line class="gl" x1="${pl}" x2="${W-pr}" y1="${y(v).toFixed(1)}" y2="${y(v).toFixed(1)}"/><text x="${pl-5}" y="${(y(v)+3.5).toFixed(1)}" text-anchor="end">${kf(v)}</text>`}).join('');
  svg=`${g}<polygon points="${pl},${Hh-pb} ${pts} ${x(n-1)},${Hh-pb}" fill="var(--brown)" opacity=".13"/><polyline points="${pts}" fill="none" stroke="var(--brown)" stroke-width="2.5" stroke-linejoin="round"/>${N.map((v,i)=>`<circle cx="${x(i).toFixed(1)}" cy="${y(v).toFixed(1)}" r="${i===n-1?4.5:2.8}" fill="var(--brown)"/>`).join('')}<text class="hl" x="${x(n-1)}" y="${(y(N[n-1])-9).toFixed(1)}" text-anchor="end">฿${kf(N[n-1])}</text>`;
  ft=`เส้นขึ้น = มูลค่าสุทธิเพิ่ม · จุดใหญ่ = เดือนล่าสุด<br>`+(lo>0?`แกนเริ่มที่ ฿${kf(lo)} เพื่อให้เห็นขึ้น-ลงชัด`:'แกนเริ่มที่ ฿0');
 }else if(hMode==='ad'){
  const A=H.map(h=>+h.assets||0),D=H.map(h=>+h.debts||0),mx=Math.max(1,...A,...D),k=ih/mx,b=Hh-pb;
  svg=H.map((h,i)=>{const ta=A[i]*k,td=Math.min(D[i],A[i]||D[i])*k,tot=Math.max(ta,td),gr=Math.max(0,tot-td),x0=(x(i)-bw/2).toFixed(1);
   return`<rect x="${x0}" y="${(b-gr).toFixed(1)}" width="${bw}" height="${gr.toFixed(1)}" rx="3" fill="${green}"/><rect x="${x0}" y="${(b-tot).toFixed(1)}" width="${bw}" height="${td.toFixed(1)}" rx="2" fill="${red}"/>`}).join('');
  const da=A[n-1]-A[0],dd=D[n-1]-D[0];
  ft=`<i style="background:${green}"></i>มูลค่าสุทธิ <i style="background:var(--red)"></i>หนี้สิน · ทั้งแท่ง = ทรัพย์สิน<br>ทรัพย์สิน${da>=0?'เพิ่ม':'ลดลง'} ${fmt(Math.abs(da))} · หนี้${dd<=0?'ลดลง':'เพิ่มขึ้น'} ${fmt(Math.abs(dd))}`;
 }else{
  const C=N.map((v,i)=>i?v-N[i-1]:null),mx=Math.max(1,...C.filter(c=>c!=null).map(Math.abs)),z=pt+ih/2,sc=(ih/2-4)/mx;
  svg=`<line x1="${pl}" x2="${W-pr}" y1="${z}" y2="${z}" stroke="var(--mute)" stroke-opacity=".5"/>`+C.map((c,i)=>{if(c==null)return'';const h=Math.max(1.5,Math.abs(c)*sc),up=c>=0,col=up?brown:red,yy=up?z-h:z;
   return`<rect x="${(x(i)-bw/2).toFixed(1)}" y="${yy.toFixed(1)}" width="${bw}" height="${h.toFixed(1)}" rx="3" fill="${col}"/><text x="${x(i).toFixed(1)}" y="${(up?yy-4:yy+h+11).toFixed(1)}" text-anchor="middle" style="fill:${col}">${up?'+':''}${kf(c)}</text>`}).join('');
  let bi=1;for(let i=2;i<n;i++)if(C[i]>C[bi])bi=i;const neg=C.map((c,i)=>c!=null&&c<0?i:-1).filter(i=>i>=0);
  ft=(C[bi]>0?`เพิ่มมากสุด ${esc(mLab(H[bi].id))} ${sgn(C[bi])}`:'ยังไม่มีเดือนที่ยอดเพิ่ม')+'<br>'+(neg.length?`ลดลง ${neg.length} เดือน (`+neg.slice(-2).map(i=>esc(mShort(H[i].id))+' '+sgn(C[i])).join(', ')+(neg.length>2?', …':'')+')':'ไม่มีเดือนที่ยอดลดลง');
 }
 box.innerHTML=`<svg viewBox="0 0 ${W} ${Hh}" role="img" aria-label="กราฟมูลค่าสุทธิรายเดือน">${svg}${lab}</svg>`;$('hFt').innerHTML=ft;
}
$('hSeg').onclick=e=>{const b=e.target.closest('button');if(!b)return;hMode=b.dataset.m;try{prefSet(HTK,hMode)}catch(er){}renderHist()};
{let lw=0;new ResizeObserver(()=>{const w=$('hChart').clientWidth;if(w&&w!==lw){lw=w;if(!$('hTop').hidden)renderHist()}}).observe($('hChart'))}

/* ---------- snapshot + backup ---------- */
let sEdit=null;
const sMonth=id=>{const[y,m]=String(id).split('-').map(Number);return new Date(y,m-1,1).toLocaleDateString('th-TH',{month:'long',year:'numeric'})};
const sCalc=()=>{$('sNet').textContent=fmt((+$('sA').value||0)-(+$('sD').value||0))};
$('hist').onclick=e=>{const b=e.target.closest('.hr');if(!b)return;if(S.locked){lockedMsg();return}
 const h=S.snaps.find(x=>String(x.id)===b.dataset.id);if(!h)return;sEdit=h;
 $('sML').hidden=true;$('sM').required=false;$('sDel').style.visibility='visible';$('sTitle').textContent='แก้ไขยอด '+sMonth(h.id);$('sAt').textContent=h.at?'บันทึกเมื่อ '+thDate(h.at):'';
 $('sA').value=Math.round((+h.assets||0)*100)/100;$('sD').value=Math.round((+h.debts||0)*100)/100;sCalc();$('sOv').classList.add('on')};
['sA','sD'].forEach(i=>$(i).addEventListener('input',sCalc));$('sM').addEventListener('input',()=>$('sErr').textContent='');
$('sCancel').onclick=()=>$('sOv').classList.remove('on');
$('sOv').onclick=e=>{if(e.target.id==='sOv')$('sOv').classList.remove('on')};
$('backBtn').onclick=()=>{if(S.locked){lockedMsg();return}
 sEdit=null;const d=new Date();d.setDate(1);d.setMonth(d.getMonth()-1);const ym=x=>x.getFullYear()+'-'+String(x.getMonth()+1).padStart(2,'0');
 let m=ym(d);for(let k=0;k<24&&S.snaps.some(x=>String(x.id)===m);k++){d.setMonth(d.getMonth()-1);m=ym(d)}
 $('sTitle').textContent='เพิ่มยอดย้อนหลัง';$('sAt').textContent='ใส่ยอดรวม ณ สิ้นเดือนนั้น (ดูจากสลิปหรือใบแจ้งยอดได้)';
 $('sML').hidden=false;$('sErr').textContent='';$('sM').required=true;$('sM').max=ym(new Date());$('sM').value=m;$('sA').value='';$('sD').value='0';sCalc();$('sDel').style.visibility='hidden';$('sOv').classList.add('on')};
$('sForm').onsubmit=async e=>{e.preventDefault();if(!store)return;
 if(!sEdit){const m=$('sM').value,a=+$('sA').value||0,d=+$('sD').value||0;if(!/^\d{4}-\d{2}$/.test(m))return;
  if(m>$('sM').max){$('sErr').textContent='เลือกเดือนในอนาคตไม่ได้';return}
  if(S.snaps.some(x=>String(x.id)===m)){$('sErr').textContent=sMonth(m)+' มียอดอยู่แล้ว เลือกเดือนอื่น หรือแตะที่แถวของเดือนนั้นเพื่อแก้ไข';return}
  $('sOv').classList.remove('on');const sv={id:m,assets:a,debts:d,net:a-d,at:m+'-'+String(new Date(+m.slice(0,4),+m.slice(5),0).getDate()).padStart(2,'0'),manual:true};
  try{await store.snap(sv);toast('เพิ่มยอด '+sMonth(m)+' แล้ว',()=>store.delSnap(m))}catch(er){toast('บันทึกไม่สำเร็จ')}return}
 const a=+$('sA').value||0,d=+$('sD').value||0,old=sEdit;$('sOv').classList.remove('on');
 try{await store.snap({...old,assets:a,debts:d,net:a-d});toast('แก้ยอด '+sMonth(old.id)+' แล้ว',()=>store.snap(old))}catch(er){toast('บันทึกไม่สำเร็จ')}};
$('sDel').onclick=async()=>{const h=sEdit;if(!h||!store)return;$('sOv').classList.remove('on');
 try{await store.delSnap(h.id);toast('ลบยอด '+sMonth(h.id)+' แล้ว',()=>store.snap(h))}catch(e){toast('ลบไม่สำเร็จ')}};
$('snapBtn').onclick=async()=>{
 if(!store)return;const T=totals(),d=today();
 try{await store.snap({id:d.slice(0,7),assets:T.a,debts:T.d,net:T.a-T.d,at:d});toast('บันทึกยอดเดือนนี้แล้ว')}catch(e){toast('บันทึกไม่สำเร็จ')}
};
async function copy(txt,msg){
 $('bk').value=txt;
 try{await navigator.clipboard.writeText(txt);$('bkMsg').textContent=msg}catch(e){$('bk').select();$('bkMsg').textContent='คัดลอกอัตโนมัติไม่ได้ — ข้อมูลอยู่ในกล่องด้านบนแล้ว กดค้างเพื่อคัดลอก'}
}
$('expBtn').onclick=()=>copy(JSON.stringify({app:'my-assets',v:4,fx:S.fx,tgt:S.tgt,goals:S.goals,ret:S.ret,items:S.items,snaps:S.snaps}),'คัดลอกข้อมูลสำรองแล้ว — วางเก็บไว้ในโน้ตหรืออีเมลของคุณ');
$('csvBtn').onclick=()=>{
 const q=v=>'"'+String(v??'').replace(/"/g,'""')+'"';
 const rows=[['ชื่อ','หมวด','สัญลักษณ์','จำนวนหน่วย','ราคาต่อหน่วย','สกุลเงิน','มูลค่าปัจจุบัน','ราคาซื้อ','วันที่ได้มา','ครบกำหนด','เก็บที่','หมายเหตุ']].concat(S.items.map(i=>[i.name,(CM[i.cat]||CM.other)[1],i.sym,i.units,i.price,i.cur,i.value,i.cost,i.date,i.warranty,i.place,i.note]));
 copy(rows.map(r=>r.map(q).join(',')).join('\n'),'คัดลอก CSV แล้ว — วางลง Excel ได้เลย');
};
$('impBtn').onclick=async()=>{
 if(S.locked)return lockedMsg();
 if(!store)return;let d;
 try{d=JSON.parse($('bk').value)}catch(e){$('bkMsg').textContent='ข้อมูลไม่ถูกต้อง — ต้องเป็นข้อมูลที่คัดลอกจากปุ่ม “คัดลอกข้อมูลสำรอง”';return}
 if(+d?.fx)try{await store.setFx(+d.fx)}catch(e){}
 if(d?.tgt&&typeof d.tgt==='object'){const t={};for(const k in d.tgt)if(GM[k]&&+d.tgt[k]>=0)t[k]=+d.tgt[k];try{await store.setTgt(t)}catch(e){}}
 const its=Array.isArray(d?.items)?d.items:[],sn=Array.isArray(d?.snaps)?d.snaps:[];
 let n=0;
 for(const it of its){if(!it||typeof it!=='object')continue;const c={...it,id:String(it.id||uid()),name:String(it.name||''),tgtT:String(it.tgtT||''),tgt:it.tgt===''||it.tgt==null?'':+it.tgt||0,priceAt:String(it.priceAt||''),cat:CM[it.cat]?it.cat:'other',value:+it.value||0,cost:it.cost===''||it.cost==null?'':+it.cost||0,date:String(it.date||''),warranty:String(it.warranty||''),place:String(it.place||''),note:String(it.note||''),sym:String(it.sym||''),cur:it.cur==='USD'?'USD':'THB',units:it.units===''||it.units==null?'':+it.units||0,price:it.price===''||it.price==null?'':+it.price||0,costUsd:it.costUsd===''||it.costUsd==null?'':+it.costUsd||0,port:['us','th','emer'].includes(it.port)?it.port:'',cashU:it.cashU===''||it.cashU==null?'':+it.cashU||0,pvdE:it.pvdE===''||it.pvdE==null?'':+it.pvdE||0,pvdR:it.pvdR===''||it.pvdR==null?'':+it.pvdR||0,updated:Date.now()};try{await store.save(c);n++}catch(e){}}
 for(const s of sn){if(s&&/^\d{4}-\d{2}$/.test(s.id))try{await store.snap({id:s.id,assets:+s.assets||0,debts:+s.debts||0,net:+s.net||0,at:String(s.at||'')})}catch(e){}}
 let gN=0;for(const g of (Array.isArray(d?.goals)?d.goals:[])){if(g&&typeof g==='object'&&g.id)try{await store.saveGoal({...g,id:String(g.id)});gN++}catch(e){}}
 if(d?.ret&&typeof d.ret==='object'&&Object.keys(d.ret).length)try{await store.setRet(d.ret);fillRet();renderRetire()}catch(e){}
 render();
 $('bkMsg').textContent='นำเข้าแล้ว '+n+' รายการ'+(gN?' · เป้าหมาย '+gN+' รายการ':'')+' (รายการเดิมที่ id ตรงกันจะถูกแทนที่)';
};

$('dlBtn').onclick=async()=>{
 const txt=JSON.stringify({app:'my-assets',v:4,fx:S.fx,tgt:S.tgt,goals:S.goals,ret:S.ret,items:S.items,snaps:S.snaps});
 const name='my-assets-backup-'+today()+'.json',blob=new Blob([txt],{type:'application/json'});
 try{const f=new File([blob],name,{type:'application/json'});if(navigator.canShare?.({files:[f]})){await navigator.share({files:[f],title:name});$('bkMsg').textContent='ส่งไฟล์สำรองแล้ว — เก็บไว้ในแอปไฟล์ / iCloud ได้';return}}catch(e){if(e?.name==='AbortError')return}
 const a=document.createElement('a');a.href=URL.createObjectURL(blob);a.download=name;document.body.appendChild(a);a.click();setTimeout(()=>{URL.revokeObjectURL(a.href);a.remove()},1500);
 $('bkMsg').textContent='บันทึกไฟล์ '+name+' แล้ว';
};
$('ulBtn').onclick=()=>{if(S.locked)return lockedMsg();$('ulFile').value='';$('ulFile').click()};
$('ulFile').onchange=async()=>{const f=$('ulFile').files?.[0];if(!f)return;try{$('bk').value=await f.text();$('impBtn').click()}catch(e){$('bkMsg').textContent='อ่านไฟล์ไม่ได้'}};
$('keyBtn').onclick=()=>{const v=askAvKey();$('bkMsg').textContent=v?'บันทึก API key แล้ว — กด "ดึงราคาหุ้น US + ค่าเงินล่าสุด" ได้เลย':(avKey()?'':'ยังไม่มี API key')};
if('serviceWorker' in navigator&&(location.protocol==='https:'||location.hostname==='localhost'))navigator.serviceWorker.register('sw.js').catch(()=>{});
/* ---------- keep an open form across reloads ---------- */
const h=window.claude?.hot;
h?.snapshot(()=>({open:$('ov').classList.contains('on'),edit:S.edit,f:S.f,vals:F.map(f=>$('f'+f).value)}));
const boot=d=>{if(d?.f)S.f=d.f;if(d?.open){openForm(null);S.edit=d.edit||null;if(d.edit){$('fTitle').textContent='แก้ไขรายการ';$('fDel').style.visibility='visible'}(d.vals||[]).forEach((v,i)=>$('f'+F[i]).value=v)}};
h?.ready?h.ready(boot):boot(h?.data??{});

render();init();
}
</script>
</body>
</html>
