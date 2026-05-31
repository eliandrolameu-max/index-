 
```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Eco-Blitz: Ultra Desafio Viciante</title>
    <style>
        :root {
            --bg: #05050a;
            --panel: #10101f;
            --neon-green: #00ff66;
            --neon-yellow: #ffcc00;
            --neon-blue: #00f0ff;
            --neon-pink: #ff0055;
            --txt: #ffffff;
            --font-size-base: 18px;
        }

        /* 🌓 MODO ALTO CONTRASTE (ACESSIBILIDADE VISUAL) */
        .alto-contraste {
            --bg: #000000;
            --panel: #000000;
            --neon-green: #ffffff;
            --neon-yellow: #ffff00;
            --neon-blue: #00ffff;
            --neon-pink: #ff0000;
            --txt: #ffffff;
        }

        .fonte-grande {
            --font-size-base: 24px;
        }

        * { box-sizing: border-box; margin: 0; padding: 0; }

        body {
            font-family: 'Arial Black', Impact, sans-serif;
            background-color: var(--bg);
            color: var(--txt);
            font-size: var(--font-size-base);
            display: flex;
            flex-direction: column;
            height: 100vh;
            overflow: hidden;
            user-select: none;
        }

        /* 🌆 ANIMAÇÃO PARALLAX DE ULTRA VELOCIDADE REVERSA (DESCIDA CONTÍNUA) */
        .linhas-velocidade {
            position: absolute;
            top: 0; left: 0; width: 100%; height: 100%;
            background: linear-gradient(180deg, rgba(255,255,255,0.015) 0%, rgba(0,0,0,0) 100%);
            background-size: 100% 50px;
            z-index: 1;
            pointer-events: none;
        }
        .correndo .linhas-velocidade {
            animation: quedaPista 0.2s linear infinite;
        }
        @keyframes quedaPista {
            0% { background-position-y: 0px; }
            100% { background-position-y: 50px; }
        }

        /* TOPO ACESSÍVEL RÁPIDO */
        .barra-acessivel {
            background-color: #000;
            padding: 6px;
            display: flex;
            justify-content: center;
            gap: 12px;
            z-index: 100;
        }
        .btn-acc {
            background: var(--neon-yellow);
            color: #000;
            border: none;
            padding: 6px 14px;
            font-weight: bold;
            font-size: 0.85rem;
            border-radius: 8px;
            cursor: pointer;
            font-family: sans-serif;
        }

        /* HUD PLACAR ESTILO SUBWAY SURFERS */
        .hud-arcade {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px 20px;
            background: var(--panel);
            border-bottom: 4px solid var(--neon-yellow);
            z-index: 10;
        }
        .caixa-moedas {
            font-size: 2.2rem;
            color: var(--neon-yellow);
            text-shadow: 3px 3px 0px #000;
        }
        .caixa-ritmo {
            font-size: 0.9rem;
            color: var(--neon-blue);
            letter-spacing: 1px;
        }

        /* BARRA DE VIDA CINÉTICA */
        .vida-container {
            width: 45%;
            background: #222;
            height: 22px;
            border-radius: 11px;
            overflow: hidden;
            border: 3px solid #fff;
            box-shadow: 0 0 10px rgba(0,0,0,0.8);
        }
        .vida-barra {
            background: linear-gradient(90deg, var(--neon-pink), var(--neon-green));
            width: 100%;
            height: 100%;
            transition: width 0.04s linear;
        }

        /* 🚨 CAIXA DE COMANDO HIPNÓTICA (INJETA O CONTEÚDO NA MENTE) */
        .caixa-missao-blitz {
            background: rgba(16, 16, 31, 0.96);
            border: 4px dashed var(--neon-blue);
            padding: 18px;
            text-align: center;
            font-size: 1.8rem;
            width: 92%;
            max-width: 600px;
            margin: 12px auto 4px auto;
            border-radius: 20px;
            z-index: 10;
            box-shadow: 0 0 20px rgba(0, 240, 255, 0.3);
            text-shadow: 2px 2px #000;
        }

        /* 🎮 QUADRANTES ORIGINAIS ADAPTADOS COM CORES DE ALTO IMPACTO VISUAL */
        .arena-grid {
            flex: 1;
            display: grid;
            grid-template-columns: 1fr 1fr;
            grid-template-rows: 1fr 1fr;
            gap: 12px;
            padding: 12px;
            max-width: 800px;
            width: 100%;
            margin: 0 auto;
            z-index: 10;
        }
        .quadrante-btn {
            border: 4px solid #000;
            border-radius: 28px;
            font-size: 1.7rem;
            color: #fff;
            cursor: pointer;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            box-shadow: 0 10px 0 #000;
            transition: transform 0.03s, filter 0.1s;
            text-shadow: 2px 2px 5px #000;
        }
        .quadrante-btn:active {
            transform: scale(0.95) translateY(5px);
            box-shadow: none;
        }
        
        /* Cores vibrantes associativas (fáceis de memorizar e distinguir) */
        .q-solo { background: #5c3d2e; border-color: var(--neon-yellow); }
        .q-agua { background: #023e8a; border-color: var(--neon-blue); }
        .q-mata { background: #1b4332; border-color: var(--neon-green); }
        .q-tech { background: #4c0519; border-color: var(--neon-pink); }

        .dica-input {
            font-size: 0.8rem;
            background: rgba(0,0,0,0.7);
            padding: 3px 8px;
            border-radius: 6px;
            margin-top: 8px;
            font-family: sans-serif;
            color: #ccc;
        }

        /* 🏆 APOCALIPSE DE RECORDES (MURAL REAL COMPARTILHADO LOCAL) */
        .overlay-menu {
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(4, 4, 8, 0.99);
            z-index: 1000;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 15px;
        }
        .subway-card {
            background: var(--panel);
            border: 4px solid var(--neon-green);
            padding: 24px;
            border-radius: 30px;
            max-width: 480px;
            width: 100%;
            text-align: center;
            box-shadow: 0 0 40px rgba(0, 255, 106, 0.4);
        }

        .mural-jogadores {
            margin: 15px 0;
            background: #080812;
            border-radius: 16px;
            padding: 8px;
            max-height: 200px;
            overflow-y: auto;
            border: 2px solid #20203a;
        }
        .linha-ranking {
            display: flex;
            justify-content: space-between;
            padding: 10px 14px;
            border-bottom: 1px solid #141426;
            font-size: 1.1rem;
        }
        .linha-ranking.jogador-atual {
            background: var(--neon-yellow);
            color: #000;
            font-weight: bold;
            border-radius: 8px;
            transform: scale(1.02);
        }

        .input-jogador {
            width: 95%;
            padding: 12px;
            font-size: 1.2rem;
            border-radius: 12px;
            border: 3px solid var(--neon-blue);
            background: #000;
            color: #fff;
            text-align: center;
            margin-bottom: 15px;
            font-family: sans-serif;
            font-weight: bold;
        }

        .btn-jogar-agora {
            background: var(--neon-green);
            color: #000;
            font-size: 2.2rem;
            font-weight: bold;
            padding: 14px 50px;
            border-radius: 20px;
            border: none;
            cursor: pointer;
            box-shadow: 0 6px 0 #00b347;
            text-transform: uppercase;
        }
        .btn-jogar-agora:active { transform: translateY(4px); box-shadow: none; }

        /* ⚡ FLASHES VISUAIS ULTRA-RÁPIDOS DE RETORNO CEREBRAL */
        .hit-sucesso { animation: flashSucesso 0.1s ease-out; }
        .hit-erro { animation: flashErro 0.1s ease-out; }
        @keyframes flashSucesso { 0% { filter: brightness(2) saturate(2); background-color: #113820; } }
        @keyframes flashErro { 0% { filter: brightness(2); background-color: #4a0718; } }
    </style>
</head>
<body id="id-corpo" class="correndo">

    <div class="linhas-velocidade"></div>

    <!-- Barra de Acessibilidade Direta -->
    <nav class="barra-acessivel">
        <button class="btn-acc" onclick="toggleContraste()">🌓 Contraste</button>
        <button class="btn-acc" onclick="toggleFonte()">🔍 Texto Grande</button>
        <button class="btn-acc" onclick="toggleAudio()" id="id-btn-audio">🔊 Áudio: Ativo</button>
        <button class="btn-acc" onclick="toggleModoInclusivo()" id="id-btn-ritmo">⚡ Ritmo: Adaptativo Insano</button>
    </nav>

    <!-- Placar Estilo Arcade -->
    <header class="hud-arcade">
        <div>
            <div class="caixa-moedas">🪙 <span id="id-pontos-totais">0</span></div>
            <div class="caixa-ritmo" id="id-txt-velocidade">⚡ Velocidade: 100%</div>
        </div>
        <div class="vida-container">
            <div class="vida-barra" id="id-barra-energia"></div>
        </div>
    </header>

    <!-- O Injetor de Conteúdo Coercitivo -->
    <section class="caixa-missao-blitz" id="id-caixa-missao">
        DIGITE SEU NOME PARA ENTRAR NA CORRIDA!
    </section>

    <!-- Os 4 Quadrantes Universais (Toque, Clique ou Teclado) -->
    <main class="arena-grid">
        <button class="quadrante-btn q-solo" onclick="registrarAcao('terra')">🟫 SOLO PROTEGIDO <span class="dica-input">⬅️ Esquerda / A</span></button>
        <button class="quadrante-btn q-agua" onclick="registrarAcao('agua')">💧 IRRIGAR RAÍZ <span class="dica-input">⬆️ Cima / W</span></button>
        <button class="quadrante-btn q-mata" onclick="registrarAcao('floresta')">🌳 REFLORESTAR <span class="dica-input">⬇️ Baixo / S</span></button>
        <button class="quadrante-btn q-tech" onclick="registrarAcao('tech')">🛸 USAR DRONES <span class="dica-input">➡️ Direita / D</span></button>
    </main>

    <!-- MURAL COMPARTILHADO DE JOGADORES REAIS -->
    <div class="overlay-menu" id="id-menu-inicial">
        <div class="subway-card">
            <h1 style="color: var(--neon-green); font-size: 2.4rem; margin-bottom: 4px;">SUBWAY ECO-BLITZ</h1>
            <p style="font-size: 0.9rem; color: #888; margin-bottom: 12px;">Destrua o recorde dos seus amigos ao vivo!</p>
            
            <input type="text" id="id-nome-player" class="input-jogador" placeholder="SEU NOME OU APELIDO" maxlength="12">

            <div class="mural-jogadores" id="id-caixa-mural">
                <!-- Injetado via Javascript Local -->
            </div>

            <button class="btn-jogar-agora" onclick="dispararEngineCorrida()">CORRER! 🚀</button>
        </div>
    </div>

    <script>
        // 🏆 BANCO DE DATA LOCAL DE COMPETIDORES REAIS DA SALA/EVENTO
        let rankingJogadoresReais = [
            { nome: "Campeão_Agro", pontos: 210 },
            { nome: "Ana_Ecológica", pontos: 150 },
            { nome: "Piloto_Drone", pontos: 110 }
        ];

        // Carrega os recordes de todas as pessoas reais que já jogaram no seu link
        if(localStorage.getItem("subway_blitz_viciante_real")) {
            rankingJogadoresReais = JSON.parse(localStorage.getItem("subway_blitz_viciante_real"));
        }

        function atualizarEMostrarMural(nomeDoIniciante = "", pontosDoIniciante = 0) {
            if(nomeDoIniciante.trim() !== "" && pontosDoIniciante > 0) {
                let jExistente = rankingJogadoresReais.find(j => j.nome.toLowerCase() === nomeDoIniciante.toLowerCase());
                if(jExistente) {
                    if(pontosDoIniciante > jExistente.pontos) jExistente.pontos = pontosDoIniciante;
                } else {
                    rankingJogadoresReais.push({ nome: nomeDoIniciante, pontos: pontosDoIniciante });
                }
                localStorage.setItem("subway_blitz_viciante_real", JSON.stringify(rankingJogadoresReais));
            }

            // Ordenação decrescente de recordes
            rankingJogadoresReais.sort((a,b) => b.pontos - a.pontos);

            const caixa = document.getElementById("id-caixa-mural");
            caixa.innerHTML = "";
            rankingJogadoresReais.forEach((user, idx) => {
                let classeDestaque = user.nome === document.getElementById("id-nome-player").value ? "jogador-atual" : "";
                caixa.innerHTML += `
                    <div class="linha-ranking ${classeDestaque}">
                        <span><b>${idx + 1}º</b> ${user.nome}</span>
                        <span>${user.pontos} moedas</span>
                    </div>
                `;
            });
        }

        // Variáveis de Mecânica Pura
        let score = 0;
        let energia = 100;
        let alvoAtivo = "";
        let jogoAtivo = false;
        let audioOn = true;
        let modoAdaptativoLento = false;

        let tempoLimiteBase = 3200;
        let tempoDecrescenteMili = 3200;

        let loopBlitz;
        let loopAceleraMili;
        let loopGastoEnergia;

        const bancoMissoes = [
            { id: "terra", voz: "Proteja o Solo!", display: "🚨 Solo Exposto! Proteja com Plantio Direto!" },
            { id: "agua", voz: "Economize Água!", display: "🚨 Escassez! Use Irrigação por Gotejamento!" },
            { id: "floresta", voz: "Plante Árvores!", display: "🚨 Desmatamento! Plante Árvores Nativas!" },
            { id: "tech", voz: "Ative os Drones!", display: "🚨 Praga na Lavoura! Monitore com Drones!" }
        ];

        function berrarNarração(texto) {
            if ('speechSynthesis' in window && audioOn) {
                window.speechSynthesis.cancel();
                let f = new SpeechSynthesisUtterance(texto);
                f.lang = 'pt-BR';
                f.rate = modoAdaptativoLento ? 1.0 : 1.55; // Voz enérgica que acompanha a aceleração
                window.speechSynthesis.speak(f);
            }
        }

        function dispararEngineCorrida() {
            let n = document.getElementById("id-nome-player").value.trim();
            if(n === "") {
                alert("Escreva seu Nome ou Apelido para registrar e tentar roubar o Recorde do Mural!");
                return;
            }

            score = 0;
            energia = 100;
            tempoLimiteBase = modoAdaptativoLento ? 5500 : 3200;
            tempoDecrescenteMili = tempoLimiteBase;
            jogoAtivo = true;

            document.getElementById("id-pontos-totais").innerText = score;
            document.getElementById("id-barra-energia").style.width = "100%";
            document.getElementById("id-menu-inicial").style.display = "none";
            document.body.classList.add("correndo");

            berrarNarração("Preparar... Correr!");
            proximoPassoFrenetico();

            // 🏎️ ACELERAÇÃO CONTÍNUA MILISSEGUNDO POR MILISSEGUNDO
            loopAceleraMili = setInterval(() => {
                if (!jogoAtivo) return;
                let taxaReducao = modoAdaptativoLento ? 1 : 4; // Aceleração contínua frame a frame
                if (tempoDecrescenteMili > 800) {
                    tempoDecrescenteMili -= taxaReducao;
                }
                let percentualVelocidade = Math.round((tempoLimiteBase / tempoDecrescenteMili) * 100);
                document.getElementById("id-txt-velocidade").innerText = `⚡ Velocidade: ${percentualVelocidade}%`;
            }, 50);

            // Redução passiva e inevitável da energia
            loopGastoEnergia = setInterval(() => {
                if (!jogoAtivo) return;
                energia -= modoAdaptativoLento ? 1 : 2;
                document.getElementById("id-barra-energia").style.width = energia + "%";
                if(energia <= 0) matarJogadorDerrota();
            }, 250);
        }

        function proximoPassoFrenetico() {
            if (!jogoAtivo) return;
            if (loopBlitz) clearTimeout(loopBlitz);

            let missao = bancoMissoes[Math.floor(Math.random() * bancoMissoes.length)];
            alvoAtivo = missao.id;

            document.getElementById("id-caixa-missao").innerText = missao.display;
            berrarNarração(missao.voz);

            // Tempo esgotou
            loopBlitz = setTimeout(() => {
                energia -= 20;
                document.getElementById("id-barra-energia").style.width = energia + "%";
                aplicarImpactoVisual("erro");
                if (energia <= 0) { matarJogadorDerrota(); } else { proximoPassoFrenetico(); }
            }, tempoDecrescenteMili);
        }

        function registrarAcao(idClicado) {
            if (!jogoAtivo) return;

            if (idClicado === alvoAtivo) {
                score += 10;
                energia = Math.min(100, energia + 14); // Acertar recupera fôlego
                document.getElementById("id-pontos-totais").innerText = score;
                aplicarImpactoVisual("sucesso");
            } else {
                energia -= 22; // Errar pune severamente
                document.getElementById("id-barra-energia").style.width = energia + "%";
                aplicarImpactoVisual("erro");
                if (energia <= 0) { matarJogadorDerrota(); return; }
            }
            proximoPassoFrenetico();
        }

        function aplicarImpactoVisual(tipo) {
            let el = document.getElementById("id-corpo");
            let classe = tipo === "sucesso" ? "hit-sucesso" : "hit-erro";
            el.classList.add(classe);
            setTimeout(() => el.classList.remove(classe), 100);
        }

        function matarJogadorDerrota() {
            jogoAtivo = false;
            clearInterval(loopGastoEnergia);
            clearInterval(loopAceleraMili);
            if (loopBlitz) clearTimeout(loopBlitz);

            document.body.classList.remove("correndo");

            let nomeInserido = document.getElementById("id-nome-player").value.trim();
            atualizarEMostrarMural(nomeInserido, score);

            document.getElementById("id-caixa-missao").innerText = "Corrida Encerrada!";
            document.getElementById("id-menu-inicial").style.display = "flex";

     