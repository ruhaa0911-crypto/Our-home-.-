// ===== PUT YOUR OWN VALUES HERE (never the service_role key) =====
const URL_='https://rezumckjybqiwhkxtdez.supabase.co', KEY='sb_publishable_p7hxPZwUmywvO2sFUJUYhw_irwqPaFe';
const sb=supabase.createClient(URL_,KEY), $=s=>document.querySelector(s);
let admin=false,muted=false,D={};
const el=(tag,props={},...kids)=>{const e=Object.assign(document.createElement(tag),props);e.append(...kids.filter(Boolean));return e};
const btn=(t,f)=>el('button',{type:'button',textContent:t,onclick:f});
const q=async p=>{const{data,error}=await p;if(error){alert(error.message);throw error}return data};
function beep(f=600){if(muted)return;const a=beep.a||=new AudioContext(),o=a.createOscillator(),g=a.createGain();o.frequency.value=f;g.gain.value=.1;o.connect(g).connect(a.destination);o.start();o.stop(a.currentTime+.1)}
async function start(){
 const{data:{session}}=await sb.auth.getSession();$('#loader').hidden=true;
 $('#login').hidden=!!session;$('#app').hidden=$('#player').hidden=!session;if(!session)return;
 const me=await q(sb.from('members').select('role').eq('user_id',session.user.id).maybeSingle());
 if(!me){await sb.auth.signOut();alert('This account is not invited.');return location.reload()}
 admin=me.role==='admin';await load();
}
async function load(){
 const t=n=>q(sb.from(n).select('*').order('id'));
 const[chapters,progress,items]=await Promise.all(['chapters','progress','items'].map(t));
 D={chapters,progress,items};
 const paths=items.filter(i=>i.path).map(i=>i.path);
 const urls=paths.length?await q(sb.storage.from('media').createSignedUrls(paths,86400)):[];
 items.forEach(i=>i.src=urls.find(u=>u.path===i.path)?.signedUrl);
 admin?await dashboard():home();
}
const done=id=>D.progress.some(p=>p.id===id);
function embed(u){try{const x=new URL(u);
 if(x.hostname==='open.spotify.com')return 'https://open.spotify.com/embed'+x.pathname;
 const v=x.hostname==='youtu.be'?x.pathname.slice(1):/(^|\.)youtube\.com$/.test(x.hostname)&&x.searchParams.get('v');
 return v?'https://www.youtube.com/embed/'+encodeURIComponent(v):null}catch{return null}}
function view(i){
 const cap=el('figcaption',{textContent:[i.day,i.title].filter(Boolean).join(' · ')});
 if(i.kind==='photo')return el('figure',{},el('img',{src:i.src,alt:i.title||'memory',loading:'lazy'}),cap);
 if(i.kind==='song')return el('figure',{},cap,el('audio',{src:i.src,controls:true}));
 if(i.kind==='link'){const s=embed(i.body);return el('figure',{},cap,s?el('iframe',{src:s,height:200,allow:'encrypted-media'}):el('p',{textContent:'Unsupported link'}))}
 return el('figure',{},cap,el('p',{textContent:i.body,style:'white-space:pre-wrap'}));
}
const content=n=>el('div',{className:'gallery'},...D.items.filter(i=>i.chapter===n).map(view));
function home(){
 const app=$('#app');app.replaceChildren(el('p',{textContent:`${D.progress.length} of 4 chapters unlocked`}),el('progress',{max:4,value:D.progress.length,style:'width:100%'}));
 for(const c of D.chapters){const s=el('section',{},el('h2',{textContent:`Chapter ${c.id}: ${c.title}`}));app.append(s);
  if(done(c.id))s.append(content(c.id));
  else if(c.id===1||done(c.id-1))s.append(btn('Play to unlock',e=>{e.target.remove();games[c.id](s)}));
  else s.append(el('p',{textContent:'Locked. Finish the chapter before this one.'}))}
 if(done(4)){const s=el('section',{style:'text-align:center'},el('h2',{textContent:'One last surprise'}));
  s.append(el('button',{className:'env',textContent:'✉',ariaLabel:'Open envelope',onclick:e=>{e.target.remove();beep(880);s.append(el('div',{className:'open'},content(5)))}}));app.append(s)}
}
async function win(){
 beep(990);const b=$('#box');b.replaceChildren(el('h2',{textContent:'You found another piece of our home. ♡'}),btn('Open',async()=>{b.close();await load();const o=[...document.querySelectorAll('section')][D.progress.length-1];o?.classList.add('open');o?.scrollIntoView()}));b.showModal();
}
const games={
 1:async s=>{const n=(await q(sb.rpc('game_info'))).balloons,key=Math.random()*n|0,sky=el('div',{className:'sky'});
  for(let i=0;i<n;i++)sky.append(el('button',{ariaLabel:'Balloon',onclick:async e=>{const b=e.target;b.className='pop';b.disabled=true;beep(300+Math.random()*500);if(i===key){await q(sb.rpc('complete_game',{c:1}));win()}}}));
  s.append(el('p',{textContent:'One balloon hides the key.'}),sky)},
 2:async s=>{const qs=await q(sb.rpc('get_quiz')),ans={},f=el('form');
  if(qs.length<3)return s.append('The quiz is not ready yet.');
  qs.forEach((x,n)=>{const sel=el('select',{required:true,onchange:()=>{ans[x.id]=+sel.value;p.textContent=`${Object.keys(ans).length}/${qs.length} answered`}},el('option',{value:'',textContent:'Choose'}),...x.options.map((o,i)=>el('option',{value:i,textContent:o})));f.append(el('label',{textContent:`${n+1}. ${x.q}`},sel))});
  const p=el('p');f.append(p,el('button',{textContent:'Check answers'}));
  f.onsubmit=async e=>{e.preventDefault();const score=await q(sb.rpc('submit_quiz',{answers:ans}));score>=3?win():p.textContent=`Score ${score}/${qs.length}. You need 3. Try again.`};s.append(f)},
 3:s=>{const g=el('div',{className:'cards'});let a=null,busy=false,found=0;
  [...'♡✿☾★♫✉♡✿☾★♫✉'].sort(()=>Math.random()-.5).forEach(v=>{const c=btn('',async()=>{if(busy||c.classList.contains('up'))return;c.classList.add('up');beep();
   if(!a)return a=c;
   if(a.textContent===v){a=null;if(++found===6){await q(sb.rpc('complete_game',{c:3}));win()}}
   else{busy=true;setTimeout(()=>{a.classList.remove('up');c.classList.remove('up');a=null;busy=false},800)}});
   c.append(el('span',{textContent:v}));g.append(c)});s.append(g)},
 4:async s=>{const i=await q(sb.rpc('game_info')),input=el('input',{placeholder:'Your answer'}),p=el('p');
  s.append(el('h3',{textContent:i.scrambled}),input,btn('Solve',async()=>{(await q(sb.rpc('solve',{guess:input.value})))?win():p.textContent='Not quite. Try again.'}),btn('Show hint',()=>p.textContent=i.hint),p)}
};
function form(title,fields,save){
 const f=el('form',{},el('h3',{textContent:title}),...fields,el('button',{textContent:'Save'}));
 f.onsubmit=async e=>{e.preventDefault();const b=f.lastChild;b.disabled=true;try{await save(f);await load()}finally{b.disabled=false}};return f;
}
const inp=(name,placeholder,o={})=>el('input',{name,placeholder,...o});
const sel=(name,list)=>el('select',{name},...list.map(([value,textContent])=>el('option',{value,textContent})));
const row=(text,edit,del)=>el('p',{},text,edit&&btn('Edit',async()=>{await edit();load()}),btn('Delete',async()=>{if(confirm('Delete this?')){await del();load()}}));
async function dashboard(){
 const[quiz,set]=await Promise.all([q(sb.from('quiz').select('*').order('id')),q(sb.from('settings').select('*').single())]);
 const where=[[0,'Background music'],...D.chapters.map(c=>[c.id,'Chapter '+c.id]),[5,'Final surprise']];
 const add=form('Add memory, letter or song',[sel('chapter',where),sel('kind',[['photo','Photo'],['message','Message'],['song','Song file'],['link','Spotify / YouTube link']]),inp('title','Caption'),inp('day','',{type:'date'}),el('textarea',{name:'body',placeholder:'Message or link'}),inp('file','',{type:'file',accept:'image/*,audio/*'})],async f=>{
  const d=Object.fromEntries(new FormData(f)),file=d.file;delete d.file;d.day||=null;
  if(d.kind==='photo'||d.kind==='song'){if(!file.size)return alert('Choose a file');d.path=crypto.randomUUID();await q(sb.storage.from('media').upload(d.path,file,{contentType:file.type}))}
  await q(sb.from('items').insert(d))});
 const list=el('section',{},el('h3',{textContent:'Uploaded'}),...D.items.map(i=>row(`${where.find(w=>w[0]===i.chapter)?.[1]}: ${i.kind} ${i.title||''}`,async()=>{const title=prompt('Caption',i.title||''),body=prompt('Message or link',i.body||'');if(title!==null&&body!==null)await q(sb.from('items').update({title,body}).eq('id',i.id))},async()=>{if(i.path)await q(sb.storage.from('media').remove([i.path]));await q(sb.from('items').delete().eq('id',i.id))})));
 const titles=el('section',{},el('h3',{textContent:'Chapter names'}),...D.chapters.map(c=>btn(`${c.id}. ${c.title}`,async()=>{const title=prompt('New name',c.title);if(title){await q(sb.from('chapters').update({title}).eq('id',c.id));load()}})));
 const fill=x=>[inp('q','Question',{required:true,value:x?.q||''}),...[0,1,2].map(n=>inp('o'+n,'Choice '+(n+1),{required:true,value:x?.options[n]||''})),sel('answer',[[0,'Choice 1 is right'],[1,'Choice 2 is right'],[2,'Choice 3 is right']])];
 const qrow=f=>{const d=new FormData(f);return{q:d.get('q'),options:[0,1,2].map(n=>d.get('o'+n)),answer:+d.get('answer')}};
 const quizBox=el('section',{},el('h3',{textContent:'Quiz (add at least 3)'}),...quiz.map(x=>row(x.q,async()=>{const t=prompt('Question',x.q),o=prompt('Three choices, separated by |',x.options.join('|'))?.split('|'),a=prompt('Right choice (1-3)',x.answer+1);if(t&&o?.length===3&&a>=1&&a<=3)await q(sb.from('quiz').update({q:t,options:o,answer:a-1}).eq('id',x.id))},()=>q(sb.from('quiz').delete().eq('id',x.id)))),form('New question',fill(),f=>q(sb.from('quiz').insert(qrow(f)))));
 const game=form('Game settings',[inp('balloons','Balloons',{type:'number',min:3,max:30,value:set.balloons}),inp('word','Secret word',{value:set.word,required:true}),inp('hint','Hint',{value:set.hint})],f=>q(sb.from('settings').update(Object.fromEntries(new FormData(f))).eq('id',1)));
 const prog=el('section',{},el('h3',{textContent:`His progress: ${D.progress.length}/4`}),...D.progress.map(p=>el('p',{textContent:`Chapter ${p.id} ✓ ${p.score!=null?'score '+p.score:''}`})),btn('Reset all progress',async()=>{if(confirm('Reset?')){await q(sb.from('progress').delete().gte('id',1));load()}}));
 $('#app').replaceChildren(prog,add,list,titles,quizBox,game);
}
$('#login').onsubmit=async e=>{e.preventDefault();await q(sb.auth.signInWithPassword({email:$('#email').value,password:$('#pass').value}));start()};
$('#out').onclick=async()=>{await sb.auth.signOut();location.reload()};
$('#mute').onclick=e=>{muted=!muted;e.target.textContent=muted?'Sound off':'Sound on'};
const bg=new Audio();bg.loop=true;
bg.onplay=()=>$('#music').textContent='Pause music';bg.onpause=()=>$('#music').textContent='Play music';
$('#music').onclick=()=>{const t=D.items?.find(i=>i.chapter===0&&i.kind==='song');if(!t)return alert('No background music uploaded yet.');if(!bg.src)bg.src=t.src;bg.paused?bg.play():bg.pause()};
start();
