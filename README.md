# CRM
<!DOCTYPE html><html lang="fr"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>CRM Commercial local</title>
<style>
:root{--bg:#f4f6f9;--c:#fff;--t:#182230;--m:#667085;--l:#e3e7ee;--a:#1f5eff;--n:#132238;--g:#12805c;--r:#c4320a}
@media(prefers-color-scheme:dark){:root{--bg:#0e131b;--c:#18202c;--t:#e8ecf3;--m:#98a2b3;--l:#2b3545;--a:#6b93ff;--n:#0a0f17;--g:#4ccb9b;--r:#ff8a65}}
{box-sizing:border-box}body{margin:0;font:15px system-ui,sans-serif;background:var(--bg);color:var(--t);display:flex;min-height:100vh}
nav{width:210px;background:var(--n);padding:14px 10px;flex:none}nav b{color:#fff;display:block;padding:6px 10px 18px}
nav button{display:block;width:100%;text-align:left;background:none;border:0;color:#c3cee0;padding:11px 10px;border-radius:8px;font:inherit;cursor:pointer;white-space:nowrap}nav button.on{background:#ffffff1f;color:#fff}
main{flex:1;padding:18px;min-width:0}h1{font-size:21px;margin:0}h2{font-size:16px}
.top{display:flex;justify-content:space-between;gap:10px;flex-wrap:wrap;align-items:center;margin-bottom:14px}
.btn{background:var(--a);color:#fff;border:0;border-radius:8px;padding:9px 14px;font:inherit;cursor:pointer}.btn.s{background:var(--c);color:var(--t);border:1px solid var(--l)}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:10px}
.card{background:var(--c);border:1px solid var(--l);border-radius:12px;padding:14px;min-width:0}.k{font-size:22px;font-weight:700;margin-top:4px}.m{color:var(--m);font-size:13px}
.board{display:flex;gap:10px;overflow-x:auto;padding-bottom:10px}.col{flex:0 0 230px;background:var(--l);border-radius:12px;padding:8px}.col .card{margin-top:8px;cursor:pointer;padding:10px}
.wrap{overflow-x:auto}table{width:100%;border-collapse:collapse;background:var(--c)}td,th{padding:10px;border-bottom:1px solid var(--l);text-align:left}tr[data-o],tr[data-v],tr[data-cl]{cursor:pointer}
input,select,textarea{width:100%;padding:9px;border:1px solid var(--l);border-radius:8px;background:var(--c);color:var(--t);font:inherit}textarea{min-height:80px}
label{display:block;font-size:13px;color:var(--m)}label>{margin-top:4px}.form{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:10px}.full{grid-column:1/-1}
.bar{height:8px;background:var(--a);border-radius:4px}.late{color:var(--r);font-weight:600}.row{display:flex;gap:8px;flex-wrap:wrap;margin-top:12px}.filters{display:flex;gap:8px;margin-bottom:10px;flex-wrap:wrap}.filters>{flex:1 1 150px;width:auto}
dialog{border:0;border-radius:14px;padding:18px;width:min(760px,96vw);background:var(--bg);color:var(--t)}dialog::backdrop{background:#0008}
.opp{margin-top:10px}#msg{color:var(--r)}
@media(max-width:700px){body{display:block}nav{width:auto;display:flex;overflow-x:auto;position:sticky;top:0;z-index:2;padding:8px}nav b{display:none}nav button{width:auto}main{padding:12px}}
</style></head><body>
<nav><b>CRM Commercial</b></nav><main><div id="msg"></div><div id="view"></div></main><dialog id="dlg"></dialog>
<script>
(()=>{const mem={},subs={};
const open=new Promise((ok,ko)=>{const r=indexedDB.open("crm-local",1);r.onupgradeneeded=()=>r.result.createObjectStore("d");r.onsuccess=()=>ok(r.result);r.onerror=()=>ko(r.error)});
const write=(entries)=>open.then(b=>new Promise((ok,ko)=>{const t=b.transaction("d","readwrite");for(const [p,v] of entries)v===null?t.objectStore("d").delete(p):t.objectStore("d").put(v,p);t.oncomplete=ok;t.onabort=t.onerror=()=>ko(t.error||new Error("écriture refusée"))}));
const load=open.then(b=>new Promise((ok,ko)=>{const r=b.transaction("d").objectStore("d").openCursor();r.onsuccess=()=>{const c=r.result;if(c){mem[c.key]=c.value;c.continue()}else ok()};r.onerror=()=>ko(r.error)})).then(async()=>{
if(Object.keys(mem).length)return;let old;try{old=JSON.parse(localStorage.getItem("crm-commercial-v1"))}catch{}if(!old)return;const e=[];for(const k of ["opps","visits"])for(const [i,v] of Object.entries(old[k]||{}))e.push([k+"/"+i,v]);await write(e);for(const [p,v] of e)mem[p]=v});
const snapDoc=p=>({id:p.split("/").pop(),exists:p in mem,data:()=>mem[p]});
const query=(k,f)=>({docs:Object.keys(mem).filter(p=>p.startsWith(k+"/")&&(!f||mem[p][f[0]]===f[1])).map(snapDoc)});
const fire=p=>(subs[p.split("/")[0]]||[]).forEach(x=>x());
const listen=(k,x)=>{(subs[k]=subs[k]||[]).push(x);x()};
const db={doc:p=>({set:async v=>{await write([[p,v]]);mem[p]=v;fire(p)},delete:async()=>{await write([[p,null]]);delete mem[p];fire(p)},onSnapshot:n=>listen(p.split("/")[0],()=>n(snapDoc(p)))}),
collection:k=>{const q=f=>({where:(a,o,v)=>q([a,v]),limit:()=>q(f),get:async()=>query(k,f),onSnapshot:n=>listen(k,()=>n(query(k,f)))});return q()}};
const downloads={save:async({filename,data})=>{const a=document.createElement("a");a.href=URL.createObjectURL(new Blob([data]));a.download=filename;a.click();setTimeout(()=>URL.revokeObjectURL(a.href),2000)}};
window.claude={use:async n=>{if(n=="downloads")return downloads;try{await load;navigator.storage?.persist?.();return db}catch{return null}}};
})();
</script>
<script>
let STAGES={"Prospection":10,"Qualification":20,"Rendez-vous":35,"Demande de prix fournisseur":45,"Proposition":60,"Tests":65,"Négociation":80,"Gagnée":100,"Perdue":0};
let CATS=["Affutage","Fabrication neuve","Négoce","Fourniture neuve Et Affutage"];
const TABS={dash:"Tableau de bord",pipe:"Pipeline",opps:"Opportunités",visits:"Rapports de visite",clients:"Clients",params:"Paramètres"};
let D={opps:{},visits:{}},db=null,dl=null,tab="dash",q="",fs="Ouverte",fc="";
const $=s=>document.querySelector(s);
const h=v=>String(v??"").replace(/[&<>"']/g,c=>"&#"+c.charCodeAt(0)+";");
const eur=n=>new Intl.NumberFormat("fr-FR",{style:"currency",currency:"EUR",maximumFractionDigits:0}).format(+n||0);
const iso=()=>{const d=new Date();return new Date(d-d.getTimezoneOffset()6e4).toISOString().slice(0,10)};
const fd=s=>s?s.split("-").reverse().join("/"):"—";
const list=k=>Object.entries(D[k]).map(([id,v])=>({...v,id}));
const status=o=>o.etape=="Gagnée"?"Gagnée":o.etape=="Perdue"?"Perdue":"Ouverte";
const pond=o=>(+o.montant||0)(+o.proba||0)/100;
const sum=(a,f)=>a.reduce((s,x)=>s+f(x),0);
const uid=p=>p+"-"+Date.now().toString(36).toUpperCase().slice(-6)+Math.random().toString(36).slice(2,4).toUpperCase();
async function put(k,id,v){try{if(db)await db.doc(k+"/"+id).set(v);if(D[k])D[k][id]=v;render();return true}catch(e){alertMsg("Enregistrement impossible : "+(e.message||e.code));return false}}
async function del(k,id){try{if(db)await db.doc(k+"/"+id).delete();delete D[k][id];render();return true}catch(e){alertMsg("Suppression impossible : "+(e.message||e.code));return false}}
function alertMsg(t){$("#msg").textContent=t;const e=$("#err");if(e)e.textContent=t}
const late=o=>status(o)=="Ouverte"&&o.dateAction&&o.dateAction<iso();
function oppRows(a){return a.length?`<div class="wrap"><table><tr><th>Client</th><th>Opportunité</th><th>Étape</th><th>Montant HT</th><th>Prochaine action</th></tr>${a.map(o=>`<tr data-o="${h(o.id)}"><td><b>${h(o.client)}</b></td><td>${h(o.titre)}<div class="m">${h(o.categorie)}</div></td><td>${h(o.etape)}</td><td>${eur(o.montant)}<div class="m">${h(o.proba)} %</div></td><td class="${late(o)?"late":""}">${h(o.action)}<div>${fd(o.dateAction)}</div></td></tr>`).join("")}</table></div>`:'<div class="card m">Aucune opportunité.</div>'}
function visitRows(a){return a.length?`<div class="wrap"><table><tr><th>Date</th><th>Client</th><th>Objet</th><th>Opportunités</th></tr>${a.sort((x,y)=>y.date.localeCompare(x.date)).map(v=>`<tr data-v="${h(v.id)}"><td>${fd(v.date)}</td><td><b>${h(v.client)}</b><div class="m">${h(v.contact)}</div></td><td>${h(v.objet)}</td><td>${list("opps").filter(o=>o.visite==v.id).length}</td></tr>`).join("")}</table></div>`:'<div class="card m">Aucun rapport de visite. Utilisez « + Rapport de visite ».</div>'}
function head(){return `<div class="top"><h1>${TABS[tab]}</h1><div><button class="btn s" data-a="newo">+ Opportunité</button> <button class="btn" data-a="newv">+ Rapport de visite</button></div></div>`}
const V={
params(){return `<div class="card"><h2>Probabilité par étape (%)</h2><form data-k="config"><div class="form">${Object.entries(STAGES).map(([n,p])=>F("p_"+n,n,p,"number",'min="0" max="100" required')).join("")}${A("cats","Catégories (une par ligne)",CATS.join("
"))}</div><div class="row"><button class="btn" type="submit">Enregistrer les paramètres</button></div></form></div><div class="card opp"><h2>Données</h2><p class="m">La restauration ajoute ou remplace les fiches présentes dans la sauvegarde, sans supprimer les autres.</p>${dl?'<button class="btn s" data-a="bak">Télécharger une sauvegarde</button>':""}<p><label>Restaurer une sauvegarde (.json)<input type="file" id="file" accept=".json"></label></p><div id="imp"></div></div>`},
dash(){const a=list("opps"),o=a.filter(x=>status(x)=="Ouverte"),w=a.filter(x=>status(x)=="Gagnée"),max=Math.max(1,...Object.keys(STAGES).map(s=>sum(o.filter(x=>x.etape==s),x=>+x.montant||0)));
const todo=o.filter(x=>x.dateAction).sort((x,y)=>x.dateAction.localeCompare(y.dateAction)).slice(0,8);
return `<div class="grid">${[["Opportunités ouvertes",o.length],["Pipeline HT",eur(sum(o,x=>+x.montant||0))],["Pipeline pondéré",eur(sum(o,pond))],["Gagnées",w.length],["Montant gagné",eur(sum(w,x=>+x.montant||0))],["Perdues",a.filter(x=>status(x)=="Perdue").length]].map(([l,v])=>`<div class="card"><div class="m">${l}</div><div class="k">${v}</div></div>`).join("")}</div>
<h2>Actions à mener</h2>${oppRows(todo)}<h2>Pipeline par étape</h2><div class="card">${Object.keys(STAGES).slice(0,7).map(s=>{const g=o.filter(x=>x.etape==s),m=sum(g,x=>+x.montant||0);return `<div style="margin-bottom:10px"><div class="m">${s} · ${g.length} · ${eur(m)}</div><div class="bar" style="width:${m/max100}%"></div></div>`}).join("")}</div>`},
pipe(){return `<p class="m">Touchez une fiche pour la modifier ou changer son étape.</p><div class="board">${Object.keys(STAGES).map(s=>{const g=list("opps").filter(x=>x.etape==s);return `<div class="col"><b>${s}</b><div class="m">${g.length} · ${eur(sum(g,x=>+x.montant||0))}</div>${g.map(o=>`<div class="card" tabindex="0" data-o="${h(o.id)}"><b>${h(o.client)}</b><div>${h(o.titre)}</div><div class="m">${eur(o.montant)} · ${h(o.proba)} %</div><div class="m ${late(o)?"late":""}">${fd(o.dateAction)}</div></div>`).join("")}</div>`}).join("")}</div>`},
opps(){return `<div class="filters"><input id="q" placeholder="Rechercher…" value="${h(q)}"><select id="fs">${opt(["","Ouverte","Gagnée","Perdue"],fs,"Tous statuts")}</select><select id="fc">${opt(["",...CATS],fc,"Toutes catégories")}</select><button class="btn s" data-a="csv" ${dl?"":"hidden"}>Exporter (Excel/CSV)</button></div><div id="res">${filtered()}</div>`},
visits(){return visitRows(list("visits"))},
clients(){const names=[...new Set([...list("opps"),...list("visits")].map(x=>x.client))].sort();return names.length?`<div class="wrap"><table><tr><th>Client</th><th>Visites</th><th>Dernière visite</th><th>Pipeline ouvert</th></tr>${names.map(n=>{const v=list("visits").filter(x=>x.client==n),o=list("opps").filter(x=>x.client==n&&status(x)=="Ouverte");return `<tr data-cl="${h(n)}"><td><b>${h(n)}</b></td><td>${v.length}</td><td>${fd(v.map(x=>x.date).sort().pop())}</td><td>${eur(sum(o,x=>+x.montant||0))} <span class="m">(${o.length})</span></td></tr>`}).join("")}</table></div>`:'<div class="card m">Aucun client.</div>'}};
function filtered(){return oppRows(list("opps").filter(o=>(!fs||status(o)==fs)&&(!fc||o.categorie==fc)&&[o.client,o.titre,o.contact].join(" ").toLowerCase().includes(q.toLowerCase())))}
function opt(a,sel,empty){return a.map(x=>`<option value="${h(x)}" ${x==sel?"selected":""}>${h(x||empty)}</option>`).join("")}
function render(){$("nav").innerHTML="<b>CRM Commercial</b>"+Object.entries(TABS).map(([k,v])=>`<button data-t="${k}" class="${k==tab?"on":""}">${v}</button>`).join("");$("#view").innerHTML=head()+V[tab]()}
const F=(n,l,v="",t="text",x="")=>`<label>${l}<input name="${n}" type="${t}" value="${h(v)}" ${x}></label>`;
const S=(n,l,a,v)=>`<label>${l}<select name="${n}">${opt(a,v)}</select></label>`;
const A=(n,l,v="")=>`<label class="full">${l}<textarea name="${n}">${h(v)}</textarea></label>`;
const clientsDL=()=>`<datalist id="cl">${[...new Set([...list("opps"),...list("visits")].map(x=>x.client))].map(c=>`<option value="${h(c)}">`).join("")}</datalist>`;
function open(html){const d=$("#dlg");d.innerHTML=html+clientsDL();if(!d.open)d.showModal()}
const foot=(canDel)=>`<div id="err" class="late"></div><div class="row"><button class="btn" type="submit">Enregistrer</button><button class="btn s" type="button" data-a="close">Fermer</button>${canDel?'<button class="btn s late" type="button" data-a="del">Supprimer</button>':""}</div>`;
function oppForm(id,pre={}){const o=D.opps[id]||{date:iso(),etape:"Prospection",proba:10,categorie:CATS[0],...pre};
open(`<form data-k="opps" data-id="${h(id||"")}"><h2>${id?h(id):"Nouvelle opportunité"}</h2><div class="form">${F("client","Client / Prospect ",o.client,"text",'required list="cl"')}${F("contact","Contact",o.contact)}${F("titre","Opportunité ",o.titre,"text","required")}${S("categorie","Catégorie",CATS,o.categorie)}${S("etape","Étape",Object.keys(STAGES),o.etape)}${F("montant","Montant HT (€)",o.montant,"number",'min="0" step="any"')}${F("proba","Probabilité (%)",o.proba,"number",'min="0" max="100"')}${F("date","Date de création",o.date,"date")}${F("cloture","Clôture prévue",o.cloture,"date")}${F("action","Prochaine action",o.action)}${F("dateAction","Date prochaine action",o.dateAction,"date")}${A("note","Commentaire",o.note)}</div>
${o.visite&&D.visits[o.visite]?`<p><button type="button" class="btn s" data-v="${h(o.visite)}">Voir le rapport de visite d'origine</button></p>`:""}${o.histo?.length?`<h2>Historique</h2>${o.histo.map(x=>`<div class="m">${fd(x.d)} — ${h(x.t)}</div>`).join("")}`:""}${foot(id)}</form>`)}
const block=()=>`<div class="card opp"><div class="form">${F("o_titre","Opportunité détectée ","","text","required")}${S("o_categorie","Catégorie",CATS)}${S("o_etape","Étape",Object.keys(STAGES).slice(0,7),"Qualification")}${F("o_montant","Montant HT estimé (€)","","number",'min="0" step="any"')}${F("o_cloture","Clôture prévue","","date")}</div><div class="row"><button type="button" class="btn s" data-a="rm">Retirer</button></div></div>`;
function visitForm(id,pre={}){const v=D.visits[id]||{date:iso(),type:"Visite sur site",...pre},linked=list("opps").filter(o=>o.visite==id&&id);
open(`<form data-k="visits" data-id="${h(id||"")}"><h2>Rapport de visite client</h2><div class="form">${F("client","Client / Prospect ",v.client,"text",'required list="cl"')}${F("contact","Contact rencontré",v.contact)}${F("date","Date de visite ",v.date,"date","required")}${S("type","Type",["Visite sur site","Rendez-vous extérieur","Visio","Appel téléphonique","Salon"],v.type)}${F("redacteur","Rédacteur",v.redacteur)}${F("participants","Autres participants",v.participants)}${F("objet","Objet de la visite ",v.objet,"text","required")}${A("cr","Compte rendu",v.cr)}${A("besoins","Besoins exprimés",v.besoins)}${A("concurrence","Concurrence / freins",v.concurrence)}${F("action","Prochaine action",v.action)}${F("dateAction","Date prochaine action",v.dateAction,"date")}</div>
<h2>Photos</h2><div id="saved" class="grid"></div><label>Ajouter des photos<input type="file" id="photos" accept="image/" multiple></label><div id="news" class="grid"></div><h2>Opportunités issues de la visite</h2>${linked.map(o=>`<p><button type="button" class="btn s" data-o="${h(o.id)}">${h(o.titre)} · ${h(o.etape)} · ${eur(o.montant)}</button></p>`).join("")}<div id="blocks"></div><button type="button" class="btn s" data-a="add">+ Ajouter une opportunité</button><p class="m">À l'enregistrement, elles sont créées dans le CRM.</p>${foot(id)}${id?`<div class="row"><button type="button" class="btn s" data-a="copy">Copier le rapport</button>${dl?'<button type="button" class="btn s" data-a="doc">Télécharger (ouvrable dans Word)</button>':""}</div>`:""}</form>`)}
const okImg=x=>typeof x=="string"&&/^data:image/jpeg;base64,[A-Za-z0-9+/=]+$/.test(x);
const thumb=(p,btn)=>`<div class="card ph"><img src="${p.data}" alt="${h(p.legende)}" style="width:100%;border-radius:8px">${btn}</div>`;
async function photosOf(v){if(!db)return[];const r=await db.collection("photos").where("visit","==",v).limit(1000).get();return r.docs.map(d=>({...d.data(),id:d.id})).filter(p=>okImg(p.data))}
async function showPhotos(v){try{const a=await photosOf(v);const box=$("#saved");if(box&&$("#dlg form").dataset.id==v)box.innerHTML=a.map(p=>thumb(p,`<div class="m">${h(p.legende)}</div><button type="button" class="btn s" data-a="delph" data-p="${h(p.id)}">Supprimer la photo</button>`)).join("")}catch(e){alertMsg("Photos illisibles : "+e.message)}}
async function shrink(file){const img=await createImageBitmap(file);let max=1280,q=.75,out;do{const k=Math.min(1,max/Math.max(img.width,img.height)),c=document.createElement("canvas");c.width=Math.max(1,Math.round(img.widthk));c.height=Math.max(1,Math.round(img.heightk));const x=c.getContext("2d");x.fillStyle="#fff";x.fillRect(0,0,c.width,c.height);x.drawImage(img,0,0,c.width,c.height);out=c.toDataURL("image/jpeg",q);max=.8;q-=.05}while(out.length>200000&&max>200);return out}
document.addEventListener("change",async e=>{const t=e.target;if(t.id!="photos")return;const box=$("#news"),send=t.form.querySelector("[type=submit]");send.disabled=true;for(const f of [...t.files]){try{const data=await shrink(f);box.insertAdjacentHTML("beforeend",thumb({data},'<input class="leg" placeholder="Légende"><button type="button" class="btn s" data-a="rmph">Retirer</button>'))}catch{alertMsg("Image non lisible : "+f.name+" (utilisez JPEG ou PNG).")}}t.value="";send.disabled=false});
function report(v){return [["Client",v.client],["Contact",v.contact],["Date",fd(v.date)],["Type",v.type],["Rédacteur",v.redacteur],["Participants",v.participants],["Objet",v.objet],["Compte rendu",v.cr],["Besoins exprimés",v.besoins],["Concurrence / freins",v.concurrence],["Prochaine action",(v.action||"")+(v.dateAction?" ("+fd(v.dateAction)+")":"")],["Opportunités",list("opps").filter(o=>o.visite==v.id).map(o=>o.titre+" – "+eur(o.montant)).join("
")]]}
document.addEventListener("submit",async e=>{e.preventDefault();const f=e.target,k=f.dataset.k,btn=f.querySelector("[type=submit]");btn.disabled=true;
if(k=="config"){const p={};for(const n in STAGES)p[n]=+f.elements["p_"+n].value;const c=f.elements.cats.value.split("
").map(x=>x.trim()).filter(Boolean);if(!c.length){alertMsg("Indiquez au moins une catégorie.");btn.disabled=false;return}
try{await db.doc("config/main").set({stages:p,cats:c});alertMsg("Paramètres enregistrés.")}catch(x){alertMsg("Enregistrement des paramètres impossible.")}btn.disabled=false;return}
const v={};new FormData(f).forEach((x,n)=>{if(!n.startsWith("o_"))v[n]=x.trim()});let id=f.dataset.id||uid(k=="opps"?"OP":"RV");f.dataset.id=id;const old=D[k][id];
if(k=="opps"){v.visite=old?.visite||"";v.histo=[...(old?.histo||[])];if(!old)v.histo.push({d:iso(),t:"Création"});else if(old.etape!=v.etape)v.histo.push({d:iso(),t:old.etape+" → "+v.etape});if(await put(k,id,v))$("#dlg").close()}
else if(await put(k,id,v)){for(const c of [...f.querySelectorAll("#news .ph")]){if(!await put("photos",uid("PH"),{visit:id,data:c.querySelector("img").getAttribute("src"),legende:c.querySelector(".leg").value.trim()})){showPhotos(id);btn.disabled=false;return}c.remove()}for(const b of [...f.querySelectorAll(".opp")]){const g=n=>b.querySelector(`[name=o_${n}]`).value.trim(),et=g("etape");
if(!await put("opps",uid("OP"),{client:v.client,contact:v.contact,titre:g("titre"),categorie:g("categorie"),etape:et,montant:g("montant"),proba:STAGES[et],cloture:g("cloture"),date:v.date,action:v.action,dateAction:v.dateAction,note:v.besoins,visite:id,histo:[{d:iso(),t:"Créée depuis la visite du "+fd(v.date)}]})){btn.disabled=false;return}b.remove()}$("#dlg").close()}
btn.disabled=false});
document.addEventListener("click",async e=>{const t=e.target.closest("[data-t],[data-a],[data-o],[data-v],[data-cl]");if(!t)return;const s=t.dataset,f=$("#dlg form");
if(s.t){tab=s.t;render()}else if(s.o)oppForm(s.o);else if(s.v){visitForm(s.v);showPhotos(s.v)}else if(s.cl!=null){tab="opps";q=s.cl;fs="";fc="";render()}
else if(s.a=="bak"){try{const r=db?await db.collection("photos").limit(1000).get():{docs:[]};save("Sauvegarde CRM "+iso()+".json",JSON.stringify({opps:D.opps,visits:D.visits,photos:Object.fromEntries(r.docs.map(d=>[d.id,d.data()]))}))}catch{alertMsg("Sauvegarde impossible.")}}else if(s.a=="imp"){t.disabled=true;let n=0;const data=pending;for(const k of ["visits","opps","photos"])for(const [id,v] of Object.entries(data[k]||{})){if(!await put(k,id,v)){return}n++;await new Promise(r=>setTimeout(r,250))}alertMsg(n+" fiches restaurées.")}
else if(s.a=="rmph")t.closest(".ph").remove();else if(s.a=="delph"){if(!t.dataset.sure){t.dataset.sure=1;t.textContent="Confirmer la suppression";return}try{await db.doc("photos/"+s.p).delete();t.closest(".ph").remove()}catch(x){alertMsg("Suppression impossible.")}}
else if(s.a=="newo")oppForm();else if(s.a=="newv")visitForm();else if(s.a=="close")$("#dlg").close();
else if(s.a=="add")$("#blocks").insertAdjacentHTML("beforeend",block());else if(s.a=="rm")t.closest(".opp").remove();
else if(s.a=="del"){if(!t.dataset.sure){t.dataset.sure=1;t.textContent="Confirmer la suppression";return}if(f.dataset.k=="visits"){try{for(const p of await photosOf(f.dataset.id))await db.doc("photos/"+p.id).delete()}catch(x){alertMsg("Suppression des photos impossible.");return}}if(await del(f.dataset.k,f.dataset.id))$("#dlg").close()}
else if(s.a=="copy"){const id=f.dataset.id;try{await navigator.clipboard.writeText(report({...D.visits[id],id}).map(([a,b])=>a+" : "+(b||"—")).join("
"));t.textContent="Copié ✓"}catch{alertMsg("Copie refusée par le navigateur.")}}
else if(s.a=="doc"){const id=f.dataset.id,v=D.visits[id];let ph=[];try{ph=await photosOf(id)}catch{alertMsg("Photos illisibles, rapport non généré.");return}save("Rapport visite "+v.date+".html",`<html><meta charset="utf-8"><body><h1>Rapport de visite client</h1>${report({...v,id}).map(([a,b])=>`<h3>${a}</h3><p>${h(b||"—").replace(/&#10;|
/g,"<br>")}</p>`).join("")}${ph.map(p=>`<p><img src="${p.data}" width="600"><br>${h(p.legende)}</p>`).join("")}</body></html>`)}
else if(s.a=="csv"){const c=["id","date","client","contact","titre","categorie","etape","montant","proba","cloture","action","dateAction","note"];const cell=x=>{x=String(x??"");if(/^[=+-@]/.test(x))x="'"+x;return '"'+x.replace(/"/g,'""')+'"'};save("Opportunites.csv","﻿"+[c.join(";"),...list("opps").map(o=>c.map(k=>cell(o[k])).join(";"))].join("
"))}});
async function save(filename,data){try{await dl.save({filename,data})}catch(e){alertMsg("Téléchargement non effectué.")}}
document.addEventListener("input",e=>{const t=e.target;if(t.id=="q")q=t.value;else if(t.id=="fs")fs=t.value;else if(t.id=="fc")fc=t.value;else{if(t.name=="etape")t.form.proba.value=STAGES[t.value];return}$("#res").innerHTML=filtered()});
let pending;
document.addEventListener("change",async e=>{if(e.target.id!="file")return;try{const n=JSON.parse(await e.target.files[0].text());const ok=o=>o&&typeof o=="object"&&Object.entries(o).every(([i,v])=>/^[\w-]+$/.test(i)&&v&&typeof v.client=="string");if(!ok(n.opps)||!ok(n.visits)||!Object.values(n.visits).every(v=>typeof v.date=="string"))throw 0;if(!Object.entries(n.photos||{}).every(([i,p])=>/^[\w-]+$/.test(i)&&p&&okImg(p.data)))throw 0;pending=n;$("#imp").innerHTML=`<button class="btn" data-a="imp">Confirmer : restaurer ${Object.keys(n.opps).length} opportunités et ${Object.keys(n.visits).length} rapports</button>`}catch{alertMsg("Fichier de sauvegarde non valide.")}});
render();
(async()=>{const use=async n=>window.claude?await window.claude.use(n):null;dl=await use("downloads");db=await use("db");render();
if(!db){alertMsg("Base de données indisponible : les saisies ne seront pas conservées.");return}
db.doc("config/main").onSnapshot(d=>{const c=d.exists&&d.data();if(c){for(const n in STAGES)if(Number.isFinite(c.stages?.[n]))STAGES[n]=c.stages[n];if(c.cats?.length)CATS=c.cats.map(String);render()}},()=>{});
for(const k of ["opps","visits"])db.collection(k).onSnapshot(s=>{D[k]=Object.fromEntries(s.docs.map(d=>[d.id,d.data()]));render()},e=>alertMsg("Lecture impossible : "+e.message))})();
</script></body></html>
