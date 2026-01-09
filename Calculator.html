<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Scientific Calculator</title>

<style>
body{
    background:#e5e7eb;
    font-family:Arial, sans-serif;
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
}

/* Calculator Box */
.calc{
    background:#f1f5f9;
    padding:15px;
    border-radius:10px;
    width:360px;
    box-shadow:0 5px 15px rgba(0,0,0,0.2);
}

/* DISPLAY (MARKED AREA) */
.display{
    background:#1e3a5f;
    color:white;
    border-radius:6px;
    padding:10px;
    margin-bottom:10px;
}

/* BIG TEXT */
.main-display{
    font-size:38px;     /* 🔥 BIG TEXT */
    text-align:right;
    min-height:45px;
}

/* Small expression line */
.sub-display{
    font-size:14px;
    opacity:0.8;
    text-align:right;
}

/* Buttons */
.buttons{
    display:grid;
    grid-template-columns:repeat(5,1fr);
    gap:6px;
}

button{
    height:45px;
    font-size:15px;
    border:none;
    border-radius:4px;
    background:#cbd5e1;
    cursor:pointer;
}

button:active{background:#94a3b8;}
.op{background:#e5e7eb;}
.equal{background:#3b82f6;color:white;}
.clear{background:#ef4444;color:white;}
.mode{background:#fde047;}
.white{background:#ffffff;}
</style>
</head>

<body>

<div class="calc">

    <!-- DISPLAY -->
    <div class="display">
        <div class="sub-display" id="expression"></div>
        <div class="main-display" id="result">0</div>
    </div>

    <!-- BUTTONS -->
    <div class="buttons">
        <button class="mode" onclick="toggleMode()">Deg</button>
        <button onclick="inv()">sin⁻¹</button>
        <button onclick="inv()">cos⁻¹</button>
        <button onclick="inv()">tan⁻¹</button>
        <button onclick="add('Math.PI')">π</button>

        <button onclick="trig('sin')">sin</button>
        <button onclick="trig('cos')">cos</button>
        <button onclick="trig('tan')">tan</button>
        <button onclick="add('Math.E')">e</button>
        <button onclick="factorial()">n!</button>

        <button onclick="power()">xʸ</button>
        <button onclick="cube()">x³</button>
        <button onclick="square()">x²</button>
        <button onclick="exp()">eˣ</button>
        <button onclick="pow10()">10ˣ</button>

        <button onclick="add('(')">(</button>
        <button onclick="add(')')">)</button>
        <button onclick="reciprocal()">1/x</button>
        <button onclick="percent()">%</button>
        <button class="white" onclick="del()">Back</button>

        <button onclick="add('7')">7</button>
        <button onclick="add('8')">8</button>
        <button onclick="add('9')">9</button>
        <button class="op" onclick="add('+')">+</button>
        <button class="white" onclick="ans()">Ans</button>

        <button onclick="add('4')">4</button>
        <button onclick="add('5')">5</button>
        <button onclick="add('6')">6</button>
        <button class="op" onclick="add('-')">−</button>
        <button class="white">M+</button>

        <button onclick="add('1')">1</button>
        <button onclick="add('2')">2</button>
        <button onclick="add('3')">3</button>
        <button class="op" onclick="add('*')">×</button>
        <button class="white">M−</button>

        <button onclick="add('0')">0</button>
        <button onclick="add('.')">.</button>
        <button onclick="add('E')">EXP</button>
        <button class="op" onclick="add('/')">÷</button>
        <button class="white">MR</button>

        <button onclick="sign()">±</button>
        <button onclick="rnd()">RND</button>
        <button class="clear" onclick="clearAll()">AC</button>
        <button class="equal" onclick="calculate()">=</button>
    </div>
</div>

<script>
let expText="";
let ansVal=0;
let deg=true;

const expDiv=document.getElementById("expression");
const resDiv=document.getElementById("result");

function add(v){
    expText+=v;
    expDiv.innerText=expText;
}

function clearAll(){
    expText="";
    resDiv.innerText="0";
    expDiv.innerText="";
}

function del(){
    expText=expText.slice(0,-1);
    expDiv.innerText=expText;
}

function calculate(){
    try{
        let r=eval(expText);
        ansVal=r;
        resDiv.innerText=r;
    }catch{
        resDiv.innerText="Error";
    }
}

function ans(){ expText+=ansVal; expDiv.innerText=expText; }

function toggleMode(){ deg=!deg; }

function trig(t){
    let x=eval(expText);
    let r=deg?x*Math.PI/180:x;
    if(t==="sin") r=Math.sin(r);
    if(t==="cos") r=Math.cos(r);
    if(t==="tan") r=Math.tan(r);
    resDiv.innerText=r;
    expText=""+r;
}

function square(){ calculate(); resDiv.innerText=ansVal**2; }
function cube(){ calculate(); resDiv.innerText=ansVal**3; }
function power(){ expText+="**"; expDiv.innerText=expText; }
function exp(){ calculate(); resDiv.innerText=Math.exp(ansVal); }
function pow10(){ calculate(); resDiv.innerText=Math.pow(10,ansVal); }
function reciprocal(){ calculate(); resDiv.innerText=1/ansVal; }
function percent(){ calculate(); resDiv.innerText=ansVal/100; }
function factorial(){
    calculate();
    let n=ansVal,f=1;
    for(let i=1;i<=n;i++)f*=i;
    resDiv.innerText=f;
}
function sign(){ calculate(); resDiv.innerText=-ansVal; }
function rnd(){ resDiv.innerText=Math.random(); }
</script>

</body>
</html>
