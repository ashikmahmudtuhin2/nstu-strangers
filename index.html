<!doctype html>
<html lang="bn">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,interactive-widget=resizes-content">
<title>NSTU Strangers</title>
<link href="https://fonts.googleapis.com/css2?family=Hind+Siliguri:wght@400;600;700&display=swap" rel="stylesheet">
<style>
:root{--bg:#eef5f3;--card:#fff;--ink:#0d2b2a;--soft:#5b7472;--sea:#0b7a70;--sun:#ffc54d;--bad:#b3362b}
@media(prefers-color-scheme:dark){:root{color-scheme:dark;--bg:#081c1c;--card:#103030;--ink:#e6f4f1;--soft:#94b3af;--sea:#14897d;--bad:#e5695c}}
*{box-sizing:border-box}
body{margin:0;height:100dvh;display:flex;flex-direction:column;background:var(--bg);color:var(--ink);font:16px/1.5 'Hind Siliguri',sans-serif}
header{padding:12px 16px;background:var(--sea);color:#fff;font-weight:700;font-size:20px}
main{flex:1;min-height:0;display:flex;flex-direction:column;width:100%;max-width:640px;margin:auto;padding:12px;gap:8px}
h1{font-size:34px;line-height:1.2;margin:24px 0 8px}
button,input{font:inherit;border-radius:12px;padding:10px 16px;border:1px solid var(--soft)}
input{background:var(--card);color:var(--ink);min-width:0}
button{background:var(--sun);color:#122;border:0;font-weight:600;cursor:pointer}
button:disabled{opacity:.5}
.log{flex:1;overflow-y:auto;display:flex;flex-direction:column;gap:6px}
.msg{max-width:80%;padding:8px 12px;border-radius:14px;background:var(--card);overflow-wrap:anywhere;white-space:pre-wrap}
.me{align-self:flex-end;background:var(--sea);color:#fff}
.row{display:flex;gap:8px;align-items:center;flex-wrap:wrap}
form{display:flex;gap:8px}form input{flex:1}
.item{background:var(--card);padding:10px;border-radius:12px;cursor:pointer}
.note{color:var(--soft);font-size:14px}.bad{background:var(--bad);color:#fff}
[hidden]{display:none!important}
.rx{display:flex;gap:4px;flex-wrap:wrap;margin-top:4px}
.chip{background:rgba(127,127,127,.3);border-radius:10px;padding:0 6px;font-size:14px}
.pick{display:flex;gap:10px;margin-top:6px}.pick span{cursor:pointer;font-size:22px}
</style>
</head>
<body>
<header style="display:flex;justify-content:space-between;align-items:center">NSTU Strangers <span id="online" style="font-size:14px;font-weight:600"></span></header>
<main id="app">লোড হচ্ছে…</main>
<script type="module">
import {initializeApp} from "https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";
import {getAuth,signInAnonymously,signInWithEmailAndPassword,onAuthStateChanged} from "https://www.gstatic.com/firebasejs/10.12.2/firebase-auth.js";
import {getFirestore,doc,collection,query,where,orderBy,limit,onSnapshot,getDoc,setDoc,addDoc,updateDoc,deleteDoc,runTransaction,serverTimestamp,getCountFromServer,deleteField,increment,writeBatch} from "https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore.js";

const config={apiKey:"AIzaSyANm86ev86XbryLuFnDePHIXto9VBbxxDI",authDomain:"nstustrangers.firebaseapp.com",projectId:"nstustrangers",appId:"1:457237215159:web:2dbfdb9cec08e4a8379a32"};

const app=document.getElementById('app');
const isAdmin=location.hash==='#admin';
window.onhashchange=()=>location.reload();
const el=(tag,props={},...kids)=>{const e=Object.assign(document.createElement(tag),props);e.append(...kids);return e};
const show=(...k)=>app.replaceChildren(...k);
const fail=e=>{console.error(e);show(el('p',{textContent:'সমস্যা হয়েছে: '+(e.code||e.message)}),el('button',{textContent:'আবার চেষ্টা করুন',onclick:()=>location.reload()}))};

const fb=initializeApp(config,isAdmin?'admin':'[DEFAULT]');
const auth=getAuth(fb),db=getFirestore(fb);
let uid,unsubs=[],timer;
const stop=()=>{unsubs.forEach(f=>f());unsubs=[];clearInterval(timer)};
const msgs=id=>query(collection(db,'chats',id,'messages'),orderBy('at'),limit(500));

const EMOJI=['❤️','😂','👍','😮','😢','😡'];
function msgNode(d,{mine=false,label='',react=null}={}){
  const m=d.data(),box=el('div',{className:'msg'+(mine?' me':'')});
  box.append(el('div',{textContent:(label?label+': ':'')+m.text}));
  const r=m.reactions||{},counts={};
  Object.values(r).forEach(e=>counts[e]=(counts[e]||0)+1);
  const keys=Object.keys(counts);
  if(keys.length)box.append(el('div',{className:'rx'},...keys.map(e=>el('span',{className:'chip',textContent:e+' '+counts[e]}))));
  if(react){
    let pk=null;
    box.onclick=()=>{
      if(pk){pk.remove();pk=null;return}
      pk=el('div',{className:'pick'},...EMOJI.map(e=>el('span',{textContent:e,onclick:ev=>{ev.stopPropagation();react(d.id,e,r[uid]===e)}})));
      box.append(pk);
    };
  }
  return box;
}

/* ---------- ব্যবহারকারী ---------- */
function home(note=''){
  stop();
  show(el('h1',{textContent:'অচেনা কারও সাথে আড্ডা দিন'}),
    el('p',{textContent:'নাম লাগবে না। NSTU-র আরেকজনের সাথে আপনাকে যুক্ত করা হবে।'}),
    el('p',{className:'note',textContent:'মডারেশনের জন্য অ্যাডমিন চ্যাট দেখতে পারেন।'}),
    el('p',{textContent:note}),
    el('button',{textContent:'চ্যাট শুরু করুন',onclick:()=>find().catch(fail)}));
}
async function find(){
  stop();
  show(el('p',{textContent:'কাউকে খোঁজা হচ্ছে…'}),el('button',{textContent:'বাতিল',onclick:async()=>{home();await deleteDoc(doc(db,'queue','waiting')).catch(()=>{})}}));
  const slot=doc(db,'queue','waiting'),started=Date.now();
  let opened=false;
  unsubs.push(onSnapshot(query(collection(db,'chats'),where('users','array-contains',uid),where('active','==',true)),s=>{
    const c=s.docs.find(d=>(d.data().created?.toMillis()??Date.now())>started-10000);
    if(c&&!opened){opened=true;chat(c.id)}
  },fail));
  const attempt=()=>runTransaction(db,async t=>{
    const w=(await t.get(slot)).data();
    if(opened)return;
    if(w&&w.uid!==uid&&Date.now()-w.at<30000){
      t.set(doc(collection(db,'chats')),{users:[w.uid,uid],active:true,created:serverTimestamp()});
      t.delete(slot);
    }else t.set(slot,{uid,at:Date.now()});
  }).catch(e=>console.warn(e));
  await attempt();
  if(!opened)timer=setInterval(attempt,8000);
}
function chat(id){
  stop();
  const log=el('div',{className:'log'}),text=el('input',{placeholder:'মেসেজ লিখুন…',maxLength:500}),send=el('button',{textContent:'পাঠান'});
  const form=el('form',{},text,send),ref=doc(db,'chats',id);
  const end=()=>updateDoc(ref,{active:false}).catch(()=>{});
  form.onsubmit=e=>{e.preventDefault();const v=text.value.trim();if(!v)return;text.value='';
    const b=writeBatch(db);
    b.set(doc(collection(ref,'messages')),{uid,text:v,at:serverTimestamp()});
    b.update(ref,{n:increment(1),last:v.slice(0,60),lastAt:serverTimestamp()});
    b.commit().catch(()=>text.value=v)};
  const react=(mid,e,same)=>updateDoc(doc(db,'chats',id,'messages',mid),{['reactions.'+uid]:same?deleteField():e}).catch(()=>{});
  show(el('div',{className:'row'},el('button',{textContent:'পরের জন',onclick:async()=>{await end();find().catch(fail)}}),
    el('button',{textContent:'শেষ করুন',className:'bad',onclick:async()=>{await end();home()}})),log,form);
  unsubs.push(onSnapshot(msgs(id),s=>{
    log.replaceChildren(...s.docs.map(d=>msgNode(d,{mine:d.data().uid===uid,react})));
    log.scrollTop=log.scrollHeight},fail));
  unsubs.push(onSnapshot(ref,d=>{if(d.data()?.active===false){text.disabled=send.disabled=true;text.placeholder='চ্যাট শেষ হয়ে গেছে'}},fail));
}

/* ---------- অ্যাডমিন ---------- */
function login(){
  const email=el('input',{type:'email',placeholder:'অ্যাডমিন ইমেইল'}),pass=el('input',{type:'password',placeholder:'পাসওয়ার্ড'}),note=el('p');
  show(email,pass,el('button',{textContent:'লগইন',onclick:()=>signInWithEmailAndPassword(auth,email.value,pass.value).catch(()=>note.textContent='ইমেইল বা পাসওয়ার্ড ভুল')}),note);
}
function admin(){
  const blocked=new Set();let chats=[],open=null,unsub;
  const list=el('div',{className:'log'}),bans=el('div',{className:'row'}),view=el('div',{className:'log'}),tools=el('div',{className:'row'});
  show(bans,list,tools,view);
  const short=u=>u.slice(0,6);
  const toggle=u=>blocked.has(u)?deleteDoc(doc(db,'blocks',u)):setDoc(doc(db,'blocks',u),{at:serverTimestamp()});
  const btn=u=>el('button',{className:blocked.has(u)?'':'bad',textContent:(blocked.has(u)?'আনব্লক ':'ব্লক ')+short(u),onclick:()=>toggle(u).catch(fail)});
  const draw=()=>{
    bans.replaceChildren(...[...blocked].map(btn));
    list.replaceChildren(...chats.map(c=>el('div',{className:'item',onclick:()=>pick(c),
      textContent:`${c.n||0} মেসেজ · ${c.active?'চলছে':'শেষ'} · ${c.lastAt?.toDate().toLocaleString('bn-BD')??''}\n${c.last??''}`,style:'white-space:pre-wrap'})));
    tools.replaceChildren(...(open?open.users.map((u,i)=>{const b=btn(u);b.textContent=(i?'B: ':'A: ')+b.textContent;return b}):[]));
  };
  function pick(c){open=c;unsub?.();draw();
    unsub=onSnapshot(msgs(c.id),s=>view.replaceChildren(...s.docs.map(d=>msgNode(d,{mine:d.data().uid===c.users[1],label:d.data().uid===c.users[0]?'A':'B'}))),fail);
  }
  onSnapshot(query(collection(db,'chats'),orderBy('lastAt','desc'),limit(100)),s=>{chats=s.docs.map(d=>({id:d.id,...d.data()}));draw()},fail);
  onSnapshot(collection(db,'blocks'),s=>{blocked.clear();s.forEach(d=>blocked.add(d.id));draw()},fail);
}

/* ---------- লাইভ অনলাইন ---------- */
let presenceOn=false;
function presence(){
  if(presenceOn)return;presenceOn=true;
  const me=doc(db,'presence',uid),badge=document.getElementById('online');
  const beat=()=>{if(document.visibilityState==='visible')setDoc(me,{lastSeen:Date.now()}).catch(()=>{})};
  const count=async()=>{
    if(document.visibilityState!=='visible')return;
    try{
      const c=await getCountFromServer(query(collection(db,'presence'),where('lastSeen','>',Date.now()-70000)));
      badge.textContent='🟢 লাইভ অনলাইনে '+c.data().count+' জন';
    }catch(e){console.warn(e)}
  };
  badge.textContent='🟢 লাইভ…';
  beat();count();
  setInterval(beat,30000);setInterval(count,15000);
  document.addEventListener('visibilitychange',()=>{beat();count()});
}

let banned=false;
onAuthStateChanged(auth,async user=>{
  try{
    if(isAdmin){
      if(!user)return login();
      if(!(await getDoc(doc(db,'admins',user.uid))).exists())return show(el('p',{textContent:'অ্যাডমিন অনুমতি নেই। আপনার UID: '+user.uid}));
      return admin();
    }
    if(!user)return void await signInAnonymously(auth);
    uid=user.uid;presence();
    onSnapshot(doc(db,'blocks',uid),d=>{
      if(d.exists()){banned=true;stop();show(el('p',{textContent:'আপনাকে ব্লক করা হয়েছে।'}))}
      else{banned=false;home()}
    },fail);
  }catch(e){fail(e)}
});
</script>
</body>
</html>
