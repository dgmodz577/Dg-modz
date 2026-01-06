<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<title>DG MODZ | Menu</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:Arial}
body{background:#000;color:#fff}

/* LOGIN */
#login{
position:absolute;top:50%;left:50%;
transform:translate(-50%,-50%);
width:320px;background:#0a0a0a;
border:2px solid #ff0000;
border-radius:14px;padding:20px;
box-shadow:0 0 25px #ff0000
}
#login h1{text-align:center;color:#ff0000}
#login input{
width:100%;padding:10px;margin:10px 0;
background:#000;border:1px solid #ff0000;color:#fff
}
#login button{
width:100%;padding:10px;
background:#ff0000;border:none;color:#fff;font-weight:bold
}

/* BOTÃO */
#openMenu{
position:fixed;bottom:20px;right:20px;
width:55px;height:55px;border-radius:50%;
background:#ff0000;color:#fff;
border:none;font-size:24px;
display:none;z-index:999;
box-shadow:0 0 15px #ff0000
}

/* MENU */
#menu{
position:fixed;top:80px;left:20px;
width:340px;background:#0a0a0a;
border:2px solid #ff0000;
border-radius:10px;display:none;
box-shadow:0 0 25px #ff0000
}

/* HEADER */
#header{
background:#c40000;
padding:10px;
text-align:center;
font-weight:bold;
letter-spacing:1px
}

/* TABS */
#tabs{display:flex;background:#b00000}
.tab{
flex:1;padding:8px;text-align:center;
font-size:13px;cursor:pointer;
border-right:1px solid #700000
}
.tab:last-child{border-right:none}
.tab.active{background:#ff0000}

/* CONTENT */
.content{padding:12px;display:none}
.content.active{display:block}

/* OPTIONS */
.row{
display:flex;justify-content:space-between;
align-items:center;margin:8px 0
}

/* TOGGLE */
.toggle{
width:42px;height:20px;
background:#333;border-radius:20px;
position:relative;cursor:pointer;
transition:.2s
}
.toggle::after{
content:"";width:16px;height:16px;
background:#ff0000;border-radius:50%;
position:absolute;top:2px;left:2px;
transition:.2s
}
.toggle.on{background:#00aa44}
.toggle.on::after{left:24px;background:#00ff88}

input[type=range]{width:100%}

.footer{
padding:8px;text-align:center;
border-top:1px solid #400000;
color:#00ff88;font-size:13px
}
</style>
</head>

<body>

<!-- LOGIN -->
<div id="login">
<h1>DG MODZ</h1>
<input id="keyInput" placeholder="Digite sua KEY">
<button onclick="checkKey()">ENTRAR</button>
</div>

<button id="openMenu" onclick="toggleMenu()">≡</button>

<!-- MENU -->
<div id="menu">
<div id="header">DG MODZ • FREE FIRE</div>

<div id="tabs">
<div class="tab active" onclick="openTab(0)">AIM</div>
<div class="tab" onclick="openTab(1)">ESP</div>
<div class="tab" onclick="openTab(2)">MISC</div>
<div class="tab" onclick="openTab(3)">SUP</div>
<div class="tab" onclick="openTab(4)">INFO</div>
</div>

<!-- AIM -->
<div class="content active">
<div class="row"><span>Ativar Aimbot</span><div class="toggle" onclick="toggleBtn(this)"></div></div>
<div class="row"><span>Exibir FOV</span><div class="toggle" onclick="toggleBtn(this)"></div></div>
<label>Regular FOV</label>
<input type="range" min="0" max="360">
<div class="row"><span>Alvo</span><span>Cabeça</span></div>
</div>

<!-- ESP -->
<div class="content">
<div class="row"><span>Ativar ESP</span><div class="toggle" onclick="toggleBtn(this)"></div></div>
<div class="row"><span>Ocultar em transmissão</span><div class="toggle" onclick="toggleBtn(this)"></div></div>
<div class="row"><span>Holograma</span><div class="toggle" onclick="toggleBtn(this)"></div></div>
</div>

<!-- MISC -->
<div class="content">
<div class="row"><span>No Recoil</span><div class="toggle" onclick="toggleBtn(this)"></div></div>
<div class="row"><span>Teleport 8m</span><div class="toggle" onclick="toggleBtn(this)"></div></div>
<div class="row"><span>Voar Player</span><div class="toggle" onclick="toggleBtn(this)"></div></div>
</div>

<!-- SUP -->
<div class="content">
<p>Suporte indisponível</p>
</div>

<!-- INFO -->
<div class="content">
<p>DG MODZ</p>
<p>Versão: 1.0</p>
<p>Status: ATIVO</p>
</div>

<div class="footer">STATUS: ACTIVE</div>
</div>

<script>
/* KEY PADRÃO */
if(!localStorage.getItem("dg_keys")){
localStorage.setItem("dg_keys",JSON.stringify([
{code:"DG-123",status:"active",expire:Date.now()+30*86400000}
]));
}

/* LOGIN */
function checkKey(){
let keys=JSON.parse(localStorage.getItem("dg_keys"));
let k=keys.find(x=>x.code===keyInput.value);
if(!k)return alert("KEY inválida");
if(k.status!=="active")return alert("KEY pausada");
if(Date.now()>k.expire)return alert("KEY expirada");
login.style.display="none";
openMenu.style.display="block";
}

/* MENU */
function toggleMenu(){
menu.style.display = menu.style.display==="block"?"none":"block";
}

/* TABS */
function openTab(i){
document.querySelectorAll('.tab').forEach(t=>t.classList.remove('active'));
document.querySelectorAll('.content').forEach(c=>c.classList.remove('active'));
document.querySelectorAll('.tab')[i].classList.add('active');
document.querySelectorAll('.content')[i].classList.add('active');
}

/* TOGGLE FUNCIONAL */
function toggleBtn(el){
el.classList.toggle("on");
}
</script>

</body>
</html>
