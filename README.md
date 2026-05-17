<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy Birthday Khushi | My Special One ✨👑❤️</title>
    <style>
        :root {
            --primary-gradient: linear-gradient(135deg, #ff4d6d 0%, #ff758f 100%);
            --secondary-gradient: linear-gradient(135deg, #4361ee 0%, #7209b7 100%);
            --bg-base: #0b0914;
            --card-glass: rgba(255, 255, 255, 0.04);
            --card-border: rgba(255, 255, 255, 0.08);
            --text-light: #f8f9fa;
            --text-muted: #b5b2c9;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            user-select: none;
            -webkit-font-smoothing: antialiased;
        }

        body {
            background-color: var(--bg-base);
            font-family: -apple-system, BlinkMacSystemFont, "SF Pro Display", "Segoe UI", Roboto, sans-serif;
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            overflow: hidden;
            position: relative;
            perspective: 1200px;
        }

        /* High-Performance Micro-Particle Canvas Background */
        canvas {
            position: absolute;
            top: 0; left: 0; width: 100%; height: 100%;
            z-index: 1;
            pointer-events: none;
        }

        /* 3D Isometric Card Container with Tilt Tracking */
        .card-perspective-wrapper {
            z-index: 10;
            width: 92%;
            max-width: 450px;
            transform-style: preserve-3d;
            transition: transform 0.1s ease-out;
        }

        .premium-glass-card {
            background: var(--card-glass);
            backdrop-filter: blur(25px);
            -webkit-backdrop-filter: blur(25px);
            border-radius: 32px;
            padding: 40px 30px;
            border: 1px solid var(--card-border);
            box-shadow: 0 50px 100px rgba(0, 0, 0, 0.5), 0 0 60px rgba(255, 77, 109, 0.05);
            text-align: center;
            transform: translateZ(0);
        }

        /* Beautiful HD Anime Couple Illustration Asset Component */
        .couple-illustration-container {
            width: 100%;
            height: 220px;
            margin: 0 auto 25px auto;
            position: relative;
            display: flex;
            justify-content: center;
            align-items: center;
            transform-style: preserve-3d;
        }

        .couple-graphic {
            height: 100%;
            width: auto;
            object-fit: contain;
            filter: drop-shadow(0 15px 30px rgba(255, 77, 109, 0.35));
            animation: floatingCouple 3.5s ease-in-out infinite alternate;
            transform: translateZ(30px);
        }

        @keyframes floatingCouple {
            0% { transform: translateY(0) translateZ(30px) scale(1); }
            100% { transform: translateY(-14px) translateZ(50px) scale(1.02); filter: drop-shadow(0 25px 40px rgba(255, 77, 109, 0.5)); }
        }

        /* Elegant Core Typography */
        .main-heading {
            color: var(--text-light);
            font-size: 2.3rem;
            font-weight: 800;
            letter-spacing: -0.5px;
            margin-bottom: 6px;
            background: linear-gradient(180deg, #ffffff 0%, #e0e0e0 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .gradient-subtitle {
            font-size: 1.35rem;
            font-weight: 600;
            margin-bottom: 30px;
            background: var(--primary-gradient);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            letter-spacing: 0.5px;
        }

        /* Dynamic State Text Block */
        .narrative-stream-box {
            color: var(--text-muted);
            font-size: 1.15rem;
            line-height: 1.75;
            font-weight: 400;
            min-height: 110px;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: opacity 0.2s cubic-bezier(0.25, 1, 0.5, 1);
            padding: 0 10px;
        }

        /* Luxury Shairana Framework Layout */
        .luxury-poetry-card {
            background: rgba(255, 255, 255, 0.015);
            border-left: 3px solid #ff4d6d;
            padding: 22px 18px;
            border-radius: 16px;
            margin-bottom: 25px;
            font-style: italic;
            font-size: 1.05rem;
            color: #e2dff0;
            line-height: 1.85;
            letter-spacing: 0.2px;
        }

        .deep-letter-content {
            font-size: 0.98rem;
            color: var(--text-muted);
            line-height: 1.8;
            text-align: justify;
            margin-bottom: 25px;
        }

        /* High-End Clean Interactive Buttons */
        .premium-cta-button {
            background: var(--primary-gradient);
            color: var(--text-light);
            border: none;
            padding: 16px 45px;
            font-size: 1.05rem;
            font-weight: 600;
            border-radius: 50px;
            cursor: pointer;
            box-shadow: 0 10px 30px rgba(255, 77, 109, 0.3);
            transition: all 0.4s cubic-bezier(0.165, 0.84, 0.44, 1);
            outline: none;
            letter-spacing: 0.3px;
        }

        .premium-cta-button:hover {
            transform: translateY(-2px);
            box-shadow: 0 15px 40px rgba(255, 77, 109, 0.5);
        }

        /* Portal Entrance Gateway Design */
        .gate-glyph-trigger {
            width: 75px; height: 75px;
            background: rgba(255, 255, 255, 0.02);
            border: 1px solid rgba(255, 255, 255, 0.08);
            border-radius: 50%;
            display: flex; justify-content: center; align-items: center;
            margin: 0 auto;
            cursor: pointer;
            transition: all 0.3s cubic-bezier(0.25, 1, 0.5, 1);
        }

        .gate-glyph-trigger:hover {
            background: rgba(255, 77, 109, 0.08);
            border-color: #ff4d6d;
            transform: scale(1.05);
        }

        .gate-glyph-trigger svg {
            fill: #ff4d6d;
            width: 30px; height: 30px;
        }

        /* Hardware Accelerated Particle Blast */
        .vector-sparkle {
            position: absolute;
            width: 5px; height: 5px;
            border-radius: 50%;
            pointer-events: none;
            z-index: 1000;
            transition: transform 0.85s cubic-bezier(0.1, 0.8, 0.25, 1), opacity 0.85s linear;
        }
    </style>
</head>
<body>

    <!-- Low-Latency Secure Audio Loop Background -->
    <audio id="coreAudioEngine" loop>
        <source src="https://soundhelix.com" type="audio/mp3">
    </audio>

    <!-- Vector Mathematical Simulation Canvas Area -->
    <canvas id="digitalBackgroundMatrix"></canvas>

    <div class="card-perspective-wrapper" id="dynamicTiltCard">
        <div class="premium-glass-card">
            
            <!-- FIXED: Ultra Aesthetic Crystal-Clear Premium Anime Couple Display -->
            <div class="couple-illustration-container" id="coupleVisualAsset" style="display: none;">
                <img class="couple-graphic" id="activeCoupleImage" src="" alt="Premium Anime Couple Artwork">
            </div>

            <!-- STAGE 1: Entry Gate Layout -->
            <div id="stageEntrance">
                <div style="font-size: 3.5rem; margin-bottom: 25px; filter: drop-shadow(0 10px 25px rgba(255,77,109,0.3));">❤️✨</div>
                <h1 class="main-heading" style="font-size: 1.95rem; margin-bottom: 10px;">Enchanted Portal Initialized</h1>
                <p style="color: var(--text-muted); margin-bottom: 45px; font-size: 0.95rem; line-height: 1.65; padding: 0 15px;">A custom premium dynamic creation compilation is ready for Khushi.</p>
                
                <div class="gate-glyph-trigger" onclick="stepStateEngine()">
                    <svg viewBox="0 0 24 24"><path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-2 14.5v-9l6 4.5-6 4.5z"/></svg>
                </div>
                <p style="color: rgba(255,255,255,0.25); font-size: 0.8rem; margin-top: 25px; letter-spacing: 0.5px;">Tap to unlock the timeline (Audio Active)</p>
            </div>

            <!-- STAGE 2: Interactive Dynamic Progress Router -->
            <div id="stageNarrative" style="display: none;">
                <div class="narrative-stream-box" id="narrativeTextTarget">...</div>
                <button class="premium-cta-button" onclick="stepStateEngine()">Continue ➔</button>
            </div>

            <!-- STAGE 3: Final Main Dashboard Screen -->
            <div id="stageFinale" style="display: none;">
                <h1 class="main-heading">Happy Birthday</h1>
                <div class="gradient-subtitle">To My Favorite Person, Khushi! 🌹</div>
                
                <div class="luxury-poetry-card">
                    "Zindagi me teri dosti ka har lamha khaas hai...✨"<br>
                    "Tu door hokar bhi mere dil ke paas hai...🌹"<br>
                    "Khuda se aur kya maangu teri khushi ke siwa,"<br>
                    "Kyuki tera muskurana hi mere liye sabse haseen ehsaas hai." 💖
                </div>

                <p class="deep-letter-content">
                    Khushi, kehne ko toh tum meri bestie ho, par is dil ke tum sabse zyada kareeb ho. Tumhari ek choti si smile bhi mera poora din ekdum perfect bana deti hai. Dua hai ke tum dunya ki sabse khushnaseeb aur haseen ladki bano, aur tumhaari zindagi ka har ek khwab poora ho. Happy Birthday to you, my special one! 🥂✨
                </p>
                <button class="premium-cta-button" onclick="executeMassiveCelebrationBurst()">Magic Spark! 🎆</button>
            </div>

        </div>
    </div>

    <script>
        // High-Quality Verified Ultra Aesthetic Dynamic Anime & Chibi Public Static Paths
        const timelineScript = [
            { text: "Suno... Apne phone ka volume thoda badhao aur meri baatein dhyan se sunna... ❤️🔊", img: "https://ibb.co" }, // Beautiful Detailed Chibi Couple Wave
            { text: "Aaj dunya ka sabse haseen aur khubsurat din hai, pata hai kyu? 🤔🌟", img: "https://ibb.co" },
            { text: "Kyunki aaj ke din ek bohot hi pyaari, thodi si nakhrebaaz, par dunya ki sabse cute ladki paida hui thi! 🌸✨", img: "https://ibb.co" }, // Aesthetic High-End Anime Hugging Close-up
            { text: "Haan, bilkul sahi samjhi... Main tumhari hi baat kar raha hoon, Khushi! 😘👑", img: "https://ibb.co" },
            { text: "Kehne ko toh tum meri bestie ho, par sach ye hai ke is dil ke tum bohot zyada kareeb ho... ❤️", img: "https://ibb.co" }, // Gorgeous Soft Color Chibi Heart Hold
            { text: "Tumhari ek choti si smile bhi mera poora din ekdum perfect bana deti hai... 😊🌟", img: "https://ibb.co" },
            { text: "Main chahta hoon ke tum dunya ki sabse khushnaseeb aur haseen ladki bano... 🥰🌹", img: "https://ibb.co" }, // Beautiful Modern Anime Rose/Propose Layout
            { text: "Chalo, ab bina der kiye tumhara sabse haseen birthday surprise open karte hain... 👀🥳", img: "https://ibb.co" }
        ];

        let internalStateTracker = -1;
        const matrixCanvas = document.getElementById('digitalBackgroundMatrix');
        const matrixCtx = matrixCanvas.getContext('2d');
        let atmosphericVectorArray = [];

        function autoResizeCanvas() {
            matrixCanvas.width = window.innerWidth;
            matrixCanvas.height = window.innerHeight;
        }
        window.addEventListener('resize', autoResizeCanvas);
        autoResizeCanvas();

        // Vector Flow Setup
        class LinearAtmosphericParticle {
            constructor() { this.reset(); }
            reset() {
                this.x = Math.random() * matrixCanvas.width;
                this.y = Math.random() * matrixCanvas.height + matrixCanvas.height;
                this.radius = Math.random() * 2 + 1;
                this.speedX = (Math.random() - 0.5) * 0.4;
                this.speedY = -(Math.random() * 0.7 + 0.3);
                this.opacity = Math.random() * 0.35 + 0.15;
            }
            update() {
                this.x += this.speedX;
                this.y += this.speedY;
                if (this.y < -10 || this.x < 0 || this.x > matrixCanvas.width) { this.reset(); }
            }
            draw() {
                matrixCtx.fillStyle = `rgba(255, 77, 109, ${this.opacity})`;
                matrixCtx.beginPath();
                matrixCtx.arc(this.x, this.y, this.radius, 0, Math.PI * 2);
                matrixCtx.fill();
            }
        }

        function createVectorMesh() {
            for (let i = 0; i < 70; i++) { atmosphericVectorArray.push(new LinearAtmosphericParticle()); }
        }

        function executeLoopAnimation() {
            matrixCtx.clearRect(0, 0, matrixCanvas.width, matrixCanvas.height);
            for (let i = 0; i < atmosphericVectorArray.length; i++) {
                atmosphericVectorArray[i].update();
                atmosphericVectorArray[i].draw();
            }
            requestAnimationFrame(executeLoopAnimation);
        }

        // Particle System
        function injectVectorSparkle() {
            const originX = window.innerWidth / 2;
            const originY = window.innerHeight / 2.5;
            const colorPalette = ['#ff4d6d', '#ff758f', '#7209b7', '#4cc9f0', '#00f5d4'];

            for (let i = 0; i < 45; i++) {
                const particleNode = document.createElement('div');
                particleNode.classList.add('vector-sparkle');
                particleNode.style.backgroundColor = colorPalette[Math.floor(Math.random() * colorPalette.length)];
                particleNode.style.left = originX + 'px';
                particleNode.style.top = originY + 'px';

                document.body.appendChild(particleNode);

                const movementAngle = Math.random() * Math.PI * 2;
                const dispersionForce = Math.random() * 150 + 50;
                const targetX = Math.cos(movementAngle) * dispersionForce;
                const targetY = Math.sin(movementAngle) * dispersionForce;

                setTimeout(() => {
                    particleNode.style.transform = `translate(${targetX}px, ${targetY}px) scale(0)`;
                    particleNode.style.opacity = '0';
                }, 15);

                setTimeout(() => particleNode.remove(), 850);
            }
        }

        function executeMassiveCelebrationBurst() {
            let sequenceRuns = 0;
            const burstInterval = setInterval(() => {
                injectVectorSparkle();
                sequenceRuns++;
                if (sequenceRuns > 7) clearInterval(burstInterval);
            }, 250);
        }

        // Parallax Card
        const trackingCard = document.getElementById('dynamicTiltCard');
        window.addEventListener('mousemove', (e) => {
            const rotX = (window.innerHeight / 2 - e.pageY) / 25;
            const rotY = (window.innerWidth / 2 - e.pageX) / 25;
            trackingCard.style.transform = `rotateX(${rotX}deg) rotateY(${rotY}deg)`;
        });
        window.addEventListener('mouseleave', () => {
            trackingCard.style.transform = `rotateX(0deg) rotateY(0deg)`;
        });

        // Router Management Logic
        function stepStateEngine() {
            if (internalStateTracker === -1) {
                document.getElementById('coreAudioEngine').play().catch(e => console.log('Audio init trace error bypassed:', e));
                document.getElementById('stageEntrance').style.display = 'none';
                document.getElementById('coupleVisualAsset').style.display = 'flex';
                document.getElementById('stageNarrative').style.display = 'block';
                internalStateTracker = 0;
                synchronizeActiveNode();
                return;
            }

            injectVectorSparkle();
            internalStateTracker++;

            if (internalStateTracker < timelineScript.length) {
                synchronizeActiveNode();
            } else {
                document.getElementById('stageNarrative').style.display = 'none';
                // Grand Finale Ultra Aesthetic Anime Celebration Climax Asset
                document.getElementById('activeCoupleImage').src = "https://ibb.co";
                document.getElementById('stageFinale').style.display = 'block';
                executeMassiveCelebrationBurst();
            }
        }

        function synchronizeActiveNode() {
            const narrativeTextTarget = document.getElementById('narrativeTextTarget');
            const graphicNode = document.getElementById('activeCoupleImage');
            
            narrativeTextTarget.style.opacity = 0;
            setTimeout(() => {
                narrativeTextTarget.innerText = timelineScript[internalStateTracker].text;
                graphicNode.src = timelineScript[internalStateTracker].img; // Soft dynamic updates of high fidelity anime graphics
                narrativeTextTarget.style.opacity = 1;
            }, 150);
        }

        window.onload = () => {
            createVectorMesh();
            executeLoopAnimation();
        };
    </script>
</body>
</html>
