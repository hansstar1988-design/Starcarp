<!DOCTYPE html>
<html lang="nl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>⭐ Starcarp 2.0</title>

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
}

body{
font-family:Arial,sans-serif;
background:#0f172a;
color:white;
max-width:1200px;
margin:auto;
padding:20px;
}

h1{
text-align:center;
margin-bottom:20px;
color:#fbbf24;
}

.card{
background:#1e293b;
padding:20px;
border-radius:15px;
margin-bottom:20px;
}

.stats{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(160px,1fr));
gap:15px;
margin-bottom:20px;
}

.stat{
background:#334155;
padding:15px;
border-radius:12px;
text-align:center;
}

.stat h3{
font-size:28px;
color:#fbbf24;
}

label{
display:block;
margin-top:10px;
}

input,
textarea{
width:100%;
padding:12px;
border:none;
border-radius:10px;
margin-top:5px;
background:#0f172a;
color:white;
}

button{
width:100%;
padding:12px;
margin-top:10px;
border:none;
border-radius:10px;
font-weight:bold;
cursor:pointer;
}

.btn-save{
background:#fbbf24;
}

.btn-gps{
background:#2563eb;
color:white;
}

.btn-delete{
background:#dc2626;
color:white;
}

.btn-edit{
background:#2563eb;
color:white;
}

#search{
margin-bottom:15px;
}

.catch{
background:#334155;
padding:15px;
border-radius:12px;
margin-bottom:15px;
}

.catch img{
width:100%;
max-height:350px;
object-fit:cover;
margin-top:10px;
border-radius:10px;
}

.gallery{
display:grid;
grid-template-columns:
repeat(auto-fill,minmax(150px,1fr));
gap:10px;
}

.gallery img{
width:100%;
height:150px;
object-fit:cover;
border-radius:10px;
cursor:pointer;
}

.small{
font-size:14px;
color:#cbd5e1;
margin-top:10px;
}

</style>

</head>

<body>

<h1>⭐ Starcarp 2.0</h1>

<div class="card">
<h2>Dashboard</h2>

<div class="stats">

<div class="stat">
<h3 id="totalFish">0</h3>
<div>Vangsten</div>
</div>

<div class="stat">
<h3 id="biggestFish">0</h3>
<div>Grootste (kg)</div>
</div>

<div class="stat">
<h3 id="averageFish">0</h3>
<div>Gemiddelde</div>
</div>

<div class="stat">
<h3 id="waters">0</h3>
<div>Wateren</div>
</div>

</div>
</div>

<div class="card">

<h2>Nieuwe vangst</h2>

<label>Gewicht (kg)</label>
<input type="number" step="0.1" id="weight">

<label>Water</label>
<input type="text" id="water">

<label>Stek</label>
<input type="text" id="spot">

<label>Aas</label>
<input type="text" id="bait">

<label>Opmerkingen</label>
<textarea id="notes"></textarea>

<label>Foto</label>
<input type="file" id="photo" accept="image/*">

<button class="btn-gps" onclick="getLocation()">
📍 GPS ophalen
</button>

<div id="gps" class="small"></div>

<button class="btn-save" onclick="saveCatch()">
💾 Opslaan
</button>

</div>

<div class="card">
<h2>Zoeken</h2>

<input
type="text"
id="search"
placeholder="Zoek op water, aas of stek..."
onkeyup="loadCatches()">

</div>

<div class="card">
<h2>📸 Galerij</h2>

<div id="gallery" class="gallery"></div>

</div>

<div class="card">

<h2>🐟 Mijn vangsten</h2>

<div id="catches"></div>

</div>

<script>

let latitude="";
let longitude="";
let editIndex=-1;

function getLocation(){

navigator.geolocation.getCurrentPosition(

function(pos){

latitude=
pos.coords.latitude.toFixed(5);

longitude=
pos.coords.longitude.toFixed(5);

document.getElementById("gps")
.innerHTML=
`📍 ${latitude}, ${longitude}`;

}

);

}

function saveCatch(){

let file=
document.getElementById("photo")
.files[0];

if(file){

let reader=new FileReader();

reader.onload=function(e){

storeCatch(e.target.result);

};

reader.readAsDataURL(file);

}else{

storeCatch("");

}

}

function storeCatch(photo){

let catches=
JSON.parse(
localStorage.getItem("starcarp")
)||[];

let data={

date:new Date().toLocaleString(),

weight:
document.getElementById("weight")
.value,

water:
document.getElementById("water")
.value,

spot:
document.getElementById("spot")
.value,

bait:
document.getElementById("bait")
.value,

notes:
document.getElementById("notes")
.value,

latitude,
longitude,

photo

};

if(editIndex>=0){

if(!photo){
data.photo=
catches[editIndex].photo;
}

catches[editIndex]=data;
editIndex=-1;

}else{

catches.push(data);

}

localStorage.setItem(
"starcarp",
JSON.stringify(catches)
);

clearForm();

loadCatches();
loadGallery();
loadStats();

}

function clearForm(){

document.getElementById("weight")
.value="";

document.getElementById("water")
.value="";

document.getElementById("spot")
.value="";

document.getElementById("bait")
.value="";

document.getElementById("notes")
.value="";

document.getElementById("photo")
.value="";

}

function deleteCatch(index){

if(!confirm("Vangst verwijderen?")){
return;
}

let catches=
JSON.parse(
localStorage.getItem("starcarp")
)||[];

catches.splice(index,1);

localStorage.setItem(
"starcarp",
JSON.stringify(catches)
);

loadCatches();
loadGallery();
loadStats();

}

function editCatch(index){

let catches=
JSON.parse(
localStorage.getItem("starcarp")
)||[];

let c=catches[index];

document.getElementById("weight")
.value=c.weight;

document.getElementById("water")
.value=c.water;

document.getElementById("spot")
.value=c.spot;

document.getElementById("bait")
.value=c.bait;

document.getElementById("notes")
.value=c.notes;

latitude=c.latitude;
longitude=c.longitude;

editIndex=index;

window.scrollTo({
top:0,
behavior:"smooth"
});

}

function loadStats(){

let catches=
JSON.parse(
localStorage.getItem("starcarp")
)||[];

document.getElementById("totalFish")
.innerText=catches.length;

if(catches.length===0){

document.getElementById("biggestFish")
.innerText=0;

document.getElementById("averageFish")
.innerText=0;

document.getElementById("waters")
.innerText=0;

return;
}

let weights=
catches.map(
c=>Number(c.weight)||0
);

let biggest=
Math.max(...weights);

let average=
(
weights.reduce(
(a,b)=>a+b,0
)
/weights.length
).toFixed(1);

let uniqueWaters=
new Set(
catches.map(c=>c.water)
);

document.getElementById("biggestFish")
.innerText=biggest;

document.getElementById("averageFish")
.innerText=average;

document.getElementById("waters")
.innerText=uniqueWaters.size;

}

function loadGallery(){

let catches=
JSON.parse(
localStorage.getItem("starcarp")
)||[];

let html="";

catches.forEach(c=>{

if(c.photo){

html+=`
<img src="${c.photo}">
`;

}

});

document.getElementById("gallery")
.innerHTML=html;

}

function loadCatches(){

let catches=
JSON.parse(
localStorage.getItem("starcarp")
)||[];

let search=
document.getElementById("search")
.value.toLowerCase();

let html="";

catches.forEach((c,index)=>{

let text=
(
c.water+
c.spot+
c.bait+
c.notes
).toLowerCase();

if(!text.includes(search)){
return;
}

html+=`

<div class="catch">

<h3>${c.weight} kg</h3>

📅 ${c.date}<br>
🌊 ${c.water}<br>
🎯 ${c.spot}<br>
🪱 ${c.bait}<br>
📍 ${c.latitude}, ${c.longitude}<br><br>

📝 ${c.notes}<br>

${c.photo
? `<img src="${c.photo}">`
: ""}

<button
class="btn-edit"
onclick="editCatch(${index})">

✏️ Bewerken

</button>

<button
class="btn-delete"
onclick="deleteCatch(${index})">

🗑️ Verwijderen

</button>

</div>

`;

});

document.getElementById("catches")
.innerHTML=html;

}

loadStats();
loadGallery();
loadCatches();

</script>

</body>
</html>
