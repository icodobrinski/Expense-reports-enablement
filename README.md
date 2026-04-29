<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Payhawk — Aggregated Expense Report Export</title>
<style>
*{margin:0;padding:0;box-sizing:border-box}
body{font-family:'Segoe UI',system-ui,-apple-system,sans-serif;background:#0f0f1a;color:#fff;overflow:hidden;height:100vh;width:100vw}

/* --- Slides --- */
.slide{position:absolute;top:0;left:0;width:100%;height:100%;display:flex;flex-direction:column;justify-content:center;align-items:center;padding:48px 80px;opacity:0;pointer-events:none;transition:opacity 0.5s ease}
.slide.active{opacity:1;pointer-events:auto}

/* --- Fade-in children --- */
.fi{opacity:0;transform:translateY(18px);transition:opacity 0.45s ease,transform 0.45s ease}
.slide.active .fi.show{opacity:1;transform:translateY(0)}

/* --- Fixed chrome --- */
.slide-number{position:fixed;bottom:30px;left:50%;transform:translateX(-50%);font-size:13px;color:rgba(255,255,255,0.3);letter-spacing:4px;z-index:100}
.controls{position:fixed;bottom:25px;right:40px;display:flex;gap:12px;z-index:100}
.controls button{background:rgba(255,255,255,0.08);border:1px solid rgba(255,255,255,0.12);color:#fff;padding:8px 18px;border-radius:8px;cursor:pointer;font-size:13px;transition:background 0.2s;font-family:inherit}
.controls button:hover{background:rgba(255,255,255,0.15)}
.controls button.auto-active{background:rgba(67,97,238,0.4);border-color:rgba(67,97,238,0.6)}
.progress-bar{position:fixed;top:0;left:0;height:3px;background:linear-gradient(90deg,#4361ee,#4cc9f0);transition:width 0.4s ease;z-index:100}
.grid-bg{position:fixed;top:0;left:0;width:100%;height:100%;opacity:0.03;background-image:linear-gradient(rgba(255,255,255,0.5) 1px,transparent 1px),linear-gradient(90deg,rgba(255,255,255,0.5) 1px,transparent 1px);background-size:80px 80px;pointer-events:none;z-index:0}

/* --- Typography --- */
h1{font-size:48px;font-weight:600;margin-bottom:16px;line-height:1.2}
h2{font-size:36px;font-weight:600;margin-bottom:20px;line-height:1.2}
h3{font-size:24px;font-weight:500;margin-bottom:16px;color:rgba(255,255,255,0.7)}
p{font-size:20px;line-height:1.7;color:rgba(255,255,255,0.8);max-width:900px;text-align:center}
.subtitle{font-size:22px;color:rgba(255,255,255,0.5);margin-top:12px;letter-spacing:2px}
.section-label{font-size:12px;letter-spacing:4px;color:rgba(255,255,255,0.3);margin-bottom:16px;text-transform:uppercase}

/* --- Tags / pills --- */
.tag{display:inline-block;padding:6px 16px;border-radius:20px;font-size:14px;font-weight:500;margin:4px;letter-spacing:1px}
.tag-cs{background:rgba(76,201,240,0.2);color:#4cc9f0;border:1px solid rgba(76,201,240,0.3)}
.tag-se{background:rgba(114,9,183,0.2);color:#c77dff;border:1px solid rgba(114,9,183,0.3)}
.tag-sales{background:rgba(6,214,160,0.2);color:#06d6a0;border:1px solid rgba(6,214,160,0.3)}
.pill{display:inline-block;padding:6px 14px;border-radius:20px;font-size:13px;margin:4px}
.pill-eur{background:rgba(67,97,238,0.2);color:#4361ee}
.pill-gbp{background:rgba(76,201,240,0.2);color:#4cc9f0}
.pill-usd{background:rgba(114,9,183,0.2);color:#c77dff}

/* --- Colors --- */
.accent-blue{color:#4361ee}.accent-cyan{color:#4cc9f0}.accent-green{color:#06d6a0}

/* --- Cards --- */
.card{background:rgba(255,255,255,0.04);border:1px solid rgba(255,255,255,0.08);border-radius:12px;padding:28px 32px;margin-bottom:16px;text-align:left}
.card h4{font-size:18px;font-weight:600;margin-bottom:8px}
.card p{font-size:16px;color:rgba(255,255,255,0.65);text-align:left;line-height:1.6}

/* --- Flow / expense cards --- */
.flow-row{display:flex;align-items:center;gap:20px;margin:20px 0;flex-wrap:wrap;justify-content:center}
.flow-arrow{font-size:28px;color:rgba(255,255,255,0.25)}
.expense-card{background:rgba(67,97,238,0.15);border:1px solid rgba(67,97,238,0.25);border-radius:8px;padding:12px 20px;margin:6px;display:inline-block;font-size:14px}
.vendor-bill{background:rgba(255,255,255,0.03);border:1px solid rgba(67,97,238,0.3);border-radius:14px;padding:24px;width:100%;max-width:500px}
.vendor-bill .header{background:rgba(67,97,238,0.3);border-radius:8px;padding:10px 16px;margin-bottom:16px;font-weight:600;font-size:15px;text-align:center}
.vendor-bill .line{display:flex;justify-content:space-between;padding:8px 12px;border-radius:6px;margin:4px 0;font-size:14px}
.vendor-bill .line:nth-child(odd){background:rgba(255,255,255,0.03)}
.vendor-bill .total{border-top:1px solid rgba(255,255,255,0.1);margin-top:12px;padding-top:12px;text-align:right;font-size:13px;color:rgba(255,255,255,0.5)}

/* --- Setup steps --- */
.step-item{display:flex;align-items:flex-start;gap:16px;margin:12px 0;text-align:left}
.step-num{background:rgba(67,97,238,0.3);border-radius:50%;width:32px;height:32px;display:flex;align-items:center;justify-content:center;font-size:14px;font-weight:600;flex-shrink:0}
.step-text{font-size:17px;color:rgba(255,255,255,0.8);line-height:1.5;padding-top:4px}

/* --- Role cards --- */
.role-card{background:rgba(255,255,255,0.03);border-radius:14px;padding:28px;border:1px solid rgba(255,255,255,0.08);flex:1;min-width:240px;text-align:left}
.role-card h4{font-size:18px;margin-bottom:12px}
.role-card p{font-size:15px;color:rgba(255,255,255,0.65);line-height:1.6;text-align:left}

/* ======== INTERACTIVE DEEP DIVE (embedded in slide) ======== */
.dd-wrap{width:100%;max-width:720px;display:flex;flex-direction:column;align-items:center}
.dd-nav{display:flex;gap:6px;margin-bottom:18px;flex-wrap:wrap;justify-content:center}
.dd-btn{padding:7px 14px;border-radius:16px;border:1px solid rgba(255,255,255,0.08);background:rgba(255,255,255,0.04);color:rgba(255,255,255,0.45);font-size:12px;cursor:pointer;transition:all 0.25s;font-family:inherit}
.dd-btn:hover{border-color:rgba(255,255,255,0.2);color:#fff}
.dd-btn.active{background:rgba(67,97,238,0.25);border-color:rgba(67,97,238,0.5);color:#fff}
.dd-btn.done{background:rgba(6,214,160,0.15);border-color:rgba(6,214,160,0.3);color:#06d6a0}
.dd-scene{width:100%;min-height:380px}
.dd-panel{display:none;animation:ddFade 0.4s ease}
.dd-panel.active{display:block}
@keyframes ddFade{from{opacity:0;transform:translateY(10px)}to{opacity:1;transform:translateY(0)}}
.dd-foot{display:flex;justify-content:space-between;width:100%;margin-top:16px}
.dd-foot button{padding:7px 18px;border-radius:8px;border:1px solid rgba(255,255,255,0.08);background:rgba(255,255,255,0.04);color:#fff;font-size:13px;cursor:pointer;font-family:inherit;transition:all 0.2s}
.dd-foot button:hover{background:rgba(255,255,255,0.1)}
.dd-foot button:disabled{opacity:0.25;cursor:default}
.dd-foot button.dd-primary{background:rgba(67,97,238,0.3);border-color:rgba(67,97,238,0.5)}
.narration{font-size:14px;color:rgba(255,255,255,0.45);line-height:1.7;margin-bottom:18px;padding:12px 16px;border-left:2px solid rgba(67,97,238,0.4);background:rgba(67,97,238,0.05);border-radius:0 8px 8px 0;text-align:left}
.er-card{background:rgba(255,255,255,0.04);border:1px solid rgba(255,255,255,0.08);border-radius:14px;padding:18px;margin-bottom:14px;width:100%}
.er-header{font-size:13px;font-weight:600;letter-spacing:1px;color:rgba(255,255,255,0.45);margin-bottom:12px;text-transform:uppercase}
.er-line{display:flex;justify-content:space-between;align-items:center;padding:9px 14px;border-radius:8px;margin:4px 0;font-size:14px}
.er-line.eur-bg{background:rgba(67,97,238,0.1)}
.er-line.gbp-bg{background:rgba(76,201,240,0.1)}
.er-line.usd-bg{background:rgba(199,125,255,0.1)}
.currency{font-weight:600;font-size:12px;padding:3px 10px;border-radius:12px;display:inline-block}
.cur-eur{background:rgba(67,97,238,0.2);color:#4361ee}
.cur-gbp{background:rgba(76,201,240,0.2);color:#4cc9f0}
.cur-usd{background:rgba(199,125,255,0.2);color:#c77dff}
.je-block{background:rgba(255,255,255,0.04);border:1px solid rgba(255,255,255,0.08);border-radius:14px;padding:16px 18px;margin-bottom:10px;width:100%;text-align:left}
.je-title{font-size:14px;font-weight:600;margin-bottom:10px;display:flex;align-items:center;gap:8px}
.je-badge{font-size:11px;padding:3px 10px;border-radius:12px;font-weight:500}
.je-row{display:flex;font-size:14px;padding:5px 0;border-bottom:1px solid rgba(255,255,255,0.04)}
.je-row:last-child{border:none}
.je-acct{flex:2;color:rgba(255,255,255,0.85)}
.je-dr,.je-cr{flex:1;text-align:right;font-weight:500}
.je-dr{color:#06d6a0}.je-cr{color:#f72585}
.je-head{font-size:11px;color:rgba(255,255,255,0.45);font-weight:600;letter-spacing:1px;text-transform:uppercase;padding-bottom:6px;border-bottom:1px solid rgba(255,255,255,0.06);margin-bottom:4px}
.arrow-down{text-align:center;font-size:20px;color:rgba(255,255,255,0.15);margin:6px 0}
.clearing-box{background:rgba(6,214,160,0.08);border:2px dashed rgba(6,214,160,0.25);border-radius:14px;padding:14px;text-align:center;width:100%;margin-top:10px}
.clearing-box .lbl{font-size:11px;color:rgba(255,255,255,0.4);letter-spacing:2px;margin-bottom:4px}
.clearing-box .bal{font-size:24px;font-weight:600;color:#06d6a0}
.clearing-box.glow{border-color:rgba(6,214,160,0.5);box-shadow:0 0 20px rgba(6,214,160,0.08)}
.info-bar{font-size:13px;color:rgba(255,255,255,0.45);padding:10px 14px;background:rgba(255,255,255,0.03);border-radius:10px;width:100%;text-align:left;line-height:1.6;margin-top:8px}
.summary-grid{display:grid;grid-template-columns:1fr 1fr;gap:10px;width:100%}
.summary-cell{background:rgba(255,255,255,0.04);border:1px solid rgba(255,255,255,0.08);border-radius:12px;padding:14px;text-align:center}
.summary-cell .lbl{font-size:11px;color:rgba(255,255,255,0.4);letter-spacing:1px;margin-bottom:4px}
.summary-cell .val{font-size:17px;font-weight:600}
.ledger-row{display:flex;gap:10px;width:100%;margin-top:10px}
.ledger{flex:1;background:rgba(255,255,255,0.04);border:1px solid rgba(255,255,255,0.08);border-radius:12px;padding:12px;text-align:center}
.ledger .lbl{font-size:11px;color:rgba(255,255,255,0.4);letter-spacing:1px;margin-bottom:4px}
.ledger .val{font-size:18px;font-weight:600}
.insight-box{padding:12px 16px;background:rgba(6,214,160,0.06);border:1px solid rgba(6,214,160,0.15);border-radius:10px;font-size:13px;color:rgba(255,255,255,0.5);line-height:1.6;width:100%;text-align:left;margin-top:10px}
</style>
</head>
<body>
<div class="grid-bg"></div>
<div class="progress-bar" id="progressBar"></div>

<!-- ===================== SLIDES ===================== -->

<!-- S0: Title -->
<div class="slide active" id="s0">
  <div class="fi"><h3 style="color:rgba(255,255,255,0.4);letter-spacing:4px;font-size:14px;margin-bottom:24px">PAYHAWK FEATURE DEEP DIVE</h3></div>
  <h1 class="fi">Aggregated Expense<br>Report Export</h1>
  <p class="subtitle fi">NetSuite &middot; MS Dynamics F&amp;O</p>
  <div style="margin-top:32px" class="fi"><span class="tag tag-cs">Customer Success</span><span class="tag tag-se">Solution Engineers</span><span class="tag tag-sales">Sales</span></div>
</div>

<!-- S1: Why -->
<div class="slide" id="s1">
  <h2 class="fi">Why expense reports matter</h2>
  <div style="display:flex;gap:60px;width:100%;max-width:1100px" class="fi">
    <div class="card"><h4>Cleaner reporting</h4><p>One consolidated record per trip or employee batch instead of dozens of scattered transactions in the ERP.</p></div>
    <div class="card"><h4>Faster approvals</h4><p>Managers sign off once on one report — not five or ten individual items. Less friction, faster reimbursement.</p></div>
  </div>
  <p class="fi" style="margin-top:24px;font-size:18px;color:rgba(255,255,255,0.5)">For growing companies, this is how you scale spend management without scaling headcount.</p>
</div>

<!-- S2: Problem -->
<div class="slide" id="s2">
  <h2 class="fi">The problem <span style="color:rgba(255,255,255,0.3)">until now</span></h2>
  <div class="flow-row fi">
    <div><div class="expense-card">Flight $842</div><div class="expense-card">Hotel £456</div><div class="expense-card">Meals €128</div><div class="expense-card">Taxi $63</div><div class="expense-card">Conf €350</div></div>
    <div class="flow-arrow">→</div>
    <div style="text-align:center">
      <div style="font-size:14px;color:rgba(255,255,255,0.4);margin-bottom:8px;letter-spacing:2px">IN THE ERP</div>
      <div style="padding:14px 22px;border-radius:10px;font-size:15px;font-weight:500;background:rgba(247,37,133,0.15);border:1px solid rgba(247,37,133,0.3);margin:4px">Transaction 1</div>
      <div style="padding:14px 22px;border-radius:10px;font-size:15px;font-weight:500;background:rgba(247,37,133,0.15);border:1px solid rgba(247,37,133,0.3);margin:4px">Transaction 2</div>
      <div style="padding:14px 22px;border-radius:10px;font-size:15px;font-weight:500;background:rgba(247,37,133,0.15);border:1px solid rgba(247,37,133,0.3);margin:4px">Transaction 3</div>
      <div style="padding:14px 22px;border-radius:10px;font-size:15px;font-weight:500;background:rgba(247,37,133,0.15);border:1px solid rgba(247,37,133,0.3);margin:4px">Transaction 4</div>
      <div style="padding:14px 22px;border-radius:10px;font-size:15px;font-weight:500;background:rgba(247,37,133,0.15);border:1px solid rgba(247,37,133,0.3);margin:4px">Transaction 5</div>
    </div>
  </div>
  <p class="fi" style="margin-top:20px;font-size:18px">Each expense exported individually. <span style="color:#f72585">Grouping lost at export.</span></p>
</div>

<!-- S3: Solution -->
<div class="slide" id="s3">
  <h2 class="fi">The solution <span class="accent-green">now</span></h2>
  <div class="flow-row fi">
    <div><div class="expense-card">Flight $842</div><div class="expense-card">Hotel £456</div><div class="expense-card">Meals €128</div><div class="expense-card">Taxi $63</div><div class="expense-card">Conf €350</div></div>
    <div class="flow-arrow">→</div>
    <div class="vendor-bill">
      <div class="header">Expense Report in Payhawk</div>
      <div class="line"><span>Line 1 — Flight</span><span>$842.00</span></div>
      <div class="line"><span>Line 2 — Hotel</span><span>£456.30</span></div>
      <div class="line"><span>Line 3 — Meals</span><span>€127.50</span></div>
      <div class="line"><span>Line 4 — Taxi</span><span>$63.00</span></div>
      <div class="line"><span>Line 5 — Conference</span><span>€350.00</span></div>
      <div class="total">1 record &middot; 5 line items</div>
    </div>
  </div>
  <p class="fi" style="margin-top:16px;font-size:18px;color:#06d6a0">One transaction. Every expense as a line item. Structure preserved.</p>
</div>

<!-- S4: Record Types -->
<div class="slide" id="s4">
  <h2 class="fi">Three export options</h2>
  <p class="fi" style="margin-bottom:32px;font-size:16px;color:rgba(255,255,255,0.4)">For both <u>NetSuite</u> and <u>MS Dynamics F&amp;O</u></p>
  <div style="display:flex;gap:20px;max-width:1000px;width:100%;flex-wrap:wrap;justify-content:center" class="fi">
    <div class="card" style="flex:1;min-width:260px;border-left:3px solid #4361ee"><h4 class="accent-blue">Aggregated Vendor Bill</h4><p>Routes through AP workflows. Each expense = a line item on the bill.</p></div>
    <div class="card" style="flex:1;min-width:260px;border-left:3px solid #4cc9f0"><h4 class="accent-cyan">Aggregated Expense Report</h4><p>Maps to the ERP's native expense report object. End-to-end structure match.</p></div>
    <div class="card" style="flex:1;min-width:260px;border-left:3px solid #7209b7"><h4 style="color:#c77dff">Aggregated Journal Entry</h4><p>Direct ledger posting for teams that prefer journal-based workflows.</p></div>
  </div>
  <p class="fi" style="margin-top:24px;font-size:16px;color:rgba(255,255,255,0.4)">Standalone expenses outside reports continue exporting as before — nothing changes.</p>
</div>

<!-- S5: Currency -->
<div class="slide" id="s5">
  <h2 class="fi">Automatic currency conversion</h2>
  <div style="display:flex;gap:40px;margin-top:24px;flex-wrap:wrap;justify-content:center;max-width:900px" class="fi">
    <div class="card" style="flex:1;min-width:320px;border-top:3px solid #4361ee"><h4 style="margin-bottom:12px"><u>NetSuite</u></h4><p style="font-size:18px">Auto-converts to the employee's <strong style="color:#4cc9f0">reimbursement currency</strong></p></div>
    <div class="card" style="flex:1;min-width:320px;border-top:3px solid #4cc9f0"><h4 style="margin-bottom:12px"><u>MS Dynamics F&amp;O</u></h4><p style="font-size:18px">Auto-converts to the <strong style="color:#4cc9f0">base currency</strong> of the connected subsidiary</p></div>
  </div>
  <p class="fi" style="margin-top:32px;font-size:18px;color:rgba(255,255,255,0.5)">No manual conversion. No spreadsheet gymnastics. The integration handles it.</p>
</div>

<!-- S6: Setup -->
<div class="slide" id="s6">
  <h2 class="fi">Setup — 5 minutes</h2>
  <div style="max-width:600px;width:100%;margin-top:16px" class="fi">
    <div class="step-item"><div class="step-num">1</div><div class="step-text">Settings → Integrations → select your integration</div></div>
    <div class="step-item"><div class="step-num">2</div><div class="step-text">Click <strong>Edit configuration</strong></div></div>
    <div class="step-item"><div class="step-num">3</div><div class="step-text">Under Expense Report export: choose <strong>Aggregated</strong> + record type</div></div>
    <div class="step-item"><div class="step-num">4</div><div class="step-text">Select a <strong>clearing GL account</strong></div></div>
    <div class="step-item"><div class="step-num">5</div><div class="step-text">Save changes — takes effect immediately</div></div>
  </div>
</div>

<!-- S7: INTERACTIVE DEEP DIVE -->
<div class="slide" id="s7">
  <div class="section-label fi">REAL-LIFE EXAMPLE — INTERACTIVE WALKTHROUGH</div>
  <h2 class="fi" style="font-size:28px;margin-bottom:14px">Multi-currency clearing account flow</h2>
  <div class="dd-wrap fi" id="deepDive">
    <div class="dd-nav" id="ddNav"></div>
    <div class="dd-scene" id="ddScene"></div>
    <div class="dd-foot">
      <button id="ddPrev" onclick="ddGo(ddCur-1)">← Previous</button>
      <button id="ddNext" class="dd-primary" onclick="ddGo(ddCur+1)">Next →</button>
    </div>
  </div>
</div>

<!-- S8: Role Takeaways -->
<div class="slide" id="s8">
  <h2 class="fi">How to use this</h2>
  <div style="display:flex;gap:20px;margin-top:20px;max-width:1100px;flex-wrap:wrap;justify-content:center" class="fi">
    <div class="role-card" style="border-top:3px solid #06d6a0"><h4><span class="tag tag-sales" style="margin:0 0 8px">Sales</span></h4><p>"Payhawk carries your expense report structure all the way to the ERP." Removes the objection that grouping gets lost at export.</p></div>
    <div class="role-card" style="border-top:3px solid #4cc9f0"><h4><span class="tag tag-cs" style="margin:0 0 8px">Customer Success</span></h4><p>Proactive outreach to existing customers. Many built workarounds — this saves time, reduces errors, and opens the door to more spend through Payhawk.</p></div>
    <div class="role-card" style="border-top:3px solid #7209b7"><h4><span class="tag tag-se" style="margin:0 0 8px">Solution Engineers</span></h4><p>Master the clearing account logic and both currency scenarios. Confident answers during implementation build trust.</p></div>
  </div>
</div>

<!-- S9: Closing -->
<div class="slide" id="s9">
  <div class="fi"><h3 style="color:rgba(255,255,255,0.4);letter-spacing:4px;font-size:14px;margin-bottom:24px">THE BOTTOM LINE</h3></div>
  <h1 class="fi" style="font-size:42px;max-width:800px;text-align:center;line-height:1.3">Scale operations.<br>Reduce reconciliation.<br><span class="accent-green">One language between<br>Payhawk and your ERP.</span></h1>
  <div style="margin-top:40px" class="fi">
    <span class="pill pill-eur" style="font-size:16px;padding:8px 20px">NetSuite</span>
    <span style="color:rgba(255,255,255,0.2);margin:0 8px">&amp;</span>
    <span class="pill pill-gbp" style="font-size:16px;padding:8px 20px">MS Dynamics F&amp;O</span>
  </div>
</div>

<!-- ===================== CHROME ===================== -->
<div class="slide-number" id="slideNum">1 / 10</div>
<div class="controls">
  <button onclick="toggleAuto()" id="autoBtn">Auto-play</button>
  <button onclick="prev()">← Prev</button>
  <button onclick="next()">Next →</button>
</div>

<script>
/* ===== MAIN SLIDE ENGINE ===== */
const TOTAL=10;
let cur=0,autoTimer=null;
const slides=document.querySelectorAll('.slide');

function activateFadeIns(slide){
  const items=slide.querySelectorAll('.fi');
  items.forEach((el,i)=>{
    el.classList.remove('show');
    void el.offsetWidth;            // force reflow
    setTimeout(()=>el.classList.add('show'),i*180);
  });
}

function go(n){
  if(n<0||n>=TOTAL)return;
  slides[cur].classList.remove('active');
  cur=n;
  slides[cur].classList.add('active');
  activateFadeIns(slides[cur]);
  document.getElementById('slideNum').textContent=(cur+1)+' / '+TOTAL;
  document.getElementById('progressBar').style.width=((cur+1)/TOTAL*100)+'%';
  if(cur===7) ddGo(0);  // reset deep dive when entering that slide
}
function next(){go(cur+1)}
function prev(){go(cur-1)}
function toggleAuto(){
  const btn=document.getElementById('autoBtn');
  if(autoTimer){clearInterval(autoTimer);autoTimer=null;btn.classList.remove('auto-active');btn.textContent='Auto-play'}
  else{autoTimer=setInterval(()=>{if(cur<TOTAL-1)next();else toggleAuto()},8000);btn.classList.add('auto-active');btn.textContent='Pause'}
}
document.addEventListener('keydown',e=>{
  // don't hijack arrows when deep dive is focused
  if(cur===7&&document.activeElement&&document.activeElement.closest('.dd-wrap'))return;
  if(e.key==='ArrowRight'||e.key===' '){e.preventDefault();next()}
  if(e.key==='ArrowLeft'){e.preventDefault();prev()}
  if(e.key==='a')toggleAuto();
});
// boot first slide
activateFadeIns(slides[0]);
document.getElementById('progressBar').style.width=(1/TOTAL*100)+'%';

/* ===== DEEP DIVE ENGINE ===== */
const ddSteps=[
{title:"Expense report",narration:"Maria from Berlin submits an expense report after a multi-country business trip. She has 3 expenses in 3 different currencies — each paid from the matching Payhawk funds wallet.",html:`
<div class="er-card">
  <div class="er-header">Expense report — Maria Weber, Berlin</div>
  <div class="er-line eur-bg"><span>Business dinner, Paris</span><span><span class="currency cur-eur">EUR</span> €340.00</span></div>
  <div class="er-line gbp-bg"><span>Conference ticket, London</span><span><span class="currency cur-gbp">GBP</span> £520.00</span></div>
  <div class="er-line usd-bg"><span>Flight rebooking fee</span><span><span class="currency cur-usd">USD</span> $185.00</span></div>
</div>
<div class="info-bar"><strong style="color:#fff">Wallets used:</strong> <span class="currency cur-eur" style="font-size:11px">EUR</span> wallet → €340 &middot; <span class="currency cur-gbp" style="font-size:11px">GBP</span> wallet → £520 &middot; <span class="currency cur-usd" style="font-size:11px">USD</span> wallet → $185</div>`},

{title:"Aggregated export",narration:"With aggregated export ON, Payhawk exports this as a single Vendor Bill in the ERP. Each expense becomes a line item hitting the correct GL account. One record, three lines — structure preserved.",html:`
<div class="er-card" style="border-color:rgba(67,97,238,0.3)">
  <div class="er-header" style="color:#4361ee">Aggregated vendor bill — Maria Weber</div>
  <div class="er-line eur-bg"><span>Line 1 — Business dinner</span><span>€340 → <em style="color:rgba(255,255,255,0.4);font-size:12px">GL: Travel &amp; Entertainment</em></span></div>
  <div class="er-line gbp-bg"><span>Line 2 — Conference ticket</span><span>£520 → <em style="color:rgba(255,255,255,0.4);font-size:12px">GL: Training &amp; Conferences</em></span></div>
  <div class="er-line usd-bg"><span>Line 3 — Flight rebooking</span><span>$185 → <em style="color:rgba(255,255,255,0.4);font-size:12px">GL: Travel — Airfare</em></span></div>
  <div style="border-top:1px solid rgba(255,255,255,0.06);margin-top:10px;padding-top:10px;font-size:12px;color:rgba(255,255,255,0.4);text-align:right">1 vendor bill &middot; 3 line items &middot; 3 currencies</div>
</div>
<div class="info-bar"><strong style="color:#f72585">Challenge:</strong> The ERP can't link a GBP payment to a EUR expense line. 3 payments in 3 currencies must settle 1 bill. <strong style="color:#06d6a0">→ Clearing account solves this.</strong></div>`},

{title:"Payment 1 — EUR",narration:"The EUR payment (€340) is recorded via two journal entries. The first debits the expense GL and credits the clearing account. The second debits the clearing account and credits the EUR bank ledger.",html:`
<div class="je-block" style="border-left:3px solid #4361ee">
  <div class="je-title"><span class="je-badge cur-eur">EUR</span> Journal entry 1a — Expense recognition</div>
  <div class="je-row je-head"><span class="je-acct">Account</span><span class="je-dr">Debit</span><span class="je-cr">Credit</span></div>
  <div class="je-row"><span class="je-acct">Travel &amp; Entertainment</span><span class="je-dr">€340.00</span><span class="je-cr"></span></div>
  <div class="je-row"><span class="je-acct">Clearing account</span><span class="je-dr"></span><span class="je-cr">€340.00</span></div>
</div>
<div class="arrow-down">↓</div>
<div class="je-block" style="border-left:3px solid #4361ee">
  <div class="je-title"><span class="je-badge cur-eur">EUR</span> Journal entry 1b — Payment settlement</div>
  <div class="je-row je-head"><span class="je-acct">Account</span><span class="je-dr">Debit</span><span class="je-cr">Credit</span></div>
  <div class="je-row"><span class="je-acct">Clearing account</span><span class="je-dr">€340.00</span><span class="je-cr"></span></div>
  <div class="je-row"><span class="je-acct">EUR bank ledger</span><span class="je-dr"></span><span class="je-cr">€340.00</span></div>
</div>
<div class="clearing-box"><div class="lbl">CLEARING ACCOUNT</div><div class="bal">€0.00</div><div style="font-size:11px;color:rgba(255,255,255,0.35);margin-top:2px">CR €340 + DR €340 = net zero</div></div>`},

{title:"Payment 2 — GBP",narration:"Same two-entry pattern for GBP. The conference expense debits Training &amp; Conferences and credits clearing. The payment debits clearing and credits the GBP bank ledger. Each currency pair resolves independently.",html:`
<div class="je-block" style="border-left:3px solid #4cc9f0">
  <div class="je-title"><span class="je-badge cur-gbp">GBP</span> Journal entry 2a — Expense recognition</div>
  <div class="je-row je-head"><span class="je-acct">Account</span><span class="je-dr">Debit</span><span class="je-cr">Credit</span></div>
  <div class="je-row"><span class="je-acct">Training &amp; Conferences</span><span class="je-dr">£520.00</span><span class="je-cr"></span></div>
  <div class="je-row"><span class="je-acct">Clearing account</span><span class="je-dr"></span><span class="je-cr">£520.00</span></div>
</div>
<div class="arrow-down">↓</div>
<div class="je-block" style="border-left:3px solid #4cc9f0">
  <div class="je-title"><span class="je-badge cur-gbp">GBP</span> Journal entry 2b — Payment settlement</div>
  <div class="je-row je-head"><span class="je-acct">Account</span><span class="je-dr">Debit</span><span class="je-cr">Credit</span></div>
  <div class="je-row"><span class="je-acct">Clearing account</span><span class="je-dr">£520.00</span><span class="je-cr"></span></div>
  <div class="je-row"><span class="je-acct">GBP bank ledger</span><span class="je-dr"></span><span class="je-cr">£520.00</span></div>
</div>
<div class="clearing-box"><div class="lbl">CLEARING ACCOUNT</div><div class="bal">€0 &middot; £0</div><div style="font-size:11px;color:rgba(255,255,255,0.35);margin-top:2px">Each currency nets to zero independently</div></div>`},

{title:"Payment 3 — USD",narration:"Final payment — USD flight rebooking. Same pattern. After this, every currency in the clearing account has netted to zero. All bank ledgers reflect the correct outflow. AP fully relieved.",html:`
<div class="je-block" style="border-left:3px solid #c77dff">
  <div class="je-title"><span class="je-badge cur-usd">USD</span> Journal entry 3a — Expense recognition</div>
  <div class="je-row je-head"><span class="je-acct">Account</span><span class="je-dr">Debit</span><span class="je-cr">Credit</span></div>
  <div class="je-row"><span class="je-acct">Travel — Airfare</span><span class="je-dr">$185.00</span><span class="je-cr"></span></div>
  <div class="je-row"><span class="je-acct">Clearing account</span><span class="je-dr"></span><span class="je-cr">$185.00</span></div>
</div>
<div class="arrow-down">↓</div>
<div class="je-block" style="border-left:3px solid #c77dff">
  <div class="je-title"><span class="je-badge cur-usd">USD</span> Journal entry 3b — Payment settlement</div>
  <div class="je-row je-head"><span class="je-acct">Account</span><span class="je-dr">Debit</span><span class="je-cr">Credit</span></div>
  <div class="je-row"><span class="je-acct">Clearing account</span><span class="je-dr">$185.00</span><span class="je-cr"></span></div>
  <div class="je-row"><span class="je-acct">USD bank ledger</span><span class="je-dr"></span><span class="je-cr">$185.00</span></div>
</div>
<div class="clearing-box glow"><div class="lbl">CLEARING ACCOUNT — ALL COMPLETE</div><div class="bal">= 0</div><div style="font-size:11px;color:#06d6a0;margin-top:2px">All 3 currencies fully cleared</div></div>`},

{title:"Final state",narration:"One aggregated vendor bill. Six journal entries (2 per payment). Each bank ledger correctly credited. AP fully relieved. Clearing account at zero. Clean, automated, auditable.",html:`
<div class="summary-grid">
  <div class="summary-cell"><div class="lbl">VENDOR BILL</div><div class="val">1 record</div><div style="font-size:11px;color:rgba(255,255,255,0.35)">3 line items</div></div>
  <div class="summary-cell"><div class="lbl">JOURNAL ENTRIES</div><div class="val">6 total</div><div style="font-size:11px;color:rgba(255,255,255,0.35)">2 per payment</div></div>
  <div class="summary-cell"><div class="lbl">CLEARING ACCOUNT</div><div class="val" style="color:#06d6a0">= 0</div><div style="font-size:11px;color:rgba(255,255,255,0.35)">fully reconciled</div></div>
  <div class="summary-cell"><div class="lbl">ACCOUNTS PAYABLE</div><div class="val" style="color:#06d6a0">relieved</div><div style="font-size:11px;color:rgba(255,255,255,0.35)">all 3 currencies</div></div>
</div>
<div class="ledger-row">
  <div class="ledger"><div class="lbl">EUR BANK</div><div class="val" style="color:#4361ee">-€340</div></div>
  <div class="ledger"><div class="lbl">GBP BANK</div><div class="val" style="color:#4cc9f0">-£520</div></div>
  <div class="ledger"><div class="lbl">USD BANK</div><div class="val" style="color:#c77dff">-$185</div></div>
</div>
<div class="insight-box"><strong style="color:#06d6a0">Key insight:</strong> The clearing account bridged the currency gap. Each expense-payment pair reconciled independently. 3 currencies, 1 vendor bill, every account balanced. No manual intervention.</div>`}
];

let ddCur=0;
function ddRender(){
  const nav=document.getElementById('ddNav');
  nav.innerHTML=ddSteps.map((s,i)=>`<button class="dd-btn ${i===ddCur?'active':i<ddCur?'done':''}" onclick="ddGo(${i})">${i<ddCur?'&#10003; ':''}${s.title}</button>`).join('');
  const scene=document.getElementById('ddScene');
  scene.innerHTML=`<div class="dd-panel active"><div class="narration">${ddSteps[ddCur].narration}</div>${ddSteps[ddCur].html}</div>`;
  document.getElementById('ddPrev').disabled=ddCur===0;
  const nb=document.getElementById('ddNext');
  if(ddCur===ddSteps.length-1){nb.textContent='Done';nb.disabled=true}else{nb.textContent='Next →';nb.disabled=false}
}
function ddGo(n){if(n>=0&&n<ddSteps.length){ddCur=n;ddRender()}}
ddRender();
</script>
</body>
</html>
