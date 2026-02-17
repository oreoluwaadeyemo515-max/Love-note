# Love-note
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>For You</title>
<style>
/* Body & Background */
body {
margin: 0;
padding: 0;
font-family: 'Helvetica Neue', sans-serif;
background: linear-gradient(135deg, #ffdde1, #ee9ca7, #fad0c4, #ff9a9e);
background-size: 400% 400%;
animation: gradientBG 20s ease infinite;
color: #3b2d2f;
text-align: center;
overflow-x: hidden;
}

@keyframes gradientBG {
0% { background-position: 0% 50%; }
50% { background-position: 100% 50%; }
100% { background-position: 0% 50%; }
}

/* Header */
header {
padding: 60px 20px;
}
h1 {
font-size: 3rem;
font-weight: 700;
margin-bottom: 10px;
opacity: 0;
animation: fadeIn 1s forwards 0.5s;
}
p.tagline {
font-size: 1.2rem;
margin-top: 0;
opacity: 0;
animation: fadeIn 1s forwards 1s;
}

/* Card */
.card {
background: rgba(255, 255, 255, 0.85);
margin: 40px auto;
padding: 30px;
border-radius: 20px;
max-width: 600px;
box-shadow: 0 10px 25px rgba(0,0,0,0.1);
opacity: 0;
transform: translateY(50px);
animation: fadeSlide 1s forwards 1.5s;
position: relative;
}
.message {
font-size: 1.2rem;
line-height: 1.7;
}

/* Heart Animation */
.heart {
font-size: 3rem;
margin-top: 20px;
animation: beat 1s infinite;
cursor: pointer;
user-select: none;
position: relative;
z-index: 1;
}
@keyframes beat {
0%, 100% { transform: scale(1); }
50% { transform: scale(1.4); }
}

/* Floating hearts */
.floating-heart {
position: absolute;
font-size: 1.2rem;
animation: floatUp 2s ease-out forwards;
pointer-events: none;
color: #ff4b5c;
}

@keyframes floatUp {
0% { opacity: 1; transform: translateY(0) scale(1); }
100% { opacity: 0; transform: translateY(-120px) scale(1.5); }
}

/* Fade-in Animation */
@keyframes fadeIn { to { opacity: 1; } }
@keyframes fadeSlide { to { opacity: 1; transform: translateY(0); } }

/* Footer */
footer {
margin-top: 50px;
padding: 20px;
font-size: 0.9rem;
opacity: 0.7;
}

/* Responsive */
@media (max-width: 640px) {
.card {
padding: 20px;
margin: 20px;
}
h1 {
font-size: 2.2rem;
}
}
</style>
</head>
<body>
<header>
<h1>For You</h1>
<p class="tagline">A little something from my heart.</p>
</header>

<div class="card">
<p class="message">
From the first time we talked, something about you felt different.<br><br>
I think about you all the time. Falling asleep on the phone with you has become my favorite part of the day. Even though we haven’t met in person yet, you’ve become someone I deeply care about. You calm me, you ground me, and you’re always on my mind.<br><br>
I just wanted you to know… I’ve caught real feelings for you.
</p>
<div class="heart" id="heart">❤️</div>
</div>

<footer>
Made for you, because you deserve something special.
</footer>

<script>
const heart = document.getElementById('heart');
heart.addEventListener('click', (e) => {
for (let i = 0; i < 5; i++) {
createFloatingHeart(e.clientX, e.clientY);
}
});

function createFloatingHeart(x, y) {
const heartEl = document.createElement('div');
heartEl.className = 'floating-heart';
heartEl.style.left = (x - 10 + Math.random() * 20) + 'px';
heartEl.style.top = (y - 10 + Math.random() * 20) + 'px';
heartEl.innerText = '💖';
document.body.appendChild(heartEl);

setTimeout(() => {
heartEl.remove();
}, 2000); // Remove after animation
}
</script>
</body>
</html>
