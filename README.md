<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy Best Friend's Day 💜</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Segoe UI', sans-serif;
}

body{
    min-height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    background:linear-gradient(135deg,#ff9a9e,#fad0c4);
    overflow:hidden;
}

.card{
    background:rgba(255,255,255,0.95);
    padding:40px;
    border-radius:25px;
    text-align:center;
    max-width:650px;
    margin:20px;
    box-shadow:0 10px 30px rgba(0,0,0,0.2);
    animation:floatCard 4s ease-in-out infinite;
}

h1{
    color:#ff4f81;
    margin-bottom:15px;
    font-size:2.5rem;
}

h2{
    color:#444;
    margin-bottom:20px;
}

p{
    color:#666;
    line-height:1.8;
    font-size:1.05rem;
}

.heart{
    font-size:60px;
    margin:20px 0;
    animation:beat 1s infinite;
}

button{
    margin-top:25px;
    padding:14px 28px;
    border:none;
    border-radius:30px;
    background:#ff4f81;
    color:white;
    font-size:1rem;
    cursor:pointer;
    transition:0.3s;
}

button:hover{
    transform:scale(1.08);
}

#message{
    margin-top:25px;
    color:#ff4f81;
    font-weight:bold;
    font-size:1.2rem;
    opacity:0;
    transform:translateY(20px);
    transition:all 0.8s ease;
}

#message.show{
    opacity:1;
    transform:translateY(0);
}

.glow{
    animation:glowEffect 1.5s infinite alternate;
}

.floating-heart{
    position:fixed;
    font-size:24px;
    pointer-events:none;
    animation:floatUp 4s linear forwards;
}

@keyframes beat{
    50%{
        transform:scale(1.2);
    }
}

@keyframes floatCard{
    50%{
        transform:translateY(-10px);
    }
}

@keyframes glowEffect{
    from{
        text-shadow:0 0 5px #ff4f81;
    }
    to{
        text-shadow:0 0 20px #ff4f81,
                    0 0 30px #ff9ec4;
    }
}

@keyframes floatUp{
    0%{
        opacity:1;
        transform:translateY(0) scale(1);
    }

    100%{
        opacity:0;
        transform:translateY(-350px) scale(1.8);
    }
}
</style>
</head>

<body>

<div class="card">

    <h1>Happy Best Friend's Day 💜</h1>

    <h2>To My Cutu Bacha 🌸</h2>

    <div class="heart">💖</div>

    <p>
        You are much more than a best friend to me—you are like the younger sister I never had.
        Thank you for always caring about me, supporting me, and being there whenever I need someone.

        <br><br>

        You have always looked out for me, and no matter what happens, I know I can count on you.

        <br><br>

        And if you're wondering why I'm here, it's because making you laugh is one of my favorite things in the world. 😆

        <br><br>

        I may be the joker in your life, but you'll always be one of the most important people in mine. ❤️
    </p>

    <button onclick="showMessage()">
        Open Your Surprise 🎁
    </button>

    <div id="message"></div>

</div>

<script>

function showMessage() {

    const msg = document.getElementById("message");

    msg.innerHTML =
    "💜 Thank you for being my best friend, my guide, my small sis, and my safe place. Happy Best Friend's Day! 💜";

    msg.classList.add("show","glow");

    const emojis = ["💜","❤️","💖","✨","🌸","🦋"];

    for(let i=0;i<30;i++){

        const heart = document.createElement("div");

        heart.classList.add("floating-heart");

        heart.innerHTML =
        emojis[Math.floor(Math.random()*emojis.length)];

        heart.style.left =
        Math.random()*window.innerWidth + "px";

        heart.style.top =
        window.innerHeight + "px";

        heart.style.animationDuration =
        (3 + Math.random()*2) + "s";

        document.body.appendChild(heart);

        setTimeout(() => {
            heart.remove();
        },5000);
    }
}

</script>

</body>
</html>
