<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Ruth Eye Gaze Treasure Hunt V5</title>

<style>
body {
   margin: 0;
   font-family: Arial;
   background: linear-gradient(#003b5c, #00cfff);
   color: white;
   overflow: hidden;
   text-align: center;
}

h1 { margin: 10px; }

#ui {
   font-size: 18px;
   padding: 10px;
}

#gameArea {
   display: grid;
   grid-template-columns: repeat(4, 1fr);
   gap: 18px;
   padding: 15px;
   height: 80vh;
}

.item {
   font-size: 70px;
   background: rgba(255,255,255,0.15);
   border-radius: 25px;
   display: flex;
   align-items: center;
   justify-content: center;
   position: relative;
   user-select: none;
   touch-action: none;
}

/* dwell bar */
.bar {
   position: absolute;
   bottom: 8px;
   left: 10px;
   right: 10px;
   height: 10px;
   background: rgba(255,255,255,0.2);
   border-radius: 10px;
   overflow: hidden;
}

.fill {
   height: 100%;
   width: 0%;
   background: lime;
}
</style>
</head>

<body>

<h1>🌊 Ruth Eye Gaze Treasure Hunt V5</h1>

<div id="ui">
Score: <span id="score">0</span> |
Level: <span id="level">1</span>
</div>

<button onclick="startGame()">Start</button>

<div id="gameArea"></div>

<script>
let score = 0;
let level = 1;

const dwellTime = 1200;

const treasures = ["🐚","⭐","💎","🪙","📦"];
const rubbish = ["🥾","🗑️","🍌","🧦","🪨"];

let activeGaze = null;
let gazeStart = 0;
let gazeTimer = null;

function speak(text){
   let msg = new SpeechSynthesisUtterance(text);
   msg.rate = 1;
   speechSynthesis.speak(msg);
}

/* START GAME */
function startGame(){
   score = 0;
   level = 1;
   updateUI();
   loadLevel();
   speak("Look at treasures to collect them");
}

/* LOAD LEVEL */
function loadLevel(){
   let area = document.getElementById("gameArea");
   area.innerHTML = "";

   let items = [];

   if(level === 1){
       items = treasures;
   } else if(level === 2){
       items = treasures.concat(rubbish.slice(0,3));
   } else {
       items = treasures.concat(rubbish);
   }

   items.sort(() => Math.random() - 0.5);

   items.forEach(createItem);
}

/* CREATE ITEM */
function createItem(symbol){
   let box = document.createElement("div");
   box.className = "item";
   box.innerHTML = symbol;

   let bar = document.createElement("div");
   bar.className = "bar";

   let fill = document.createElement("div");
   fill.className = "fill";

   bar.appendChild(fill);
   box.appendChild(bar);

   /* 👁️ KEY FIX: POINTER BASED GAZE TRACKING */
   box.addEventListener("pointermove", () => {
       if(activeGaze !== box){
           activeGaze = box;
           gazeStart = Date.now();

           clearInterval(gazeTimer);

           gazeTimer = setInterval(() => {
               let elapsed = Date.now() - gazeStart;
               let percent = Math.min(100, (elapsed / dwellTime) * 100);

               fill.style.width = percent + "%";

               if(elapsed >= dwellTime){
                   clearInterval(gazeTimer);
                   select(symbol, box, fill);
               }
           }, 30);
       }
   });

   box.addEventListener("pointerleave", () => {
       if(activeGaze === box){
           activeGaze = null;
       }
       clearInterval(gazeTimer);
       fill.style.width = "0%";
   });

   document.getElementById("gameArea").appendChild(box);
}

/* SELECT ITEM */
function select(symbol, box, fill){
   if(treasures.includes(symbol)){
       score += 10;
       speak("Well done Ruth");
       box.style.background = "rgba(0,255,0,0.3)";
   } else {
       score -= 5;
       speak("Try again");
       box.style.background = "rgba(255,0,0,0.3)";
   }

   fill.style.width = "100%";

   if(score >= 50) level = 2;
   if(score >= 100) level = 3;

   updateUI();
}

/* UI */
function updateUI(){
   document.getElementById("score").innerText = score;
   document.getElementById("level").innerText = level;
}

/* AUTO START */
startGame();
</script>

</body>
</html>
