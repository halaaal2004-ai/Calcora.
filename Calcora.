<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>CalcHub – Free Online Calculators</title>
<meta name="description" content="Free online calculators for health, finance, math, everyday life and unit conversion. No sign-up required.">
<style>
:root{--bg:#f5f7fb;--card:#fff;--text:#1b2433;--muted:#667085;--brand:#2563eb;--brand2:#1d4ed8;--line:#e3e8f0;--ok:#e8f0ff;--r:14px}
@media(prefers-color-scheme:dark){:root{--bg:#0f1420;--card:#171e2d;--text:#e8ecf4;--muted:#98a2b3;--brand:#4f8bff;--brand2:#6b9dff;--line:#273049;--ok:#1d2a4a}}
*{box-sizing:border-box}
body{margin:0;font-family:system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;background:var(--bg);color:var(--text);line-height:1.55}
a{color:var(--brand);text-decoration:none}
.wrap{max-width:1100px;margin:0 auto;padding:0 16px}
header{background:var(--card);border-bottom:1px solid var(--line);position:sticky;top:0;z-index:10}
.nav{display:flex;align-items:center;justify-content:space-between;gap:12px;height:60px}
.logo{font-weight:800;font-size:1.3rem;color:var(--text)}.logo span{color:var(--brand)}
nav a{margin-left:18px;color:var(--muted);font-weight:500}nav a:hover{color:var(--brand)}
.hero{text-align:center;padding:42px 0 24px}
.hero h1{font-size:clamp(1.7rem,4.5vw,2.6rem);margin:0 0 8px}
.hero p{color:var(--muted);margin:0 auto 20px;max-width:560px}
.search{width:100%;max-width:520px;padding:14px 18px;border-radius:999px;border:1px solid var(--line);background:var(--card);color:var(--text);font-size:1rem;outline:none}
.search:focus,input:focus,select:focus{border-color:var(--brand);box-shadow:0 0 0 3px var(--ok)}
.chips{display:flex;flex-wrap:wrap;gap:8px;justify-content:center;margin:18px 0}
.chip{border:1px solid var(--line);background:var(--card);color:var(--text);padding:7px 16px;border-radius:999px;cursor:pointer;font-size:.92rem}
.chip.on{background:var(--brand);border-color:var(--brand);color:#fff}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(240px,1fr));gap:14px;margin-bottom:30px}
.tile{background:var(--card);border:1px solid var(--line);border-radius:var(--r);padding:18px;color:var(--text);display:block;transition:.15s}
.tile:hover{transform:translateY(-3px);border-color:var(--brand);box-shadow:0 8px 20px rgba(0,0,0,.08)}
.tile .ic{font-size:1.6rem}.tile h3{margin:6px 0 4px;font-size:1.05rem}.tile p{margin:0;color:var(--muted);font-size:.9rem}
.tag{display:inline-block;font-size:.72rem;color:var(--brand);background:var(--ok);padding:2px 9px;border-radius:99px;margin-top:10px}
.layout{display:grid;grid-template-columns:1fr 300px;gap:22px;padding:26px 0}
@media(max-width:860px){.layout{grid-template-columns:1fr}nav a{margin-left:12px}}
.box{background:var(--card);border:1px solid var(--line);border-radius:var(--r);padding:22px}
.box h1{margin:0 0 4px;font-size:1.6rem}.box .sub{color:var(--muted);margin:0 0 18px}
.fields{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:14px}
label{display:block;font-size:.85rem;font-weight:600;margin-bottom:5px}
input,select,textarea{width:100%;padding:11px 12px;border-radius:10px;border:1px solid var(--line);background:var(--bg);color:var(--text);font-size:1rem;font-family:inherit}
.res{margin-top:20px;background:var(--ok);border-radius:12px;padding:6px 16px}
.row{display:flex;justify-content:space-between;gap:12px;padding:11px 0;border-bottom:1px solid var(--line)}
.row:last-child{border:0}.row b{font-size:1.1rem;color:var(--brand2);text-align:right}
.btn{background:var(--brand);color:#fff;border:0;padding:12px 24px;border-radius:10px;font-size:1rem;cursor:pointer;font-weight:600}
.btn:hover{background:var(--brand2)}
.ghost{background:none;border:1px solid var(--line);color:var(--text);padding:9px 16px;border-radius:10px;cursor:pointer;margin-left:8px}
.ad-slot{background:repeating-linear-gradient(45deg,transparent 0 10px,rgba(128,128,128,.06) 10px 20px);border:1px dashed var(--line);border-radius:10px;display:flex;align-items:center;justify-content:center;color:var(--muted);font-size:.75rem;text-transform:uppercase;letter-spacing:.08em}
.ad-banner{min-height:90px;margin:18px 0}.ad-side{min-height:250px;margin-bottom:18px}
.side h4{margin:0 0 10px}.side a{display:block;padding:6px 0;border-bottom:1px solid var(--line)}
.page h2{margin-top:26px}.page p,.page li{color:var(--muted)}
.empty{text-align:center;color:var(--muted);padding:40px 0}
footer{border-top:1px solid var(--line);background:var(--card);padding:26px 0;color:var(--muted);font-size:.9rem;margin-top:30px}
footer .wrap{display:flex;flex-wrap:wrap;justify-content:space-between;gap:12px}footer a{margin-right:14px}
</style>
</head>
<body>
<header><div class="wrap nav">
  <a class="logo" href="#/">Calc<span>Hub</span></a>
  <nav><a href="#/">Calculators</a><a href="#/about">About</a><a href="#/contact">Contact</a></nav>
</div></header>

<main class="wrap" id="app"></main>

<footer><div class="wrap">
  <div>© <span id="yr"></span> CalcHub. All rights reserved.</div>
  <div><a href="#/about">About</a><a href="#/contact">Contact</a><a href="#/privacy">Privacy Policy</a></div>
</div></footer>

<script>
const $=s=>document.querySelector(s);
const f=(n,d=2)=>isFinite(n)?Number(n).toLocaleString('en-US',{maximumFractionDigits:d}):'—';
const m=n=>isFinite(n)?'$'+Number(n).toLocaleString('en-US',{minimumFractionDigits:2,maximumFractionDigits:2}):'—';
const AD=(c)=>`<div class="ad-slot ${c}" data-ad-slot="${c}">Advertisement</div>`;

/* ---------- unit tables ---------- */
const LEN={Meter:1,Kilometer:1000,Centimeter:.01,Millimeter:.001,Mile:1609.344,Yard:.9144,Foot:.3048,Inch:.0254};
const WGT={Kilogram:1,Gram:.001,Pound:.45359237,Ounce:.0283495231,Ton:1000,Stone:6.35029318};
const opts=o=>Object.keys(o);
const conv=(t)=>[{id:'v',label:'Value',value:1},{id:'a',label:'From',type:'select',options:opts(t),value:opts(t)[0]},{id:'b',label:'To',type:'select',options:opts(t),value:opts(t)[1]}];
const convCalc=t=>v=>{const r=v.v*t[v.a]/t[v.b];return[['Result',f(r,6)+' '+v.b],['Formula',`1 ${v.a} = ${f(t[v.a]/t[v.b],6)} ${v.b}`]]};

/* ---------- calculators ---------- */
const CATS=['Health','Finance','Math','Everyday','Converters'];
const C=[
{id:'bmi',name:'BMI Calculator',cat:'Health',ic:'⚖️',desc:'Check your body mass index.',
 fields:[{id:'w',label:'Weight (kg)',value:70},{id:'h',label:'Height (cm)',value:170}],
 calc:v=>{const b=v.w/Math.pow(v.h/100,2);const c=b<18.5?'Underweight':b<25?'Normal':b<30?'Overweight':'Obese';return[['BMI',f(b,1)],['Category',c]]}},
{id:'bmr',name:'Calorie & BMR Calculator',cat:'Health',ic:'🔥',desc:'Daily calorie needs.',
 fields:[{id:'s',label:'Sex',type:'select',options:['Male','Female'],value:'Male'},{id:'a',label:'Age',value:30},{id:'w',label:'Weight (kg)',value:70},{id:'h',label:'Height (cm)',value:170},
 {id:'act',label:'Activity',type:'select',options:['Sedentary','Light','Moderate','Active','Very active'],value:'Light'}],
 calc:v=>{const b=10*v.w+6.25*v.h-5*v.a+(v.s==='Male'?5:-161);const k={Sedentary:1.2,Light:1.375,Moderate:1.55,Active:1.725,'Very active':1.9}[v.act];return[['BMR',f(b,0)+' kcal/day'],['Maintenance',f(b*k,0)+' kcal/day'],['To lose weight',f(b*k-500,0)+' kcal/day'],['To gain weight',f(b*k+500,0)+' kcal/day']]}},
{id:'loan',name:'Loan Calculator',cat:'Finance',ic:'🏦',desc:'Monthly payment and total interest.',
 fields:[{id:'p',label:'Loan amount ($)',value:20000},{id:'r',label:'Annual rate (%)',value:6.5},{id:'y',label:'Term (years)',value:5}],
 calc:v=>{const n=v.y*12,i=v.r/1200;const pm=i?v.p*i/(1-Math.pow(1+i,-n)):v.p/n;return[['Monthly payment',m(pm)],['Total paid',m(pm*n)],['Total interest',m(pm*n-v.p)]]}},
{id:'compound',name:'Compound Interest Calculator',cat:'Finance',ic:'📈',desc:'See your savings grow.',
 fields:[{id:'p',label:'Principal ($)',value:5000},{id:'r',label:'Annual rate (%)',value:7},{id:'y',label:'Years',value:10},{id:'n',label:'Compounds per year',type:'select',options:['1','4','12','365'],value:'12'},{id:'c',label:'Monthly deposit ($)',value:100}],
 calc:v=>{const n=+v.n,r=v.r/100;const g=Math.pow(1+r/n,n*v.y);const mr=Math.pow(1+r/n,n/12)-1;const fv=v.p*g+(mr?v.c*(Math.pow(1+mr,12*v.y)-1)/mr:v.c*12*v.y);const dep=v.p+v.c*12*v.y;return[['Future value',m(fv)],['Total deposited',m(dep)],['Interest earned',m(fv-dep)]]}},
{id:'simple',name:'Simple Interest Calculator',cat:'Finance',ic:'💰',desc:'Interest without compounding.',
 fields:[{id:'p',label:'Principal ($)',value:1000},{id:'r',label:'Rate (%/year)',value:5},{id:'y',label:'Years',value:3}],
 calc:v=>{const i=v.p*v.r*v.y/100;return[['Interest',m(i)],['Total amount',m(v.p+i)]]}},
{id:'vat',name:'VAT / Sales Tax Calculator',cat:'Finance',ic:'🧾',desc:'Add or remove tax.',
 fields:[{id:'a',label:'Amount',value:100},{id:'r',label:'Tax rate (%)',value:15},{id:'m',label:'Mode',type:'select',options:['Add tax','Remove tax'],value:'Add tax'}],
 calc:v=>{const add=v.m==='Add tax';const net=add?v.a:v.a/(1+v.r/100);const t=net*v.r/100;return[['Net amount',m(net)],['Tax',m(t)],['Gross amount',m(net+t)]]}},
{id:'percent',name:'Percentage Calculator',cat:'Math',ic:'％',desc:'Three common percentage problems.',
 fields:[{id:'mode',label:'Type',type:'select',options:['X% of Y','X is what % of Y','% change from X to Y'],value:'X% of Y'},{id:'x',label:'X',value:20},{id:'y',label:'Y',value:150}],
 calc:v=>v.mode==='X% of Y'?[['Result',f(v.x/100*v.y,4)]]:v.mode==='X is what % of Y'?[['Result',f(v.x/v.y*100,4)+'%']]:[['Change',f((v.y-v.x)/Math.abs(v.x)*100,4)+'%']]},
{id:'avg',name:'Average Calculator',cat:'Math',ic:'∑',desc:'Mean, sum, min and max of a list.',
 fields:[{id:'l',label:'Numbers (comma or space separated)',type:'text',value:'12, 18, 25, 31, 9'}],
 calc:v=>{const a=String(v.l).split(/[\s,;]+/).map(Number).filter(x=>!isNaN(x)&&x!==undefined);if(!a.length||String(v.l).trim()==='')return[['Result','Enter numbers']];const s=a.reduce((x,y)=>x+y,0);const so=[...a].sort((x,y)=>x-y);const md=so.length%2?so[(so.length-1)/2]:(so[so.length/2-1]+so[so.length/2])/2;return[['Count',a.length],['Sum',f(s,6)],['Average',f(s/a.length,6)],['Median',f(md,6)],['Min / Max',f(so[0])+' / '+f(so[so.length-1])]]}},
{id:'age',name:'Age Calculator',cat:'Everyday',ic:'🎂',desc:'Exact age in years, months and days.',
 fields:[{id:'d',label:'Date of birth',type:'date',value:'1995-06-15'}],
 calc:v=>{const b=new Date(v.d),t=new Date();if(isNaN(b)||b>t)return[['Result','Enter a valid past date']];let y=t.getFullYear()-b.getFullYear(),mo=t.getMonth()-b.getMonth(),d=t.getDate()-b.getDate();if(d<0){mo--;d+=new Date(t.getFullYear(),t.getMonth(),0).getDate()}if(mo<0){y--;mo+=12}const days=Math.floor((t-b)/864e5);let nb=new Date(t.getFullYear(),b.getMonth(),b.getDate());if(nb<t)nb.setFullYear(t.getFullYear()+1);return[['Age',`${y} years, ${mo} months, ${d} days`],['Total days',f(days,0)],['Next birthday in',Math.ceil((nb-t)/864e5)+' days']]}},
{id:'datediff',name:'Date Difference Calculator',cat:'Everyday',ic:'📅',desc:'Days between two dates.',
 fields:[{id:'a',label:'Start date',type:'date',value:new Date().toISOString().slice(0,10)},{id:'b',label:'End date',type:'date',value:new Date(Date.now()+30*864e5).toISOString().slice(0,10)}],
 calc:v=>{const a=new Date(v.a),b=new Date(v.b);if(isNaN(a)||isNaN(b))return[['Result','Enter both dates']];const d=Math.round((b-a)/864e5);return[['Days',f(d,0)],['Weeks',f(d/7,2)],['Approx. months',f(d/30.4375,2)]]}},
{id:'tip',name:'Tip Calculator',cat:'Everyday',ic:'🍽️',desc:'Split the bill with tip.',
 fields:[{id:'b',label:'Bill ($)',value:80},{id:'t',label:'Tip (%)',value:15},{id:'n',label:'People',value:2}],
 calc:v=>{const t=v.b*v.t/100;const n=Math.max(1,v.n);return[['Tip',m(t)],['Total',m(v.b+t)],['Per person',m((v.b+t)/n)]]}},
{id:'discount',name:'Discount Calculator',cat:'Everyday',ic:'🏷️',desc:'Sale price and savings.',
 fields:[{id:'p',label:'Original price',value:120},{id:'d',label:'Discount (%)',value:25}],
 calc:v=>{const s=v.p*v.d/100;return[['You save',m(s)],['Final price',m(v.p-s)]]}},
{id:'fuel',name:'Fuel Cost Calculator',cat:'Everyday',ic:'⛽',desc:'Estimate trip fuel cost.',
 fields:[{id:'d',label:'Distance (km)',value:300},{id:'e',label:'Consumption (L/100km)',value:8},{id:'p',label:'Price per liter',value:1.2}],
 calc:v=>{const l=v.d*v.e/100;return[['Fuel needed',f(l,2)+' L'],['Trip cost',m(l*v.p)]]}},
{id:'length',name:'Length Converter',cat:'Converters',ic:'📏',desc:'Meters, miles, feet and more.',fields:conv(LEN),calc:convCalc(LEN)},
{id:'weight',name:'Weight Converter',cat:'Converters',ic:'🏋️',desc:'Kilograms, pounds, ounces and more.',fields:conv(WGT),calc:convCalc(WGT)},
{id:'temp',name:'Temperature Converter',cat:'Converters',ic:'🌡️',desc:'Celsius, Fahrenheit, Kelvin.',
 fields:[{id:'v',label:'Value',value:25},{id:'a',label:'From',type:'select',options:['Celsius','Fahrenheit','Kelvin'],value:'Celsius'},{id:'b',label:'To',type:'select',options:['Celsius','Fahrenheit','Kelvin'],value:'Fahrenheit'}],
 calc:v=>{const c=v.a==='Celsius'?v.v:v.a==='Fahrenheit'?(v.v-32)*5/9:v.v-273.15;const r=v.b==='Celsius'?c:v.b==='Fahrenheit'?c*9/5+32:c+273.15;return[['Result',f(r,4)+' '+v.b]]}}
];

/* ---------- views ---------- */
let state={q:'',cat:'All'};
function home(){
 $('#app').innerHTML=`<section class="hero"><h1>Free Online Calculators</h1><p>Fast, accurate and private. Everything runs in your browser — no sign-up needed.</p>
 <input class="search" id="q" type="search" placeholder="Search calculators…" value="${state.q}" aria-label="Search calculators"></section>
 <div class="chips" id="chips"></div>${AD('ad-banner')}<div class="grid" id="grid"></div>${AD('ad-banner')}`;
 $('#q').oninput=e=>{state.q=e.target.value;list()};list();
}
function list(){
 $('#chips').innerHTML=['All',...CATS].map(c=>`<button class="chip ${state.cat===c?'on':''}" data-c="${c}">${c}</button>`).join('');
 $('#chips').onclick=e=>{const c=e.target.dataset.c;if(c){state.cat=c;list()}};
 const q=state.q.toLowerCase().trim();
 const r=C.filter(c=>(state.cat==='All'||c.cat===state.cat)&&(!q||(c.name+c.desc+c.cat).toLowerCase().includes(q)));
 $('#grid').innerHTML=r.length?r.map(c=>`<a class="tile" href="#/calc/${c.id}"><div class="ic">${c.ic}</div><h3>${c.name}</h3><p>${c.desc}</p><span class="tag">${c.cat}</span></a>`).join(''):'<div class="empty" style="grid-column:1/-1">No calculators found. Try another search.</div>';
}
function calcPage(id){
 const c=C.find(x=>x.id===id);if(!c)return home();
 document.title=c.name+' – CalcHub';
 const fld=c.fields.map(x=>{const t=x.type||'number';
  const inp=t==='select'?`<select id="f_${x.id}">${x.options.map(o=>`<option ${o===x.value?'selected':''}>${o}</option>`).join('')}</select>`:`<input id="f_${x.id}" type="${t}" ${t==='number'?'step="any" inputmode="decimal"':''} value="${x.value}">`;
  return`<div><label for="f_${x.id}">${x.label}</label>${inp}</div>`}).join('');
 const rel=C.filter(x=>x.cat===c.cat&&x.id!==c.id).concat(C.filter(x=>x.cat!==c.cat)).slice(0,6);
 $('#app').innerHTML=`<div class="layout"><div><div class="box"><a href="#/">← All calculators</a><h1>${c.ic} ${c.name}</h1><p class="sub">${c.desc}</p>
 <div class="fields">${fld}</div><div class="res" id="res"></div><div style="margin-top:16px"><button class="btn" id="calc">Calculate</button><button class="ghost" id="reset">Reset</button></div></div>${AD('ad-banner')}</div>
 <aside class="side">${AD('ad-side')}<div class="box"><h4>More calculators</h4>${rel.map(x=>`<a href="#/calc/${x.id}">${x.ic} ${x.name}</a>`).join('')}</div></aside></div>`;
 const read=()=>{const v={};c.fields.forEach(x=>{const e=$('#f_'+x.id);v[x.id]=(x.type==='select'||x.type==='date'||x.type==='text')?e.value:parseFloat(e.value)});return v};
 const run=()=>{const v=read();let out;try{out=Object.values(v).some(x=>typeof x==='number'&&isNaN(x))?[['Result','Please fill in all fields']]:c.calc(v)}catch(e){out=[['Error','Check your input']]}
  $('#res').innerHTML=out.map(r=>`<div class="row"><span>${r[0]}</span><b>${r[1]}</b></div>`).join('')};
 c.fields.forEach(x=>{const e=$('#f_'+x.id);e.oninput=run;e.onchange=run});
 $('#calc').onclick=run;
 $('#reset').onclick=()=>{c.fields.forEach(x=>$('#f_'+x.id).value=x.value);run()};
 run();
}
function page(title,html){document.title=title+' – CalcHub';$('#app').innerHTML=`<div class="layout"><div class="box page"><h1>${title}</h1>${html}</div><aside class="side">${AD('ad-side')}</aside></div>${AD('ad-banner')}`}
const PAGES={
about:()=>page('About Us',`<p>CalcHub provides free, simple and accurate online calculators for health, finance, math, everyday tasks and unit conversion.</p>
<h2>Our mission</h2><p>To make everyday calculations quick and accessible to everyone, on any device, without registration.</p>
<h2>Privacy by design</h2><p>All calculations run directly in your browser. The numbers you enter are never sent to our servers.</p>
<h2>Disclaimer</h2><p>Results are estimates for informational purposes only and are not financial, medical or professional advice.</p>`),
contact:()=>{page('Contact Us',`<p>Have a question, suggestion or a calculator request? Send us a message.</p>
<form id="cf"><div class="fields"><div><label for="cn">Name</label><input id="cn" required></div><div><label for="ce">Email</label><input id="ce" type="email" required></div></div>
<div style="margin:14px 0"><label for="cm">Message</label><textarea id="cm" rows="6" required></textarea></div><button class="btn" type="submit">Send message</button></form>`);
 $('#cf').onsubmit=e=>{e.preventDefault();const to='contact@example.com'; /* TODO: replace with your email or connect a form service */
  location.href=`mailto:${to}?subject=${encodeURIComponent('CalcHub message from '+$('#cn').value)}&body=${encodeURIComponent($('#cm').value+'\n\nFrom: '+$('#ce').value)}`}},
privacy:()=>page('Privacy Policy',`<p>Last updated: ${new Date().toLocaleDateString('en-US',{year:'numeric',month:'long',day:'numeric'})}</p>
<h2>Information we collect</h2><p>We do not require registration and we do not store the values you enter in our calculators. All calculations happen locally in your browser.</p>
<h2>Cookies &amp; advertising</h2><p>We may display ads from third-party advertising partners in the future. These partners may use cookies to serve ads based on your visits to this and other websites. You can opt out through your browser settings or your ad provider's opt-out tools.</p>
<h2>Analytics</h2><p>We may use privacy-respecting analytics to understand how the site is used (pages visited, device type). No personally identifying data is sold.</p>
<h2>Third-party links</h2><p>Our site may link to external websites. We are not responsible for their content or privacy practices.</p>
<h2>Contact</h2><p>For privacy questions, use our <a href="#/contact">contact page</a>.</p>`)
};
function route(){
 const h=location.hash.replace(/^#\/?/,'');const [a,b]=h.split('/');
 document.title='CalcHub – Free Online Calculators';window.scrollTo(0,0);
 if(a==='calc')calcPage(b);else if(PAGES[a])PAGES[a]();else home();
}
addEventListener('hashchange',route);
$('#yr').textContent=new Date().getFullYear();
route();
</script>
</body>
</html>
