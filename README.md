<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sürpriz 💖</title>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&family=Dancing+Script:wght@400;500;600;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            --secondary: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
            --success: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
            --danger: linear-gradient(135deg, #fa709a 0%, #fee140 100%);
            --text-primary: #ffffff;
            --text-secondary: rgba(255, 255, 255, 0.9);
            --glass-bg: rgba(255, 255, 255, 0.15);
            --glass-border: rgba(255, 255, 255, 0.25);
            --shadow-light: 0 8px 32px rgba(255, 255, 255, 0.1);
            --shadow-dark: 0 8px 32px rgba(0, 0, 0, 0.3);
            --transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
            --border-radius: 20px;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            font-family: 'Poppins', sans-serif;
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            overflow: hidden;
            background: linear-gradient(-45deg, #ee7752, #e73c7e, #23a6d5, #23d5ab, #ff6b6b, #4ecdc4);
            background-size: 400% 400%;
            animation: gradientShift 20s ease infinite;
            position: relative;
            user-select: none;
        }

        @keyframes gradientShift {
            0%, 100% { background-position: 0% 50%; }
            25% { background-position: 100% 0%; }
            50% { background-position: 100% 100%; }
            75% { background-position: 0% 100%; }
        }

        /* Animated Background Elements */
        .bg-animation {
            position: absolute;
            width: 100%;
            height: 100%;
            pointer-events: none;
            overflow: hidden;
            z-index: 1;
        }

        .floating-shape {
            position: absolute;
            opacity: 0.1;
            animation: floatShape 25s infinite linear;
        }

        .shape-1 { left: -5%; animation-delay: 0s; font-size: clamp(20px, 3vw, 40px); }
        .shape-2 { left: 10%; animation-delay: 5s; font-size: clamp(15px, 2.5vw, 30px); }
        .shape-3 { left: 25%; animation-delay: 10s; font-size: clamp(25px, 3.5vw, 45px); }
        .shape-4 { left: 40%; animation-delay: 15s; font-size: clamp(18px, 2.8vw, 35px); }
        .shape-5 { left: 55%; animation-delay: 2s; font-size: clamp(22px, 3.2vw, 42px); }
        .shape-6 { left: 70%; animation-delay: 7s; font-size: clamp(16px, 2.6vw, 32px); }
        .shape-7 { left: 85%; animation-delay: 12s; font-size: clamp(24px, 3.4vw, 44px); }
        .shape-8 { left: 100%; animation-delay: 17s; font-size: clamp(19px, 2.9vw, 38px); }

        @keyframes floatShape {
            0% { 
                transform: translateY(100vh) rotate(0deg) scale(0.5); 
                opacity: 0;
            }
            10% { opacity: 0.1; }
            90% { opacity: 0.1; }
            100% { 
                transform: translateY(-10vh) rotate(360deg) scale(1.2); 
                opacity: 0;
            }
        }

        /* Particles System */
        .particles {
            position: absolute;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 2;
        }

        .particle {
            position: absolute;
            width: 4px;
            height: 4px;
            background: rgba(255, 255, 255, 0.6);
            border-radius: 50%;
            animation: particleFloat 15s infinite linear;
        }

        @keyframes particleFloat {
            0% {
                transform: translateY(100vh) translateX(0px);
                opacity: 0;
            }
            10% { opacity: 1; }
            90% { opacity: 1; }
            100% {
                transform: translateY(-10vh) translateX(100px);
                opacity: 0;
            }
        }

        /* Main Container */
        .main-container {
            position: relative;
            z-index: 10;
            width: 100%;
            height: 100%;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }

        .card {
            background: var(--glass-bg);
            backdrop-filter: blur(20px);
            -webkit-backdrop-filter: blur(20px);
            border: 2px solid var(--glass-border);
            border-radius: var(--border-radius);
            box-shadow: var(--shadow-dark), inset 0 1px 0 rgba(255, 255, 255, 0.2);
            padding: clamp(20px, 5vw, 60px);
            text-align: center;
            max-width: 500px;
            width: 100%;
            position: relative;
            transform: translateY(0);
            transition: var(--transition);
        }

        .card::before {
            content: '';
            position: absolute;
            top: -2px;
            left: -2px;
            right: -2px;
            bottom: -2px;
            background: linear-gradient(45deg, #ff6b6b, #4ecdc4, #45b7d1, #f39c12, #e74c3c);
            background-size: 300% 300%;
            border-radius: var(--border-radius);
            z-index: -1;
            animation: borderGlow 5s ease infinite;
            opacity: 0.7;
        }

        @keyframes borderGlow {
            0%, 100% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
        }

        .title {
            font-size: clamp(1.2rem, 4vw, 2.5rem);
            font-weight: 700;
            color: var(--text-primary);
            text-shadow: 2px 2px 20px rgba(0, 0, 0, 0.5);
            margin-bottom: 2rem;
            line-height: 1.3;
            animation: titleAnimation 2s ease-out;
            font-family: 'Dancing Script', cursive;
        }

        @keyframes titleAnimation {
            0% {
                opacity: 0;
                transform: translateY(-30px) scale(0.8);
            }
            50% { transform: translateY(-10px) scale(1.05); }
            100% {
                opacity: 1;
                transform: translateY(0) scale(1);
            }
        }

        .subtitle {
            font-size: clamp(0.9rem, 2.5vw, 1.2rem);
            color: var(--text-secondary);
            margin-bottom: 3rem;
            animation: fadeInUp 2s ease-out 0.5s both;
            font-weight: 400;
        }

        /* Button Container */
        .button-container {
            position: relative;
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 20px;
            margin-bottom: 2rem;
            min-height: 80px;
            flex-wrap: wrap;
        }

        .btn {
            padding: clamp(12px, 3vw, 18px) clamp(24px, 6vw, 40px);
            font-size: clamp(1rem, 2.5vw, 1.3rem);
            font-weight: 600;
            border: none;
            border-radius: 50px;
            color: white;
            cursor: pointer;
            position: relative;
            overflow: hidden;
            transition: var(--transition);
            box-shadow: var(--shadow-dark);
            font-family: 'Poppins', sans-serif;
            min-width: clamp(100px, 25vw, 140px);
            z-index: 5;
        }

        .btn::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.3), transparent);
            transition: left 0.6s ease;
        }

        .btn:hover::before {
            left: 100%;
        }

        .btn-yes {
            background: var(--success);
            animation: slideInLeft 1s ease-out 1s both;
        }

        .btn-yes:hover,
        .btn-yes:active {
            transform: translateY(-8px) scale(1.08);
            box-shadow: 0 15px 40px rgba(79, 172, 254, 0.5), var(--shadow-light);
        }

        .btn-no {
            background: var(--secondary);
            animation: slideInRight 1s ease-out 1s both;
            transition: all 0.3s cubic-bezier(0.68, -0.55, 0.265, 1.55);
        }

        .btn-no:hover,
        .btn-no:active {
            transform: translateY(-8px) scale(1.08);
            box-shadow: 0 15px 40px rgba(245, 87, 108, 0.5), var(--shadow-light);
        }

        /* Animations */
        @keyframes slideInLeft {
            from {
                opacity: 0;
                transform: translateX(-100px);
            }
            to {
                opacity: 1;
                transform: translateX(0);
            }
        }

        @keyframes slideInRight {
            from {
                opacity: 0;
                transform: translateX(100px);
            }
            to {
                opacity: 1;
                transform: translateX(0);
            }
        }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        /* Heart Animation */
        .heart-container {
            position: absolute;
            left: 50%;
            top: 50%;
            transform: translate(-50%, -50%);
            pointer-events: none;
            z-index: 20;
        }

        .heart {
            width: clamp(60px, 10vw, 100px);
            height: clamp(60px, 10vw, 100px);
            background: linear-gradient(45deg, #ff6b81, #ff1e56);
            position: relative;
            transform: rotate(-45deg) scale(0);
            border-radius: 50% 50% 0 50%;
            filter: drop-shadow(0 0 20px rgba(255, 107, 129, 0.6));
        }

        .heart::before,
        .heart::after {
            content: '';
            width: clamp(60px, 10vw, 100px);
            height: clamp(60px, 10vw, 100px);
            position: absolute;
            background: linear-gradient(45deg, #ff6b81, #ff1e56);
            border-radius: 50% 50% 50% 0;
        }

        .heart::before {
            left: clamp(30px, 5vw, 50px);
            top: 0;
            transform: rotate(-45deg);
            transform-origin: 0 100%;
        }

        .heart::after {
            left: 0;
            top: clamp(-30px, -5vw, -50px);
            transform: rotate(45deg);
            transform-origin: 100% 100%;
        }

        .heart.animate {
            animation: heartPulse 3s ease forwards;
        }

        @keyframes heartPulse {
            0% { 
                transform: rotate(-45deg) scale(0);
                filter: drop-shadow(0 0 20px rgba(255, 107, 129, 0.6));
            }
            20% { 
                transform: rotate(-45deg) scale(1.4);
                filter: drop-shadow(0 0 30px rgba(255, 107, 129, 0.8));
            }
            40% { transform: rotate(-45deg) scale(1); }
            60% { transform: rotate(-45deg) scale(1.2); }
            80% { transform: rotate(-45deg) scale(1); }
            100% { 
                transform: rotate(-45deg) scale(0);
                filter: drop-shadow(0 0 40px rgba(255, 107, 129, 1));
            }
        }

        /* Success Message */
        .success-message {
            position: absolute;
            left: 50%;
            top: 80%;
            transform: translateX(-50%);
            font-size: clamp(1rem, 3vw, 1.6rem);
            font-weight: 600;
            color: var(--text-primary);
            text-shadow: 2px 2px 20px rgba(0, 0, 0, 0.7);
            opacity: 0;
            transition: all 1s ease;
            text-align: center;
            max-width: 90%;
            font-family: 'Dancing Script', cursive;
            z-index: 15;
        }

        .success-message.show {
            opacity: 1;
            animation: messageAnimation 1s ease;
        }

        @keyframes messageAnimation {
            0% {
                transform: translateX(-50%) translateY(20px) scale(0.8);
                opacity: 0;
            }
            50% { transform: translateX(-50%) translateY(-10px) scale(1.1); }
            100% {
                transform: translateX(-50%) translateY(0) scale(1);
                opacity: 1;
            }
        }

        /* Progress System */
        .progress-container {
            position: absolute;
            top: 10px;
            right: 10px;
            display: flex;
            gap: 5px;
            z-index: 15;
        }

        .progress-dot {
            width: 12px;
            height: 12px;
            border-radius: 50%;
            background: rgba(255, 255, 255, 0.3);
            transition: var(--transition);
        }

        .progress-dot.active {
            background: #4ecdc4;
            box-shadow: 0 0 15px rgba(78, 205, 196, 0.6);
        }

        /* Sound Controls */
        .sound-control {
            position: absolute;
            top: 10px;
            left: 10px;
            background: var(--glass-bg);
            border: 1px solid var(--glass-border);
            border-radius: 50px;
            padding: 10px 15px;
            color: white;
            cursor: pointer;
            transition: var(--transition);
            backdrop-filter: blur(10px);
            font-size: 0.9rem;
            z-index: 15;
        }

        .sound-control:hover {
            background: rgba(255, 255, 255, 0.25);
            transform: scale(1.05);
        }

        /* Confetti */
        .confetti-piece {
            position: absolute;
            font-size: clamp(16px, 3vw, 28px);
            pointer-events: none;
            animation: confettiAnimation 3s ease forwards;
            z-index: 25;
        }

        @keyframes confettiAnimation {
            0% {
                transform: translate(0, 0) rotate(0deg) scale(1);
                opacity: 1;
            }
            100% {
                transform: translate(var(--x), var(--y)) rotate(var(--rotation)) scale(0.4);
                opacity: 0;
            }
        }

        /* Special Effects */
        .pulse-effect {
            animation: pulseGlow 2s infinite;
        }

        @keyframes pulseGlow {
            0% { 
                transform: scale(1);
                box-shadow: var(--shadow-dark);
            }
            50% { 
                transform: scale(1.05);
                box-shadow: 0 8px 40px rgba(79, 172, 254, 0.4), var(--shadow-light);
            }
            100% { 
                transform: scale(1);
                box-shadow: var(--shadow-dark);
            }
        }

        .shake-effect {
            animation: shake 0.5s ease-in-out;
        }

        @keyframes shake {
            0%, 100% { transform: translateX(0); }
            25% { transform: translateX(-10px); }
            75% { transform: translateX(10px); }
        }

        /* Mobile Specific */
        @media (max-width: 768px) {
            .card {
                margin: 10px;
                padding: clamp(15px, 4vw, 30px);
            }
            
            .button-container {
                flex-direction: column;
                gap: 15px;
                min-height: 120px;
            }
            
            .btn {
                width: 100%;
                max-width: 250px;
            }
            
            .floating-shape {
                font-size: clamp(12px, 4vw, 25px) !important;
            }
            
            .sound-control {
                font-size: 0.8rem;
                padding: 8px 12px;
            }
            
            .progress-container {
                top: 5px;
                right: 5px;
            }
            
            .progress-dot {
                width: 10px;
                height: 10px;
            }
        }

        @media (max-width: 480px) {
            .card {
                border-radius: 15px;
            }
            
            .title {
                margin-bottom: 1.5rem;
            }
            
            .subtitle {
                margin-bottom: 2rem;
            }
            
            .button-container {
                margin-bottom: 1.5rem;
            }
        }
    </style>
</head>
<body>
    <!-- Animated Background -->
    <div class="bg-animation">
        <div class="floating-shape shape-1">💖</div>
        <div class="floating-shape shape-2">✨</div>
        <div class="floating-shape shape-3">🍦</div>
        <div class="floating-shape shape-4">💕</div>
        <div class="floating-shape shape-5">⭐</div>
        <div class="floating-shape shape-6">🌟</div>
        <div class="floating-shape shape-7">💖</div>
        <div class="floating-shape shape-8">✨</div>
    </div>

    <!-- Particles -->
    <div class="particles" id="particles"></div>

    <!-- Sound Control -->
    <div class="sound-control" id="soundToggle">
        🔊 Ses
    </div>

    <!-- Progress System -->
    <div class="progress-container" id="progressContainer">
        <div class="progress-dot"></div>
        <div class="progress-dot"></div>
        <div class="progress-dot"></div>
        <div class="progress-dot"></div>
        <div class="progress-dot"></div>
    </div>

    <!-- Main Container -->
    <div class="main-container">
        <div class="card" id="mainCard">
            <h1 class="title" id="mainTitle">Dondurma yemek ister misin? 🍦💖</h1>
            <p class="subtitle" id="subtitle">Birlikte harika zaman geçirelim!</p>
            
            <div class="button-container" id="buttonContainer">
                <button class="btn btn-yes pulse-effect" id="yesBtn">
                    Evet! 😍
                </button>
                <button class="btn btn-no" id="noBtn">
                    Hayır
                </button>
            </div>
            
            <div class="heart-container">
                <div class="heart" id="heart"></div>
            </div>
            
            <div class="success-message" id="successMessage">
                Seninle her şey çok daha tatlı! 💕✨
            </div>
        </div>
    </div>

    <script>
        class SurpriseApp {
            constructor() {
                // DOM Elements
                this.yesBtn = document.getElementById('yesBtn');
                this.noBtn = document.getElementById('noBtn');
                this.mainCard = document.getElementById('mainCard');
                this.heart = document.getElementById('heart');
                this.successMessage = document.getElementById('successMessage');
                this.mainTitle = document.getElementById('mainTitle');
                this.subtitle = document.getElementById('subtitle');
                this.buttonContainer = document.getElementById('buttonContainer');
                this.soundToggle = document.getElementById('soundToggle');
                this.progressContainer = document.getElementById('progressContainer');
                
                // State
                this.moveAttempts = 0;
                this.soundEnabled = true;
                this.gameCompleted = false;
                
                // Messages for different phases
                this.phrases = {
                    titles: [
                        "Dondurma yemek ister misin? 🍦💖",
                        "Hadi ama, lütfen! 🥺",
                        "Son şans! Ne dersin? 🎯",
                        "Gerçekten mi hayır diyorsun? 😅",
                        "Tamam, bu sefer kesin evet de! 🙏"
                    ],
                    subtitles: [
                        "Birlikte harika zaman geçirelim!",
                        "Çok eğlenceli olacak, söz veriyorum!",
                        "En sevdiğin dondurmadan alacağım!",
                        "Sadece birkaç dakika, lütfen!",
                        "Bu kadar ısrar etmem boşuna değil!"
                    ],
                    yesBtnTexts: [
                        "Evet! 😍",
                        "Tabii ki! 🎉",
                        "Hemen gidelim! 🏃‍♀️",
                        "Çok mutluyum! 💃",
                        "En iyisi bu! 👑"
                    ],
                    noBtnTexts: [
                        "Hayır",
                        "Yine hayır 😏",
                        "Hala hayır 🤨",
                        "Dur yakaladım! 😂",
                        "Kaçamazsın! 😈"
                    ]
                };
                
                this.init();
            }

            init() {
                this.setupEventListeners();
                this.createParticles();
                this.startBackgroundAnimations();
            }

            setupEventListeners() {
                // No button events
                this.noBtn.addEventListener('mouseenter', () => this.handleNoButton());
                this.noBtn.addEventListener('click', (e) => {
                    e.preventDefault();
                    this.handleNoButton();
                });
                this.noBtn.addEventListener('touchstart', (e) => {
                    e.preventDefault();
                    this.handleNoButton();
                });
                
                // Yes button events
                this.yesBtn.addEventListener('click', () => this.handleYesButton());
                this.yesBtn.addEventListener('touchstart', () => this.handleYesButton());
                
                // Sound toggle
                this.soundToggle.addEventListener('click', () => this.toggleSound());
                
                // Mouse movement for dynamic effects
                document.addEventListener('mousemove', (e) => this.handleMouseMove(e));
            }

            handleNoButton() {
                if (this.gameCompleted) return;
                
                this.moveAttempts++;
                this.moveNoButton();
                this.updatePhase();
                this.updateProgress();
                
                // Add shake effect to the card
                this.mainCard.classList.add('shake-effect');
                setTimeout(() => {
                    this.mainCard.classList.remove('shake-effect');
                }, 500);
            }

            moveNoButton() {
                const container = this.buttonContainer.getBoundingClientRect();
                const btn = this.noBtn.getBoundingClientRect();
                const padding = 20;
                
                // Calculate movement area
                const maxX = container.width - btn.width - padding;
                const maxY = container.height - btn.height - padding;
                
                // Generate random position
                const x = Math.random() * Math.max(0, maxX);
                const y = Math.random() * Math.max(0, maxY);
                
                // Apply movement
                this.noBtn.style.position = 'absolute';
                this.noBtn.style.left = x + 'px';
                this.noBtn.style.top = y + 'px';
                
                // Add rotation for fun
                const rotation = Math.random() * 20 - 10;
                this.noBtn.style.transform = `rotate(${rotation}deg)`;
            }

            updatePhase() {
                const phase = Math.min(this.moveAttempts - 1, this.phrases.titles.length - 1);
                
                if (phase >= 0 && phase < this.phrases.titles.length) {
                    this.mainTitle.textContent = this.phrases.titles[phase];
                    this.subtitle.textContent = this.phrases.subtitles[phase];
                    this.yesBtn.textContent = this.phrases.yesBtnTexts[phase];
                    this.noBtn.textContent = this.phrases.noBtnTexts[phase];
                }
                
                // Make yes button more attractive
                if (this.moveAttempts > 2) {
                    this.yesBtn.style.transform = 'scale(1.1)';
                    this.yesBtn.style.background = 'linear-gradient(135deg, #ff6b6b 0%, #4ecdc4 100%)';
                }
                
                if (this.moveAttempts > 4) {
                    this.yesBtn.style.transform = 'scale(1.2)';
                    this.yesBtn.style.animation = 'pulseGlow 1s infinite';
                }
            }

            updateProgress() {
                const dots = this.progressContainer.querySelectorAll('.progress-dot');
                const activeCount = Math.min(this.moveAttempts, dots.length);
                
                dots.forEach((dot, index) => {
                    if (index < activeCount) {
                        dot.classList.add('active');
                    }
                });
            }

            handleYesButton() {
                if (this.gameCompleted) return;
                
                this.gameCompleted = true;
                
                // Hide buttons with animation
                this.yesBtn.style.opacity = '0';
                this.noBtn.style.opacity = '0';
                this.yesBtn.style.transform = 'scale(0)';
                this.noBtn.style.transform = 'scale(0)';
                
                // Show heart animation
                setTimeout(() => {
                    this.heart.classList.add('animate');
                }, 300);
                
                // Show success message
                setTimeout(() => {
                    this.successMessage.classList.add('show');
                }, 800);
                
                // Create confetti
                setTimeout(() => {
                    this.createConfetti();
                }, 1000);
                
                // Update title
                setTimeout(() => {
                    this.mainTitle.textContent = 'Yaşasın! Harika zaman geçireceğiz! 🎉🍦';
                    this.subtitle.textContent = 'Sen gerçekten çok özelsin! 💖';
                }, 1200);
                
                // Reset heart animation
                setTimeout(() => {
                    this.heart.classList.remove('animate');
                }, 4000);
                
                // Show restart option
                setTimeout(() => {
                    this.showRestartOption();
                }, 5000);
            }

            createConfetti() {
                const emojis = ['🎉', '✨', '💖', '🍦', '⭐', '🌟', '💕', '🎊', '🥳', '🎈'];
                
                for (let i = 0; i < 50; i++) {
                    setTimeout(() => {
                        const confetti = document.createElement('div');
                        confetti.className = 'confetti-piece';
                        confetti.textContent = emojis[Math.floor(Math.random() * emojis.length)];
                        
                        // Random starting position around the center
                        const startX = window.innerWidth / 2 + (Math.random() - 0.5) * 200;
                        const startY = window.innerHeight / 2 + (Math.random() - 0.5) * 200;
                        
                        confetti.style.left = startX + 'px';
                        confetti.style.top = startY + 'px';
                        
                        // Random movement
                        const x = (Math.random() - 0.5) * 400;
                        const y = (Math.random() - 0.5) * 400;
                        const rotation = Math.random() * 720;
                        
                        confetti.style.setProperty('--x', x + 'px');
                        confetti.style.setProperty('--y', y + 'px');
                        confetti.style.setProperty('--rotation', rotation + 'deg');
                        
                        document.body.appendChild(confetti);
                        
                        // Remove after animation
                        setTimeout(() => {
                            if (confetti.parentNode) {
                                confetti.parentNode.removeChild(confetti);
                            }
                        }, 3000);
                    }, i * 100);
                }
            }

            showRestartOption() {
                const restartBtn = document.createElement('button');
                restartBtn.className = 'btn btn-yes';
                restartBtn.textContent = 'Tekrar Oyna! 🔄';
                restartBtn.style.position = 'absolute';
                restartBtn.style.bottom = '20px';
                restartBtn.style.left = '50%';
                restartBtn.style.transform = 'translateX(-50%)';
                restartBtn.style.opacity = '0';
                restartBtn.style.animation = 'fadeInUp 1s ease forwards';
                
                restartBtn.addEventListener('click', () => this.restartGame());
                
                this.mainCard.appendChild(restartBtn);
            }

            restartGame() {
                // Reset state
                this.moveAttempts = 0;
                this.gameCompleted = false;
                
                // Reset UI
                this.mainTitle.textContent = this.phrases.titles[0];
                this.subtitle.textContent = this.phrases.subtitles[0];
                this.yesBtn.textContent = this.phrases.yesBtnTexts[0];
                this.noBtn.textContent = this.phrases.noBtnTexts[0];
                
                // Reset button styles
                this.yesBtn.style.opacity = '1';
                this.noBtn.style.opacity = '1';
                this.yesBtn.style.transform = 'scale(1)';
                this.noBtn.style.transform = 'scale(1)';
                this.yesBtn.style.background = 'var(--success)';
                this.yesBtn.style.animation = 'pulseGlow 2s infinite';
                
                // Reset no button position
                this.noBtn.style.position = 'relative';
                this.noBtn.style.left = 'auto';
                this.noBtn.style.top = 'auto';
                
                // Hide success message
                this.successMessage.classList.remove('show');
                
                // Reset progress dots
                const dots = this.progressContainer.querySelectorAll('.progress-dot');
                dots.forEach(dot => dot.classList.remove('active'));
                
                // Remove restart button
                const restartBtn = this.mainCard.querySelector('button[style*="bottom"]');
                if (restartBtn) {
                    restartBtn.remove();
                }
            }

            createParticles() {
                const particlesContainer = document.getElementById('particles');
                
                for (let i = 0; i < 50; i++) {
                    const particle = document.createElement('div');
                    particle.className = 'particle';
                    particle.style.left = Math.random() * 100 + '%';
                    particle.style.animationDelay = Math.random() * 15 + 's';
                    particle.style.animationDuration = (15 + Math.random() * 10) + 's';
                    particlesContainer.appendChild(particle);
                }
            }

            toggleSound() {
                this.soundEnabled = !this.soundEnabled;
                this.soundToggle.textContent = this.soundEnabled ? '🔊 Ses' : '🔇 Ses';
            }

            handleMouseMove(e) {
                // Dynamic background color based on mouse position
                const x = e.clientX / window.innerWidth;
                const y = e.clientY / window.innerHeight;
                
                const hue1 = Math.floor(x * 60 + 340);
                const hue2 = Math.floor(y * 60 + 280);
                const hue3 = Math.floor(x * 60 + 200);
                const hue4 = Math.floor(y * 60 + 140);
                
                document.body.style.background = `
                    linear-gradient(-45deg, 
                        hsl(${hue1}, 70%, 60%), 
                        hsl(${hue2}, 70%, 60%), 
                        hsl(${hue3}, 70%, 60%), 
                        hsl(${hue4}, 70%, 60%)
                    )
                `;
                document.body.style.backgroundSize = '400% 400%';
                document.body.style.animation = 'gradientShift 20s ease infinite';
            }

            startBackgroundAnimations() {
                // Add floating shapes periodically
                setInterval(() => {
                    this.addRandomFloatingShape();
                }, 3000);
                
                // Add particle effects
                setInterval(() => {
                    this.addRandomParticle();
                }, 1000);
            }

            addRandomFloatingShape() {
                const shapes = ['💖', '✨', '🍦', '💕', '⭐', '🌟', '🎈', '🎉', '💫', '🌸'];
                const shape = document.createElement('div');
                shape.className = 'floating-shape';
                shape.textContent = shapes[Math.floor(Math.random() * shapes.length)];
                shape.style.left = Math.random() * 100 + '%';
                shape.style.fontSize = Math.random() * 20 + 15 + 'px';
                shape.style.animationDuration = Math.random() * 10 + 20 + 's';
                
                document.querySelector('.bg-animation').appendChild(shape);
                
                setTimeout(() => {
                    if (shape.parentNode) {
                        shape.parentNode.removeChild(shape);
                    }
                }, 30000);
            }

            addRandomParticle() {
                const particle = document.createElement('div');
                particle.className = 'particle';
                particle.style.left = Math.random() * 100 + '%';
                particle.style.animationDuration = Math.random() * 5 + 10 + 's';
                
                document.getElementById('particles').appendChild(particle);
                
                setTimeout(() => {
                    if (particle.parentNode) {
                        particle.parentNode.removeChild(particle);
                    }
                }, 15000);
            }
        }

        // Initialize the app when DOM is loaded
        document.addEventListener('DOMContentLoaded', () => {
            new SurpriseApp();
        });

        // Add some extra interactivity for touch devices
        document.addEventListener('touchstart', (e) => {
            const touch = e.touches[0];
            const x = touch.clientX / window.innerWidth;
            const y = touch.clientY / window.innerHeight;
            
            // Create touch effect
            const effect = document.createElement('div');
            effect.style.position = 'fixed';
            effect.style.left = touch.clientX + 'px';
            effect.style.top = touch.clientY + 'px';
            effect.style.width = '20px';
            effect.style.height = '20px';
            effect.style.background = 'rgba(255, 255, 255, 0.6)';
            effect.style.borderRadius = '50%';
            effect.style.transform = 'translate(-50%, -50%)';
            effect.style.pointerEvents = 'none';
            effect.style.animation = 'fadeOut 0.5s ease forwards';
            effect.style.zIndex = '1000';
            
            document.body.appendChild(effect);
            
            setTimeout(() => {
                if (effect.parentNode) {
                    effect.parentNode.removeChild(effect);
                }
            }, 500);
        });

        // Add fadeOut animation for touch effect
        const style = document.createElement('style');
        style.textContent = `
            @keyframes fadeOut {
                0% {
                    transform: translate(-50%, -50%) scale(0);
                    opacity: 1;
                }
                100% {
                    transform: translate(-50%, -50%) scale(2);
                    opacity: 0;
                }
            }
        `;
        document.head.appendChild(style);
    </script>
</body>
</html>
