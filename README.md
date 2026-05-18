[Taboooo.html](https://github.com/user-attachments/files/27948459/Taboooo.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Chaos Taboo Game</title>

<style>

body{
    background:#0f0f0f;
    color:white;
    font-family:Arial;
    margin:0;
    text-align:center;
}

h1{
    color:#00ffcc;
    font-size:50px;
    margin-top:20px;
}

.subtitle{
    color:#aaa;
    margin-bottom:20px;
    font-size:20px;
    line-height:1.6;
}

.scoreboard{
    display:flex;
    justify-content:center;
    gap:50px;
    margin:20px;
    flex-wrap:wrap;
}

.scoreBox{
    background:#1f1f1f;
    padding:20px;
    border-radius:20px;
    width:220px;
    box-shadow:0 0 20px #00ffcc;
}

.score{
    font-size:40px;
    margin:10px;
    color:yellow;
}

button{
    cursor:pointer;
}

.scoreBtn{
    padding:10px 20px;
    border:none;
    border-radius:10px;
    background:#00ffcc;
    font-size:18px;
}

.grid{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(80px,1fr));
    gap:15px;
    padding:20px;
    max-width:1000px;
    margin:auto;
}

.cardBtn{
    height:80px;
    font-size:30px;
    border:none;
    border-radius:20px;
    background:#222;
    color:white;
    transition:0.3s;
    box-shadow:0 0 10px #ff00ff;
}

.cardBtn:hover{
    transform:scale(1.1);
    background:#ff00ff;
}

.modal{
    display:none;
    position:fixed;
    z-index:1000;
    left:0;
    top:0;
    width:100%;
    height:100%;
    background:rgba(0,0,0,0.8);
}

.modal-content{
    background:#1f1f1f;
    margin:5% auto;
    padding:30px;
    border-radius:20px;
    width:80%;
    max-width:700px;
    box-shadow:0 0 30px #00ffcc;
    animation:pop 0.3s ease;
}

@keyframes pop{
    from{
        transform:scale(0.5);
        opacity:0;
    }
    to{
        transform:scale(1);
        opacity:1;
    }
}

.word{
    font-size:50px;
    color:#00ffcc;
    margin-bottom:20px;
}

.forbidden{
    color:#ff5555;
    font-size:24px;
    line-height:1.8;
}

.aiBox{
    margin-top:25px;
    background:#111;
    padding:20px;
    border-radius:15px;
    display:none;
    color:#ffff88;
    font-size:22px;
}

.showBtn{
    margin-top:20px;
    padding:15px 25px;
    border:none;
    border-radius:15px;
    background:orange;
    font-size:20px;
}

.closeBtn{
    margin-top:20px;
    padding:15px 25px;
    border:none;
    border-radius:15px;
    background:red;
    color:white;
    font-size:20px;
}

.usedCard{
    animation:shake 0.4s;
    transform:scale(0.95);
    cursor:not-allowed !important;
}

@keyframes shake{
    0%{transform:translateX(0);}
    25%{transform:translateX(-5px);}
    50%{transform:translateX(5px);}
    75%{transform:translateX(-5px);}
    100%{transform:translateX(0);}
}

.popup{
    position:fixed;
    top:20px;
    left:50%;
    transform:translateX(-50%);
    background:#111;
    color:#00ffcc;
    padding:20px 40px;
    border-radius:20px;
    font-size:30px;
    z-index:9999;
    box-shadow:0 0 20px #00ffcc;
    animation:fadeOut 2s forwards;
}

@keyframes fadeOut{

    0%{
        opacity:1;
    }

    80%{
        opacity:1;
    }

    100%{
        opacity:0;
        top:-100px;
    }

}

</style>
</head>

<body>

<h1>😈 CHAOS TABOO 😈</h1>

<div class="subtitle">
Explain the word without saying forbidden words! 😈<br>
Whose explanation was better? Let’s find out.
</div>

<div class="scoreboard">

<div class="scoreBox">
<h2>🐨 Sheeja</h2>
<div class="score" id="teacherScore">0</div>
<button class="scoreBtn" onclick="addTeacherPoint()">+1 Point</button>
</div>

<div class="scoreBox">
<h2>🐘 Valik</h2>
<div class="score" id="studentScore">0</div>
<button class="scoreBtn" onclick="addStudentPoint()">+1 Point</button>
</div>

</div>

<div class="grid" id="grid"></div>

<div class="modal" id="modal">

<div class="modal-content">

<div class="word" id="word"></div>

<div class="forbidden" id="forbidden"></div>

<button class="showBtn" onclick="showAI()">
🤖 Show Description — I'm better than both of you 😎
</button>

<div class="aiBox" id="aiBox"></div>

<br>

<button class="closeBtn" onclick="closeModal()">
Close
</button>

</div>

</div>

<script>

let teacherScore = 0;
let studentScore = 0;

function addTeacherPoint(){
    teacherScore++;
    document.getElementById("teacherScore").innerText = teacherScore;
}

function addStudentPoint(){
    studentScore++;
    document.getElementById("studentScore").innerText = studentScore;
}

const words = [

{
word:"Zombie",
forbidden:["dead","brain","monster","horror"],
ai:"A person who looks exactly like me before morning coffee."
},

{
word:"Wi-Fi",
forbidden:["internet","router","password","signal"],
ai:"Invisible magic that destroys families when it stops working."
},

{
word:"Banana",
forbidden:["yellow","monkey","fruit","peel"],
ai:"Nature’s boomerang."
},

{
word:"Teacher",
forbidden:["school","student","lesson","homework"],
ai:"A professional survivor of chaos."
},

{
word:"Exam",
forbidden:["test","questions","student","grade"],
ai:"A legal method of emotional damage."
},

{
word:"Pizza",
forbidden:["Italy","cheese","slice","tomato"],
ai:"Circular happiness."
},

{
word:"Alien",
forbidden:["space","UFO","green","planet"],
ai:"Tourist without visa."
},

{
word:"Dentist",
forbidden:["teeth","mouth","doctor","pain"],
ai:"A person who buys yachts because you ate candy."
},

{
word:"Gym",
forbidden:["exercise","sport","muscles","workout"],
ai:"A building where people suffer voluntarily."
},

{
word:"TikTok",
forbidden:["video","phone","app","scroll"],
ai:"A time machine that skips 5 hours instantly."
},

{
word:"Coffee",
forbidden:["drink","morning","caffeine","cup"],
ai:"Human restart button."
},

{
word:"Ghost",
forbidden:["dead","spirit","haunted","transparent"],
ai:"Someone paying zero rent forever."
},

{
word:"Toilet",
forbidden:["bathroom","pee","poop","flush"],
ai:"The thinking room."
},

{
word:"Robot",
forbidden:["machine","AI","metal","computer"],
ai:"Future replacement for humans."
},

{
word:"Snoring",
forbidden:["sleep","noise","night","loud"],
ai:"Free horror soundtrack."
},

{
word:"Shrek",
forbidden:["green","ogre","donkey","swamp"],
ai:"The most handsome creature alive."
},

{
word:"Vampire",
forbidden:["blood","Dracula","night","fangs"],
ai:"Mosquito premium edition."
},

{
word:"Laptop",
forbidden:["computer","keyboard","screen","internet"],
ai:"Portable procrastination device."
},

{
word:"Meme",
forbidden:["funny","internet","picture","joke"],
ai:"Modern art for broken brains."
},

{
word:"Panda",
forbidden:["bear","China","black","white"],
ai:"A fluffy vegetarian celebrity."
},

{
word:"Chicken",
forbidden:["bird","egg","farm","wings"],
ai:"A dinosaur that gave up."
},

{
word:"Pirate",
forbidden:["ship","sea","treasure","captain"],
ai:"An unemployed sailor."
},

{
word:"Mosquito",
forbidden:["bug","blood","fly","bite"],
ai:"Tiny flying vampire."
},

{
word:"Homework",
forbidden:["school","student","study","teacher"],
ai:"A crime against happiness."
},

{
word:"Cat",
forbidden:["animal","pet","meow","fur"],
ai:"A tiny dictator."
},

{
word:"Elevator",
forbidden:["lift","floor","building","up"],
ai:"A teleportation box with anxiety."
},

{
word:"Zombie Apocalypse",
forbidden:["dead","virus","survival","monster"],
ai:"Monday morning simulator."
},

{
word:"Google",
forbidden:["search","internet","browser","website"],
ai:"The place where people become fake doctors."
},

{
word:"Sleep",
forbidden:["bed","night","dream","tired"],
ai:"Temporary death with ads."
},

{
word:"Duck",
forbidden:["bird","water","quack","wings"],
ai:"A walking trumpet."
}

];

const emojis = [
"😈","👽","🤡","💀","👻","🧠","🍕","🚀","🐸","🦆",
"🔥","🎃","💩","🤖","🛸","🐱","🍌","🦖","👀","☠️",
"🐼","🧟","🦄","🐔","📱","😵","🛑","⚡","🎮","🧨"
];

const grid = document.getElementById("grid");

words.forEach((item,index)=>{

const btn = document.createElement("button");

btn.className = "cardBtn";

btn.innerHTML = emojis[index] + "<br>" + (index+1);

btn.onclick = ()=>{

if(btn.classList.contains("usedCard")){
    return;
}

openCard(item);

const results = [

"😎 VALIK COOKED",
"👨‍🏫 SHEEJA DESTROYED THIS ROUND",
"💀 FORBIDDEN WORD DETECTED",
"🔥 LEGENDARY ENGLISH",
"🤡 TOTAL CHAOS",
"🧠 BIG BRAIN ENERGY",
"🚨 ENGLISH POLICE APPROVED",
"💥 EMOTIONAL DAMAGE",
"🐸 SHREK WOULD BE PROUD",
"🦆 DUCK LEVEL EXPLANATION"

];

const randomResult =
results[Math.floor(Math.random()*results.length)];

btn.style.background =
"linear-gradient(45deg,#00ff99,#00ccff)";

btn.innerHTML = "✅<br>" + (index+1);

btn.classList.add("usedCard");

btn.disabled = true;

const popup = document.createElement("div");

popup.className = "popup";

popup.innerText = randomResult;

document.body.appendChild(popup);

setTimeout(()=>{

popup.remove();

},2000);

};

grid.appendChild(btn);

});

function openCard(item){

document.getElementById("modal").style.display="block";

document.getElementById("word").innerText=item.word;

document.getElementById("forbidden").innerHTML =
"❌ Forbidden Words:<br><br>" +
item.forbidden.join("<br>");

document.getElementById("aiBox").style.display="none";

document.getElementById("aiBox").innerText=item.ai;

}

function closeModal(){
document.getElementById("modal").style.display="none";
}

function showAI(){
document.getElementById("aiBox").style.display="block";
}

</script>

</body>
</html>
