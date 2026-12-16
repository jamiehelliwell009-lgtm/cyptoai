# 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#090d16">
<title>CryptoAI</title>
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
<style>
:root{--bg:#090d16;--panel:#111827;--panel2:#172235;--line:#263247;--text:#eef3fb;--muted:#93a2b8;--green:#35d49a;--red:#ff6b78}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--text);font:15px system-ui,sans-serif}
header{padding:20px 17px 14px;position:sticky;top:0;background:#090d16ed;z-index:5;border-bottom:1px solid var(--line)}
.brand{display:flex;align-items:center;justify-content:space-between}
.brand h1{font-size:23px;margin:0}
.brand h1 span{color:var(--green)}
.pill{font-size:11px;color:var(--green);border:1px solid #286b56;border-radius:20px;padding:5px 9px}
nav{display:flex;gap:8px;overflow:auto;padding-top:12px}
nav button{white-space:nowrap;border:1px solid var(--line);background:var(--panel);color:var(--muted);border-radius:10px;padding:9px 12px;font-weight:600}
nav button.active{background:#193a36;color:var(--green)}
main{max-width:900px;margin:auto;padding:17px}
.page{display:none}
.page.active{display:block}
.section-head{display:flex;align-items:center;justify-content:space-between;margin:8px 0 12px}
.section-head h2{font-size:17px;margin:0}
.muted{color:var(--muted)}
.small{font-size:12px}
.grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:11px}
.card{background:var(--panel);border:1px solid var(--line);border-radius:16px;padding:15px;margin-bottom:12px}
.metric{font-size:23px;font-weight:750;margin:5px 0}
.price{font-weight:700}
.up{color:var(--green)}
.down{color:var(--red)}
.rowline{display:flex;align-items:center;justify-content:space-between;padding:12px 0;border-bottom:1px solid var(--line);gap:8px}
.rowline:last-child{border:0}
input,select{width:100%;padding:12px;background:#0b1220;border:1px solid var(--line);border-radius:10px;color:var(--text);font:inherit;margin:6px 0 10px}
button.primary{background:var(--green);color:#07130f;border:0;border-radius:10px;padding:11px 14px;font-weight:750}
button.secondary{background:var(--panel2);color:var(--text);border:1px solid var(--line);border-radius:10px;padding:10px 12px}
button.danger{background:#3a2029;color:#ff9aa4;border:1px solid #6a3540;border-radius:10px;padding:9px 12px}
.actions{display:flex;gap:8px;flex-wrap:wrap}
.chart-wrap{height:260px;position:relative}
.searchrow{display:flex;gap:8px}
.searchrow input{flex:1}
.searchrow button{margin:6px 0 10px}
.notice{background:#172235;border:1px solid #344763;color:#b8c9df;border-radius:12px;padding:12px;font-size:12px;line-height:1.5;margin:12px 0}
footer{text-align:center;color:var(--muted);font-size:11px;padding:25px}
@media(min-width:650px){.grid{grid-template-columns:repeat(3,minmax(0,1fr))}main{padding:24px}}
</style>
</head>
<body>
<header>
<div class="brand">
<h1>Crypto<span>AI</span></h1>
<span class="pill" id="connection">CONNECTING</span>
</div>
<nav id="nav">
<button class="active" data-page="home">Overview</button>
<button data-page="markets">Markets</button>
<button data-page="chart">Charts</button>
<button data-page="news">News</button>
<button data-page="watchlist">Watchlist</button>
<button data-page="paper">Paper trading</button>
</nav>
</header>
<main>
<section id="home" class="page active">
<div class="section-head"><h2>Market overview</h2><span class="small muted" id="updated">Loading prices…</span></div>
<div class="grid" id="summary"><div class="card">Loading market data…</div></div>
<div class="section-head"><h2>Top 3 major coins</h2><span class="small muted">By 24h volume</span></div>
<div class="card" id="majors">Loading…</div>
<div class="section-head"><h2>Top 3 meme coins</h2><span class="small muted">By 24h volume</span></div>
<div class="card" id="memes">Loading…</div>
<div class="notice">Market activity scores describe recent movement and news mentions. They are not predictions or trading signals.</div>
</section>

<section id="markets" class="page">
<div class="section-head"><h2>Explore markets</h2><span class="small muted" id="marketCount">—</span></div>
<div class="searchrow">
<input id="marketSearch" placeholder="Search BTC, ETH, DOGE…">
<button class="secondary" onclick="renderMarkets()">Search</button>
</div>
<div class="card" id="marketList">Loading markets…</div>
</section>

<section id="chart" class="page">
<div class="section-head"><h2>Live price chart</h2></div>
<div class="card">
<label class="small muted">Trading pair</label>
<input id="chartSymbol" value="BTCUSDT">
<label class="small muted">Timeframe</label>
<select id="interval">
<option value="15m">15 minutes</option>
<option value="1h" selected>1 hour</option>
<option value="4h">4 hours</option>
<option value="1d">1 day</option>
</select>
<button class="primary" onclick="loadChart()">Load chart</button>
<div class="metric" id="chartPrice">—</div>
<div class="chart-wrap"><canvas id="priceChart"></canvas></div>
<div class="small muted" id="chartCaption">Historical market data.</div>
</div>
</section>

<section id="news" class="page">
<div class="section-head"><h2>Crypto headlines</h2><button class="secondary" onclick="loadNews()">Refresh</button></div>
<div id="newsList" class="card">Loading headlines…</div>
<div class="notice">Headlines are informational. Check original articles for context.</div>
</section>

<section id="watchlist" class="page">
<div class="section-head"><h2>Your watchlist</h2></div>
<div class="searchrow">
<input id="watchInput" placeholder="Add coin, e.g. SOL">
<button class="primary" onclick="addWatch()">Add</button>
</div>
<div class="card" id="watchList"></div>
</section>

<section id="paper" class="page">
<div class="section-head"><h2>Paper trading simulator</h2><span class="pill">VIRTUAL ONLY</span></div>
<div class="grid">
<div class="card"><div class="small muted">Virtual cash</div><div class="metric" id="cash">£10,000</div></div>
<div class="card"><div class="small muted">Open positions</div><div class="metric" id="positionCount">0</div></div>
</div>
<div class="card">
<h3>Open a demo position</h3>
<label class="small muted">Coin pair</label>
<input id="paperSymbol" value="BTCUSDT">
<label class="small muted">Virtual amount (£)</label>
<input id="paperAmount" type="number" min="1" value="100">
<div class="actions">
<button class="primary" onclick="openPaper()">Open demo position</button>
<button class="secondary" onclick="resetPaper()">Reset simulator</button>
</div>
</div>
<div class="card"><h3>Demo positions</h3><div id="positions">No open positions.</div></div>
<div class="notice">This simulator uses virtual balances only. It does not connect to an exchange account or place real orders.</div>
</section>
</main>
<footer>CryptoAI · Educational market dashboard · Not financial advice</footer>

<script>
const API='https://data-api.binance.vision/api/v3';
const MEMES=['DOGE','SHIB','PEPE','BONK','FLOKI','WIF','BOME','BRETT','TURBO','POPCAT','MEME','NEIRO'];
const MAJORS=['BTC','ETH','BNB','SOL','XRP','ADA','TRX','AVAX','LINK','DOT'];

let markets=[];
let watch=JSON.parse(localStorage.getItem('cryptoai_watch')||'["BTCUSDT","ETHUSDT","DOGEUSDT"]');
let cash=Number(localStorage.getItem('cryptoai_cash')||10000);
let positions=JSON.parse(localStorage.getItem('cryptoai_positions')||'[]');
let chart;

const money=n=>Number(n).toLocaleString('en-GB',{maximumFractionDigits:8});
const pct=n=>`${Number(n)>=0?'+':''}${Number(n).toFixed(2)}%`;
const esc=s=>String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));

async function api(path){
const r=await fetch(API+path);
if(!r.ok)throw Error('Market data request failed ('+r.status+')');
return r.json();
}

function changeClass(n){return Number(n)>=0?'up':'down'}

function coinRow(c){
return `<div class="rowline">
<div><strong>${esc(c.baseAsset||c.symbol.replace('USDT',''))}</strong><div class="small muted">${esc(c.symbol)}</div></div>
<div style="text-align:right"><div class="price">$${money(c.lastPrice)}</div><div class="small ${changeClass(c.priceChangePercent)}">${pct(c.priceChangePercent)}</div></div>
</div>`;
}

async function refresh(){
try{
const [tickers,info]=await Promise.all([
api('/ticker/24hr'),
api('/exchangeInfo?permissions=SPOT')
]);
const allowed=new Set(info.symbols.filter(s=>s.status==='TRADING'&&s.quoteAsset==='USDT').map(s=>s.symbol));
markets=tickers.filter(t=>allowed.has(t.symbol)&&Number(t.lastPrice)>0).map(t=>({...t,baseAsset:t.symbol.slice(0,-4)}));
document.getElementById('connection').textContent='LIVE DATA';
document.getElementById('updated').textContent='Updated '+new Date().toLocaleTimeString('en-GB');
renderHome();renderMarkets();renderWatch();renderPositions();
}catch(e){
document.getElementById('connection').textContent='DATA UNAVAILABLE';
document.getElementById('updated').textContent=e.message;
}
}

function renderHome(){
const btc=markets.find(x=>x.symbol==='BTCUSDT');
const eth=markets.find(x=>x.symbol==='ETHUSDT');
document.getElementById('summary').innerHTML=[
['Bitcoin',btc],['Ethereum',eth]
].map(([name,c])=>`<div class="card"><div class="small muted">${name}</div><div class="metric">${c?'$'+money(c.lastPrice):'—'}</div><div class="${c?changeClass(c.priceChangePercent):''}">${c?pct(c.priceChangePercent):'No data'}</div></div>`).join('');

const rank=list=>markets.filter(c=>list.includes(c.baseAsset)).sort((a,b)=>Number(b.quoteVolume)-Number(a.quoteVolume)).slice(0,3);
document.getElementById('majors').innerHTML=rank(MAJORS).map(coinRow).join('')||'No data';
document.getElementById('memes').innerHTML=rank(MEMES).map(coinRow).join('')||'No data';
}

function renderMarkets(){
const q=(document.getElementById('marketSearch')?.value||'').trim().toUpperCase();
const arr=markets.filter(c=>c.symbol.includes(q)||c.baseAsset.includes(q)).sort((a,b)=>Number(b.quoteVolume)-Number(a.quoteVolume)).slice(0,100);
document.getElementById('marketCount').textContent=arr.length+' shown';
document.getElementById('marketList').innerHTML=arr.map(coinRow).join('')||'No matching USDT markets.';
}

function go(page){
document.querySelectorAll('.page').forEach(p=>p.classList.toggle('active',p.id===page));
document.querySelectorAll('nav button').forEach(b=>b.classList.toggle('active',b.dataset.page===page));
if(page==='watchlist')renderWatch();
if(page==='paper')renderPositions();
if(page==='news'&&!document.getElementById('newsList').dataset.loaded)loadNews();
}

document.getElementById('nav').addEventListener('click',e=>{
const b=e.target.closest('button[data-page]');
if(b)go(b.dataset.page);
});

async function loadChart(){
const symbol=document.getElementById('chartSymbol').value.trim().toUpperCase();
const interval=document.getElementById('interval').value;
if(!/^[A-Z0-9]{3,20}USDT$/.test(symbol)){
alert('Enter a valid USDT pair, e.g. BTCUSDT');return;
}
try{
const d=await api(`/klines?symbol=${encodeURIComponent(symbol)}&interval=${interval}&limit=100`);
const labels=d.map(x=>new Date(x[0]).toLocaleString('en-GB',{month:'short',day:'numeric',hour:'2-digit',minute:'2-digit'}));
const closes=d.map(x=>Number(x[4]));
document.getElementById('chartPrice').textContent='$'+money(closes.at(-1));
if(chart)chart.destroy();
chart=new Chart(document.getElementById('priceChart'),{
type:'line',
data:{labels,datasets:[{data:closes,borderColor:'#35d49a',backgroundColor:'#35d49a18',fill:true,tension:.25,pointRadius:0,borderWidth:2}]},
options:{responsive:true,maintainAspectRatio:false,plugins:{legend:{display:false}},scales:{x:{ticks:{color:'#93a2b8',maxTicksLimit:5},grid:{color:'#263247'}},y:{ticks:{color:'#93a2b8'},grid:{color:'#263247'}}}}
});
document.getElementById('chartCaption').textContent=`${symbol} · ${interval} candles · ${d.length} historical points`;
}catch(e){
document.getElementById('chartCaption').textContent='Could not load this pair. Check the symbol and try again.';
}
}

function addWatch(){
const s=document.getElementById('watchInput').value.trim().toUpperCase();
const pair=s.endsWith('USDT')?s:s+'USDT';
if(!/^[A-Z0-9]{3,20}USDT$/.test(pair)){alert('Enter a coin symbol, e.g. SOL');return}
if(!watch.includes(pair))watch.push(pair);
localStorage.setItem('cryptoai_watch',JSON.stringify(watch));
document.getElementById('watchInput').value='';
renderWatch();
}

function renderWatch(){
document.getElementById('watchList').innerHTML=watch.map(s=>{
const c=markets.find(x=>x.symbol===s);
return `<div class="rowline"><div><strong>${esc(s)}</strong><div class="small muted">${c?'$'+money(c.lastPrice):'Price unavailable'}</div></div><div class="actions"><button class="secondary" onclick="document.getElementById('chartSymbol').value='${esc(s)}';go('chart');loadChart()">Chart</button><button class="danger" onclick="removeWatch('${esc(s)}')">Remove</button></div></div>`;
}).join('')||'Your watchlist is empty.';
}

function removeWatch(s){
watch=watch.filter(x=>x!==s);
localStorage.setItem('cryptoai_watch',JSON.stringify(watch));
renderWatch();
}

function savePaper(){
localStorage.setItem('cryptoai_cash',String(cash));
localStorage.setItem('cryptoai_positions',JSON.stringify(positions));
}

function openPaper(){
const s=document.getElementById('paperSymbol').value.trim().toUpperCase();
const amount=Number(document.getElementById('paperAmount').value);
const c=markets.find(x=>x.symbol===s);
if(!c){alert('Pair not found. Try BTCUSDT.');return}
if(!Number.isFinite(amount)||amount<=0||amount>cash){alert('Enter an amount within your virtual cash balance.');return}
positions.push({id:Date.now(),symbol:s,amount,entry:Number(c.lastPrice)});
cash-=amount;
savePaper();
renderPositions();
}

function closePaper(id){
const p=positions.find(x=>x.id===id);
if(!p)return;
const c=markets.find(x=>x.symbol===p.symbol);
if(!c)return;
cash+=p.amount*Number(c.lastPrice)/p.entry;
positions=positions.filter(x=>x.id!==id);
savePaper();
renderPositions();
}

function renderPositions(){
document.getElementById('cash').textContent='£'+money(cash);
document.getElementById('positionCount').textContent=positions.length;
document.getElementById('positions').innerHTML=positions.map(p=>{
const c=markets.find(x=>x.symbol===p.symbol);
const now=c?Number(c.lastPrice):p.entry;
const val=p.amount*now/p.entry;
const profit=val-p.amount;
return `<div class="rowline"><div><strong>${esc(p.symbol)}</strong><div class="small muted">Demo amount £${money(p.amount)} · Entry $${money(p.entry)}</div><div class="${changeClass(profit)} small">Demo value £${money(val)} (${profit>=0?'+':''}£${money(profit)})</div></div><button class="secondary" onclick="closePaper(${p.id})">Close demo</button></div>`;
}).join('')||'No open positions.';
}

function resetPaper(){
if(!confirm('Reset all virtual positions and restore £10,000 demo cash?'))return;
cash=10000;positions=[];savePaper();renderPositions();
}

async function loadNews(){
const box=document.getElementById('newsList');
box.textContent='Loading headlines…';
const feeds=['https://www.coindesk.com/arc/outboundfeeds/rss/','https://cointelegraph.com/rss'];
try{
const all=await Promise.all(feeds.map(async u=>{
const r=await fetch('https://api.rss2json.com/v1/api.json?rss_url='+encodeURIComponent(u));
if(!r.ok)throw Error();
return r.json();
}));
const items=all.flatMap(x=>x.items||[]).sort((a,b)=>new Date(b.pubDate)-new Date(a.pubDate)).slice(0,15);
if(!items.length)throw Error();
box.innerHTML=items.map(x=>`<div class="rowline"><div><a href="${esc(x.link)}" target="_blank" rel="noopener" style="color:var(--text);text-decoration:none;font-weight:650">${esc(x.title)}</a><div class="small muted">${esc(x.author||'Crypto news')} · ${new Date(x.pubDate).toLocaleString('en-GB')}</div></div></div>`).join('');
box.dataset.loaded='1';
}catch(e){
box.innerHTML='Headlines could not load right now. Try refreshing later.';
}
}

refresh();
loadChart();
setInterval(refresh,60000);
</script>
</body>
</html>
