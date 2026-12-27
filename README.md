# shinari25.github.io

<!doctype html>
<html lang="ja">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>KPR - KIT Power Ranking</title>
<style>
:root{--bg:#fff;--fg:#1a1a1a;--mut:#6b6b76;--card:#f4f4f7;--bd:#d8d8de;--ac:#2563eb;--acfg:#fff}
@media(prefers-color-scheme:dark){:root{--bg:#16161a;--fg:#ececf0;--mut:#9a9aa6;--card:#212127;--bd:#383840;--ac:#6ea0ff;--acfg:#101015}}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--fg);font:15px/1.6 system-ui,"Hiragino Sans","Yu Gothic",sans-serif}
main{max-width:860px;margin:0 auto;padding:24px 16px 64px}
h1{font-size:22px;margin:0 0 4px}
.sub{color:var(--mut);margin:0 0 20px;font-size:13px}
.card{background:var(--card);border:1px solid var(--bd);border-radius:10px;padding:16px;margin-bottom:16px}
label{display:block;font-size:13px;color:var(--mut);margin:10px 0 4px}
input,textarea,select{width:100%;padding:8px 10px;border:1px solid var(--bd);border-radius:6px;background:var(--bg);color:var(--fg);font:inherit}
textarea{min-height:90px;font-family:ui-monospace,monospace;font-size:13px}
.row{display:grid;grid-template-columns:repeat(auto-fit,minmax(170px,1fr));gap:12px}
@media(max-width:560px){.row{grid-template-columns:1fr}}
button{background:var(--ac);color:var(--acfg);border:0;border-radius:6px;padding:9px 18px;font:inherit;font-weight:600;cursor:pointer}
button.sec{background:transparent;color:var(--ac);border:1px solid var(--ac)}
button:disabled{opacity:.5;cursor:wait}
#log{font-size:13px;color:var(--mut);white-space:pre-wrap;margin-top:10px}
#err{color:#d33;font-size:13px;margin-top:10px;white-space:pre-wrap}
.tw{overflow-x:auto}
table{border-collapse:collapse;width:100%;font-size:14px}
th,td{padding:6px 10px;text-align:right;border-bottom:1px solid var(--bd);white-space:nowrap}
th:nth-child(2),td:nth-child(2){text-align:left}
th{color:var(--mut);font-weight:600;font-size:12px}
.h2h{display:grid;grid-template-columns:1fr 1fr;gap:12px}
#h2hout{margin-top:10px;font-size:16px;font-weight:600}
.hide{display:none}
input[type=checkbox]{width:auto}
.ev{display:flex;gap:8px;align-items:center;padding:6px 0;border-bottom:1px solid var(--bd);font-size:14px}
.ev span{flex:1;min-width:0;overflow-wrap:anywhere}
.ev button{padding:3px 10px;font-size:12px}
.c{cursor:pointer}.c:hover{background:var(--bd)}
.tl2 th:first-child,.tl2 td:first-child,.ts th:nth-child(4),.ts td:nth-child(4){text-align:left}
.lk{color:var(--ac);cursor:pointer;text-decoration:underline}
.tl th:nth-child(2),.tl td:nth-child(2){text-align:right}
.tl th:first-child,.tl td:first-child{text-align:left}
h2{font-size:18px;margin:0 0 4px}h3{font-size:14px;margin:16px 0 6px;color:var(--mut)}
.bar{display:flex;gap:8px;flex-wrap:wrap;margin-top:12px}
</style>
</head>
<body>
<main>
<h1>KPR <span style="font-size:14px;font-weight:400;color:var(--mut)">KIT Power Ranking</span></h1>
<p class="sub">イベントURLから対戦結果を取得し、SPSP(spsp.games)の方式を参考に、順位評価と直対評価(Glicko2)の順位を平均した総合順位を計算します。通信はすべてこのブラウザからstart.ggへ直接行われます。順位表の行をクリックすると選手ページが開きます。</p>

<div class="card">
  <label for="tok">start.gg APIトークン(Settings → Developer Settings で発行。このブラウザ内にのみ保存)</label>
  <input id="tok" type="password" autocomplete="off">
  <label for="urls">イベントURL(1行に1つ、複数可。追加したイベントは保存され、次回以降は貼り直し不要)</label>
  <textarea id="urls" placeholder="https://www.start.gg/tournament/xxxx/event/yyyy"></textarea>
  <div class="row">
    <div><label for="win">直対評価: 最高値を取る期間(日)</label><input id="win" type="number" min="1" value="180"></div>
    <div><label for="mg">表示する最小試合数</label><input id="mg" type="number" min="0" value="3"></div>
  </div>
  <p style="margin:14px 0 0"><button id="go">取得して保存</button></p>
  <div id="log"></div><div id="err"></div>
</div>

<div class="card">
  <strong id="evcount"></strong>
  <div id="evs"></div>
  <div class="bar"><button class="sec" id="exp">JSON書き出し</button><button class="sec" id="imp">JSON読み込み</button><input id="impf" type="file" accept=".json" class="hide"></div>
  <div class="sub" style="margin:8px 0 0">チェックを外したイベントは集計から除外されます。データはこのブラウザに保存されるため、バックアップ用にJSON書き出しも使えます。</div>
</div>

<div id="ep" class="card hide"></div>

<div id="res" class="hide">
  <div id="pl" class="card hide"></div>
  <div class="card">
    <div class="bar" id="tabs" style="margin:0 0 12px"></div>
    <div id="vdesc" class="sub" style="margin:0 0 8px"></div>
    <div class="tw"><table><thead id="th"></thead><tbody id="tb"></tbody></table></div>
    <p style="margin:14px 0 0"><button class="sec" id="csv">CSVを保存</button></p>
  </div>
  <div class="card">
    <strong>直接対決</strong>
    <div class="h2h"><div><label>選手A</label><select id="pa"></select></div><div><label>選手B</label><select id="pb"></select></div></div>
    <div id="h2hout"></div>
  </div>
</div>
</main>

<script>
const API="https://api.start.gg/gql/alpha";
const SETS=`query($slug:String!,$page:Int!,$pp:Int!){event(slug:$slug){name startAt tournament{name} sets(page:$page,perPage:$pp,sortType:STANDARD){pageInfo{totalPages} nodes{winnerId completedAt fullRoundText slots{entrant{id participants{player{id gamerTag}}} standing{stats{score{value}}}}}}}}`;
const STD=`query($slug:String!,$page:Int!,$pp:Int!){event(slug:$slug){standings(query:{page:$page,perPage:$pp}){pageInfo{totalPages} nodes{placement entrant{participants{player{id gamerTag}}}}}}}`;
const $=id=>document.getElementById(id);
const sleep=ms=>new Promise(r=>setTimeout(r,ms));
const log=t=>{$("log").textContent+=t+"\n"};
let rows=[],matches=[],lastEvs=[],curPid=null,curEv=null;
let DB={events:{},tags:{}};
try{const d=JSON.parse(localStorage.getItem("sgg_db"));if(d&&d.events)DB=d}catch(e){}
const saveDB=()=>{try{localStorage.setItem("sgg_db",JSON.stringify(DB))}catch(e){$("err").textContent="保存に失敗しました(容量超過の可能性)。JSON書き出しでバックアップしてください。"}};

try{$("tok").value=localStorage.getItem("sgg_tok")||""}catch(e){}

const slugOf=u=>{const m=u.match(/(tournament\/[^\/?#\s]+\/event\/[^\/?#\s]+)/);return m&&m[1]};

async function gql(q,v,tok){
  for(let i=0;i<6;i++){
    const r=await fetch(API,{method:"POST",headers:{"Content-Type":"application/json",Authorization:"Bearer "+tok},body:JSON.stringify({query:q,variables:v})});
    if(r.status==429||r.status>=500){await sleep(1000*2**i);continue}
    if(!r.ok)throw new Error("HTTP "+r.status+(r.status==401?"(トークンを確認してください)":""));
    const d=await r.json();
    if(d.errors)throw new Error(JSON.stringify(d.errors));
    return d.data;
  }
  throw new Error("リトライ上限に達しました");
}

const single=e=>{
  const p=e&&e.participants;
  return p&&p.length==1&&p[0].player?{id:p[0].player.id,tag:p[0].player.gamerTag}:null;
};

async function fetchEvent(url,tok,tags){
  const slug=slugOf(url);
  if(!slug)throw new Error("イベントURLとして解釈できません: "+url);
  const ms=[],st={};
  let page=1,total=1,name="",t0=null;
  while(page<=total){
    const ev=(await gql(SETS,{slug,page,pp:40},tok)).event;
    if(!ev)throw new Error("イベントが見つかりません: "+slug);
    name=ev.tournament.name+" / "+ev.name;t0=ev.startAt;
    total=ev.sets.pageInfo.totalPages||1;
    for(const s of ev.sets.nodes||[]){
      if(!s.slots||s.slots.length!=2||!s.winnerId)continue;
      const a=s.slots.map(x=>single(x.entrant));
      if(!a[0]||!a[1])continue;
      const sc=s.slots.map(x=>{const v=x.standing&&x.standing.stats&&x.standing.stats.score;return v?v.value:null});
      if(sc.some(v=>v!=null&&v<0))continue; // DQ
      a.forEach(p=>tags[p.id]=p.tag);
      const w=s.slots[0].entrant.id==s.winnerId?0:s.slots[1].entrant.id==s.winnerId?1:-1;
      if(w<0||a[0].id==a[1].id)continue;
      ms.push({w:a[w].id,l:a[1-w].id,t:s.completedAt,rd:s.fullRoundText||null,ws:sc[w],ls:sc[1-w]});
    }
    page++;
  }
  page=1;total=1;
  while(page<=total){
    const s=(await gql(STD,{slug,page,pp:100},tok)).event.standings;
    total=s.pageInfo.totalPages||1;
    for(const n of s.nodes||[]){const p=single(n.entrant);if(p&&n.placement){st[p.id]=n.placement;tags[p.id]=p.tag}}
    page++;
  }
  return{ms,st,name,t0};
}

// ---- core ----
const GSC=173.7178;
const gF=p=>1/Math.sqrt(1+3*p*p/(Math.PI*Math.PI));
// Glicko2: 1試合=1レーティング期間。me/op = {mu,phi,sigma}(opは更新前の値)
function g2update(me,op,s,tau){
  const gj=gF(op.phi),Ej=1/(1+Math.exp(-gj*(me.mu-op.mu)));
  const v=1/(gj*gj*Ej*(1-Ej)),delta=v*gj*(s-Ej),a=Math.log(me.sigma*me.sigma),p2=me.phi*me.phi;
  const f=x=>{const ex=Math.exp(x);return ex*(delta*delta-p2-v-ex)/(2*Math.pow(p2+v+ex,2))-(x-a)/(tau*tau)};
  let A=a,B;
  if(delta*delta>p2+v)B=Math.log(delta*delta-p2-v);
  else{let k=1;while(f(a-k*tau)<0)k++;B=a-k*tau}
  let fA=f(A),fB=f(B);
  while(Math.abs(B-A)>1e-6){const C=A+(A-B)*fA/(fB-fA),fC=f(C);if(fC*fB<=0){A=B;fA=fB}else fA/=2;B=C;fB=fC}
  const sigma=Math.exp(A/2),phiS=Math.sqrt(p2+sigma*sigma),phi=1/Math.sqrt(1/(phiS*phiS)+1/v);
  return{mu:me.mu+phi*phi*gj*(s-Ej),phi,sigma};
}
const FY_SHR=0.5; // 年度が変わるごとに、レートの初期値(1500)からの差にかける係数
function shrinkAll(P,n){const k=Math.pow(FY_SHR,n);for(const p of P.values())p.rho=1500+(p.rho-1500)*k}
function runGlicko(evs,ref){
  const all=[];
  for(const e of evs)for(const m of e.ms)all.push({w:m.w,l:m.l,t:m.t||e.t});
  all.sort((a,b)=>a.t-b.t);
  const P=new Map();
  const get=id=>{if(!P.has(id))P.set(id,{rho:1500,rd:350,sig:.06,last:null,hist:[],w:0,l:0});return P.get(id)};
  const infl=(p,t)=>{ // 復帰加算
    if(p.last==null)return;
    const d=(t-p.last)/86400;if(d<=30)return;
    p.rd=Math.max(p.rd,128/(1+Math.exp(-(d-540)/180)));
  };
  let cfy=null;
  for(const m of all){
    const fy=fyOf(m.t);
    if(cfy==null)cfy=fy;else if(fy>cfy){shrinkAll(P,fy-cfy);cfy=fy}
    const a=get(m.w),b=get(m.l);
    infl(a,m.t);infl(b,m.t);
    const A={mu:(a.rho-1500)/GSC,phi:a.rd/GSC,sigma:a.sig},B={mu:(b.rho-1500)/GSC,phi:b.rd/GSC,sigma:b.sig};
    const nA=g2update(A,B,1,.5),nB=g2update(B,A,0,.5);
    a.rho=nA.mu*GSC+1500;a.rd=nA.phi*GSC;a.sig=nA.sigma;
    b.rho=nB.mu*GSC+1500;b.rd=nB.phi*GSC;b.sig=nB.sigma;
    a.last=b.last=m.t;a.hist.push([m.t,a.rho]);b.hist.push([m.t,b.rho]);a.w++;b.l++;
  }
  if(cfy!=null&&fyOf(ref)>cfy)shrinkAll(P,fyOf(ref)-cfy);
  return P;
}
const btMax=(p,ref,days)=>{ // 過去の値も、年度をまたいだ分だけ同じ縮小をかけて比較
  let m=p.rho;const fr=fyOf(ref);
  for(const [t,r] of p.hist)if(t>=ref-days*86400){const v=1500+(r-1500)*Math.pow(FY_SHR,Math.max(0,fr-fyOf(t)));if(v>m)m=v}
  return m;
};
// 最終順位 → 敗者復活ラウンド段
function tierOf(p){
  if(p<=4)return p-1;
  let tier=4,start=5,size=2;
  for(;;){
    if(p<start+size)return tier;start+=size;tier++;
    if(p<start+size)return tier;start+=size;tier++;size*=2;
  }
}
const FY_MUL=0.5; // 年度が1つ変わるごとに素点へかける係数(4月始まり)
const fyOf=t=>{const d=new Date(t*1000);return d.getFullYear()-(d.getMonth()<3?1:0)};
function computeRanking(events,tags,o){
  const evs=[];
  for(const e of events){
    const matched=new Set();
    for(const m of e.ms){matched.add(m.w);matched.add(m.l)}
    const ent=[];
    for(const id in e.st){const p=e.st[id];if(e.ms.length&&p>2&&!matched.has(+id))continue;ent.push({id:+id,p})} // 暗黙DQ除外
    if(ent.length<o.minN)continue;
    let t=e.t0||0;
    if(!t)for(const m of e.ms)t=Math.max(t,m.t||0);
    if(!t)t=Math.floor((e.at||0)/1000);
    evs.push({ms:e.ms,ent,n:ent.length,t,name:e.name,slug:e.slug});
  }
  const matches=evs.flatMap(e=>e.ms);
  if(!matches.length)return{rows:[],matches,evs:[]};
  const ref=Math.max(...evs.map(e=>e.t));
  const P=runGlicko(evs,ref);
  let mx=-Infinity;for(const p of P.values())mx=Math.max(mx,p.rho);
  const shift=mx-2500,R=id=>P.has(id)?P.get(id).rho-shift:1500;
  const val=r=>Math.log2(1+Math.pow(10,(r-o.prm.base)/400));
  const pts=new Map();
  for(const e of evs){
    const n=e.n,nT=tierOf(n);
    const rs=e.ent.map(x=>R(x.id)).sort((a,b)=>b-a); // シード=レート順で代用
    const rwSeed=rs.map((_,i)=>Math.max(0,nT-tierOf(i+1)));
    const cum=[0];
    for(let j=1;j<=nT;j++){
      let sum=0,c=0;
      for(let i=1;i<n;i++)if(rwSeed[i]>=j-1){sum+=val(Math.max(rs[i],o.prm.floor));c++} // 最上位は除外
      cum[j]=cum[j-1]+.01+(c?sum/c:0);
    }
    const yf=Math.pow(FY_MUL,Math.max(0,fyOf(ref)-fyOf(e.t))),sz=Math.sqrt(Math.log2(n)),dec=Math.pow(.96,Math.max(0,(ref-e.t)/86400)/30);
    for(const x of e.ent){
      const rw=Math.max(0,nT-tierOf(x.p));
      if(!pts.has(x.id))pts.set(x.id,[]);
      pts.get(x.id).push({v:cum[rw]*sz*yf*dec,raw:cum[rw]*sz,yf,slug:e.slug});
    }
  }
  const S=new Map(),BK=new Map();
  for(const [id,arr] of pts){
    arr.sort((a,b)=>b.v-a.v);let s=0;
    arr.forEach((x,i)=>{x.wt=i+1<=o.prm.top?1:Math.pow(.3,i+1-o.prm.top);x.c=x.v*x.wt;s+=x.c});
    S.set(id,s);BK.set(id,arr);
  }
  const ids=[...new Set([...P.keys(),...S.keys()])];
  const bt=new Map(ids.map(id=>[id,P.has(id)?btMax(P.get(id),ref,o.win):null]));
  const rank=m=>{const r=new Map();ids.filter(id=>m.get(id)!=null).sort((a,b)=>m.get(b)-m.get(a)).forEach((id,i)=>r.set(id,i+1));return r};
  const rR=rank(S),rB=rank(bt),N=ids.length+1;
  const rows=ids.map(id=>{
    const a=rR.get(id)||N,b=rB.get(id)||N,p=P.get(id);
    return{id,tag:tags[id]||String(id),rk:a,bt:b,avg:(a+b)/2,rkScore:S.has(id)?S.get(id)*17.5:null,bt180:bt.get(id),rho:p?p.rho:null,rd:p?p.rd:null,w:p?p.w:0,l:p?p.l:0,brk:BK.get(id)||[]};
  });
  rows.sort((x,y)=>x.avg-y.avg||x.bt-y.bt);
  return{rows,matches,evs};
}
// ---- end core ----

function h2h(a,b){
  let x=0,y=0;
  for(const m of matches){if(m.w==a&&m.l==b)x++;else if(m.w==b&&m.l==a)y++}
  return[x,y];
}
function showH2H(){
  const a=+$("pa").value,b=+$("pb").value;
  const ta=$("pa").selectedOptions[0].textContent,tb=$("pb").selectedOptions[0].textContent;
  const [x,y]=h2h(a,b);
  $("h2hout").textContent=a==b?"":`${ta} ${x} - ${y} ${tb}`;
}

const el=(t,txt,cls)=>{const e=document.createElement(t);if(txt!=null)e.textContent=txt;if(cls)e.className=cls;return e};
function tbl(heads,data,cls){
  const t=el("table",null,cls||"tl"),hr=el("tr");
  heads.forEach(x=>hr.appendChild(el("th",x)));
  t.appendChild(el("thead")).appendChild(hr);
  const b=el("tbody");
  data.forEach(r=>{const tr=el("tr");r.forEach(c=>{const td=el("td");if(c instanceof Node)td.appendChild(c);else td.textContent=c;tr.appendChild(td)});b.appendChild(tr)});
  t.appendChild(b);const w=el("div",null,"tw");w.appendChild(t);return w;
}
const evLink=(slug,name)=>{const c=el("span",name||"(名称不明)","lk");c.onclick=()=>showEvent(slug);return c};
function showEvent(slug,keep){
  const e=DB.events[slug],box=$("ep");
  if(!e){curEv=null;box.classList.add("hide");return}
  curEv=slug;box.textContent="";box.classList.remove("hide");
  const hd=el("div",null,"bar");hd.style.cssText="justify-content:space-between;align-items:center;margin:0";
  hd.append(el("h2",e.name));
  const cl=el("button","閉じる","sec");cl.onclick=()=>{curEv=null;box.classList.add("hide")};
  hd.append(cl);box.append(hd);
  let t=e.t0||0;if(!t)for(const m of e.ms)t=Math.max(t,m.t||0);if(!t)t=Math.floor(e.at/1000);
  box.append(el("div",`開催日 ${new Date(t*1000).toLocaleDateString()} / 順位登録 ${Object.keys(e.st).length}人 / 試合 ${e.ms.length}件`+(e.off?" / 集計から除外中":"")));
  const byId=new Map(rows.map(x=>[x.id,x]));
  const pc=id=>{const c=el("span",DB.tags[id]||String(id));if(byId.has(+id)){c.className="lk";c.onclick=()=>showPlayer(id)}return c};
  const sd=Object.entries(e.st).sort((a,b)=>a[1]-b[1]).map(([id,p])=>[p+"位",pc(id),byId.has(+id)?byId.get(+id).rank+"位":"-"]);
  box.append(el("h3","最終順位"));
  box.append(tbl(["順位","選手","総合順位"],sd,"tl2"));
  const ms=[...e.ms].sort((a,b)=>(a.t||0)-(b.t||0)).map(m=>[m.rd||"-",pc(m.w),m.ws!=null&&m.ls!=null?m.ws+" - "+m.ls:"-",pc(m.l)]);
  box.append(el("h3","試合結果("+ms.length+"件・時系列)"));
  box.append(tbl(["ラウンド","勝者","スコア","敗者"],ms,"tl2 ts"));
  if(e.ms.some(m=>m.rd==null&&m.ws==null))box.append(el("div","ラウンドとスコアは、このイベントを「再取得」すると表示されます。","sub"));
  if(!keep)box.scrollIntoView({behavior:"smooth",block:"start"});
}
function showPlayer(id,keep){
  const box=$("pl"),byId=new Map(rows.map(x=>[x.id,x])),r=byId.get(+id);
  if(!r){curPid=null;box.classList.add("hide");return}
  curPid=r.id;box.textContent="";box.classList.remove("hide");
  const hd=el("div",null,"bar");hd.style.cssText="justify-content:space-between;align-items:center;margin:0";
  hd.append(el("h2",r.tag));
  const cl=el("button","閉じる","sec");cl.onclick=()=>{curPid=null;box.classList.add("hide")};
  hd.append(cl);box.append(hd);
  box.append(el("div",`総合 ${r.rank}位 / 順位評価 ${r.rk}位(${f1(r.rkScore,0)}pt) / 直対評価 ${r.bt}位(最高値 ${f1(r.bt180,1)}・内部レート ${f1(r.rho,1)}) / ${r.w}勝${r.l}敗`));
  // 出場大会
  const ev=[];
  for(const e of lastEvs){
    const x=e.ent.find(q=>q.id==r.id);
    let w=0,l=0;
    for(const m of e.ms){if(m.w==r.id)w++;else if(m.l==r.id)l++}
    const b=r.brk.find(q=>q.slug==e.slug);
    if(x||w+l)ev.push([e.t,evLink(e.slug,e.name),new Date(e.t*1000).toLocaleDateString(),x?x.p+"位":"-",e.n+"人",w+"-"+l,
      b?f1(b.raw*17.5,1):"-",b?"×"+b.yf.toFixed(2):"-",b?f1(b.v*17.5,1):"-",b?"×"+b.wt.toFixed(2):"-",b?f1(b.c*17.5,1):"-"]);
  }
  ev.sort((a,b)=>b[0]-a[0]);
  box.append(el("h3","出場大会("+ev.length+"件)"));
  box.append(tbl(["大会","開催日","最終順位","参加者","勝-敗","素点","年度係数","時間減衰後","係数","獲得pt"],ev.map(x=>x.slice(1))));
  box.append(el("div",`獲得pt = 素点×年度係数(年度が変わるごとに×0.5・4月始まり)×時間減衰×係数(減衰後の高い順に上位${PRM.top}件は×1、以降は×0.3ずつ重ねて減衰)。合計 ${f1(r.rkScore,1)}pt`,"sub"));
  // 直接対決
  const op=new Map();
  for(const m of matches){
    if(m.w!=r.id&&m.l!=r.id)continue;
    const o=m.w==r.id?m.l:m.w,v=op.get(o)||[0,0];
    v[m.w==r.id?0:1]++;op.set(o,v);
  }
  const od=[...op].sort((a,b)=>(b[1][0]+b[1][1])-(a[1][0]+a[1][1])||b[1][0]-a[1][0]).map(([o,[w,l]])=>{
    const nm=DB.tags[o]||String(o),ro=byId.get(o),c=el("span",nm);
    if(ro){c.className="lk";c.onclick=()=>showPlayer(o)}
    return[c,w+"-"+l,ro?ro.rank+"位":"-"];
  });
  box.append(el("h3","直接対決("+od.length+"人)"));
  box.append(tbl(["対戦相手","勝-敗","相手の総合順位"],od));
  if(!keep)box.scrollIntoView({behavior:"smooth",block:"start"});
}
const f1=(v,d)=>v==null?"-":v.toFixed(d);
const pct=r=>r.w+r.l?(100*r.w/(r.w+r.l)).toFixed(0)+"%":"-";
const VIEWS={
  total:{name:"総合",desc:"順位評価の順位と直対評価の順位の平均で並べています。",
    h:["総合","名前","順位評価","直対評価","直対最高値","順位pt","勝","敗"],
    list:()=>rows,
    row:r=>[r.rank,r.tag,r.rk+"位",r.bt+"位",f1(r.bt180,1),f1(r.rkScore,0),r.w,r.l]},
  rank:{name:"順位評価",desc:"大会での最終順位から算出したポイントの順位表です(年度係数・時間減衰・位置減衰込み)。",
    h:["順位","名前","順位評価pt","出場大会数","最高獲得pt","総合順位"],
    list:()=>rows.filter(r=>r.rkScore!=null).sort((a,b)=>a.rk-b.rk),
    row:r=>[r.rk,r.tag,f1(r.rkScore,1),r.brk.length,f1(Math.max(...r.brk.map(x=>x.c))*17.5,1),r.rank+"位"]},
  bt:{name:"直接対決",desc:"試合結果から算出したGlicko2レートの順位表です。順位は直近の最高値で決まります。年度が変わるごとに、レートの初期値(1500)からの差を半分にしています。",
    h:["順位","名前","最高値","現在レート","RD","勝","敗","勝率","総合順位"],
    list:()=>rows.filter(r=>r.bt180!=null).sort((a,b)=>a.bt-b.bt),
    row:r=>[r.bt,r.tag,f1(r.bt180,1),f1(r.rho,1),f1(r.rd,0),r.w,r.l,pct(r),r.rank+"位"]}
};
let view="total";
function renderTable(){
  const V=VIEWS[view],tabs=$("tabs");tabs.textContent="";
  for(const k in VIEWS){
    const b=el("button",VIEWS[k].name,k==view?"":"sec");
    b.onclick=()=>{view=k;renderTable()};tabs.appendChild(b);
  }
  const L=V.list();
  $("vdesc").textContent=V.desc+(view=="total"?"":" 最小試合数に満たない選手は非表示のため、順位が飛ぶことがあります。")+" 行をクリックで選手ページ。";
  const th=$("th");th.textContent="";
  const hr=el("tr");V.h.forEach(x=>hr.appendChild(el("th",x)));th.appendChild(hr);
  const tb=$("tb");tb.textContent="";
  L.forEach(r=>{
    const tr=el("tr",null,"c");tr.onclick=()=>showPlayer(r.id);
    V.row(r).forEach(v=>tr.appendChild(el("td",v)));
    tb.appendChild(tr);
  });
}
function render(){
  renderTable();
  for(const id of ["pa","pb"]){
    const s=$(id);s.textContent="";
    rows.forEach(r=>{const o=document.createElement("option");o.value=r.id;o.textContent=r.tag;s.appendChild(o)});
  }
  if(rows.length>1)$("pb").selectedIndex=1;
  showH2H();
  $("res").classList.remove("hide");
}

async function addEvent(url,tok){
  const slug=slugOf(url),tags={};
  const e=await fetchEvent(url,tok,tags);
  DB.events[slug]={name:e.name,t0:e.t0,ms:e.ms,st:e.st,at:Date.now()};
  Object.assign(DB.tags,tags);
  saveDB();renderEvents();
  log(`保存: ${e.name}(試合${e.ms.length}件, 順位${Object.keys(e.st).length}人)`);
}
function getTok(){
  const tok=$("tok").value.trim();
  if(!tok)throw new Error("APIトークンを入力してください。");
  try{localStorage.setItem("sgg_tok",tok)}catch(e){}
  return tok;
}
async function run(fn){
  $("log").textContent="";$("err").textContent="";$("go").disabled=true;
  try{await fn()}catch(e){
    $("err").textContent="エラー: "+e.message+(e instanceof TypeError?"\n(ネットワーク/CORSエラーの可能性があります。このHTMLをファイルとして直接開いているか確認してください)":"");
  }finally{$("go").disabled=false;calc()}
}
$("go").onclick=()=>run(async()=>{
  const tok=getTok(),urls=$("urls").value.split(/\s+/).filter(Boolean);
  if(!urls.length)throw new Error("URLを入力してください。");
  const left=[];
  for(const u of urls){
    const slug=slugOf(u);
    if(!slug){log("解釈できないURLをスキップ: "+u);continue}
    if(DB.events[slug]){log("保存済みのためスキップ: "+slug+"(再取得は一覧のボタンから)");continue}
    try{log("取得中: "+slug);await addEvent(u,tok)}
    catch(e){log("失敗: "+slug+" - "+e.message);left.push(u)}
  }
  $("urls").value=left.join("\n");
});
function renderEvents(){
  const box=$("evs");box.textContent="";
  const slugs=Object.keys(DB.events);
  $("evcount").textContent=slugs.length?`保存済みイベント ${slugs.length}件`:"保存済みイベントはありません";
  for(const slug of slugs){
    const e=DB.events[slug],d=document.createElement("div");d.className="ev";
    const cb=document.createElement("input");cb.type="checkbox";cb.checked=!e.off;
    cb.onchange=()=>{e.off=!cb.checked;saveDB();calc()};
    const sp=document.createElement("span");
    const nm=el("span",e.name,"lk");nm.onclick=()=>showEvent(slug);sp.append(nm,`(試合${e.ms.length}件・${new Date(e.at).toLocaleDateString()}取得)`);
    const rf=document.createElement("button");rf.className="sec";rf.textContent="再取得";
    rf.onclick=()=>run(async()=>{const was=e.off;log("再取得: "+slug);await addEvent("https://www.start.gg/"+slug,getTok());DB.events[slug].off=was;saveDB();renderEvents()});
    const del=document.createElement("button");del.className="sec";del.textContent="削除";
    del.onclick=()=>{if(confirm("このイベントを削除しますか?")){if(curEv==slug){curEv=null;$("ep").classList.add("hide")}delete DB.events[slug];saveDB();renderEvents();calc()}};
    d.append(cb,sp,rf,del);box.appendChild(d);
  }
}
const PRM={base:1700,floor:350,top:3}; // top: 位置減衰なしで満額になる大会数
function calc(){
  const o={minN:0,prm:PRM,win:+$("win").value||180};
  const r=computeRanking(Object.entries(DB.events).filter(([k,e])=>!e.off).map(([k,e])=>({...e,slug:k})),DB.tags,o);
  matches=r.matches;lastEvs=r.evs;
  if(!matches.length){rows=[];curPid=null;$("res").classList.add("hide");if(curEv&&DB.events[curEv])showEvent(curEv,true);return}
  rows=r.rows.filter(x=>x.w+x.l>=+$("mg").value);
  rows.forEach((x,i)=>x.rank=i+1);
  render();
  if(curPid!=null)showPlayer(curPid,true);
  if(curEv&&DB.events[curEv])showEvent(curEv,true);
}
for(const id of ["win","mg"])$(id).onchange=calc;
$("exp").onclick=()=>{
  const a=document.createElement("a");
  a.href=URL.createObjectURL(new Blob([JSON.stringify(DB)],{type:"application/json"}));
  a.download="startgg_data.json";a.click();
};
$("imp").onclick=()=>$("impf").click();
$("impf").onchange=async()=>{
  try{
    const d=JSON.parse(await $("impf").files[0].text());
    if(!d.events)throw new Error("形式が正しくありません");
    Object.assign(DB.events,d.events);Object.assign(DB.tags,d.tags||{});
    saveDB();renderEvents();calc();log("読み込み完了");
  }catch(e){$("err").textContent="読み込み失敗: "+e.message}
  $("impf").value="";
};
$("pa").onchange=$("pb").onchange=showH2H;
$("csv").onclick=()=>{
  const q=s=>'"'+String(s).replace(/"/g,'""')+'"';
  const t="\ufeff"+["rank,tag,player_id,rank_eval_rank,bt_rank,bt_180d_max,rank_points,internal_rating,wins,losses",...rows.map(r=>[r.rank,q(r.tag),r.id,r.rk,r.bt,f1(r.bt180,1),f1(r.rkScore,1),f1(r.rho,1),r.w,r.l].join(","))].join("\n");
  const a=document.createElement("a");
  a.href=URL.createObjectURL(new Blob([t],{type:"text/csv"}));
  a.download="ranking.csv";a.click();
};
renderEvents();calc();
</script>
</body>
</html>
