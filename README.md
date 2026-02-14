<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Joyeuse Saint-Valentin ❤️</title>

<style>
body {
    margin: 0;
    padding: 0;
    font-family: 'Arial', sans-serif;
    background: linear-gradient(135deg, #ff9a9e, #fecfef);
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    overflow: hidden;
    text-align: center;
    color: white;
}

.container {
    background: rgba(255, 255, 255, 0.15);
    padding: 40px;
    border-radius: 20px;
    backdrop-filter: blur(10px);
    box-shadow: 0 0 30px rgba(255, 0, 100, 0.4);
    max-width: 500px;
}

h1 {
    font-size: 2em;
}

p {
    font-size: 1.2em;
    line-height: 1.6em;
}

button {
    margin-top: 20px;
    padding: 12px 25px;
    border: none;
    border-radius: 30px;
    background-color: #ff4b7d;
    color: white;
    font-size: 1em;
    cursor: pointer;
    transition: 0.3s;
}

button:hover {
    background-color: #ff1e63;
    transform: scale(1.1);
}

.heart {
    position: absolute;
    color: rgba(255,255,255,0.7);
    font-size: 20px;
    animation: floatUp 6s linear infinite;
}

@keyframes floatUp {
    0% {
        transform: translateY(100vh) scale(1);
        opacity: 1;
    }
    100% {
        transform: translateY(-10vh) scale(1.5);
        opacity: 0;
    }
}
</style>
</head>

<body>

<div class="container">
    <h1>Joyeuse Saint-Valentin mon amour ❤️</h1>
    <p>
        Ce soir, j'ai prévu quelque chose de spécial pour nous…<br><br>
        Un dîner romantique aux bougies 🕯️<br>
        Ta musique préférée 🎶<br>
        Et une surprise qui, j'espère, te fera sourire autant que tu illumines ma vie chaque jour ✨<br><br>
        Je t'aime plus que tout 💖
    </p>

    <button onclick="showMessage()">Clique ici mon amour 💕</button>
</div>

<script>
function showMessage() {
    alert("Prépare-toi pour une soirée magique rien que nous deux ❤️");
}

function createHeart() {
    const heart = document.createElement("div");
    heart.classList.add("heart");
    heart.innerHTML = "❤";
    heart.style.left = Math.random() * 100 + "vw";
    heart.style.fontSize = Math.random() * 20 + 15 + "px";
    heart.style.animationDuration = Math.random() * 3 + 3 + "s";
    document.body.appendChild(heart);

    setTimeout(() => {
        heart.remove();
    }, 6000);
}

setInterval(createHeart, 300);
</script>

</body>
</html>
