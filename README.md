# Satria-Tani
Aplikasi AI untuk identifikasi tanaman, penyakit tanaman, dan solusi pengendalian alami maupun kimia.
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Satria-Tani - Identifikasi Tanaman</title>
<style>
*{box-sizing:border-box;font-family:sans-serif}
body{margin:0;background:#f0f7ee;color:#1a2e1a;padding-bottom:80px}
header{background:#2e7d32;color:white;padding:20px;text-align:center;border-radius:0 0 20px 20px}
header h1{margin:0;font-size:24px}
header p{margin:5px 0 0;font-size:13px;opacity:.9}
.card{background:white;margin:15px;border-radius:16px;padding:16px;box-shadow:0 2px 10px rgba(0,0,0,.08)}
#preview{width:100%;height:260px;object-fit:cover;border-radius:12px;background:#e8f5e9;display:none}
.btn{display:block;width:100%;padding:14px;border:none;border-radius:12px;font-size:16px;font-weight:bold;cursor:pointer;margin-top:10px}
.btn-green{background:#2e7d32;color:white}
.btn-white{background:#e8f5e9;color:#2e7d32}
input{width:100%;padding:12px;border:1px solid #ddd;border-radius:10px;margin-top:10px}
.result{display:none}
.badge{display:inline-block;background:#e8f5e9;color:#2e7d32;padding:5px 10px;border-radius:20px;font-size:12px;font-weight:bold;margin:3px}
h3{margin:10px 0 5px}
.solusi{background:#fff8e1;padding:12px;border-radius:10px;margin-top:10px}
.solusi-kimia{background:#fce4ec;padding:12px;border-radius:10px;margin-top:10px}
.history-item{border-bottom:1px solid #eee;padding:10px 0;font-size:14px}
</style>
</head>
<body>

<header>
<h1>🌱 Satria-Tani</h1>
<p>Identifikasi Tanaman, Penyakit & Solusi Alami / Kimia</p>
</header>

<div class="card">
<h2>1. Foto Tanaman Kamu</h2>
<img id="preview">
<input type="file" id="inputFoto" accept="image/*" capture="environment">
<input type="password" id="apiKey" placeholder="Masukkan API Key PlantNet (gratis dari my.plantnet.org)">
<button class="btn btn-green" onclick="identifikasi()">🔍 IDENTIFIKASI SEKARANG</button>
<p id="status" style="text-align:center;font-size:13px;color:#666"></p>
</div>

<div class="card result" id="hasilCard">
<h2>✅ Hasil Identifikasi</h2>
<div id="hasil"></div>
<h3>🩺 Diagnosa Penyakit (Perkiraan)</h3>
<div id="penyakit"></div>
<div class="solusi">
<b>🌿 Solusi Alami:</b>
<ul>
<li>Semprot air bawang putih + sabun cuci piring 1 tetes / 500ml</li>
<li>Tabur abu sekam / arang di pangkal batang</li>
<li>Pangkas daun yang sakit, jangan dibuang di dekat tanaman</li>
</ul>
</div>
<div class="solusi-kimia">
<b>🧪 Solusi Kimia (Jika Parah):</b>
<ul>
<li>Jamur: Fungisida Mancozeb / Antracol sesuai dosis label</li>
<li>Hama Kutu: Insektisida Imidakloprid dosis rendah</li>
<li>Selalu pakai masker & sarung tangan, semprot sore hari</li>
</ul>
</div>
</div>

<div class="card">
<h2>� history Riwayat</h2>
<div id="riwayat">Belum ada riwayat</div>
<button class="btn btn-white" onclick="hapusRiwayat()">Hapus Riwayat</button>
</div>

<script>
let riwayat = JSON.parse(localStorage.getItem('satria_tani') || '[]');
tampilRiwayat();

document.getElementById('inputFoto').addEventListener('change', function(e){
  let file = e.target.files[0];
  if(!file) return;
  let url = URL.createObjectURL(file);
  let img = document.getElementById('preview');
  img.src = url; img.style.display='block';
});

function tampilRiwayat(){
  let el = document.getElementById('riwayat');
  if(riwayat.length==0){ el.innerHTML='Belum ada riwayat'; return; }
  el.innerHTML = riwayat.map(r=>`<div class="history-item">🌿 <b>${r.nama}</b><br><small>${r.tanggal}</small></div>`).join('');
}
function hapusRiwayat(){ localStorage.removeItem('satria_tani'); riwayat=[]; tampilRiwayat(); }

async function identifikasi(){
  let fileInput = document.getElementById('inputFoto');
  let apiKey = document.getElementById('apiKey').value.trim();
  if(!fileInput.files[0]){ alert('Foto dulu tanamannya!'); return; }
  if(!apiKey){ alert('Masukkan API Key PlantNet dulu! Daftar gratis di my.plantnet.org'); return; }
  document.getElementById('status').innerText = 'Mengidentifikasi... tunggu 5 detik...';
  let form = new FormData();
  form.append('images', fileInput.files[0]);
  form.append('organs', 'leaf');
  try{
    let res = await fetch(`https://my-api.plantnet.org/v2/identify/all?api-key=${apiKey}`, {method:'POST', body:form});
    let data = await res.json();
    if(!data.results || data.results.length==0){ document.getElementById('status').innerText='Tidak dikenali, coba foto lebih dekat'; return; }
    let best = data.results[0];
    let namaLatin = best.species.scientificName;
    let namaUmum = (best.species.commonNames||[]).join(', ') || '-';
    let skor = (best.score*100).toFixed(1);
    document.getElementById('hasilCard').style.display='block';
    document.getElementById('hasil').innerHTML = `<span class="badge">Kecocokan ${skor}%</span><br><br><b>Nama Latin:</b> ${namaLatin}<br><b>Nama Umum:</b> ${namaUmum}<br><b>Famili:</b> ${best.species.family?.scientificName||'-'}`;
    // Diagnosa sederhana
    document.getElementById('penyakit').innerHTML = `Daun terlihat kemungkinan <b>kekurangan nutrisi / serangan jamur ringan</b>. Cek apakah ada bercak kuning, putih, atau daun menggulung. Jika ada bercak, kemungkinan jamur / hama.`;
    document.getElementById('status').innerText='Berhasil!';
    riwayat.unshift({nama:namaLatin, tanggal:new Date().toLocaleString('id-ID')});
    localStorage.setItem('satria_tani', JSON.stringify(riwayat));
    tampilRiwayat();
    window.scrollTo({top:300, behavior:'smooth'});
  }catch(e){ document.getElementById('status').innerText='Error: '+e.message+' - Cek API Key & Internet'; }
}
</script>
</body>
</html>
