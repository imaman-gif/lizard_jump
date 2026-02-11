# lizard_jump
lizardgame

<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<title>Lizard Jump</title>
<style>
    body {
        margin: 0;
        overflow: hidden;
        font-family: Arial, sans-serif;
        background: linear-gradient(to top, #87CEEB, #ffffff);
        text-align: center;
    }

    #menu, #countdown, #gameOver {
        position: absolute;
        width: 100%;
        top: 40%;
        transform: translateY(-50%);
    }

    h1 {
        font-size: 60px;
        margin-bottom: 20px;
    }

    button {
        padding: 15px 40px;
        font-size: 24px;
        cursor: pointer;
        border: none;
        border-radius: 10px;
        background-color: #4CAF50;
        color: white;
    }

    #gameCanvas {
        display: none;
        background: #d4f1f9;
    }
</style>
</head>
<body>

<div id="menu">
    <h1>Lizard Jump 🦎</h1>
    <button onclick="startCountdown()">Play</button>
</div>

<div id="countdown" style="display:none;">
    <h1 id="countText">3</h1>
</div>

<div id="gameOver" style="display:none;">
    <h1>Game Over</h1>
    <button onclick="location.reload()">Restart</button>
</div>

<canvas id="gameCanvas" width="800" height="400"></canvas>

<audio id="bgm" loop>
    <source src="https://files.freemusicarchive.org/storage-freemusicarchive-org/music/no_curator/Komiku/Its_time_for_adventure/Komiku_-_12_-_Battle_of_Pogs.mp3" type="audio/mpeg">
</audio>

<script>
const canvas = document.getElementById("gameCanvas");
const ctx = canvas.getContext("2d");
const lizard = { x: 50, y: 300, width: 50, height: 50, dy: 0, jumping: false };
let obstacles = [];
let gameRunning = false;

function startCountdown() {
    document.getElementById("menu").style.display = "none";
    document.getElementById("countdown").style.display = "block";
    let count = 3;
    const counter = setInterval(() => {
        document.getElementById("countText").innerText = count;
        count--;
        if (count < 0) {
            clearInterval(counter);
            document.getElementById("countdown").style.display = "none";
            startGame();
        }
    }, 1000);
}

function startGame() {
    canvas.style.display = "block";
    document.getElementById("bgm").play();
    gameRunning = true;
    spawnObstacle();
    gameLoop();
}

function spawnObstacle() {
    if (!gameRunning) return;
    obstacles.push({ x: 800, y: 320, width: 30, height: 80 });
    setTimeout(spawnObstacle, 2000);
}

function gameLoop() {
    if (!gameRunning) return;

    ctx.clearRect(0, 0, canvas.width, canvas.height);

    // 중력
    if (lizard.jumping) {
        lizard.dy += 1;
        lizard.y += lizard.dy;
        if (lizard.y >= 300) {
            lizard.y = 300;
            lizard.jumping = false;
            lizard.dy = 0;
        }
    }

    // 도마뱀 그리기
    ctx.fillStyle = "green";
    ctx.fillRect(lizard.x, lizard.y, lizard.width, lizard.height);

    // 장애물
    ctx.fillStyle = "red";
    for (let i = 0; i < obstacles.length; i++) {
        obstacles[i].x -= 5;
        ctx.fillRect(obstacles[i].x, obstacles[i].y, obstacles[i].width, obstacles[i].height);

        // 충돌 체크
        if (lizard.x < obstacles[i].x + obstacles[i].width &&
            lizard.x + lizard.width > obstacles[i].x &&
            lizard.y < obstacles[i].y + obstacles[i].height &&
            lizard.y + lizard.height > obstacles[i].y) {
                endGame();
        }
    }

    requestAnimationFrame(gameLoop);
}

function endGame() {
    gameRunning = false;
    document.getElementById("bgm").pause();
    document.getElementById("gameOver").style.display = "block";
}

document.addEventListener("keydown", function(e) {
    if (e.code === "Space" && !lizard.jumping) {
        lizard.jumping = true;
        lizard.dy = -15;
    }
});
</script>

</body>
</html>

