# Dashboard-perpustakaan-LITERASIA-21-SMAN-21-BONE-
Data jumlah buku dan jumlah peminjaman perpustakaan LITERASIA

<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8"><meta name="viewport" content="width=device-width, initial-scale=1">
<title>Dashboard Perpustakaan SMAN 21 Bone</title>
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
<style>
:root{--navy:#094782;--blue:#0b72d7;--sky:#54b5fb;--mint:#71c0a7;--bg:#eef4f8;--ink:#18344c}
*{box-sizing:border-box}body{margin:0;background:var(--bg);font-family:Arial,sans-serif;color:var(--ink)}
header{background:linear-gradient(120deg,#07345f,#0b72d7);color:white;padding:22px 4%;display:flex;align-items:center;gap:18px;box-shadow:0 4px 16px #18344c22}
header img{width:82px;height:82px;object-fit:contain;background:#ffffff18;border-radius:14px;padding:5px}
header h1{margin:0;font-size:clamp(19px,3vw,30px);letter-spacing:.5px}header p{margin:7px 0 0;color:#dceeff}
main{max-width:1400px;margin:24px auto;padding:0 18px}
.note{background:#fff8df;border-left:4px solid #e5ad32;padding:12px 15px;border-radius:8px;margin-bottom:18px;font-size:13px;line-height:1.5}
.topbar{display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap;margin-bottom:16px}
.topbar h2{margin:0;font-size:19px}input{padding:10px 12px;border:1px solid #cbd8e3;border-radius:8px;min-width:220px}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:18px}
.card{background:white;border-radius:14px;padding:18px;box-shadow:0 5px 20px #163c5a0d;min-width:0}
.card h3{margin:0 0 16px;color:var(--navy);font-size:17px}
.wide{grid-column:1/-1}.chartbox{height:320px;position:relative}
footer{text-align:center;padding:24px;color:#6b8193;font-size:12px}
button{background:var(--navy);color:white;border:0;padding:10px 14px;border-radius:8px;cursor:pointer}button:hover{background:var(--blue)}
@media(max-width:760px){header{padding:18px}header img{width:60px;height:60px}.grid{grid-template-columns:1fr}.wide{grid-column:auto}.chartbox{height:280px}}
</style></head>
<body>
<header>
<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAcYAAAIlCAYAAABPWliYAAAQAElEQVR4Aex9B6AlN3X2kTR95tZ37+const dataPinjam = [
 {anggota:"Andi", jumlah:5},{anggota:"Siti",jumlah:8},
 {anggota:"Budi",jumlah:4},{anggota:"Nur",jumlah:7},
 {anggota:"Rahmat",jumlah:3},{anggota:"Dewi",jumlah:6}
];
const palette=['#094782','#0b72d7','#098bf5','#54b5fb','#71c0a7','#57b956'];
const common={responsive:true,maintainAspectRatio:false,plugins:{legend:{position:'bottom'}}};
let charts=[];
function draw(q=''){
 const books=dataBuku.filter(x=>x.judul.toLowerCase().includes(q));
 const loans=dataPinjam.filter(x=>x.anggota.toLowerCase().includes(q));
 charts.forEach(c=>c.destroy());charts=[];
 charts.push(new Chart(document.getElementById('stokChart'),{type:'doughnut',data:{labels:books.map(x=>x.judul),datasets:[{data:books.map(x=>x.stok),backgroundColor:palette,borderWidth:2,borderColor:'#fff'}]},options:{...common,cutout:'55%'}}));
 charts.push(new Chart(document.getElementById('totalChart'),{type:'bar',data:{labels:books.map(x=>x.judul),datasets:[{label:'Jumlah total',data:books.map(x=>x.total),backgroundColor:palette,borderRadius:6}]},options:{...common,scales:{y:{beginAtZero:true}}}}));
 charts.push(new Chart(document.getElementById('pinjamChart'),{type:'line',data:{labels:loans.map(x=>x.anggota),datasets:[{label:'Jumlah peminjaman',data:loans.map(x=>x.jumlah),borderColor:'#0b72d7',backgroundColor:'#54b5fb55',fill:true,tension:.35,pointRadius:5}]},options:{...common,scales:{y:{beginAtZero:true}}}}));
}
document.getElementById('filter').addEventListener('input',e=>draw(e.target.value.toLowerCase()));
draw();
</script></body></html>
