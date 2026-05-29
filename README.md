<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy Birthday Amma!</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #fff5f5;
            overflow: hidden;
            height: 100vh;
            width: 100vw;
        }

        .page {
            position: absolute;
            top: 0;
            left: 0;
            width: 100vw;
            height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            opacity: 0;
            pointer-events: none;
            transition: opacity 0.5s ease-in-out;
            z-index: 1;
        }

        .page.active {
            opacity: 1;
            pointer-events: auto;
            z-index: 2;
        }

        /* --- PAGE 1: BEIGE CURTAINS --- */
        #page1 {
            background-color: #f3e6d7;
        }

        .curtain-container {
            position: absolute;
            width: 100%;
            height: 100%;
            display: flex;
            z-index: 10;
            overflow: hidden;
            pointer-events: auto;
        }

        .curtain {
            width: 50%;
            height: 100%;
            background: linear-gradient(90deg, #e6d5c3 0%, #f5ebd3 50%, #e6d5c3 100%);
            background-size: 60px 100%;
            transition: transform 1.5s cubic-bezier(0.25, 1, 0.5, 1);
        }

        .curtain.left {
            transform-origin: left center;
            border-right: 1px solid #d4c0ab;
        }

        .curtain.right {
            transform-origin: right center;
            border-left: 1px solid #d4c0ab;
        }

        .curtains-open .curtain.left {
            transform: translateX(-100%);
        }

        .curtains-open .curtain.right {
            transform: translateX(100%);
        }

        .curtain-button {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 40px;
            height: 40px;
            background-color: #5c4033; 
            border: 3px solid #3d2b22;
            border-radius: 50%;
            cursor: pointer;
            z-index: 11;
            box-shadow: 0 4px 8px rgba(0,0,0,0.4);
            transition: transform 0.2s, opacity 0.4s;
        }

        .curtain-button:hover {
            transform: translate(-50%, -50%) scale(1.15);
        }

        .curtains-open .curtain-button {
            opacity: 0;
            pointer-events: none;
        }

        .welcome-text {
            text-align: center;
            color: #7a431d;
            padding: 20px;
            z-index: 5;
        }

        .welcome-text h1 {
            font-size: 2.5rem;
            margin-bottom: 15px;
        }

        .next-btn {
            margin-top: 25px;
            padding: 12px 35px;
            background-color: #b85c2c;
            color: white;
            border: none;
            border-radius: 25px;
            font-size: 1.1rem;
            cursor: pointer;
            box-shadow: 0 4px 10px rgba(0,0,0,0.15);
        }

        /* --- PAGE 2: REVOLVING GIFT BOX --- */
        #page2 {
            background: radial-gradient(circle, #fffdfa 0%, #fceade 100%);
        }

        .gift-container {
            perspective: 1000px;
            width: 160px;
            height: 160px;
            cursor: pointer;
            position: relative;
            margin-top: 20px;
            pointer-events: auto;
        }

        .gift-box {
            width: 100%;
            height: 100%;
            position: absolute;
            transform-style: preserve-3d;
            animation: spinBox 4s infinite linear;
            transition: transform 0.4s ease-out;
        }

        .gift-face {
            position: absolute;
            width: 160px;
            height: 160px;
            background: #e74c3c;
            border: 2px solid #c0392b;
        }

        .gift-face::before {
            content: '';
            position: absolute;
            left: 50%;
            transform: translateX(-50%);
            width: 25px;
            height: 100%;
            background: #f1c40f;
        }
        .gift-face::after {
            content: '';
            position: absolute;
            top: 50%;
            transform: translateY(-50%);
            width: 100%;
            height: 25px;
            background: #f1c40f;
        }

        .face-front  { transform: rotateY(0deg) translateZ(80px); }
        .face-back   { transform: rotateY(180deg) translateZ(80px); }
        .face-left   { transform: rotateY(-90deg) translateZ(80px); }
        .face-right  { transform: rotateY(90deg) translateZ(80px); }
        .face-top    { transform: rotateX(90deg) translateZ(80px); background: #f05243; }
        .face-bottom { transform: rotateX(-90deg) translateZ(80px); }

        @keyframes spinBox {
            0% { transform: rotateX(-20deg) rotateY(0deg); }
            100% { transform: rotateX(-20deg) rotateY(360deg); }
        }

        .cake-particle {
            position: absolute;
            font-size: 3rem;
            pointer-events: none;
            opacity: 0;
            left: 50%;
            top: 50%;
            transform: translate(-50%, -50%);
            transition: transform 1.5s cubic-bezier(0.1, 0.8, 0.25, 1), opacity 1.2s ease-out;
            z-index: 99;
        }

        /* --- PAGE 3: TEMPLE & BELL --- */
        #page3 {
            background: linear-gradient(to bottom, #fff3e0 0%, #ffe0b2 100%);
        }

        .temple-wrapper {
            display: flex;
            flex-direction: column;
            align-items: center;
            width: 100%;
            max-width: 500px;
            padding: 20px;
        }

        .temple-graphic {
            width: 240px;
            height: auto;
            fill: #a62626;
            filter: drop-shadow(0px 8px 12px rgba(0,0,0,0.2));
            margin-bottom: 10px;
        }

        .bell-box {
            margin-bottom: 25px;
            transform-origin: top center;
            display: inline-block;
        }

        .bell-box.swing-active {
            animation: swingBell 0.4s ease-in-out infinite alternate;
        }

        .temple-bell {
            font-size: 4.5rem;
            color: #d4af37;
            cursor: pointer;
            filter: drop-shadow(0 4px 6px rgba(0,0,0,0.2));
            display: block;
        }

        @keyframes swingBell {
            0% { transform: rotate(-20deg); }
            100% { transform: rotate(20deg); }
        }

        .bless-btn {
            background-color: #a62626;
            color: white;
            padding: 14px 45px;
            font-size: 1.25rem;
            border: none;
            border-radius: 30px;
            cursor: pointer;
            font-weight: 600;
            box-shadow: 0 5px 15px rgba(166, 38, 38, 0.35);
        }

        .telugu-blessings {
            margin-top: 25px;
            font-size: 1.5rem;
            color: #3e1b04;
            font-weight: bold;
            line-height: 1.8;
            text-align: center;
            opacity: 0;
            transition: opacity 0.5s ease-in-out;
            padding: 0 15px;
        }

        .translation-text {
            font-size: 1.1rem;
            color: #6d4c41;
            display: block;
            margin-top: 6px;
            font-weight: normal;
        }
    </style>
</head>
<body>

    <div id="page1" class="page active">
        <div class="curtain-container" id="curtainWrapper">
            <div class="curtain left"></div>
            <div class="curtain-button" onclick="revealCurtains()" title="Open Curtains"></div>
            <div class="curtain right"></div>
        </div>
        <div class="welcome-text">
            <h1>Happy Birthday, Amma! ❤️</h1>
            <p style="font-size: 1.2rem;">You mean the entire world to me.</p>
            <button class="next-btn" onclick="goToPage(2)">Next Surprise ✨</button>
        </div>
    </div>

    <div id="page2" class="page">
        <h2 id="giftTitle" style="color: #e74c3c; margin-bottom: 50px; font-size: 1.8rem; text-align: center;">Tap the box to open your gift!</h2>
        <div class="gift-container" id="giftClickArea" onclick="openGiftBox()">
            <div class="gift-box" id="spinningBox">
                <div class="gift-face face-front"></div>
                <div class="gift-face face-back"></div>
                <div class="gift-face face-left"></div>
                <div class="gift-face face-right"></div>
                <div class="gift-face face-top"></div>
                <div class="gift-face face-bottom"></div>
            </div>
        </div>
        <div id="cakeBursts"></div>
    </div>

    <div id="page3" class="page">
        <div class="temple-wrapper">
            <svg class="temple-graphic" viewBox="0 0 100 100">
                <path d="M50 2 L38 20 L62 20 Z M40 20 L32 40 L68 40 L60 20 Z M34 40 L24 65 L76 65 L66 40 Z M26 65 L16 95 L84 95 L74 65 Z M44 72 L44 95 L56 95 L56 72 Z"/>
            </svg>

            <div class="bell-box" id="bellContainer">
                <span class="temple-bell" onclick="ringAndBless()">🔔</span>
            </div>

            <button class="bless-btn" onclick="ringAndBless()">Press for Blessings 🙏</button>
            
            <div class="telugu-blessings" id="blessingsOutput"></div>
        </div>
    </div>

    <script>
        // Global Audio Context initialized on user gesture
        let audioCtx = null;

        function initAudio() {
            if (!audioCtx) {
                const AudioContext = window.AudioContext || window.webkitAudioContext;
                if (AudioContext) {
                    audioCtx = new AudioContext();
                }
            }
        }

        function goToPage(pageNum) {
            document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
            document.getElementById(`page${pageNum}`).classList.add('active');
        }

        function revealCurtains() {
            initAudio(); // Initialize audio context early on click
            document.getElementById('curtainWrapper').classList.add('curtains-open');
            setTimeout(() => {
                document.getElementById('curtainWrapper').style.display = 'none';
            }, 1500);
        }

        // --- SCENE 2: MUSIC SYNTHESIZER ENGINE ---
        function playNote(frequency, duration, startTime) {
            if (!audioCtx) return;
            
            const osc = audioCtx.createOscillator();
            const gainNode = audioCtx.createGain();
            
            osc.type = 'sine';
            osc.frequency.setValueAtTime(frequency, startTime);
            
            gainNode.gain.setValueAtTime(0.2, startTime);
            // Sweet chime fade-out effect for notes
            gainNode.gain.exponentialRampToValueAtTime(0.001, startTime + duration - 0.05);
            
            osc.connect(gainNode);
            gainNode.connect(audioCtx.destination);
            
            osc.start(startTime);
            osc.stop(startTime + duration);
        }

        function playHappyBirthday() {
            initAudio();
            if (!audioCtx) return;
            
            const now = audioCtx.currentTime;
            
            // Notes mapping to frequencies
            const notes = {
                'C4': 261.63, 'D4': 293.66, 'E4': 329.63, 'F4': 349.23, 
                'G4': 392.00, 'A4': 440.00, 'B4': 493.88, 'C5': 523.25
            };

            // Melody layout: [Note frequency, duration in seconds]
            const melody = [
                [notes['C4'], 0.4], [notes['C4'], 0.4], [notes['D4'], 0.8], [notes['C4'], 0.8], [notes['F4'], 0.8], [notes['E4'], 1.2],
                [notes['C4'], 0.4], [notes['C4'], 0.4], [notes['D4'], 0.8], [notes['C4'], 0.8], [notes['G4'], 0.8], [notes['F4'], 1.2]
            ];

            let currentDelay = 0;
            melody.forEach(note => {
                playNote(note[0], note[1], now + currentDelay);
                currentDelay += note[1];
            });
        }

        // --- GIFT UNWRAP & AUTO NAVIGATION ---
        let giftOpened = false;
        function openGiftBox() {
            if (giftOpened) return;
            giftOpened = true;

            // Trigger the custom synthesized Happy Birthday tune!
            playHappyBirthday();

            document.getElementById('spinningBox').style.display = 'none';
            document.getElementById('giftTitle').innerText = "Sweet blessings coming your way!";

            const cakeContainer = document.getElementById('cakeBursts');
            const cakeTypes = ['🎂', '🍰', '🧁', '🍩'];

            for (let i = 0; i < 25; i++) {
                const element = document.createElement('div');
                element.className = 'cake-particle';
                element.innerText = cakeTypes[Math.floor(Math.random() * cakeTypes.length)];
                cakeContainer.appendChild(element);

                const angle = Math.random() * Math.PI * 2;
                const radius = 120 + Math.random() * 200;
                const targetX = Math.cos(angle) * radius;
                const targetY = Math.sin(angle) * radius;

                setTimeout(() => {
                    element.style.opacity = '1';
                    element.style.transform = `translate(-50%, -50%) translate(${targetX}px, ${targetY}px) scale(1.4)`;
                }, 20);
            }

            // Move to Page 3 (Temple) automatically after the song's first phrases finish
            setTimeout(() => {
                cakeContainer.innerHTML = ''; 
                goToPage(3);
            }, 4500);
        }

        // --- SCENE 3: TEMPLE BELL AUDIO ENGINE ---
        function playBellAudio() {
            initAudio();
            if (!audioCtx) return;
            
            const now = audioCtx.currentTime;
            const oscillator = audioCtx.createOscillator();
            const gainNode = audioCtx.createGain();
            
            oscillator.type = 'sine';
            oscillator.frequency.setValueAtTime(850, now); // High resonant metallic pitch
            
            gainNode.gain.setValueAtTime(0.3, now);
            gainNode.gain.exponentialRampToValueAtTime(0.001, now + 1.5); // Deep long echo ring
            
            oscillator.connect(gainNode);
            gainNode.connect(audioCtx.destination);
            
            oscillator.start();
            oscillator.stop(now + 1.5);
        }

        function ringAndBless() {
            const bell = document.getElementById('bellContainer');
            const output = document.getElementById('blessingsOutput');
            
            bell.classList.add('swing-active');
            playBellAudio();

            setTimeout(() => {
                bell.classList.remove('swing-active');
            }, 1200);

            output.innerHTML = `
                ఆయురారోగ్య ఐశ్వర్యాభివృద్ధిరస్తు! 🌸
                <span class="translation-text">(May you be blessed with long life, health, and wealth!)</span>
                <br>
                అమ్మకి జన్మదిన శుభాకాంక్షలు! ❤️
                <span class="translation-text">(Happy Birthday to my wonderful Mom!)</span>
            `;
            output.style.opacity = '1';
        }
    </script>
</body>
</html>
