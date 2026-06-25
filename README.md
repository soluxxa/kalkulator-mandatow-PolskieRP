<!DOCTYPE html>
<html lang="pl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Kalkulator mandatów PolskieRP</title>

<style>
body{
  font-family:Arial;
  background:#111;
  color:#fff;
  max-width:1000px;
  margin:20px auto;
  padding:20px;
}

.card{
  background:#222;
  padding:10px;
  margin:8px 0;
  border-radius:8px;
}

.row{
  display:grid;
  grid-template-columns:40px 1fr 1fr 220px;
  gap:10px;
  align-items:center;
}

.right{font-size:14px;}

.right div{margin-bottom:4px;}

input[type=range],input{width:100%;}

button{
  padding:8px;
  margin-top:5px;
  width:100%;
  cursor:pointer;
  background:#444;
  color:#fff;
  border:none;
  border-radius:6px;
}

button:hover{background:#555;}

#topLogin{
  position:fixed;
  top:10px;
  right:10px;
  background:#222;
  padding:8px;
  border-radius:8px;
  width:180px;
  font-size:12px;
}

#adminPanel{
  display:none;
  background:#222;
  padding:10px;
  margin-bottom:10px;
  border-radius:8px;
}
</style>
</head>

<body>

<h1>Kalkulator mandatów PolskieRP</h1>

<!-- LOGIN -->
<div id="topLogin">
<input id="login" placeholder="login">
<input type="password" id="password" placeholder="hasło">
<button onclick="login()">OK</button>
</div>

<!-- ADMIN PANEL -->
<div id="adminPanel">
<h3>👮 ADMIN PANEL</h3>

<input id="editName" placeholder="Nazwa">
<input id="editAmount" type="number" placeholder="Kwota">
<input id="editPoints" type="number" placeholder="Punkty">

<button onclick="addMandat()">➕ Dodaj</button>

<hr>

<select id="selectEdit" onchange="loadEdit()"></select>

<button onclick="saveEdit()">✏️ Zapisz</button>
<button onclick="deleteMandat()">❌ Usuń</button>
</div>

<h3>Prędkość</h3>
<input type="number" id="speed" value="0" oninput="update()">

<p>Mandat: <b id="speedMoney">0</b> zł | Punkty: <b id="speedPoints">0</b></p>

<div id="list"></div>

<h2>Podsumowanie</h2>
<p>Punkty: <span id="points">0</span></p>
<p>Kwota: <span id="money">0</span></p>

<h3>Status</h3>
<p id="status">OK</p>

<ul id="selected"></ul>

<button onclick="saveData()">💾 Zapisz</button>
<button onclick="clearAll()">🧹 Wyczyść</button>

<script>

let isAdmin=false;
let editIndex=0;

/* DANE */
let data = JSON.parse(localStorage.getItem("mandaty")) || [
{name:"Jazda pod prąd",amount:2000,points:15},
{name:"Nieustąpienie pierwszeństwa",amount:1250,points:13},
{name:"Wyprzedzanie na przejściu",amount:1500,points:15},
{name:"Wyprzedzanie na skrzyżowaniu",amount:1000,points:10},
{name:"Nieużywanie kierunkowskazów",amount:200,points:2},
{name:"Nieprawidłowe parkowanie",amount:200,points:3},

{name:"Najechanie na linię ciągłą",amount:200,points:1},

{name:"Ucieczka przed policją",amount:5000,points:15},

{name:"Znieważenie funkcjonariusza",amount:2000,points:5},

{name:"Próba przekupstwa funkcjonariusza",amount:5000,points:15,extra:"⚖️ SPRAWA KARNA"},

{name:"Spowodowanie kolizji",amount:2200,points:8},
{name:"Spowodowanie wypadku",amount:3000,points:10},

{name:"Jazda bez uprawnień",amount:1500,points:0},

{name:"Alkohol",amount:2500,points:0},

{name:"Niebezpieczna jazda",amount:1500,points:10},

{name:"NIEDOZWOLONE MODYFIKACJE",amount:500,points:0,extra:"🚫 ZABRANIE DOWODU REJESTRACYJNEGO"},

{name:"JAZDA USZKODZONYM POJAZDEM",amount:750,points:4}
];
/* LOGIN */
function login(){
let u=document.getElementById("login").value;
let p=document.getElementById("password").value;

if(u==="Szef" && p==="7165"){
isAdmin=true;
document.getElementById("adminPanel").style.display="block";
renderSelect();
render();
}
}

/* RENDER */
function render(){
let box=document.getElementById("list");
box.innerHTML="";

data.forEach((o,i)=>{
box.innerHTML+=`
<div class="card">
<div class="row">

<input type="checkbox" data-i="${i}" onchange="update()">

<div>${o.name}</div>

<div>
<input type="range"
min="${Math.max(0,o.amount-500)}"
max="${o.amount+500}"
step="50"
value="${o.amount}"
oninput="change(${i},this.value)">
</div>

<div class="right">
<div id="amount-${i}">${o.amount} zł</div>
<div id="points-${i}">${o.points} pkt</div>

${o.extra ? `<div style="color:orange;font-size:12px">${o.extra}</div>` : ""}

<input type="number" value="${o.amount}"
oninput="editAmount(${i},this.value)">

<input type="number" value="${o.points}"
oninput="editPoints(${i},this.value)">
</div>

</div>
</div>`;
});
renderSelect();
}

/* SUWAK */
function change(i,val){
data[i].amount=Number(val);
document.getElementById("amount-"+i).innerText = data[i].amount + " zł";
update();
}

/* EDYCJA */
function editAmount(i,val){
data[i].amount=Number(val);
document.getElementById("amount-"+i).innerText = data[i].amount + " zł";
update();
}

function editPoints(i,val){
data[i].points=Number(val);
document.getElementById("points-"+i).innerText = data[i].points + " pkt";
update();
}

/* ADMIN */
function renderSelect(){
let s=document.getElementById("selectEdit");
s.innerHTML="";
data.forEach((d,i)=>{
s.innerHTML+=`<option value="${i}">${d.name}</option>`;
});
}

function loadEdit(){
editIndex=document.getElementById("selectEdit").value;
document.getElementById("editName").value=data[editIndex].name;
document.getElementById("editAmount").value=data[editIndex].amount;
document.getElementById("editPoints").value=data[editIndex].points;
}

function addMandat(){
data.push({
name:document.getElementById("editName").value,
amount:Number(document.getElementById("editAmount").value),
points:Number(document.getElementById("editPoints").value)
});
render();
update();
}

function saveEdit(){
data[editIndex].name=document.getElementById("editName").value;
data[editIndex].amount=Number(document.getElementById("editAmount").value);
data[editIndex].points=Number(document.getElementById("editPoints").value);
render();
update();
}

function deleteMandat(){
data.splice(editIndex,1);
render();
update();
}

/* SPEED */
function speedCalc(km){
km=Number(km);

if(km<=10)return{amount:0,points:0,ban:false};
if(km<=20)return{amount:200,points:3,ban:false};
if(km<=30)return{amount:400,points:5,ban:false};
if(km<=40)return{amount:800,points:7,ban:false};
if(km<=50)return{amount:1000,points:9,ban:false};

return{amount:1500,points:0,ban:true};
}

/* UPDATE */
function update(){

let p=0,a=0;

let list=document.getElementById("selected");
list.innerHTML="";

document.querySelectorAll('input[type=checkbox]').forEach(el=>{
if(el.checked){
let i=el.dataset.i;
p+=data[i].points;
a+=data[i].amount;

let li=document.createElement("li");
li.innerText =
`${data[i].name} | ${data[i].amount} zł | ${data[i].points} pkt` +
(data[i].extra ? " | " + data[i].extra : "");

list.appendChild(li);
}
});

let km=document.getElementById("speed").value;
let s=speedCalc(km);

document.getElementById("speedMoney").innerText=s.amount;
document.getElementById("speedPoints").innerText=s.points;

p+=s.points;
a+=s.amount;

document.getElementById("points").innerText=p;
document.getElementById("money").innerText=a;

document.getElementById("status").innerText =
(p>=25 || s.ban) ? "🚫 +51 UTRATA PRAWA JAZDY " : "✅ POSIADASZ PRAWO JAZDY";
}

/* SAVE */
function saveData(){
localStorage.setItem("mandaty",JSON.stringify(data));
alert("Zapisano!");
}

/* CLEAR */
function clearAll(){
document.querySelectorAll('input[type=checkbox]').forEach(x=>x.checked=false);
document.getElementById("speed").value=0;
update();
}

render();
update();

</script>

</body>
</html>
