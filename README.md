<!DOCTYPE html>
<html>
<head>

<title>A letter</title>

<link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@500&display=swap" rel="stylesheet">

<style>

body{
background: linear-gradient(#fde2ff,#e0f7ff);
font-family: 'Dancing Script', cursive;
text-align:center;
padding:40px;
}

h1{
font-size:24px;
}

.container{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(200px,1fr));
gap:25px;
margin-top:40px;
}

.envelope{
background:#fff;
border-radius:20px;
padding:25px;
box-shadow:0 10px 20px rgba(0,0,0,0.1);
cursor:pointer;
transition:0.3s;
}

.envelope:hover{
transform:scale(1.08);
}

.passwordBox{
display:none;
margin-top:30px;
}

input{
padding:10px;
border-radius:10px;
border:none;
}

button{
padding:10px 20px;
border:none;
border-radius:10px;
background:#ff9fd6;
cursor:pointer;
}

#letter{
display:none;
max-width:700px;
margin:40px auto;
font-size:26px;
background:white;
padding:40px;
border-radius:20px;
box-shadow:0 10px 20px rgba(0,0,0,0.1);
line-height:1.6;
text-align:left;
white-space:pre-line;
}

</style>

</head>

<body>

<h1>🌙 A small letter to you Arisha ✨</h1>
<p>Choose your envelope</p>

<div class="container">

<div class="envelope" onclick="selectPerson('Arisha')">💌 Arisha</div>

</div>

<div class="passwordBox" id="passwordBox">

<p>Enter your letter code ✨</p>

<input id="passwordInput" placeholder="Enter code">
<button onclick="checkPassword()">Open Envelope</button>

</div>

<div id="letter"></div>

<script>

let currentPerson=""

const passwords={
Arisha:"1234",
}

const letters={

Arisha:Kese ho Arisha 

— Your annyoing and stupid bhai, Ayman :)`,


function selectPerson(person){

currentPerson=person
document.getElementById("passwordBox").style.display="block"
document.getElementById("bgMusic").play()

}

function checkPassword(){

let input=document.getElementById("passwordInput").value

if(input===passwords[currentPerson]){

let letterBox=document.getElementById("letter")
letterBox.style.display="block"
letterBox.innerText=letters[currentPerson]

}else{

alert("Wrong code 👀")

}

}

function startScratch(){

document.getElementById("scratchCanvas").style.display="block"
document.getElementById("letter").style.display="block"

document.getElementById("letter").innerText=letters[currentPerson]

let canvas=document.getElementById("scratchCanvas")
let ctx=canvas.getContext("2d")

ctx.fillStyle="#bbbbbb"
ctx.fillRect(0,0,600,300)

canvas.addEventListener("mousemove",function(e){

let rect=canvas.getBoundingClientRect()

let x=e.clientX-rect.left
let y=e.clientY-rect.top

ctx.globalCompositeOperation="destination-out"

ctx.beginPath()
ctx.arc(x,y,20,0,Math.PI*2)
ctx.fill()

})

}

</script>

<audio id="bgMusic" loop>
  <source src="Kabira_Song.mp3" type="audio/mpeg">
</audio>
  
</body>
</html>
