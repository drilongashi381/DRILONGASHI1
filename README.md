# DRILONGASHI1
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Ultimate Space Fight</title>

<style>
body{
    margin:0;
    overflow:hidden;
    font-family:Arial;
    text-align:center;
    color:white;
}

canvas{
    display:block;
    margin:auto;
    border:3px solid white;
}
#ui{
    margin-top:10px;
}
button{
    padding:8px 12px;
    margin:5px;
    cursor:pointer;
}
</style>
</head>

<body>

<h2>🚀 Ultimate Space Fight</h2>

<canvas id="game" width="900" height="500"></canvas>

<div id="ui">
Money: $<span id="money">0</span> |
Level: <span id="level">1</span> |
Ship: <span id="ship">Basic</span>
</div>

<div>
<button onclick="buyShip(1)">Basic (Free)</button>
<button onclick="buyShip(2)">Speed ($50)</button>
<button onclick="buyShip(3)">Laser ($120)</button>
</div>

<script>

const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");

// PLAYER
let player = { x:450, y:450 };

let bullets = [];
let rocks = [];

let money = 0;
let level = 1;
let shipType = 1;

const ships = {
    1:{speed:6,color:"cyan"},
    2:{speed:9,color:"lime"},
    3:{speed:7,color:"purple"}
};

let keys = {};

// CONTROLS
document.addEventListener("keydown", e=>{
    keys[e.key] = true;
});

canvas.addEventListener("mousedown", ()=>{
    bullets.push({x:player.x, y:player.y});
});

// SHOP
function buyShip(type){
    if(type === 1) shipType = 1;

    if(type === 2 && money >= 50){
        money -= 50;
        shipType = 2;
    }

    if(type === 3 && money >= 120){
        money -= 120;
        shipType = 3;
    }

    updateUI();
}

// ENEMIES (SPACE ROCKS)
function spawnRock(){
    rocks.push({
        x:Math.random()*860,
        y:-20,
        size:20+Math.random()*25,
        speed:1 + level*0.5
    });
}

setInterval(()=>spawnRock(),800);

// UPDATE
function update(){

    let speed = ships[shipType].speed;

    if(keys["ArrowLeft"]) player.x -= speed;
    if(keys["ArrowRight"]) player.x += speed;
    if(keys["ArrowUp"]) player.y -= speed;
    if(keys["ArrowDown"]) player.y += speed;

    // bullets
    bullets.forEach((b,i)=>{
        b.y -= 8;
        if(b.y < 0) bullets.splice(i,1);
    });

    // rocks
    rocks.forEach((r,ri)=>{

        r.y += r.speed;

        // hit player
        if(Math.abs(r.x-player.x)<20 && Math.abs(r.y-player.y)<20){
            money -= 5;
            r.y = 9999;
        }

        // hit bullet
        bullets.forEach((b,bi)=>{
            if(Math.abs(b.x-r.x)<20 && Math.abs(b.y-r.y)<20){

                rocks.splice(ri,1);
                bullets.splice(bi,1);

                money += 10;

                if(money % 100 === 0){
                    level++;
                }

                updateUI();
            }
        });
    });
}

// 🌌 BACKGROUND (BETTER SPACE LOOK)
function drawBackground(){

    // deep space base (NOT flat black)
    let grad = ctx.createLinearGradient(0,0,0,500);
    grad.addColorStop(0,"#02030a");
    grad.addColorStop(1,"#000000");
    ctx.fillStyle = grad;
    ctx.fillRect(0,0,900,500);

    // stars moving
    for(let i=0;i<120;i++){
        let x = (i*83 + performance.now()/30)%900;
        let y = (i*47)%500;

        ctx.fillStyle="white";
        ctx.fillRect(x,y,2,2);
    }

    // nebula glow
    let glow = ctx.createRadialGradient(450,250,50,450,250,400);
    glow.addColorStop(0,"rgba(0,255,255,0.08)");
    glow.addColorStop(0.5,"rgba(100,0,255,0.05)");
    glow.addColorStop(1,"transparent");

    ctx.fillStyle = glow;
    ctx.fillRect(0,0,900,500);
}

// SHIP DRAW
function drawShip(){

    ctx.fillStyle = ships[shipType].color;

    ctx.beginPath();
    ctx.moveTo(player.x, player.y - 20);
    ctx.lineTo(player.x - 15, player.y + 20);
    ctx.lineTo(player.x + 15, player.y + 20);
    ctx.closePath();
    ctx.fill();
}

// DRAW
function draw(){

    drawBackground();

    // ship
    drawShip();

    // bullets
    ctx.fillStyle="yellow";
    bullets.forEach(b=>{
        ctx.fillRect(b.x,b.y,3,10);
    });

    // space rocks
    ctx.fillStyle="red";
    rocks.forEach(r=>{
        ctx.fillRect(r.x,r.y,r.size,r.size);
    });
}

// UI
function updateUI(){
    document.getElementById("money").innerText = money;
    document.getElementById("level").innerText = level;

    let name = "Basic";
    if(shipType===2) name="Speed";
    if(shipType===3) name="Laser";

    document.getElementById("ship").innerText = name;
}

// LOOP
function loop(){
    update();
    draw();
    requestAnimationFrame(loop);
}

loop();

</script>

</body>
</html>
