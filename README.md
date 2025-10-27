# Laucher-Minecraft-
Laucher for Minecraft 0.15.10
<!doctype html>
<html lang="pt-BR">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1"/>
<title>Legend Launcher by Paulo</title>
<style>
:root {
  --bg:#0b0b0d;
  --card:#121216;
  --accent:#00ff80;
  --muted:#bdbdbd;
}
html,body{margin:0;padding:0;font-family:system-ui,Roboto,Arial;background:var(--bg);color:#eee;}
body{display:flex;justify-content:center;align-items:flex-start;padding:12px;}
.app{max-width:820px;width:100%;margin-top:20px;}
.card{background:var(--card);border-radius:16px;padding:16px;box-shadow:0 8px 30px rgba(0,0,0,.6);}
h1{margin:0;font-size:20px;color:var(--accent);}
p.lead{font-size:13px;color:var(--muted);}
label{display:block;margin:10px 0 4px;font-size:13px;color:var(--muted);}
input,select,textarea,button{width:100%;box-sizing:border-box;border-radius:10px;padding:10px;border:1px solid #232327;background:#0b0b0d;color:#eee;font-size:13px;}
.row{display:flex;gap:8px;}
.row> *{flex:1;}
pre{background:#060607;padding:10px;border-radius:8px;overflow:auto;max-height:180px;font-size:12px;}
.actions{display:flex;gap:8px;margin-top:8px;}
.btn{background:var(--accent);color:#022;font-weight:600;border:none;cursor:pointer;}
.btn.ghost{background:transparent;border:1px solid #2a2a2f;color:var(--muted);}
.credits{margin-top:12px;padding:10px;border-radius:10px;background:#0a0a0b;color:var(--muted);font-size:13px;}
</style>
</head>
<body>
<div class="app">
  <div class="card">
    <h1>Legend Launcher by Paulo</h1>
    <p class="lead">Launcher experimental para Minecraft 0.15.10 / 0.14.3. Abra seu jogo ou use o editor de mundos. <strong>Faça backup sempre!</strong></p>
    
    <div class="credits">
      Créditos: <strong>@paulo_wzy77</strong> (Instagram) • <strong>@messicalvo5206</strong> (Discord)
    </div>

    <hr/>

    <label>Abrir Minecraft LegendPro</label>
    <button id="openGame" class="btn">Abrir Minecraft</button>
    <label>Ou colocar outro package name:</label>
    <input id="customPackage" placeholder="Ex: com.mojang.minecraftpe0143" />
    <button id="openCustom" class="btn ghost">Abrir outro pacote</button>

    <hr/>

    <h2 style="color:var(--accent);font-size:16px;margin-top:10px;">Pocket Editor</h2>
    <p class="lead">Edite seu mundo offline (level.dat / player.dat) — Hex + NBT experimental</p>
    <label>Selecione arquivo do mundo:</label>
    <input id="file" type="file" accept="*/*"/>
    <div class="row">
      <input id="fromHex" placeholder="Byte/Hex ou sequência (01,02,03)"/>
      <input id="toHex" placeholder="Novo byte/hex"/>
    </div>
    <div class="actions">
      <button id="countBtn" class="btn ghost">Contar ocorrências</button>
      <button id="replaceBtn" class="btn">Substituir e baixar</button>
    </div>
    <pre id="preview">Nenhum arquivo carregado.</pre>

    <div id="nbtStatus" style="margin-top:8px;color:var(--muted);font-size:13px;">Editor NBT carregado.</div>
    
    <footer style="margin-top:12px;font-size:12px;color:var(--muted);">Obs: editor NBT offline — faça backup antes de salvar alterações.</footer>
  </div>
</div>

<script src="https://unpkg.com/pako@2.1.0/dist/pako.min.js"></script>
<script src="https://unpkg.com/nbt@1.0.0/nbt.js"></script>

<script>
const openGame = document.getElementById('openGame');
const openCustom = document.getElementById('openCustom');
const customPackage = document.getElementById('customPackage');

openGame.addEventListener('click', ()=>{
  window.location.href = "intent://#Intent;package=com.mojang.LegendPro;end";
});

openCustom.addEventListener('click', ()=>{
  const pkg = customPackage.value.trim();
  if(!pkg){ alert('Digite um package name válido'); return; }
  window.location.href = `intent://#Intent;package=${pkg};end`;
});

// Editor Hex básico
function normalizeHexInput(s){
  if(!s) return null;
  s = String(s).trim().replace(/0x/gi,'').replace(/[^0-9a-fA-F, ]+/g,'');
  const parts = s.split(/[,\\s]+/).filter(Boolean);
  const bytes = parts.map(p=>{
    const n=parseInt(p,16);
    if(Number.isNaN(n)||n<0||n>255) throw new Error('Hex inválido: '+p);
    return n;
  });
  return new Uint8Array(bytes);
}
function toHex(b){ return (b<16?'0':'')+b.toString(16).toUpperCase(); }

const fileInput = document.getElementById('file');
const preview = document.getElementById('preview');
const status = document.getElementById('nbtStatus');
let currentBuffer = null;

fileInput.addEventListener('change', e=>{
  const f = e.target.files[0]; if(!f) return;
  const reader = new FileReader();
  reader.onload = ev=>{
    currentBuffer = ev.target.result;
    showPreview(currentBuffer);
    status.textContent = 'Arquivo carregado: ' + f.name + ' (' + currentBuffer.byteLength + ' bytes)';
  };
  reader.onerror=()=>{ status.textContent='Erro ao ler arquivo.'; };
  reader.readAsArrayBuffer(f);
});

function showPreview(buf){
  const view = new Uint8Array(buf.slice(0,1024));
  let lines = [];
  for(let i=0;i<view.length;i+=16){
    const chunk = view.slice(i,i+16);
    const hex = Array.from(chunk).map(b=>toHex(b)).join(' ');
    lines.push(i.toString(16).padStart(6,'0')+'  '+hex);
  }
  preview.textContent = lines.join('\n');
}

document.getElementById('countBtn').addEventListener('click', ()=>{
  try{
    if(!currentBuffer) throw new Error('Nenhum arquivo carregado');
    const from = normalizeHexInput(document.getElementById('fromHex').value);
    if(!from) throw new Error('Insira o byte ou sequência a ser buscada');
    const arr = new Uint8Array(currentBuffer);
    let c=0;
    for(let i=0;i<=arr.length-from.length;i++){
      let ok=true; for(let j=0;j<from.length;j++) if(arr[i+j]!==from[j]){ok=false;break;}
      if(ok) c++;
    }
    status.textContent='Encontrado(s) '+c+' ocorrência(s)';
  }catch(e){ status.textContent='Erro: '+e.message; }
});

document.getElementById('replaceBtn').addEventListener('click', ()=>{
  try{
    if(!currentBuffer) throw new Error('Nenhum arquivo carregado');
    const from = normalizeHexInput(document.getElementById('fromHex').value);
    const to = normalizeHexInput(document.getElementById('toHex').value);
    if(!from||!to) throw new Error('Preencha ambos os campos');
    if(from.length!==to.length) throw new Error('Origem e destino devem ter mesmo comprimento');
    const arr = new Uint8Array(currentBuffer.slice(0));
    let replaced=0;
    for(let i=0;i<=arr.length-from.length;i++){
      let ok=true; for(let j=0;j<from.length;j++) if(arr[i+j]!==from[j]){ok=false;break;}
      if(ok){ for(let j=0;j<to.length;j++) arr[i+j]=to[j]; replaced++; }
    }
    if(replaced===0){ status.textContent='Nenhuma ocorrência encontrada'; return; }
    const blob = new Blob([arr],{type:'application/octet-stream'});
    const a = document.createElement('a'); a.href=URL.createObjectURL(blob); a.download='patched_'+(fileInput.files[0]?fileInput.files[0].name:'file.patched');
    document.body.appendChild(a); a.click(); a.remove();
    status.textContent='Substituído '+replaced+' ocorrência(s).';
  }catch(e){ status.textContent='Erro: '+e.message; }
});
</script>
</body>
</html>
