<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>GC Services</title>

<style>
body{
  margin:0;
  font-family:'Segoe UI',sans-serif;
  background:#f4f6f9;
}
.screen{display:none;padding:25px;}
.active{display:block;}

#welcome{
  background:#123c8c;
  color:white;
  height:100vh;
  display:flex;
  justify-content:center;
  align-items:center;
  flex-direction:column;
  font-size:24px;
}

.header{
  text-align:center;
  font-size:20px;
  font-weight:600;
  color:#123c8c;
  margin-bottom:20px;
}

.card{
  background:white;
  padding:15px;
  margin:12px 0;
  border-radius:10px;
  box-shadow:0 3px 8px rgba(0,0,0,0.08);
  cursor:pointer;
}

button{
  width:100%;
  padding:10px;
  margin-top:10px;
  border:none;
  border-radius:6px;
  background:#123c8c;
  color:white;
  cursor:pointer;
}

input, textarea, select{
  width:100%;
  padding:8px;
  margin-top:8px;
  border-radius:6px;
  border:1px solid #ccc;
}

#chatBox{
  background:white;
  height:260px;
  overflow:auto;
  padding:10px;
  border-radius:8px;
  margin-bottom:10px;
}

.user{text-align:right;}
.system{color:#123c8c;}

.small{font-size:12px;color:#666;}
</style>
</head>
<body>

<!-- Welcome -->
<div id="welcome" class="screen active">
  <div>GC Services</div>
  <div class="small">Sistem Layanan Bimbingan dan Konseling</div>
</div>

<!-- Dashboard -->
<div id="home" class="screen">
  <div class="header">Beranda Layanan</div>

  <div class="card" onclick="openScreen('kategori')">
    Layanan Konsultasi
  </div>

  <div class="card" onclick="openScreen('assessment')">
    Asesmen Kondisi Emosi
  </div>

  <div class="card" onclick="openScreen('jadwal')">
    Pengajuan Jadwal Konseling
  </div>

  <div class="card" onclick="openScreen('kotak')">
    Kotak Aspirasi dan Permasalahan
  </div>

  <div class="card" onclick="openScreen('history')">
    Riwayat Konsultasi
  </div>
</div>

<!-- Kategori Konsultasi -->
<div id="kategori" class="screen">
  <div class="header">Pilih Bidang Konsultasi</div>

  <div class="card" onclick="startChat('akademik')">Akademik</div>
  <div class="card" onclick="startChat('pribadi')">Pribadi</div>
  <div class="card" onclick="startChat('sosial')">Sosial</div>

  <button onclick="openScreen('home')">Kembali</button>
</div>

<!-- Chat -->
<div id="chat" class="screen">
  <div class="header">Sesi Konsultasi</div>
  <div id="chatBox"></div>
  <input type="text" id="chatInput" placeholder="Tuliskan permasalahan atau pertanyaan...">
  <button onclick="sendMessage()">Kirim</button>
  <button onclick="saveSession()">Simpan Sesi</button>
  <button onclick="openScreen('kategori')">Kembali</button>
</div>

<!-- Assessment -->
<div id="assessment" class="screen">
  <div class="header">Asesmen Emosi</div>

  <label>Kondisi perasaan saat ini:</label>
  <select id="mood">
    <option>Tenang</option>
    <option>Cemas</option>
    <option>Sedih</option>
    <option>Marah</option>
  </select>

  <button onclick="checkMood()">Lihat Rekomendasi</button>
  <div id="result" style="margin-top:10px;"></div>

  <button onclick="openScreen('home')">Kembali</button>
</div>

<!-- Jadwal -->
<div id="jadwal" class="screen">
  <div class="header">Pengajuan Jadwal</div>

  <input type="text" placeholder="Nama">
  <select>
    <option>Tatap Muka</option>
    <option>Virtual</option>
  </select>
  <input type="date">

  <button onclick="alert('Pengajuan berhasil dikirim.')">Kirim</button>
  <button onclick="openScreen('home')">Kembali</button>
</div>

<!-- Kotak -->
<div id="kotak" class="screen">
  <div class="header">Kotak Aspirasi (Anonim)</div>

  <textarea id="anonText" rows="5"></textarea>
  <button onclick="saveAnon()">Kirim</button>
  <button onclick="openScreen('home')">Kembali</button>
</div>

<!-- History -->
<div id="history" class="screen">
  <div class="header">Riwayat Konsultasi</div>
  <div id="historyList"></div>
  <button onclick="openScreen('home')">Kembali</button>
</div>

<script>

setTimeout(()=>{openScreen('home')},2000);

function openScreen(id){
  document.querySelectorAll('.screen').forEach(s=>s.classList.remove('active'));
  document.getElementById(id).classList.add('active');
}

/* CHAT SYSTEM */
let currentCategory="";
let session=[];

function startChat(category){
  currentCategory=category;
  session=[];
  document.getElementById("chatBox").innerHTML="";
  openScreen("chat");
}

function generateResponse(text){
  text=text.toLowerCase();

  if(currentCategory==="akademik"){
    if(text.includes("nilai")) return "Perlu ditinjau strategi belajar yang digunakan. Apakah sudah memiliki jadwal belajar rutin?";
    if(text.includes("tidak paham")) return "Bagian mana yang paling sulit dipahami?";
  }

  if(currentCategory==="pribadi"){
    if(text.includes("sedih")) return "Perasaan tersebut wajar. Apakah ada peristiwa tertentu yang memicunya?";
    if(text.includes("cemas")) return "Coba jelaskan situasi yang membuat Anda merasa demikian.";
  }

  if(currentCategory==="sosial"){
    if(text.includes("teman")) return "Apakah terjadi kesalahpahaman atau konflik?";
    if(text.includes("dibully")) return "Situasi tersebut perlu ditangani dengan serius. Mohon jelaskan lebih lanjut.";
  }

  return "Terima kasih telah menyampaikan hal tersebut. Mohon uraikan lebih rinci.";
}

function sendMessage(){
  let input=document.getElementById("chatInput");
  if(input.value.trim()==="") return;

  session.push("Pengguna: "+input.value);
  document.getElementById("chatBox").innerHTML+=`<p class="user">${input.value}</p>`;

  let reply=generateResponse(input.value);

  setTimeout(()=>{
    session.push("Sistem: "+reply);
    document.getElementById("chatBox").innerHTML+=`<p class="system">${reply}</p>`;
  },500);

  input.value="";
}

function saveSession(){
  let all=JSON.parse(localStorage.getItem("sessions")||"[]");
  all.push(session);
  localStorage.setItem("sessions",JSON.stringify(all));
  alert("Sesi berhasil disimpan.");
}

/* HISTORY */
document.getElementById("history").addEventListener("click",()=>{
  let list=document.getElementById("historyList");
  list.innerHTML="";
  let data=JSON.parse(localStorage.getItem("sessions")||"[]");
  data.forEach((s,i)=>{
    list.innerHTML+=`<div class="card"><b>Sesi ${i+1}</b><br>${s.join("<br>")}</div>`;
  });
});

/* ANON */
function saveAnon(){
  let text=document.getElementById("anonText").value;
  let data=JSON.parse(localStorage.getItem("anon")||"[]");
  data.push(text);
  localStorage.setItem("anon",JSON.stringify(data));
  alert("Pesan berhasil dikirim.");
}

/* MOOD */
function checkMood(){
  let mood=document.getElementById("mood").value;
  let result="";
  if(mood==="Cemas") result="Disarankan melakukan teknik relaksasi dan konsultasi lebih lanjut.";
  if(mood==="Sedih") result="Pertimbangkan berbagi cerita melalui layanan konsultasi.";
  if(mood==="Marah") result="Ambil waktu menenangkan diri sebelum mengambil keputusan.";
  if(mood==="Tenang") result="Pertahankan kondisi positif tersebut.";
  document.getElementById("result").innerHTML=result;
}

</script>

</body>
</html>
