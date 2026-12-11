<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore-compat.js"></script>
<script>
  firebase.initializeApp({ /* your config from Firebase */ });
  const db = firebase.firestore();
</script>
          <!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Owner Dashboard</title>
<link href="https://fonts.googleapis.com/css2?family=Sora:wght@400;600;700&display=swap" rel="stylesheet">
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-database-compat.js"></script>
<style>
:root{--bg:#EEF2F1;--card:#fff;--ink:#17302B;--muted:#5E716C;--line:#D4DDDA;--call:#C8412D;--new:#E8A317;--cook:#2B6CB0;--done:#2F7D4F}
@media (prefers-color-scheme:dark){:root{--bg:#0F1C19;--card:#182925;--ink:#E6EFEC;--muted:#93A6A1;--line:#2A3F3A}}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ink);font-family:Sora,system-ui,sans-serif}
header{padding:16px 20px;display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:8px}
h1{font-size:1.3rem;margin:0}h2{font-size:1rem;margin:0 0 10px}
main{padding:0 20px 40px;display:grid;gap:20px;max-width:1100px;margin:auto}
section{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:16px}
.tables{display:grid;grid-template-columns:repeat(auto-fill,minmax(90px,1fr));gap:10px}
.t{border-radius:10px;padding:14px 8px;text-align:center;font-weight:700;border:2px solid var(--line)}
.t small{display:block;font-weight:400;font-size:.75rem;color:var(--muted);margin-top:4px}
.t.call{border-color:var(--call);background:color-mix(in srgb,var(--call) 15%,transparent);animation:pulse 1s infinite}
.t.busy{border-color:var(--new)}
@keyframes pulse{50%{opacity:.6}}@media (prefers-reduced-motion:reduce){.t.call{animation:none}}
.row{display:flex;justify-content:space-between;align-items:center;gap:10px;padding:10px 0;border-top:1px solid var(--line);flex-wrap:wrap}
.row:first-of-type{border-top:0}
.tag{font-size:.75rem;padding:3px 8px;border-radius:20px;color:#fff}
.new{background:var(--new)}.preparing{background:var(--cook)}.served{background:var(--done)}.paid{background:var(--muted)}
button{font:inherit;font-size:.85rem;border:0;border-radius:8px;padding:8px 12px;background:var(--ink);color:var(--bg);cursor:pointer}
button.alt{background:transparent;color:var(--ink);border:1px solid var(--line)}
button:focus-visible,input:focus-visible{outline:3px solid var(--new);outline-offset:2px}
input{font:inherit;padding:8px;border-radius:8px;border:1px solid var(--line);background:var(--bg);color:var(--ink)}
.muted{color:var(--muted);font-size:.85rem}
.hide{display:none}
.t a{display:block;color:inherit;text-decoration:none}.t .qr{font-size:.72rem;font-weight:400;text-decoration:underline;margin-top:6px}.t button{margin-top:6px;padding:4px 8px;font-size:.72rem}
.stats{display:grid;grid-template-columns:repeat(auto-fit,minmax(140px,1fr));gap:10px}.stat{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:14px}.stat b{display:block;font-size:1.4rem;overflow-wrap:anywhere}.stat span{color:var(--muted);font-size:.8rem}
.cancelled{background:var(--call)}.tabs{display:flex;gap:6px;flex-wrap:wrap;margin-bottom:8px}
.form{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:8px;margin-bottom:10px}select{font:inherit;padding:8px;border-radius:8px;border:1px solid var(--line);background:var(--bg);color:var(--ink)}
label.chk{display:flex;gap:8px;align-items:center;margin-bottom:10px}
header a{color:inherit;font-size:.85rem}
</style>
</head>
<body>
<div id="app">
<header><h1 id="hTitle">My Restaurant – Owner</h1><span><a href="customer.html?table=1" target="_blank">Open customer page ↗</a> · <label class="muted"><input type="checkbox" id="snd" checked> Sound</label> · <span class="muted" id="sales">Today: ₹0</span></span></header>
<main>
<p id="banner" class="hide" style="background:#C8412D;color:#fff;padding:12px;border-radius:10px;margin:0"></p>
<div class="stats" id="stats"></div>
<section><h2>Waiter calls</h2><div id="calls"><p class="muted">No one is waiting.</p></div></section>
<section><h2>Tables</h2><p class="muted">Tap a table to open its customer page. Use that link for the table’s QR code.</p><div class="tables" id="tables"></div></section>
<section><h2>Orders</h2><div class="tabs" id="otabs"></div><div id="orders"><p class="muted">No orders yet. New orders appear here instantly.</p></div></section>
<section><h2>Menu</h2>
<div class="form"><input id="dName" placeholder="Dish name"><input id="dPrice" type="number" placeholder="Price ₹"><input id="dCat" placeholder="Category (e.g. Starters)" list="cats"><datalist id="cats"></datalist>
<select id="dVeg"><option value="">Veg or non-veg?</option><option value="v">Veg</option><option value="n">Non-veg</option></select><input id="dDesc" placeholder="Short description (optional)"></div>
<button onclick="addDish()">Add dish</button> <input id="mSearch" placeholder="Search menu" oninput="renderMenu()" style="margin-left:8px">
<div id="menu"><p class="muted">No dishes yet. Add your first dish above.</p></div></section>
<section><h2>Payments</h2>
<p class="muted">Customers pay to this UPI ID through GPay, PhonePe or Paytm. The money goes to the bank account linked to it.</p>
<input id="upi" placeholder="UPI ID (e.g. name@okaxis)"> <input id="payee" placeholder="Name on account">
<button onclick="savePay()">Save payment details</button> <span id="payMsg" class="muted"></span></section>
<section><h2>Daily earnings</h2>
<div id="earnings"><p class="muted">Earnings appear here once orders are marked paid.</p></div></section>
<section><h2>Orders by day</h2>
<input id="day" type="date" onchange="renderDay()"> <span id="dayTotal" class="muted"></span> <button class="alt" onclick="exportCsv()">Download all orders (CSV)</button>
<div id="dayList"></div></section>
<section><h2>Restaurant settings</h2><div class="form"><input id="sName" placeholder="Restaurant name"><input id="sGst" type="number" min="0" max="28" placeholder="GST %"><input id="sTables" type="number" min="1" max="60" placeholder="Number of tables"></div>
<input id="sNotice" placeholder="Message shown at the top of the customer page (optional)" style="width:100%;margin-bottom:10px">
<label class="chk"><input type="checkbox" id="sOpen" checked> Accepting orders</label>
<button onclick="saveSettings()">Save settings</button> <span id="setMsg" class="muted"></span></section>
<section><h2>WiFi password shown to customers</h2>
<input id="wifi" placeholder="WiFi password"> <button onclick="saveWifi()">Save password</button> <span id="wifiMsg" class="muted"></span></section>
</main></div>

<script>
// Paste your Firebase config here (Firebase console → Project settings → Your apps).
const firebaseConfig = {
  apiKey: "PASTE_HERE",
  authDomain: "PASTE_HERE",
  databaseURL: "PASTE_HERE",
  projectId: "PASTE_HERE"
};
let TABLES = 10, SET = {};

let db, setupError = '';
try{
  if(JSON.stringify(firebaseConfig).includes('PASTE_HERE'))
    throw new Error('Firebase config is not filled in yet. Paste your config at the top of the script.');
  if(!firebaseConfig.databaseURL)
    throw new Error('databaseURL is missing from the config. Copy it from Realtime Database (the link at the top, ending in firebaseio.com or firebasedatabase.app).');
  firebase.initializeApp(firebaseConfig);
  db = firebase.database();
}catch(e){ setupError = 'Setup problem: ' + e.message; }

// Stops a request that never answers from freezing the button
const withTimeout = p => Promise.race([p, new Promise((_,r)=>setTimeout(()=>r(new Error('No response from the database. Check databaseURL and that Realtime Database is created.')),10000))]);
let orders = {}, calls = {}, started = false, seenN = null, ofilter = 'all';


function showBanner(t){ banner.textContent = t; banner.classList.remove('hide'); }
const fail = e => showBanner('Could not load data: ' + (/permission/i.test(e.message) ? 'the database rules are blocking it. Set Realtime Database rules to allow read and write.' : e.message));
function beep(){if(!snd.checked)return;try{const a=new AudioContext(),o=a.createOscillator();o.connect(a.destination);o.frequency.value=880;o.start();o.stop(a.currentTime+.4)}catch(e){}}

function start(){
  if(started) return; started=true;
  db.ref('orders').on('value', s=>{const n=Object.keys(s.val()||{}).length;if(seenN!==null&&n>seenN)beep();seenN=n;orders=s.val()||{};render()}, fail);
  let first=true;
  db.ref('calls').on('value', s=>{
    const c=s.val()||{}, before=Object.keys(calls).length;
    calls=c; if(!first && Object.values(c).filter(x=>!x.done).length>before) beep();
    first=false; render();
  }, fail);
  db.ref('settings/wifi').once('value', s=>document.getElementById('wifi').value=s.val()||'');
}

function render(){
  const open=Object.entries(calls).filter(([,c])=>!c.done);
  document.getElementById('calls').innerHTML = open.length ? open.map(([id,c])=>
    `<div class="row"><b>Table ${c.table}</b><span class="muted">${c.type==='bill'?'Wants the bill':'Called waiter'} at ${new Date(c.time).toLocaleTimeString()}</span>
     <button onclick="db.ref('calls/${id}/done').set(true)">Mark attended</button></div>`).join('')
    : '<p class="muted">No one is waiting.</p>';

  const active=Object.entries(orders).filter(([,o])=>o.status!=='paid'&&o.status!=='cancelled').sort((a,b)=>b[1].time-a[1].time);
  const shown=active.filter(([,o])=>ofilter==='all'||o.status===ofilter); renderTabs(active);
  let t='';
  for(let i=1;i<=TABLES;i++){
    const calling=open.some(([,c])=>c.table==i), mine=active.filter(([,o])=>o.table==i);
    const due=mine.reduce((s,[,o])=>s+(o.total||0),0);
    const url=new URL('customer.html?table='+i,location.href).href, st=calling?'call':mine.length?'busy':'';
    t+=`<div class="t ${st}"><a href="customer.html?table=${i}" target="_blank">Table ${i}<small>${calling?'Calling!':mine.length?'₹'+due+' due':'Free'}</small></a><a class="qr" href="https://api.qrserver.com/v1/create-qr-code/?size=400x400&data=${encodeURIComponent(url)}" target="_blank">QR code</a>${mine.length?`<button onclick="payTable(${i})">Mark paid</button>`:''}</div>`;
  }
  document.getElementById('tables').innerHTML=t;

  document.getElementById('orders').innerHTML = shown.length ? shown.map(([id,o])=>{
    const items=(o.items||[]).map(x=>`${x.qty}× ${x.name}`).join(', ');
    const next=o.status==='new'?['preparing','Start preparing']:o.status==='preparing'?['served','Mark served']:['paid','Mark paid'];
    return `<div class="row"><div><b>Table ${o.table}</b> <span class="tag ${o.status}">${o.status}</span><br>
      <span class="muted">${items} – ₹${o.total||0}</span></div>
      <button onclick="db.ref('orders/${id}/status').set('${next[0]}')">${next[1]}</button> <button class="alt" onclick="if(confirm('Cancel this order?'))db.ref('orders/${id}/status').set('cancelled')">Cancel</button></div>`}).join('')
    : '<p class="muted">No orders yet. New orders appear here instantly.</p>';

  const today=new Date().toDateString();
  const sales=Object.values(orders).filter(o=>o.status==='paid'&&new Date(o.time).toDateString()===today).reduce((s,o)=>s+(o.total||0),0);
  document.getElementById('sales').textContent='Today: ₹'+sales;
}

let menu = {};
const esc=t=>String(t).replace(/[&<>"']/g,c=>'&#'+c.charCodeAt(0)+';');
function addDish(){
  const name=dName.value.trim(), price=Number(dPrice.value), category=dCat.value.trim()||'Other';
  if(!name||!price){alert('Enter a dish name and price.');return}
  const d={name,price,category,available:true,desc:dDesc.value.trim()}; if(dVeg.value) d.veg=dVeg.value==='v';
  db.ref('menu').push(d);
  dName.value=dPrice.value=dDesc.value='';
}
function editDish(id){
  const d=menu[id]; if(!d) return;
  const name=prompt('Dish name',d.name); if(name===null) return;
  const price=prompt('Price ₹',d.price); if(price===null) return;
  const category=prompt('Category',d.category); if(category===null) return;
  const desc=prompt('Description (optional)',d.desc||''); if(desc===null) return;
  const veg=(prompt('Veg or non-veg? Type v or n, or leave empty',d.veg===true?'v':d.veg===false?'n':'')||'').trim().toLowerCase();
  if(!name.trim()||!Number(price)){alert('A dish needs a name and a price.');return}
  db.ref('menu/'+id).update({name:name.trim(),price:Number(price),category:category.trim()||'Other',desc:desc.trim(),veg:veg==='v'?true:veg==='n'?false:null});
}
function renderMenu(){
  const q=mSearch.value.trim().toLowerCase();
  cats.innerHTML=[...new Set(Object.values(menu).map(d=>d.category))].map(c=>`<option value="${esc(c)}">`).join('');
  const list=Object.entries(menu).filter(([,d])=>!q||(d.name+' '+d.category).toLowerCase().includes(q))
    .sort((a,b)=>(a[1].category||'').localeCompare(b[1].category||'')||a[1].name.localeCompare(b[1].name));
  document.getElementById('menu').innerHTML = list.length ? list.map(([id,d])=>
    `<div class="row"><div><b>${d.veg===true?'🟢 ':d.veg===false?'🔴 ':''}${esc(d.name)}</b> – ₹${d.price}<br><span class="muted">${esc(d.category)}${d.desc?' · '+esc(d.desc):''}${d.available?'':' · Sold out'}</span></div>
     <div><button class="alt" onclick="db.ref('menu/${id}/available').set(${!d.available})">${d.available?'Mark sold out':'Mark available'}</button>
     <button class="alt" onclick="editDish('${id}')">Edit</button>
     <button class="alt" onclick="if(confirm('Delete this dish?'))db.ref('menu/${id}').remove()">Delete</button></div></div>`).join('')
    : '<p class="muted">'+(Object.keys(menu).length?'No dishes match your search.':'No dishes yet. Add your first dish above.')+'</p>';
}
function renderTabs(active){
  const c=k=>k==='all'?active.length:active.filter(([,o])=>o.status===k).length;
  otabs.innerHTML=[['all','All'],['new','New'],['preparing','Preparing'],['served','Served']].map(([k,l])=>`<button class="${ofilter===k?'':'alt'}" onclick="ofilter='${k}';render()">${l} (${c(k)})</button>`).join('');
}
function payTable(i){
  if(!confirm('Mark every open order on table '+i+' as paid?')) return;
  Object.entries(orders).filter(([,o])=>o.table==i&&o.status!=='paid'&&o.status!=='cancelled').forEach(([id])=>db.ref('orders/'+id+'/status').set('paid'));
}
function renderStats(){
  const td=new Date().toDateString(), today=Object.values(orders).filter(o=>new Date(o.time).toDateString()===td&&o.status!=='cancelled');
  const paid=today.filter(o=>o.status==='paid').reduce((s,o)=>s+(o.total||0),0), unpaid=today.filter(o=>o.status!=='paid').reduce((s,o)=>s+(o.total||0),0);
  const cnt={}; today.forEach(o=>(o.items||[]).forEach(x=>cnt[x.name]=(cnt[x.name]||0)+x.qty));
  const top=Object.entries(cnt).sort((a,b)=>b[1]-a[1])[0], waiting=Object.values(calls).filter(c=>!c.done).length;
  stats.innerHTML=[['₹'+paid,'Collected today'],['₹'+unpaid,'Still to collect'],[today.length,'Orders today'],[today.length?'₹'+Math.round((paid+unpaid)/today.length):'–','Average order'],
    [top?esc(top[0]):'–',top?'Top dish today ('+top[1]+' sold)':'Top dish today'],[waiting,'Waiter calls waiting']].map(([v,l])=>`<div class="stat"><b>${v}</b><span>${l}</span></div>`).join('');
}
function saveSettings(){
  const v={name:sName.value.trim(),gst:Math.max(0,Number(sGst.value)||0),tables:Math.min(60,Math.max(1,Math.round(Number(sTables.value))||10)),notice:sNotice.value.trim(),open:sOpen.checked};
  db.ref('settings').update(v).then(()=>setMsg.textContent='Saved',e=>setMsg.textContent='Could not save: '+e.message);
}
function exportCsv(){
  const rows=[['Date','Time','Table','Items','Total','Status','Payment']];
  Object.values(orders).sort((a,b)=>a.time-b.time).forEach(o=>{const d=new Date(o.time);rows.push([d.toLocaleDateString('en-CA'),d.toLocaleTimeString(),o.table,(o.items||[]).map(x=>x.qty+'x '+x.name).join('; '),o.total||0,o.status,o.payment||''])});
  const csv=rows.map(r=>r.map(c=>'"'+String(c).replace(/"/g,'""')+'"').join(',')).join('\n');
  const a=document.createElement('a');a.href=URL.createObjectURL(new Blob([csv],{type:'text/csv'}));a.download='orders.csv';a.click();
}
function savePay(){
  if(!/^[\w.\-]+@[\w]+$/.test(upi.value.trim())){payMsg.textContent='Enter a valid UPI ID like name@okaxis';return}
  db.ref('settings/payment').set({upi:upi.value.trim(),payee:payee.value.trim()}).then(()=>payMsg.textContent='Saved');
}
function renderDay(){
  if(!day.value) return;
  const list=Object.values(orders).filter(o=>{const d=new Date(o.time);
    return d.getFullYear()+'-'+String(d.getMonth()+1).padStart(2,'0')+'-'+String(d.getDate()).padStart(2,'0')===day.value})
    .sort((a,b)=>a.time-b.time);
  const paid=list.filter(o=>o.status==='paid').reduce((s,o)=>s+(o.total||0),0);
  dayTotal.textContent=`${list.length} orders · ₹${paid} collected`;
  dayList.innerHTML = list.length ? list.map(o=>`<div class="row"><div><b>Table ${o.table}</b> <span class="muted">${new Date(o.time).toLocaleTimeString()}</span><br>
    <span class="muted">${(o.items||[]).map(x=>x.qty+'× '+x.name).join(', ')}</span></div><span>₹${o.total||0} <span class="tag ${o.status}">${o.status}</span></span></div>`).join('')
    : '<p class="muted">No orders on this day.</p>';
}
const _render = render;
function renderEarnings(){
  const days={};
  Object.values(orders).forEach(o=>{
    const key=new Date(o.time).toLocaleDateString('en-CA');
    days[key]=days[key]||{count:0,earned:0};
    days[key].count++;
    if(o.status==='paid') days[key].earned+=o.total||0;
  });
  const keys=Object.keys(days).sort().reverse();
  const grand=keys.reduce((s,k)=>s+days[k].earned,0);
  earnings.innerHTML = keys.length ? keys.map(k=>{
    const label=new Date(k+'T00:00').toLocaleDateString('en-IN',{weekday:'short',day:'numeric',month:'short',year:'numeric'});
    return `<div class="row" style="cursor:pointer" onclick="day.value='${k}';renderDay();day.scrollIntoView({behavior:'smooth'})">
      <div><b>${label}</b><br><span class="muted">${days[k].count} orders</span></div><b>₹${days[k].earned}</b></div>`}).join('')
    + `<div class="row"><b>Total</b><b>₹${grand}</b></div>`
    : '<p class="muted">Earnings appear here once orders are marked paid.</p>';
}
render = function(){ _render(); renderDay(); renderEarnings(); renderStats(); };
document.addEventListener('DOMContentLoaded',()=>{});
const _start = start;
start = function(){
  _start();
  let filled=false;
  db.ref('settings').on('value',s=>{SET=s.val()||{};TABLES=+SET.tables||10;hTitle.textContent=(SET.name||'My Restaurant')+' – Owner';document.title=hTitle.textContent;
    if(!filled){filled=true;sName.value=SET.name||'';sGst.value=SET.gst??5;sTables.value=TABLES;sNotice.value=SET.notice||'';sOpen.checked=SET.open!==false}
    render()},fail);
  day.value=new Date().toLocaleDateString('en-CA');
  db.ref('menu').on('value',s=>{menu=s.val()||{};renderMenu()}, fail);
  renderDay();
  db.ref('settings/payment').once('value',s=>{const p=s.val()||{};upi.value=p.upi||'';payee.value=p.payee||''});
};

function saveWifi(){
  db.ref('settings/wifi').set(document.getElementById('wifi').value)
    .then(()=>document.getElementById('wifiMsg').textContent='Saved');
}

// Open the dashboard straight away (no login)
window.addEventListener('load', ()=>{
  if(setupError) return showBanner(setupError);
  start();
});
</script>
</body>
</html>
