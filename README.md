<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy Birthday Bharvi</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Dancing+Script:wght@700&family=Poppins:wght@300;400;600&display=swap');

        body {
            margin: 0;
            padding: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            background: radial-gradient(circle, #ffafbd, #ffc3a0);
            font-family: 'Poppins', sans-serif;
            overflow: hidden;
            color: #4a4a4a;
        }

        /* Floating Hearts Background */
        .hearts {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: -1;
        }

        .heart {
            position: absolute;
            list-style: none;
            display: block;
            width: 20px;
            height: 20px;
            background: rgba(255, 255, 255, 0.5);
            animation: animate 20s linear infinite;
            bottom: -150px;
        }

        @keyframes animate {
            0% { transform: translateY(0) rotate(0deg); opacity: 1; border-radius: 0; }
            100% { transform: translateY(-1000px) rotate(720deg); opacity: 0; border-radius: 50%; }
        }

        /* Main Card */
        .card {
            background: rgba(255, 255, 255, 0.85);
            padding: 40px;
            border-radius: 20px;
            box-shadow: 0 15px 35px rgba(0,0,0,0.1);
            text-align: center;
            max-width: 500px;
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255,255,255,0.5);
            animation: fadeIn 2s ease-in-out;
        }

        h1 {
            font-family: 'Dancing Script', cursive;
            font-size: 3.5rem;
            color: #ff4d6d;
            margin-bottom: 10px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.1);
        }

        .message {
            font-size: 1.1rem;
            line-height: 1.6;
            margin-bottom: 20px;
        }

        .highlight {
            color: #ff4d6d;
            font-weight: 600;
        }

        /* Birthday Button/Pulse */
        .btn {
            display: inline-block;
            padding: 12px 30px;
            background-color: #ff4d6d;
            color: white;
            text-decoration: none;
            border-radius: 50px;
            font-weight: 600;
            transition: 0.3s;
            box-shadow: 0 5px 15px rgba(255, 77, 109, 0.4);
        }

        .btn:hover {
            transform: scale(1.1);
            background-color: #ff758c;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>
<body>

    <div class="hearts">
        <!-- Hearts for background decoration -->
        <div class="heart" style="left: 25%; width: 80px; height: 80px; animation-delay: 0s;"></div>
        <div class="heart" style="left: 10%; width: 20px; height: 20px; animation-delay: 2s; animation-duration: 12s;"></div>
        <div class="heart" style="left: 70%; width: 20px; height: 20px; animation-delay: 4s;"></div>
        <div class="heart" style="left: 40%; width: 60px; height: 60px; animation-delay: 0s; animation-duration: 18s;"></div>
        <div class="heart" style="left: 65%; width: 20px; height: 20px; animation-delay: 0s;"></div>
    </div>

    <div class="card">
        <h1>Happy Birthday Bharvi! 🎂</h1>
        <div class="message">
            <p>Aaj ka din mere liye bhi utna hi khaas hai jitna tumhare liye. Tumhari muskurahat duniya ki sabse pyari cheez hai.</p>
            <p>Main bas itna kehna chahta hoon ki tum jaise ho, hamesha waise hi rehna. <span class="highlight">Tum bohot special ho.</span></p>
        </div>
        <p style="font-style: italic; font-size: 0.9rem;">— With all my heart</p>
        <a href="#" class="btn" onclick="alert('Wishing you a year full of love and happiness!')">Click for a Surprise! ✨</a>
    </div>

    <script>
        // Simple script to create more random hearts
        function createHeart() {
            const heart = document.createElement('div');
            heart.classList.add('heart');
            heart.style.left = Math.random() * 100 + "vw";
            heart.style.animationDuration = Math.random() * 2 + 3 + "s";
            heart.innerText = "❤️";
            heart.style.background = "transparent";
            heart.style.fontSize = Math.random() * 20 + 10 + "px";
            document.body.appendChild(heart);
            
            setTimeout(() => {
                heart.remove();
            }, 5000);
        }
        setInterval(createHeart, 300);
    </script>
</body>
</html>
