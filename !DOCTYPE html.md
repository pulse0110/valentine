#   
<!DOCTYPE html>  
<html lang="en">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    <title>Will You Be My Valentine? ❤️</title>  
    <style>  
        * {  
            margin: 0;  
            padding: 0;  
            box-sizing: border-box;  
        }  
  
        body {  
            font-family: 'Georgia', serif;  
            background: linear-gradient(135deg, #ff9a9e 0%, #fecfef 50%, #fecfef 100%);  
            min-height: 100vh;  
            display: flex;  
            justify-content: center;  
            align-items: center;  
            overflow: hidden;  
            position: relative;  
        }  
  
        /* Floating hearts background */  
        .heart {  
            position: absolute;  
            color: rgba(255, 255, 255, 0.3);  
            animation: float 6s ease-in-out infinite;  
            font-size: 20px;  
        }  
  
        @keyframes float {  
            0%, 100% { transform: translateY(0px) rotate(0deg); }  
            50% { transform: translateY(-20px) rotate(10deg); }  
        }  
  
        .container {  
            text-align: center;  
            background: rgba(255, 255, 255, 0.9);  
            padding: 50px;  
            border-radius: 20px;  
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);  
            backdrop-filter: blur(10px);  
            max-width: 600px;  
            z-index: 10;  
            position: relative;  
        }  
  
        h1 {  
            color: #d63384;  
            font-size: 2.5em;  
            margin-bottom: 20px;  
            animation: pulse 2s ease-in-out infinite;  
        }  
  
        @keyframes pulse {  
            0%, 100% { transform: scale(1); }  
            50% { transform: scale(1.05); }  
        }  
  
        .message {  
            font-size: 1.3em;  
            color: #6c757d;  
            margin-bottom: 30px;  
            line-height: 1.6;  
        }  
  
        .question {  
            font-size: 2em;  
            color: #d63384;  
            margin: 30px 0;  
            font-weight: bold;  
        }  
  
        .buttons {  
            display: flex;  
            gap: 30px;  
            justify-content: center;  
            margin-top: 30px;  
        }  
  
        .btn {  
            padding: 15px 40px;  
            font-size: 1.2em;  
            border: none;  
            border-radius: 50px;  
            cursor: pointer;  
            transition: all 0.3s ease;  
            font-weight: bold;  
            text-transform: uppercase;  
            letter-spacing: 1px;  
        }  
  
        .yes-btn {  
            background: linear-gradient(45deg, #ff6b6b, #ee5a52);  
            color: white;  
            box-shadow: 0 5px 15px rgba(238, 90, 82, 0.4);  
        }  
  
        .yes-btn:hover {  
            transform: translateY(-3px);  
            box-shadow: 0 8px 25px rgba(238, 90, 82, 0.6);  
        }  
  
        .no-btn {  
            background: linear-gradient(45deg, #6c757d, #5a6268);  
            color: white;  
            box-shadow: 0 5px 15px rgba(108, 117, 125, 0.4);  
            position: relative;  
        }  
  
        .no-btn:hover {  
            transform: translateY(-3px);  
            box-shadow: 0 8px 25px rgba(108, 117, 125, 0.6);  
        }  
  
        /* Make "No" button move away when hovered */  
        .no-btn:hover {  
            animation: runaway 0.5s ease-in-out;  
        }  
  
        @keyframes runaway {  
            0% { transform: translateX(0); }  
            25% { transform: translateX(10px) translateY(-5px); }  
            50% { transform: translateX(-10px) translateY(5px); }  
            75% { transform: translateX(5px) translateY(-10px); }  
            100% { transform: translateX(0); }  
        }  
  
        .hidden {  
            display: none;  
        }  
  
        .result {  
            font-size: 1.5em;  
            color: #d63384;  
            margin-top: 20px;  
            animation: fadeIn 1s ease-in;  
        }  
  
        @keyframes fadeIn {  
            from { opacity: 0; transform: translateY(20px); }  
            to { opacity: 1; transform: translateY(0); }  
        }  
  
        .hearts-animation {  
            font-size: 3em;  
            animation: bounce 1s ease-in-out infinite;  
        }  
  
        @keyframes bounce {  
            0%, 100% { transform: scale(1); }  
            50% { transform: scale(1.2); }  
        }  
  
        .roses {  
            font-size: 2em;  
            margin: 20px 0;  
        }  
  
        .poem {  
            font-style: italic;  
            color: #6c757d;  
            margin: 20px 0;  
            font-size: 1.1em;  
            line-height: 1.8;  
        }  
  
        .fireworks {  
            position: absolute;  
            width: 100%;  
            height: 100%;  
            top: 0;  
            left: 0;  
            pointer-events: none;  
        }  
  
        .firework {  
            position: absolute;  
            width: 4px;  
            height: 4px;  
            background: #ff6b6b;  
            border-radius: 50%;  
            animation: firework 1s ease-out forwards;  
        }  
  
        @keyframes firework {  
            0% {  
                transform: scale(1);  
                opacity: 1;  
            }  
            100% {  
                transform: scale(20);  
                opacity: 0;  
            }  
        }  
    </style>  
</head>  
<body>  
    <!-- Floating hearts background -->  
    <div class="heart" style="top: 10%; left: 10%;">💕</div>  
    <div class="heart" style="top: 20%; left: 80%; animation-delay: 1s;">💖</div>  
    <div class="heart" style="top: 60%; left: 20%; animation-delay: 2s;">💗</div>  
    <div class="heart" style="top: 80%; left: 70%; animation-delay: 3s;">💝</div>  
    <div class="heart" style="top: 40%; left: 90%; animation-delay: 4s;">💕</div>  
    <div class="heart" style="top: 70%; left: 5%; animation-delay: 5s;">💖</div>  
  
    <div class="container">  
        <div id="main-content">  
            <div class="roses">🌹🌹🌹</div>  
            <h1>To My Beautiful Valentine</h1>  
            <div class="poem">  
                Roses are red, violets are blue,<br>  
                My heart beats faster when I'm with you.<br>  
                Every moment, every day,<br>  
                I love you more than words can say.  
            </div>  
            <div class="message">  
                From the first time we met, I knew you were special.   
                Your smile lights up my world, your laugh is my favorite song,   
                and your love makes every day better than the last.  
            </div>  
            <div class="question">Will you be my Valentine? 💕</div>  
            <div class="buttons">  
                <button class="btn yes-btn" onclick="sayYes()">Yes! ❤️</button>  
                <button class="btn no-btn" onclick="sayNo()">No</button>  
            </div>  
        </div>  
  
        <div id="yes-response" class="hidden">  
            <div class="hearts-animation">💕💖💗💝💕</div>  
            <div class="result">  
                <h2>You made me the happiest person in the world!</h2>  
                <p>I promise to make every day special for you.</p>  
                <div class="poem">  
                    Together we'll write our love story,<br>  
                    Filled with joy, laughter, and endless glory.<br>  
                    Thank you for choosing me,<br>  
                    Forever together, just you and me.  
                </div>  
                <div class="roses">🌹🌹🌹</div>  
            </div>  
        </div>  
  
        <div id="no-response" class="hidden">  
            <div class="result">  
                <h2>Are you sure? 😢</h2>  
                <p>I'll keep trying until you say yes!</p>  
                <div class="poem">  
                    I won't give up, I'll keep on trying,<br>  
                    Because without you, I'd be crying.<br>  
                    Maybe ask again? What do you say?<br>  
                    Will you be my Valentine today?  
                </div>  
                <button class="btn yes-btn" onclick="tryAgain()">Ask Again 💕</button>  
            </div>  
        </div>  
    </div>  
  
    <div class="fireworks" id="fireworks"></div>  
  
    <script>  
        function sayYes() {  
            document.getElementById('main-content').classList.add('hidden');  
            document.getElementById('yes-response').classList.remove('hidden');  
            createFireworks();  
            playCelebration();  
        }  
  
        function sayNo() {  
            document.getElementById('main-content').classList.add('hidden');  
            document.getElementById('no-response').classList.remove('hidden');  
        }  
  
        function tryAgain() {  
            document.getElementById('no-response').classList.add('hidden');  
            document.getElementById('main-content').classList.remove('hidden');  
        }  
  
        function createFireworks() {  
            const fireworksContainer = document.getElementById('fireworks');  
            for (let i = 0; i < 10; i++) {  
                setTimeout(() => {  
                    const firework = document.createElement('div');  
                    firework.className = 'firework';  
                    firework.style.left = Math.random() * 100 + '%';  
                    firework.style.top = Math.random() * 100 + '%';  
                    firework.style.background = `hsl(${Math.random() * 360}, 100%, 50%)`;  
                    fireworksContainer.appendChild(firework);  
                      
                    setTimeout(() => {  
                        firework.remove();  
                    }, 1000);  
                }, i * 200);  
            }  
        }  
  
        function playCelebration() {  
            // Create a simple celebration sound effect using Web Audio API  
            const audioContext = new (window.AudioContext || window.webkitAudioContext)();  
              
            // Create a simple melody  
            const notes = [523.25, 659.25, 783.99, 1046.50]; // C, E, G, C  
            notes.forEach((frequency, index) => {  
                setTimeout(() => {  
                    const oscillator = audioContext.createOscillator();  
                    const gainNode = audioContext.createGain();  
                      
                    oscillator.connect(gainNode);  
                    gainNode.connect(audioContext.destination);  
                      
                    oscillator.frequency.setValueAtTime(frequency, audioContext.currentTime);  
                    oscillator.type = 'sine';  
                      
                    gainNode.gain.setValueAtTime(0.3, audioContext.currentTime);  
                    gainNode.gain.exponentialRampToValueAtTime(0.01, audioContext.currentTime + 0.5);  
                      
                    oscillator.start(audioContext.currentTime);  
                    oscillator.stop(audioContext.currentTime + 0.5);  
                }, index * 200);  
            });  
        }  
  
        // Add some interactive elements  
        document.addEventListener('DOMContentLoaded', function() {  
            // Make hearts follow mouse slightly  
            document.addEventListener('mousemove', function(e) {  
                const hearts = document.querySelectorAll('.heart');  
                hearts.forEach((heart, index) => {  
                    const speed = (index + 1) * 0.02;  
                    const x = (e.clientX * speed);  
                    const y = (e.clientY * speed);  
                    heart.style.transform = `translate(${x}px, ${y}px)`;  
                });  
            });  
        });  
    </script>  
</body>  
</html>  
