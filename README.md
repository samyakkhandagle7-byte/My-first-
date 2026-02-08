# My-first-<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cute Crush Confessor 💕</title>
    <style>
        body {
            margin: 0;
            padding: 20px;
            background: linear-gradient(135deg, #ff9a9e, #fecfef);
            font-family: 'Arial', sans-serif;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            min-height: 100vh;
            overflow: hidden;
        }
        .container {
            text-align: center;
            background: rgba(255, 255, 255, 0.3);
            padding: 40px;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
            backdrop-filter: blur(10px);
        }
        .cat {
            width: 150px;
            height: 150px;
            margin: 0 auto 20px;
            animation: wave 2s infinite;
        }
        @keyframes wave {
            0%, 100% { transform: rotate(0deg); }
            10%, 30%, 50%, 70%, 90% { transform: rotate(15deg); }
        }
        h1 {
            color: #ff6b9d;
            font-size: 28px;
            margin: 0 0 30px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.1);
        }
        .buttons {
            display: flex;
            gap: 20px;
            justify-content: center;
        }
        button {
            padding: 15px 30px;
            font-size: 18px;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
        }
        .yes { background: #ff6b9d; color: white; }
        .no { background: #ffd93d; color: #333; }
        button:hover {
            transform: scale(1.05);
        }
        .hearts {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 1000;
        }
        .heart {
            position: absolute;
            font-size: 30px;
            color: #ff69b4;
            animation: float 2s ease-out forwards;
        }
        @keyframes float {
            0% { transform: translateY(100vh) scale(0); opacity: 1; }
            100% { transform: translateY(-100px) scale(1); opacity: 0; }
        }
        .response {
            margin-top: 20px;
            font-size: 24px;
            color: #ff6b9d;
            min-height: 30px;
            opacity: 0;
            transition: opacity 0.5s;
        }
    </style>
</head>
<body>
    <div class="container">
        <img src="https://via.placeholder.com/150/ff69b4/fff?text=🐱" alt="Cute Cat" class="cat" id="cat">
        <h1>Do you love me? 😻</h1>
        <div class="buttons">
            <button class="yes" onclick="yesClick()">Yes 😍</button>
            <button class="no" onclick="noClick()">No 😿</button>
        </div>
        <div class="response" id="response"></div>
    </div>
    <div class="hearts" id="hearts"></div>

    <script>
        function createHeart() {
            const heart = document.createElement('div');
            heart.innerHTML = '💖';
            heart.className = 'heart';
            heart.style.left = Math.random() * 100 + '%';
            heart.style.animationDuration = (Math.random() * 2 + 1) + 's';
            document.getElementById('hearts').appendChild(heart);
            setTimeout(() => heart.remove(), 3000);
        }

        function yesClick() {
            document.getElementById('response').innerHTML = 'Yay! I love you too! 💕💕';
            document.getElementById('response').style.opacity = 1;
            for (let i = 0; i < 10; i++) {
                setTimeout(createHeart, i * 200);
            }
            document.getElementById('cat').src = 'https://via.placeholder.com/150/ff1493/fff?text=😻';
        }

        function noClick() {
            document.getElementById('response').innerHTML = 'Aww, try again? 🥺';
            document.getElementById('response').style.opacity = 1;
            const noBtn = document.querySelector('.no');
            noBtn.textContent = 'Try Yes! 😘';
            noBtn.onclick = yesClick;
        }
    </script>
</body>
</html>
