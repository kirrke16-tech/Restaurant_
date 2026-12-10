# Restaurant
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Owner Dashboard</title>
<link href="https://fonts.googleapis.com/css2?family=Sora:wght@400;600;700&display=swap" rel="stylesheet">
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-database-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-auth-compat.js"></script>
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
#login{max-width:320px;margin:15vh auto;text-align:center}
.hide{display:none}
</style>
</head>
<body>
<div id="login"><section>
<h1 id="formTitle">Owner login</h1>
<p><input id="mobile" type="tel" inputmode="numeric" maxlength="10" placeholder="Mobile number" style="width:100%"></p>
<p><input id="pass" type="password" placeholder="Password (min 6 characters)" style="width:100%"></p>
<p id="confirmBox" class="hide"><input id="pass2" type="password" placeholder="Confirm password" style="width:100%"></p>
<button id="mainBtn" onclick="submitForm()" style="width:100%">Log in</button>
<p id="err" class="muted"></p>
<p class="muted" id="switchText">New here? <a href="#" onclick="toggleMode();return false">Create account</a></p>
</section></div>

<div id="app" class="hide">
<header><h1>My Restaurant – Owner</h1><span><span class="muted" id="sales">Today: ₹0</span> <button class="alt" onclick="logout()">Log out</button></span></header>
<main>
<section><h2>Waiter calls</h2><div id="calls"><p class="muted">No one is waiting.</p></div></section>
<section><h2>Tables</h2><div class="tables" id="tables"></div></section>
<section><h2>Orders</h2><div id="orders"><p class="muted">No orders yet. New orders appear here instantly.</p></div></section>
<section><h2>Menu</h2>
<input id="dName" placeholder="Dish name"> <input id="dPrice" type="number" placeholder="Price ₹" style="width:100px">
<input id="dCat" placeholder="Category (e.g. Starters)"> <button onclick="addDish()">Add dish</button>
<div id="menu"><p class="muted">No dishes yet. Add your first dish above.</p></div></section>
<section><h2>Payments</h2>
<p class="muted">Customers pay to this UPI ID through GPay, PhonePe or Paytm. The money goes to the bank account linked to it.</p>
<input id="upi" placeholder="UPI ID (e.g. name@okaxis)"> <input id="payee" placeholder="Name on account">
<button onclick="savePay()">Save payment details</button> <span id="payMsg" class="muted"></span></section>
<section><h2>Daily earnings</h2>
<div id="earnings"><p class="muted">Earnings appear here once orders are marked paid.</p></div></section>
<section><h2>Orders by day</h2>
<input id="day" type="date" onchange="renderDay()"> <span id="dayTotal" class="muted"></span>
<div id="dayList"></div></section>
<section><h2>WiFi password shown to customers</h2>
<input id="wifi" placeholder="WiFi password"> <button onclick="saveWifi()">Save password</button> <span id="wifiMsg" class="muted"></span></section>
</main></div>

<script>
// 1) Paste your Firebase config here (Firebase console → Project settings → Your apps)
const firebaseConfig = {
  apiKey: "PASTE_HERE",
  authDomain: "PASTE_HERE",
  databaseURL: "PASTE_HERE",
  projectId: "PASTE_HERE"
};
const TABLES = 10;

firebase.initializeApp(firebaseConfig);
const db = firebase.database();
const auth = firebase.auth();
let orders = {}, calls = {}, started = false, signup = false;

// Mobile number is turned into a login ID behind the scenes
const toEmail = m => m + '@owner.myrestaurant.app';
const showErr = t => err.textContent = t;

function toggleMode(){
  signup = !signup;
  formTitle.textContent = signup ? 'Create owner account' : 'Owner login';
  mainBtn.textContent = signup ? 'Create account' : 'Log in';
  confirmBox.classList.toggle('hide', !signup);
  switchText.innerHTML = signup
    ? 'Already have an account? <a href="#" onclick="toggleMode();return false">Log in</a>'
    : 'New here? <a href="#" onclick="toggleMode();return false">Create account</a>';
  showErr('');
}

async function submitForm(){
  const m = mobile.value.trim(), p = pass.value;
  if(!/^[6-9]\d{9}$/.test(m)) return showErr('Enter a valid 10-digit mobile number.');
  if(p.length < 6) return showErr('Password must be at least 6 characters.');
  try{
    if(signup){
      if(p !== pass2.value) return showErr('Passwords do not match.');
      const owner = (await db.ref('settings/ownerUid').once('value')).val();
      if(owner) return showErr('This restaurant already has an owner account. Log in instead.');
      const cred = await auth.createUserWithEmailAndPassword(toEmail(m), p);
      await db.ref('settings/ownerUid').set(cred.user.uid);
    } else {
      await auth.signInWithEmailAndPassword(toEmail(m), p);
    }
  }catch(e){
    showErr(e.code==='auth/email-already-in-use' ? 'This mobile number already has an account. Log in instead.'
      : e.code==='auth/invalid-credential' || e.code==='auth/wrong-password' || e.code==='auth/user-not-found' ? 'Wrong mobile number or password.'
      : 'Could not log in: ' + e.message);
  }
}

function logout(){ auth.signOut(); location.reload(); }

// Stay logged in on this phone until "Log out" is pressed
auth.onAuthStateChanged(async user=>{
  if(!user) return;
  const owner = (await db.ref('settings/ownerUid').once('value')).val();
  if(owner && owner !== user.uid){ auth.signOut(); return showErr('This account is not the owner of this restaurant.'); }
  login.classList.add('hide');
  app.classList.remove('hide');
  start();
});
function beep(){try{const a=new AudioContext(),o=a.createOscillator();o.connect(a.destination);o.frequency.value=880;o.start();o.stop(a.currentTime+.4)}catch(e){}}

function start(){
  if(started) return; started=true;
  db.ref('orders').on('value', s=>{orders=s.val()||{};render()});
  let first=true;
  db.ref('calls').on('value', s=>{
    const c=s.val()||{}, before=Object.keys(calls).length;
    calls=c; if(!first && Object.values(c).filter(x=>!x.done).length>before) beep();
    first=false; render();
  });
  db.ref('settings/wifi').once('value', s=>document.getElementById('wifi').value=s.val()||'');
}

function render(){
  const open=Object.entries(calls).filter(([,c])=>!c.done);
  document.getElementById('calls').innerHTML = open.length ? open.map(([id,c])=>
    `<div class="row"><b>Table ${c.table}</b><span class="muted">${c.type==='bill'?'Wants the bill':'Called waiter'} at ${new Date(c.time).toLocaleTimeString()}</span>
     <button onclick="db.ref('calls/${id}/done').set(true)">Mark attended</button></div>`).join('')
    : '<p class="muted">No one is waiting.</p>';

  const active=Object.entries(orders).filter(([,o])=>o.status!=='paid').sort((a,b)=>b[1].time-a[1].time);
  let t='';
  for(let i=1;i<=TABLES;i++){
    const calling=open.some(([,c])=>c.table==i), mine=active.filter(([,o])=>o.table==i);
    const due=mine.reduce((s,[,o])=>s+(o.total||0),0);
    t+=`<div class="t ${calling?'call':mine.length?'busy':''}">Table ${i}<small>${calling?'Calling!':mine.length?'₹'+due+' due':'Free'}</small></div>`;
  }
  document.getElementById('tables').innerHTML=t;

  document.getElementById('orders').innerHTML = active.length ? active.map(([id,o])=>{
    const items=(o.items||[]).map(x=>`${x.qty}× ${x.name}`).join(', ');
    const next=o.status==='new'?['preparing','Start preparing']:o.status==='preparing'?['served','Mark served']:['paid','Mark paid'];
    return `<div class="row"><div><b>Table ${o.table}</b> <span class="tag ${o.status}">${o.status}</span><br>
      <span class="muted">${items} – ₹${o.total||0}</span></div>
      <button onclick="db.ref('orders/${id}/status').set('${next[0]}')">${next[1]}</button></div>`}).join('')
    : '<p class="muted">No orders yet. New orders appear here instantly.</p>';

  const today=new Date().toDateString();
  const sales=Object.values(orders).filter(o=>o.status==='paid'&&new Date(o.time).toDateString()===today).reduce((s,o)=>s+(o.total||0),0);
  document.getElementById('sales').textContent='Today: ₹'+sales;
}

let menu = {};
function addDish(){
  const name=dName.value.trim(), price=Number(dPrice.value), category=dCat.value.trim()||'Other';
  if(!name||!price){alert('Enter a dish name and price.');return}
  db.ref('menu').push({name,price,category,available:true});
  dName.value=dPrice.value='';
}
function renderMenu(){
  const list=Object.entries(menu);
  document.getElementById('menu').innerHTML = list.length ? list.map(([id,d])=>
    `<div class="row"><div><b>${d.name}</b> – ₹${d.price}<br><span class="muted">${d.category}${d.available?'':' · Sold out'}</span></div>
     <div><button class="alt" onclick="db.ref('menu/${id}/available').set(${!d.available})">${d.available?'Mark sold out':'Mark available'}</button>
     <button class="alt" onclick="if(confirm('Delete ${d.name.replace(/'/g,'')}?'))db.ref('menu/${id}').remove()">Delete</button></div></div>`).join('')
    : '<p class="muted">No dishes yet. Add your first dish above.</p>';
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
render = function(){ _render(); renderDay(); renderEarnings(); };
document.addEventListener('DOMContentLoaded',()=>{});
const _start = start;
start = function(){
  _start();
  day.value=new Date().toLocaleDateString('en-CA');
  db.ref('menu').on('value',s=>{menu=s.val()||{};renderMenu()});
  db.ref('settings/payment').once('value',s=>{const p=s.val()||{};upi.value=p.upi||'';payee.value=p.payee||''});
};

function saveWifi(){
  db.ref('settings/wifi').set(document.getElementById('wifi').value)
    .then(()=>document.getElementById('wifiMsg').textContent='Saved');
}
