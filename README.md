<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>1D Reaction Game</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <h1>🎯 1D Reaction Game</h1>
  <div class="game-area" id="gameArea">
    <div class="marker" id="marker"></div>
    <div class="center-line"></div>
  </div>

  <div class="buttons">
    <button id="startBtn">Start</button>
    <button id="stopBtn">Stop</button>
  </div>

  <div class="score">Score: <span id="score">0</span></div>
  <div class="message" id="message"></div>

  <script src="script.js"></script>
</body>
</html>body {
  font-family: Arial, sans-serif;
  background: linear-gradient(135deg, #1a1a2e, #16213e);
  color: #fff;
  text-align: center;
  height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  margin: 0;
}

h1 {
  font-size: 2em;
  margin-bottom: 20px;
}

.game-area {
  position: relative;
  width: 80%;
  max-width: 600px;
  height: 10px;
  background-color: #333;
  border-radius: 5px;
  overflow: hidden;
}

.marker {
  position: absolute;
  width: 10px;
  height: 20px;
  background-color: #00ffcc;
  bottom: -5px;
  border-radius: 3px;
}

.center-line {
  position: absolute;
  left: 50%;
  top: -5px;
  width: 2px;
  height: 20px;
  background-color: #ff4757;
}

.buttons {
  margin-top: 30px;
}

button {
  background-color: #00ffcc;
  border: none;
  color: #111;
  font-weight: bold;
  padding: 10px 20px;
  border-radius: 8px;
  cursor: pointer;
  margin: 0 10px;
  transition: 0.2s;
}

button:hover {
  background-color: #00cca0;
}

.score {
  margin-top: 15px;
  font-size: 1.3em;
}

.message {
  margin-top: 10px;
  font-size: 1.1em;
  color: #fffa65;
}const marker = document.getElementById("marker");
const startBtn = document.getElementById("startBtn");
const stopBtn = document.getElementById("stopBtn");
const scoreDisplay = document.getElementById("score");
const message = document.getElementById("message");
const gameArea = document.getElementById("gameArea");

let position = 0;
let direction = 1;
let speed = 3;
let score = 0;
let animation;
let gameActive = false;

function moveMarker() {
  const areaWidth = gameArea.offsetWidth - marker.offsetWidth;
  position += direction * speed;

  if (position <= 0 || position >= areaWidth) {
    direction *= -1;
  }

  marker.style.left = position + "px";
  animation = requestAnimationFrame(moveMarker);
}

function startGame() {
  if (gameActive) return;
  position = 0;
  score = 0;
  speed = 3;
  gameActive = true;
  message.textContent = "";
  scoreDisplay.textContent = score;
  moveMarker();
}

function stopGame() {
  if (!gameActive) return;

  cancelAnimationFrame(animation);
  gameActive = false;

  const center = gameArea.offsetWidth / 2;
  const markerCenter = position + marker.offsetWidth / 2;
  const distance = Math.abs(center - markerCenter);

  if (distance < 20) {
    score++;
    speed += 0.5;
    scoreDisplay.textContent = score;
    message.textContent = "🔥 Great timing! Keep going!";
    gameActive = true;
    moveMarker();
  } else {
    message.textContent = "💥 Missed! Game Over. Final Score: " + score;
  }
}

startBtn.addEventListener("click", startGame);
stopBtn.addEventListener("click", stopGame);

document.addEventListener("keydown", (e) => {
  if (e.code === "Space") {
    stopGame();
  }
});
