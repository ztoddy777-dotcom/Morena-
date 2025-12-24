# Morena-
Feliz Natal
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Morena 🍄🎄🎁</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            user-select: none;
        }

        /* Tela de bloqueio até a data */
        #tela-bloqueio {
            position: fixed;
            top: 0;
            left: 0;
            width: 100vw;
            height: 100vh;
            background-color: #1a1a2e;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            z-index: 1000;
            color: #fff;
            text-align: center;
            padding: 20px;
        }

        #tela-bloqueio h2 {
            font-size: 2rem;
            margin-bottom: 1rem;
            color: #f1c40f;
        }

        #tela-bloqueio p {
            font-size: 1.2rem;
            color: #ddd;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #121212;
            min-height: 100vh;
            padding: 20px;
            position: relative;
            overflow: hidden;
            display: flex;
            flex-direction: column;
            align-items: center;
            color: #fff;
            display: none; /* Escondido até a data */
        }

        /* Partículas (corações e gatinhos) */
        .particula {
            position: absolute;
            font-size: 1.5rem;
            animation: cair linear infinite;
            z-index: 1;
        }

        @keyframes cair {
            from { transform: translateY(-50px) rotate(0deg); opacity: 1; }
            to { transform: translateY(110vh) rotate(360deg); opacity: 0; }
        }

        /* Título */
        h1 {
            font-size: 2.8rem;
            margin: 30px 0;
            color: #f1c40f;
            text-shadow: 0 0 15px rgba(241, 196, 15, 0.7);
            text-align: center;
            z-index: 10;
        }

        /* Presente interativo */
        .presente {
            width: 180px;
            height: 180px;
            position: relative;
            margin: 40px 0;
            cursor: pointer;
            z-index: 10;
            transition: transform 0.2s;
        }

        .presente:hover {
            transform: scale(1.05);
        }

        .presente-caixa {
            width: 100%;
            height: 100%;
            background-color: #e74c3c;
            border-radius: 10px;
            box-shadow: 0 0 20px rgba(231, 76, 60, 0.5);
            position: relative;
        }

        .presente-fita-h {
            position: absolute;
            top: 45%;
            left: 0;
            width: 100%;
            height: 10%;
            background-color: #f1c40f;
        }

        .presente-fita-v {
            position: absolute;
            top: 0;
            left: 45%;
            width: 10%;
            height: 100%;
            background-color: #f1c40f;
        }

        .presente-laço {
            position: absolute;
            top: -15px;
            left: 50%;
            transform: translateX(-50%);
            width: 40px;
            height: 40px;
            background-color: #f1c40f;
            border-radius: 50%;
            box-shadow: 0 0 15px rgba(241, 196, 15, 0.7);
        }

        #contador-cliques {
            margin-top: 10px;
            font-size: 1.1rem;
            color: #ddd;
            z-index: 10;
        }

        /* Área da mensagem (escondida inicialmente) */
        #area-mensagem {
            max-width: 800px;
            width: 100%;
            background-color: #1e1e1e;
            border-radius: 16px;
            padding: 30px;
            margin: 20px 0;
            box-shadow: 0 0 25px rgba(255, 255, 255, 0.1);
            display: none;
            z-index: 10;
        }

        .mensagem {
            font-size: 1.15rem;
            line-height: 1.8;
            color: #eee;
            margin-bottom: 30px;
            text-align: justify;
        }

        .mensagem span {
            color: #f1c40f;
            font-weight: bold;
        }

        /* Slider de fotos */
        .slider {
            position: relative;
            max-width: 600px;
            width: 100%;
            height: 300px;
            margin: 0 auto;
            overflow: hidden;
            border-radius: 12px;
            border: 3px solid #f1c40f;
        }

        .slider-container {
            display: flex;
            transition: transform 0.5s ease;
            height: 100%;
        }

        .slider-foto {
            min-width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .slider-btn {
            position: absolute;
            top: 50%;
            transform: translateY(-50%);
            background-color: rgba(0, 0, 0, 0.7);
            color: #fff;
            border: none;
            padding: 10px 15px;
            font-size: 1.5rem;
            cursor: pointer;
            z-index: 20;
            transition: background-color 0.3s;
        }

        .slider-btn:hover {
            background-color: rgba(241, 196, 15, 0.8);
        }

        .btn-anterior {
            left: 10px;
        }

        .btn-proximo {
            right: 10px;
        }

        .slider-indicadores {
            position: absolute;
            bottom: 10px;
            left: 50%;
            transform: translateX(-50%);
            display: flex;
            gap: 8px;
        }

        .indicador {
            width: 12px;
            height: 12px;
            background-color: #ddd;
            border-radius: 50%;
            cursor: pointer;
            transition: background-color 0.3s;
        }

        .indicador.ativo {
            background-color: #f1c40f;
        }

        /* Responsivo */
        @media (max-width: 600px) {
            h1 {
                font-size: 2.2rem;
            }

            .presente {
                width: 140px;
                height: 140px;
            }

            #area-mensagem {
                padding: 20px;
            }

            .mensagem {
                font-size: 1rem;
            }

            .slider {
                height: 200px;
            }
        }
    </style>
</head>
<body>
    <!-- Tela de bloqueio até 25/12/2025 00:00 -->
    <div id="tela-bloqueio">
        <h2>Ainda não é hora, morena 🍄</h2>
        <p>Este presente estará disponível apenas às 00:00h do dia 25 de dezembro de 2025. Aguarde um pouco mais! 🎄</p>
    </div>

    <!-- Título -->
    <h1>Morena 🍄🎄🎁</h1>

    <!-- Presente interativo -->
    <div class="presente" id="presente">
        <div class="presente-caixa">
            <div class="presente-fita-h"></div>
            <div class="presente-fita-v"></div>
            <div class="presente-laço"></div>
        </div>
    </div>
    <p id="contador-cliques">Clique no presente <span id="cliques">0</span>/5 vezes para abrir!</p>

    <!-- Área da mensagem e slider -->
    <div id="area-mensagem">
        <div class="mensagem">
            Bom Dia 🍄🌤<br><br>

            Feliz Natal Morena 🍄🎄🎁 vim por meio desta mensagem demonstrando todo o meu carinho por você desejando lhe um Feliz Natal ❤️🎁 espero que seu dia seja repleto de bênçãos e realizações, que seu dia seje tão esplêndido quanto você, peço desculpas se alguma atitude minha te incomodou.. mas você é uma amiga tão especial para mim, em tão pouco tempo você se tornou alguém tão única em meu coração. Você tem me ajudado bastante, suas lições e seus pensamentos fora dos padrões me motivam e me iluminam, sou grato por cada momento e cada minuto ao teu lado, gostaria de carregar sua amizade para 2026 também, e não somente para 2026.. para sempre 🎄🍄❤️ sei que simples palavras não serão o suficiente, vou melhorar para ser um bom amigo para você também assim como você é por mim 🎁🌹<br><br>

            de seu "amigo" <span>zToddy</span>
        </div>

        <!-- Slider de fotos -->
        <div class="slider">
            <div class="slider-container" id="slider-container">
                <!-- Substitua os links pelas URLs das SUAS fotos -->
                <img src="https://picsum.photos/600/300?random=10" alt="Foto 1" class="slider-foto">
                <img src="https://picsum.photos/600/300?random=11" alt="Foto 2" class="slider-foto">
                <img src="https://picsum.photos/600/300?random=12" alt="Foto 3" class="slider-foto">
            </div>
            <button class="slider-btn btn-anterior" id="btn-anterior">&#10094;</button>
            <button class="slider-btn btn-proximo" id="btn-proximo">&#10095;</button>
            <div class="slider-indicadores" id="slider-indicadores">
                <div class="indicador ativo"></div>
                <div class="indicador"></div>
                <div class="indicador"></div>
            </div>
        </div>
    </div>

    <script>
        // Configuração da data de liberação: 25/12/2025 00:00:00
        const DATA_LIBERACAO = new Date(2025, 11, 25, 0, 0, 0); // Mês é 0-indexado (11 = dezembro)

        // Verificar data e liberar site
        function verificarData() {
            const dataAtual = new Date();
            if (dataAtual >= DATA_LIBERACAO) {
                document.getElementById('tela-bloqueio').style.display = 'none';
                document.body.style.display = 'flex';
                iniciarParticulas();
            } else {
                // Atualizar a cada segundo
                setTimeout(verificarData, 1000);
            }
        }

        // Gerar partículas (corações e gatinhos)
        function iniciarParticulas() {
            const elementos = ['❤️', '🍄', '🎄', '😺', '💖'];
            const quantidade = 30;

            function criarParticula() {
                const particula = document.createElement('div');
                particula.classList.add('particula');
                particula.textContent = elementos[Math.floor(Math.random() * elementos.length)];
                particula.style.left = `${Math.random() * 100}vw`;
                particula.style.animationDuration = `${5 + Math.random() * 10}s`;
                particula.style.fontSize = `${1 + Math.random() * 1.5}rem`;
                particula.style.color = Math.random() > 0.5 ? '#f1c40f' : '#e74c3c';
                
                document.body.appendChild(particula);

                // Remover após animação
                setTimeout(() => {
                    particula.remove();
                }, parseInt(particula.style.animationDuration) * 1000);
            }

            // Criar novas partículas continuamente
            setInterval(criarParticula, 500);
            for (let i = 0; i < quantidade; i++) criarParticula();
        }

        // Interatividade do presente (5 cliques para abrir)
        let contadorCliques = 0;
        const presente = document.getElementById('presente');
        const cliquesElemento = document.getElementById('cliques');
        const areaMensagem = document.getElementById('area-mensagem');

        presente.addEventListener('click', () => {
            contadorCliques++;
            cliquesElemento.textContent = contadorCliques;

            // Tremor no presente ao clicar
            presente.style.transform = 'scale(0.95)';
            setTimeout(() => {
                presente.style.transform = 'scale(1.05)';
                setTimeout(() => {
                    presente.style.transform = 'scale(1)';
                }, 100);
            }, 100);

            // Abrir mensagem após 5 cliques
            if (contadorCliques >= 5) {
                areaMensagem.style.display = 'block';
                // Animação de entrada
                areaMensagem.style.opacity = '0';
                areaMensagem.style.transform = 'translateY(20px)';
                setTimeout(() => {
                    areaMensagem.style.transition = 'opacity 0.5s, transform 0.5s';
                    areaMensagem.style.opacity = '1';
                    areaMensagem.style.transform = 'translateY(0)';
                }, 10);
                document.getElementById('contador-cliques').textContent = 'Presente aberto! 🎉';
            }
        });

        // Slider de fotos
        let slideAtual = 0;
        const sliderContainer = document.getElementById('slider-container');
        const fotos = document.querySelectorAll('.slider-foto');
        const btnAnterior = document.getElementById('btn-anterior');
        const btnProximo = document.getElementById('btn-proximo');
        const indicadores = document.querySelectorAll('.indicador');

        function atualizarSlider() {
            sliderContainer.style.transform = `translateX(-${slideAtual * 100}%)`;
            // Atualizar indicadores
            indicadores.forEach((ind, idx) => {
                ind.classList.toggle('ativo', idx === slideAtual);
            });
        }

        btnProximo.addEventListener('click', () => {
            slideAtual = (slideAtual + 1) % fotos.length;
            atualizarSlider();
        });

        btnAnterior.addEventListener('click', () => {
            slideAtual = (slideAtual - 1 + fotos.length) % fotos.length;
            atualizarSlider();
        });

        // Clique nos indicadores
        indicadores.forEach((ind, idx) => {
            ind.addEventListener('click', () => {
                slideAtual = idx;
                atualizarSlider();
            });
        });

        // Iniciar verificação de data
        verificarData();
    </script>
</body>
</html
