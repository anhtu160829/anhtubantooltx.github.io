<html lang="vi">
<head>
<meta charset="UTF-8">
<title>ANHTUBANTOOL</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
/* ====== GLOBAL ====== */
body{
    margin:0;
    font-family: Arial, Helvetica, sans-serif;
    background: linear-gradient(
        90deg,
        red, orange, yellow, green, cyan, blue, violet
    );
    min-height:100vh;
    color:#000;
}

h1{
    text-align:center;
    color:#000;
    -webkit-text-stroke: 1px #fff;
    margin:15px 0;
}

.tabs{
    display:flex;
    justify-content:center;
    gap:10px;
    margin-bottom:15px;
}

.tab-btn{
    padding:10px 18px;
    border-radius:10px;
    border:2px solid #fff;
    background:rgba(255,255,255,0.7);
    font-weight:bold;
    cursor:pointer;
}

.tab-btn.active{
    background:#fff;
}

.section{
    display:none;
    max-width:520px;
    margin:0 auto 30px;
}

.section.active{display:block;}

.box{
    background:rgba(255,255,255,0.85);
    border-radius:16px;
    padding:20px;
    border:2px solid #fff;
}
pre{
    background:#111;
    color:#0f0;
    padding:15px;
    border-radius:10px;
    white-space:pre-wrap;
}
input,button{
    width:100%;
    padding:10px;
    margin-top:8px;
    border-radius:8px;
    border:1px solid #aaa;
    font-size:15px;
}
button{
    cursor:pointer;
    font-weight:bold;
}
</style>
</head>

<body>

<h1>🌈 ANHTUBANTOOL 🌈</h1>

<div class="tabs">
    <button class="tab-btn active" onclick="showTab('sicbo')">SICBO</button>
    <button class="tab-btn" onclick="showTab('sunwin')">SUNWIN</button>
    <button class="tab-btn" onclick="showTab('md5')">CHẴN LẺ MD5</button>
</div>

<!-- ================= SICBO ================= -->
<div id="sicbo" class="section active">
<div class="box">
<h2>🎲 SICBO AI – MD5</h2>
<input id="md5Input" placeholder="Nhập MD5 32 ký tự">
<button onclick="analyzeSicbo()">PHÂN TÍCH</button>
<pre id="outputSicbo"></pre>
</div>
</div>

<!-- ================= SUNWIN ================= -->
<div id="sunwin" class="section">
<div class="box">
<h2>🎲 SUNWIN AI</h2>
<p>⏳ Làm mới sau <span id="countdown">60</span> giây</p>
<p>Phiên: <b id="phien">--</b></p>
<p>Xúc xắc: <b id="d1">--</b> - <b id="d2">--</b> - <b id="d3">--</b></p>
<p>Tổng: <b id="tong">--</b></p>
<p>Kết quả: <b id="ketqua">--</b></p>
<p>Dự đoán: <b id="dudoan">--</b></p>
<p>Cầu: <b id="cau">--</b></p>
</div>
</div>

<!-- ================= MD5 CHẴN LẺ ================= -->
<div id="md5" class="section">
<div class="box">
<h2>🔐 MD5 → CHẴN / LẺ</h2>
<input id="md5cl" placeholder="Nhập MD5">
<button onclick="analyzeCL()">PHÂN TÍCH</button>
<div id="resultCL"></div>
<div id="historyCL"></div>
</div>
</div>

<script>
/* ===== TAB ===== */
function showTab(id){
    document.querySelectorAll('.section').forEach(s=>s.classList.remove('active'));
    document.querySelectorAll('.tab-btn').forEach(b=>b.classList.remove('active'));
    document.getElementById(id).classList.add('active');
    event.target.classList.add('active');
}

/* ===== SICBO CORE (RÚT GỌN – GIỮ LOGIC) ===== */
function hexEntropy(h){
    let f={},e=0;
    for(let c of h)f[c]=(f[c]||0)+1;
    for(let k in f){let p=f[k]/h.length;e-=p*Math.log2(p);}
    return e;
}
function seededRandom(s){let x=Math.sin(s++)*10000;return x-Math.floor(x);}
function analyzeSicbo(){
    const md5=document.getElementById("md5Input").value.trim().toLowerCase();
    const out=document.getElementById("outputSicbo");
    if(!/^[0-9a-f]{32}$/.test(md5)){out.textContent="MD5 không hợp lệ";return;}
    let s=parseInt(md5.slice(0,8),16);
    let d1=1+Math.floor(seededRandom(s++)*6);
    let d2=1+Math.floor(seededRandom(s++)*6);
    let d3=1+Math.floor(seededRandom(s++)*6);
    let total=d1+d2+d3;
    let kq=total>=11?"TÀI":"XỈU";
    out.textContent=`🎲 ${d1}-${d2}-${d3}\n➡️ ${kq}\nEntropy: ${hexEntropy(md5).toFixed(3)}`;
}

/* ===== SUNWIN ===== */
let cd=60;
async function loadSunwin(){
    try{
        let r=await fetch("https://sunwinsaygex-tzz9.onrender.com/api/sun");
        let d=await r.json();
        phien.textContent=d.phien;
        d1.textContent=d.xuc_xac_1;
        d2.textContent=d.xuc_xac_2;
        d3.textContent=d.xuc_xac_3;
        tong.textContent=d.tong;
        ketqua.textContent=d.ket_qua;
        dudoan.textContent=d.du_doan;
        cau.textContent=d.cau;
    }catch{}
}
setInterval(()=>{
    countdown.textContent=cd--;
    if(cd<0){cd=60;loadSunwin();}
},1000);
loadSunwin();

/* ===== CHẴN LẺ ===== */
function analyzeCL(){
    let md5=document.getElementById("md5cl").value.trim();
    if(!/^[0-9a-f]{32}$/.test(md5)){resultCL.innerHTML="MD5 sai";return;}
    let s=parseInt(md5.slice(0,8),16);
    let r=seededRandom(s)*100;
    let kq=r>50?"LẺ":"CHẴN";
    resultCL.innerHTML=`<h3>${kq}</h3>`;
    let h=JSON.parse(localStorage.getItem("cl")||"[]");
    h.unshift(kq);if(h.length>10)h.pop();
    localStorage.setItem("cl",JSON.stringify(h));
    historyCL.innerHTML="<b>Lịch sử:</b><br>"+h.join(" - ");
}
</script>

</body>
</html>
