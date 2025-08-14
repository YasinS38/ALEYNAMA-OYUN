<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tıklama Oyunu</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
            background-color: #f0f0f0;
        }
        #gameArea {
            width: 500px;
            height: 500px;
            position: relative;
            background-color: #ffffff;
            border: 2px solid #000;
        }
        .target {
            position: absolute;
            width: 50px;
            height: 50px;
            background-color: red;
            border-radius: 50%;
            cursor: pointer;
        }
        #score {
            font-size: 20px;
            margin-top: 20px;
        }
        #timer {
            font-size: 20px;
            margin-top: 10px;
        }
    </style>
</head>
<body>

    <div id="gameArea">
        <!-- Oyun alanı -->
    </div>
    <div id="score">Puan: 0</div>
    <div id="timer">Zaman: 30</div>

    <script>
        let score = 0;
        let timeLeft = 30;
        let gameInterval;
        let timerInterval;
        
        // Rastgele pozisyon için fonksiyon
        function getRandomPosition() {
            const x = Math.random() * (500 - 50); // 500px genişlik - hedefin genişliği
            const y = Math.random() * (500 - 50); // 500px yükseklik - hedefin yüksekliği
            return { x, y };
        }

        // Hedef oluşturma fonksiyonu
        function createTarget() {
            const target = document.createElement('div');
            target.classList.add('target');
            const position = getRandomPosition();
            target.style.left = `${position.x}px`;
            target.style.top = `${position.y}px`;

            target.addEventListener('click', () => {
                score++;
                document.getElementById('score').innerText = `Puan: ${score}`;
                target.remove(); // Hedef tıklanınca kaybolur
            });

            document.getElementById('gameArea').appendChild(target);
        }

        // Zamanlayıcı başlatma
        function startTimer() {
            timerInterval = setInterval(() => {
                timeLeft--;
                document.getElementById('timer').innerText = `Zaman: ${timeLeft}`;
                if (timeLeft === 0) {
                    clearInterval(timerInterval);
                    clearInterval(gameInterval);
                    alert(`Oyun bitti! Puanınız: ${score}`);
                }
            }, 1000);
        }

        // Oyun başlatma
        function startGame() {
            gameInterval = setInterval(createTarget, 1000); // Her 1 saniyede bir hedef oluştur
            startTimer(); // Zamanlayıcıyı başlat
        }

        startGame(); // Oyunu başlat

    </script>

</body>
</html>
