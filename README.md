# VOIDTR-ANIMATION
VOIDTR ANIMATION APP<!doctype html>
<html lang="tr">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#111318">
<title>VOIDTR ANIMATION</title>
<style>
:root{color-scheme:dark;--bg:#111318;--panel:#1b1f27;--line:#303744;--red:#e43d45;--muted:#aab2c0}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:#f4f6fa;font:15px system-ui,Arial}
header{height:64px;padding:0 18px;display:flex;align-items:center;justify-content:space-between;border-bottom:1px solid var(--line);background:#171a21;position:sticky;top:0}
.logo{font-weight:900;letter-spacing:1.5px}.logo b{color:var(--red)}.tag{font-size:11px;color:var(--muted)}
main{max-width:1100px;margin:auto;padding:16px;display:grid;gap:14px}
.toolbar,.panel{background:var(--panel);border:1px solid var(--line);border-radius:14px;padding:14px}
.toolbar{display:flex;gap:9px;flex-wrap:wrap;align-items:center}
button,select,.filebtn{border:1px solid var(--line);background:#252b36;color:#fff;padding:10px 13px;border-radius:9px;font:inherit}
button.active{background:var(--red);border-color:var(--red)}button:active{transform:scale(.98)}
.filebtn{cursor:pointer;display:inline-block}input[type=file]{display:none}
.workspace{display:grid;grid-template-columns:minmax(0,1fr) 260px;gap:14px}
.stage{min-height:390px;display:grid;place-items:center;background:#0c0e12;border:1px solid var(--line);border-radius:12px;overflow:hidden;position:relative}
#scene{width:100%;height:100%;min-height:390px;object-fit:contain;background:#fff}
.hint{position:absolute;bottom:10px;left:10px;background:#111c;color:#fff;padding:7px 10px;border-radius:7px;font-size:12px}
.side{display:grid;gap:14px;align-content:start}.panel h3{margin:0 0 10px;font-size:14px}.muted{color:var(--muted);font-size:12px;line-height:1.5}
select{width:100%;margin:5px 0 12px}.wide{width:100%;margin-top:8px}
.timeline{height:62px;border:1px dashed #465064;border-radius:10px;display:flex;align-items:center;padding:10px;color:var(--muted);font-size:13px}
footer{color:var(--muted);font-size:11px;text-align:center;padding:6px 0 20px}
@media(max-width:720px){.workspace{grid-template-columns:1fr}.stage,#scene{min-height:300px}.side{grid-template-columns:1fr 1fr}}
@media(max-width:420px){.side{grid-template-columns:1fr}header{height:56px}}
</style></head>
<body>
<header><div class="logo">VOIDTR <b>ANIMATION</b></div><div class="tag">2D / 3D • MOBILE STUDIO</div></header>
<main>
<div class="toolbar">
<button id="two" class="active" onclick="setMode('2D')">2D</button><button id="three" onclick="setMode('3D')">3D</button>
<label class="filebtn" for="bgfile">＋ Galeriden arka plan</label><input id="bgfile" type="file" accept="image/*">
<label class="filebtn" for="charfile">＋ Karakter fotoğrafı</label><input id="charfile" type="file" accept="image/*">
<button onclick="resetScene()">Sahneyi sıfırla</button>
</div>
<div class="workspace">
<section class="panel">
<div class="stage"><img id="scene" alt="Animasyon sahnesi" src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='1200' height='675'%3E%3Crect width='100%25' height='100%25' fill='white'/%3E%3Ctext x='50%25' y='48%25' text-anchor='middle' font-family='Arial' font-size='48' fill='%2399a0aa'%3EVOIDTR ANIMATION%3C/text%3E%3Ctext x='50%25' y='56%25' text-anchor='middle' font-family='Arial' font-size='22' fill='%23c43b42'%3EFotoğraf ekleyerek başla%3C/text%3E%3C/svg%3E"><div class="hint" id="modehint">2D sahne • Görsel ekleyebilirsin</div></div>
<div style="display:flex;justify-content:space-between;align-items:center;margin:14px 0 8px"><b>Zaman çizelgesi</b><span class="muted">Klip 1 · 00:00</span></div>
<div class="timeline">＋ Fotoğraf veya karakter ekleyerek sahneni oluştur</div>
</section>
<aside class="side">
<div class="panel"><h3>Proje ayarları</h3><label class="muted">Çözünürlük</label><select id="res"><option>720p</option><option>1080p</option><option>1440p</option><option selected>4K (3840 × 2160)</option></select><label class="muted">Kare hızı</label><select><option>24 FPS</option><option selected>30 FPS</option><option>60 FPS</option></select><button class="wide active" onclick="exportImage()">Sahneyi PNG olarak dışa aktar</button></div>
<div class="panel"><h3>Karakter alanı</h3><p class="muted" id="charstatus">Galeriden karakter fotoğrafı ekleyebilirsin. Bu başlangıç demosunda karakteri sahneye yerleştirme ve animasyon araçları henüz tamamlanmadı.</p></div>
<div class="panel"><h3>Ücretsiz başlangıç</h3><p class="muted">Bu, arayüz prototipidir. Gerçek 2D/3D animasyon motoru, video render ve 4K video dışa aktarma henüz dahil değildir.</p></div>
</aside>
</div>
<footer>VOIDTR ANIMATION • Başlangıç prototipi • Fotoğraflar cihazında işlenir</footer>
</main>
<script>
let mode='2D', bg=null, character=null;
function setMode(m){mode=m;document.getElementById('two').classList.toggle('active',m==='2D');document.getElementById('three').classList.toggle('active',m==='3D');document.getElementById('modehint').textContent=m+' sahne • '+(m==='3D'?'3D modu önizleme':'2D modu');}
function loadFile(input,kind){const f=input.files&&input.files[0];if(!f)return;const r=new FileReader();r.onload=()=>{if(kind==='bg'){bg=r.result;document.getElementById('scene').src=bg;}else{character=r.result;document.getElementById('charstatus').textContent='Karakter görseli yüklendi: '+f.name+' (bu demoda ayrı katman olarak henüz düzenlenemiyor).';}};r.readAsDataURL(f);}
document.getElementById('bgfile').addEventListener('change',e=>loadFile(e.target,'bg'));
document.getElementById('charfile').addEventListener('change',e=>loadFile(e.target,'char'));
function resetScene(){bg=null;document.getElementById('scene').src='data:image/svg+xml,%3Csvg xmlns="http://www.w3.org/2000/svg" width="1200" height="675"%3E%3Crect width="100%25" height="100%25" fill="white"/%3E%3Ctext x="50%25" y="50%25" text-anchor="middle" font-size="48" fill="%2399a0aa"%3EVOIDTR ANIMATION%3C/text%3E%3C/svg%3E';}
function exportImage(){const img=document.getElementById('scene');const c=document.createElement('canvas');c.width=3840;c.height=2160;const x=c.getContext('2d');x.fillStyle='#fff';x.fillRect(0,0,c.width,c.height);if(img.complete&&img.naturalWidth){const s=Math.max(c.width/img.naturalWidth,c.height/img.naturalHeight);const w=img.naturalWidth*s,h=img.naturalHeight*s;x.drawImage(img,(c.width-w)/2,(c.height-h)/2,w,h);}c.toBlob(b=>{const a=document.createElement('a');a.href=URL.createObjectURL(b);a.download='voidtr-scene-4k.png';a.click();URL.revokeObjectURL(a.href);},'image/png');}
</script></body></html>
