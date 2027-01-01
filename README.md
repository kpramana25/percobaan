<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>MY NOTES</title>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<style>
*{box-sizing:border-box}body{font-family:system-ui;background:#eef3f0;color:#18392e;margin:0;padding:24px}main{max-width:440px;margin:40px auto;background:white;padding:24px;border-radius:20px;box-shadow:0 10px 30px #0001}h1{margin:0 0 8px}input,button{font:inherit;width:100%;padding:12px;margin:7px 0;border-radius:10px;border:1px solid #b6c9bf}button{background:#185b43;color:white;border:0;cursor:pointer}button:disabled{opacity:.6}li{padding:10px;border-bottom:1px solid #ddd;overflow-wrap:anywhere}#status{font-size:14px;overflow-wrap:anywhere} [hidden]{display:none!important}
</style>
</head>
<body>
<main>
<h1>MY NOTES</h1>
<p>Latihan GitHub + Supabase</p>
<form id="login">
<input id="email" type="email" placeholder="Email" required>
<input id="password" type="password" placeholder="Password" required>
<button type="submit">Masuk</button>
</form>
<section id="notes" hidden>
<form id="add">
<input id="title" placeholder="Tulis catatan..." required maxlength="200">
<button type="submit">Simpan catatan</button>
</form>
<ul id="list"></ul>
<button id="logout">Keluar</button>
</section>
<p id="status" role="status"></p>
</main>
<script>
const db = window.supabase.createClient(
  'https://pusyuaxxuthahrgufnak.supabase.co',
  'sb_publishable_c-hGjne5W3oVRDka7XCcFw_0oRmNSqj'
);
const el = id => document.getElementById(id);
const say = text => el('status').textContent = text;
async function loadNotes(){
  const {data,error} = await db.from('demo_notes')
    .select('id,title,created_at').order('created_at',{ascending:false});
  if(error){say(error.message);return;}
  el('list').replaceChildren();
  for(const item of data){
    const li = document.createElement('li');
    li.textContent = item.title;
    el('list').append(li);
  }
  say(data.length ? data.length + ' catatan tersimpan.' : 'Belum ada catatan.');
}
async function showSession(session){
  el('login').hidden=!!session;
  el('notes').hidden=!session;
  el('list').replaceChildren();
  if(session) await loadNotes();
  else say('Silakan masuk.');
}
el('login').onsubmit=async e=>{
  e.preventDefault();
  const btn=e.currentTarget.querySelector('button');
  btn.disabled=true;
  try{
    const {data,error}=await db.auth.signInWithPassword({
      email:el('email').value.trim(),password:el('password').value
    });
    el('password').value='';
    if(error){say(error.message);return;}
    await showSession(data.session);
  }finally{btn.disabled=false;}
};
el('add').onsubmit=async e=>{
  e.preventDefault();
  const title=el('title').value.trim();
  if(!title)return;
  const btn=e.currentTarget.querySelector('button');
  btn.disabled=true;
  try{
    const {error}=await db.from('demo_notes').insert({title});
    if(error){say(error.message);return;}
    el('title').value='';
    await loadNotes();
  }finally{btn.disabled=false;}
};
el('logout').onclick=async()=>{
  const {error}=await db.auth.signOut();
  if(error){say(error.message);return;}
  await showSession(null);
};
db.auth.getSession().then(({data,error})=>{
  if(error)say(error.message);
  else showSession(data.session);
});
</script>
</body>
</html>
