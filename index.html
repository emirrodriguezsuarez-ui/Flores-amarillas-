<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Flores Amarillas</title>
    <style>
        body {
            margin: 0;
            padding: 0;
            background-color: #F8F3EC;
            font-family: 'Times New Roman', Times, serif;
            color: #795548;
            overflow: hidden;
            height: 100vh;
            display: flex;
            flex-direction: column;
            user-select: none;
        }

        /* --- PANTALLA DE INICIO (Botón Girasol) --- */
        #loading-screen {
            position: fixed;
            inset: 0;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            background-color: #F8F3EC;
            z-index: 100;
            transition: opacity 0.8s ease;
        }

        .sunflower-btn {
            width: 150px;
            cursor: pointer;
            transition: transform 0.3s ease;
            filter: drop-shadow(0 5px 15px rgba(0,0,0,0.1));
        }

        .sunflower-btn:hover { transform: scale(1.1); }
        .sunflower-btn:active { transform: scale(0.9); }

        .start-text {
            font-size: 32px;
            margin-top: 20px;
            border-bottom: 2px solid #795548;
            padding-bottom: 5px;
        }

        /* --- DISEÑO PRINCIPAL --- */
        #main-content {
            display: flex;
            flex-direction: column;
            height: 100vh;
            width: 100%;
            visibility: hidden; /* Se activa tras el clic */
            padding: 40px;
            box-sizing: border-box;
        }

        .top-section {
            display: grid;
            grid-template-columns: 1fr 1fr;
            flex: 1;
            align-items: center;
        }

        .text-column {
            padding-right: 20px;
            min-height: 250px;
        }

        #typed-message {
            font-size: 16px;
            line-height: 1.6;
        }

        .tree-column {
            position: relative;
            display: flex;
            justify-content: center;
            align-items: flex-end; /* Crece desde abajo */
            height: 100%;
        }

        /* --- ANIMACIÓN DE CRECIMIENTO DEL ÁRBOL --- */
        #heart-tree {
            max-width: 100%;
            max-height: 70vh;
            /* Efecto de crecimiento hacia arriba */
            clip-path: inset(100% 0 0 0); 
            transform: scale(0.8);
            transition: clip-path 3s ease-out, transform 3s ease-out, opacity 1s ease;
            opacity: 0;
        }

        #heart-tree.grow {
            clip-path: inset(0% 0 0 0);
            transform: scale(1);
            opacity: 1;
        }

        /* --- PARTE INFERIOR --- */
        .bottom-section {
            width: 100%;
            margin-top: 20px;
            opacity: 0;
            transition: opacity 1s ease;
        }

        .separator-line {
            border: none;
            border-top: 2px solid #795548;
            margin-bottom: 15px;
        }

        .counter-area { font-size: 22px; }
        .counter-number { font-weight: bold; font-size: 28px; margin-top: 5px;}

        /* --- PÉTALOS FALLING --- */
        .petal {
            position: absolute;
            width: 20px;
            height: 20px;
            background-size: contain;
            background-repeat: no-repeat;
            pointer-events: none;
            z-index: 10;
        }

        @keyframes drift {
            0% { transform: translateY(0) rotate(0deg) translateX(0); opacity: 1; }
            100% { transform: translateY(100vh) rotate(720deg) translateX(50px); opacity: 0; }
        }
    </style>
</head>
<body>

    <div id="loading-screen">
        <img src="flor.png" alt="Click aquí" class="sunflower-btn" onclick="startExperience()">
        <div class="start-text">Flores Para Amy</div>
    </div>

    <div id="main-content">
        <div class="top-section">
            <div class="text-column">
                <div id="typed-message"></div>
            </div>
            <div class="tree-column">
                <img src="arbol.png" alt="Árbol Corazón" id="heart-tree">
                <div id="falling-flowers-container"></div>
            </div>
        </div>

        <div class="bottom-section" id="bottom-info">
            <hr class="separator-line">
            <div class="counter-area">
                <div style="font-size: 20px;">Mi amor por ti comenzó hace...</div>
                <div id="clock" class="counter-number">000 días 00 horas 00 minutos 00 segundos</div>
            </div>
        </div>
    </div>

    <script>
        const startDateTime = new Date(2025, 8, 18, 10, 0, 0); 
        const messageParts = [
            "Flores amarillas para mi niña:",
            "\n\n",
            "Si pudiera elegir un lugar seguro, sería a tu lado.",
            "\n\n",
            "Cuanto más tiempo estoy contigo más te amo.",
            "\n\n",
            "❤️"
        ];

        function startExperience() {
            // 1. Ocultar inicio
            document.getElementById('loading-screen').style.opacity = '0';
            setTimeout(() => {
                document.getElementById('loading-screen').style.display = 'none';
                const main = document.getElementById('main-content');
                main.style.visibility = 'visible';
                
                // 2. Iniciar crecimiento del árbol
                const tree = document.getElementById('heart-tree');
                tree.classList.add('grow');

                // 3. Aparecer contador y texto después del árbol
                setTimeout(() => {
                    document.getElementById('bottom-info').style.opacity = '1';
                    setInterval(updateCounter, 1000);
                    typeWriter();
                    // Iniciar pétalos cuando el árbol ya se ve bien
                    setInterval(createFallingFlower, 500);
                }, 2500); 

            }, 800);
        }

        function typeWriter() {
            let partIndex = 0;
            let charIndex = 0;
            const target = document.getElementById('typed-message');

            function write() {
                if (partIndex < messageParts.length) {
                    const currentPart = messageParts[partIndex];
                    if (charIndex < currentPart.length) {
                        target.innerHTML += currentPart.charAt(charIndex) === '\n' ? '<br>' : currentPart.charAt(charIndex);
                        charIndex++;
                        setTimeout(write, 40);
                    } else {
                        charIndex = 0;
                        partIndex++;
                        setTimeout(write, 500);
                    }
                }
            }
            write();
        }

        function updateCounter() {
            const now = new Date();
            const diff = now - startDateTime;
            const d = Math.floor(diff / 86400000);
            const h = String(Math.floor((diff % 86400000) / 3600000)).padStart(2, '0');
            const m = String(Math.floor((diff % 3600000) / 60000)).padStart(2, '0');
            const s = String(Math.floor((diff % 60000) / 1000)).padStart(2, '0');
            document.getElementById('clock').innerHTML = `${d} <small>días</small> ${h}:${m}:${s}`;
        }

        function createFallingFlower() {
            const container = document.getElementById('falling-flowers-container');
            const petal = document.createElement('div');
            petal.className = 'petal';
            petal.style.backgroundImage = "url('flor.png')";
            
            const treeRect = document.getElementById('heart-tree').getBoundingClientRect();
            
            // Salen de la zona de la copa (el corazón)
            const randomX = (Math.random() - 0.5) * treeRect.width * 0.8;
            petal.style.left = `calc(50% + ${randomX}px)`;
            petal.style.top = `30%`;

            const duration = Math.random() * 4 + 4;
            petal.style.animation = `drift ${duration}s linear forwards`;

            container.appendChild(petal);
            setTimeout(() => petal.remove(), duration * 1000);
        }
    </script>
</body>
</html>
