<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Tokentrim: LLM cost optimizer</title>
<meta name="claude:search" content="A prototype LLM API cost calculator. Enter workload lines to see estimated monthly spend and savings from model choice, routing, caching, batch and committed pricing. Prices are editable placeholders.">
<style>
:root{--bg:#f3f6f5;--card:#fff;--ink:#132a2a;--mut:#4d6463;--line:#c9d7d5;--acc:#006d64;--warn:#fff0c2;color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme=light]){--bg:#0e1d1e;--card:#162a2b;--ink:#e6f1ef;--mut:#a3bcb9;--line:#2e4a4a;--acc:#4fd1c1;--warn:#4a3b0c;color-scheme:dark}}
:root[data-theme=dark]{--bg:#0e1d1e;--card:#162a2b;--ink:#e6f1ef;--mut:#a3bcb9;--line:#2e4a4a;--acc:#4fd1c1;--warn:#4a3b0c;color-scheme:dark}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.5 system-ui,sans-serif}
main{max-width:860px;margin:auto;padding:24px 16px}
h1{font-size:clamp(2rem,6vw,3.2rem);line-height:1.05;margin:0 0 8px;letter-spacing:-.03em}
p{color:var(--mut)}
.box{background:var(--card);border:1px solid var(--line);border-radius:8px;padding:16px;margin:12px 0}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(190px,1fr));gap:10px}
label{display:block;font-size:.85rem;color:var(--mut)}
input,select,button{font:inherit;color:var(--ink);background:var(--card);border:1px solid var(--line);border-radius:6px;padding:8px;width:100%}
button{width:auto;cursor:pointer;border-color:var(--acc);margin-top:10px}
:focus-visible{outline:3px solid var(--acc)}
.nums b{display:block;font-size:2rem;color:var(--acc)}
.bar{height:12px;background:var(--acc);border-radius:3px;min-width:1px}
.note{background:var(--warn);color:var(--ink);padding:10px;border-radius:6px}
.scroll{overflow-x:auto}
td,th{padding:4px 10px 4px 0;text-align:left}
</style>
</head>
<body>
<main>
<h1>Find what your LLM bill doesn’t need to cost</h1>
<p>Describe each workload. The estimate updates as you type.</p>
<p class="note">Prototype: all prices and quality tiers below are placeholders. Replace them with checked official figures before relying on any result.</p>
<div id="lines"></div>
<button id="add">Add workload</button>
<section id="out" aria-live="polite"></section>
<details class="box"><summary>Placeholder prices, $ per 1M tokens</summary><div class="scroll"><table id="prices"></table></div></details>
<p>Assumptions: cached input costs 10% of normal (cache write fees ignored), batch is 50% off, Meterline is 20% off list price. “Must stay frontier” lines route 30% of requests to the same provider’s small model, assuming that share is easy. Test this on your own traffic.</p>
</main>
<script>
const KEY='tokentrim';
const providers=['OpenAI','Anthropic','Google','Mistral','DeepSeek','Open-weight (hosted)'];
const tiers={3:'flagship',2:'mid',1:'small'};
const base={3:[5,20],2:[1,5],1:[.15,.6]};
const scale=[1,1.2,.8,.7,.3,.4];
let models=providers.flatMap((p,i)=>[3,2,1].map(t=>({name:p+' '+tiers[t],p,t,in:+(base[t][0]*scale[i]).toFixed(3),out:+(base[t][1]*scale[i]).toFixed(3)})));
const blank=()=>({m:0,req:40000,inT:2000,outT:400,task:'chat',q:'good',pre:50,batch:0});
let lines=[blank()];
try{const s=JSON.parse(localStorage.getItem(KEY));if(s){lines=s.lines;s.prices.forEach((x,i)=>Object.assign(models[i],x))}}catch{}

const $=s=>document.querySelector(s);
const money=n=>'$'+n.toLocaleString('en-US',{maximumFractionDigits:n<100?2:0});
const cost=(l,m,cached=0,batch=0)=>l.req*(l.inT*(1-cached*.9)*m.in+l.outT*m.out)/1e6*(1-batch*.5);

function analyse(l){
  const cur=models[l.m];
  let need={frontier:3,good:2,cheap:1}[l.q];
  if(l.q==='cheap'&&['code generation','agentic'].includes(l.task))need=2;
  const options=models.filter(m=>m.t>=need).sort((a,b)=>cost(l,a)-cost(l,b));
  const best=cost(l,options[0])<cost(l,cur)?options[0]:cur;
  const small=models.find(m=>m.p===best.p&&m.t===1);
  const share=l.q==='frontier'&&cost(l,small)<cost(l,best)?.3:0;
  const mix=(c,b)=>cost(l,best,c,b)*(1-share)+cost(l,small,c,b)*share;
  const pre=l.pre/100,bat=l.batch/100;
  const s=[cost(l,cur),cost(l,best),mix(0,0),mix(pre,0),mix(pre,bat)];
  s.push(s[4]*.8);
  return{s,best,share,options:options.slice(0,3)};
}

function results(){
  const r=lines.map(analyse);
  const sum=i=>r.reduce((a,x)=>a+x.s[i],0);
  const now=sum(0),after=sum(5),save=now-after;
  const levers=['Model change','Routing','Prompt caching','Batch','Meterline discount'].map((n,i)=>[n,sum(i)-sum(i+1)]);
  const msg=save<50?'Your setup is already lean. Switching is unlikely to be worth the effort.':save>1000?'Savings are over $1,000 a month. A call with Meterline could be worth it.':'Try the largest lever first and compare output quality.';
  $('#out').innerHTML=`<div class="box grid nums"><div>Monthly now<b>${money(now)}</b></div><div>Monthly optimised<b>${money(after)}</b></div><div>Annual savings<b>${money(save*12)}</b></div></div><p class="note">${msg}</p>
  <div class="box">${levers.map(([n,v])=>`<div>${n}: ${money(v)} a month<div class="bar" style="width:${save>0?v/save*100:0}%"></div></div>`).join('')}</div>`+
  r.map((x,i)=>`<div class="box"><strong>Workload ${i+1}: ${models[lines[i].m].name} → ${x.best.name}</strong><p>${money(x.s[0])} → ${money(x.s[5])} a month.${x.share?' 30% of requests go to the small model.':''}</p>Cheapest options that meet your requirement, at list price:<ul>${x.options.map(m=>`<li>${m.name}: ${money(cost(lines[i],m))}, ${tiers[m.t]} tier</li>`).join('')}</ul></div>`).join('');
  try{localStorage.setItem(KEY,JSON.stringify({lines,prices:models.map(m=>({in:m.in,out:m.out}))}))}catch{}
}

const opt=(v,t,sel)=>`<option value="${v}"${v==sel?' selected':''}>${t}</option>`;
function form(){
  $('#lines').innerHTML=lines.map((l,i)=>{
    const num=(k,t,max='')=>`<label>${t}<input type="number" min="0" ${max&&'max='+max} data-i="${i}" data-k="${k}" value="${l[k]}"></label>`;
    const sel=(k,t,o)=>`<label>${t}<select data-i="${i}" data-k="${k}">${o.map(([v,n])=>opt(v,n,l[k])).join('')}</select></label>`;
    return `<div class="box"><div class="grid">${sel('m','Current model',models.map((m,j)=>[j,m.name]))}${num('req','Requests per month')}${num('inT','Input tokens per request')}${num('outT','Output tokens per request')}${sel('task','Task',['chat','classification/extraction','summarisation','code generation','RAG/Q&A','agentic'].map(t=>[t,t]))}${sel('q','Quality needed',[['frontier','Must stay frontier'],['good','Good enough is fine'],['cheap','Cheapest that works']])}${num('pre','Repeated input prefix, %',100)}${num('batch','Can wait 24 hours, %',100)}</div>${lines.length>1?`<button data-del="${i}">Remove workload</button>`:''}</div>`;
  }).join('');
}
$('#prices').innerHTML='<tr><th>Model<th>Input<th>Output</tr>'+models.map((m,i)=>`<tr><td>${m.name}`+['in','out'].map(k=>`<td><input type="number" min="0" step="any" aria-label="${m.name} ${k}put price" data-p="${i}" data-k="${k}" value="${m[k]}">`).join('')).join('');

document.addEventListener('input',e=>{
  const{i,p,k}=e.target.dataset;if(!k)return;
  let v=e.target.value;
  if(k!=='task'&&k!=='q'){v=Math.max(0,Number(v)||0);if(k==='pre'||k==='batch')v=Math.min(100,v)}
  (p!==undefined?models[p]:lines[i])[k]=v;results();
});
$('#add').onclick=()=>{lines.push(blank());form();results()};
$('#lines').onclick=e=>{const d=e.target.dataset.del;if(d!==undefined){lines.splice(d,1);form();results()}};
form();results();
</script>
</body>
</html>
