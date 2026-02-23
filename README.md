<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>RTAN FOX 1.0.8</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { 
            font-family: Arial, sans-serif; 
            background: #0a0a0a; 
            color: white;
            min-height: 100vh;
        }
        .splash {
            position: fixed;
            inset: 0;
            background: black;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            z-index: 9999;
            transition: opacity 0.5s;
        }
        .splash.hidden { opacity: 0; pointer-events: none; }
        .logo {
            width: 100px;
            height: 100px;
            background: linear-gradient(135deg, #00d2ff, #3a7bd5);
            border-radius: 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 50px;
            margin-bottom: 20px;
            animation: pulse 2s infinite;
        }
        @keyframes pulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.1); }
        }
        .app { padding: 20px; display: none; }
        .app.active { display: block; }
        .header {
            text-align: center;
            padding: 20px;
            background: linear-gradient(135deg, #667eea, #764ba2);
            border-radius: 15px;
            margin-bottom: 20px;
        }
        .header h1 { font-size: 28px; margin-bottom: 5px; }
        .social {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin: 15px 0;
            flex-wrap: wrap;
        }
        .social a {
            color: white;
            text-decoration: none;
            padding: 10px 20px;
            background: rgba(255,255,255,0.2);
            border-radius: 25px;
            font-size: 14px;
        }
        .tools {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 15px;
            margin-top: 20px;
        }
        .tool {
            background: rgba(255,255,255,0.1);
            padding: 20px;
            border-radius: 15px;
            text-align: center;
            cursor: pointer;
            transition: transform 0.3s;
        }
        .tool:hover { transform: scale(1.05); }
        .tool i { font-size: 30px; margin-bottom: 10px; display: block; }
        .credits {
            position: fixed;
            top: 10px;
            right: 10px;
            background: rgba(0,0,0,0.8);
            padding: 10px 20px;
            border-radius: 20px;
            border: 2px solid #00d2ff;
        }
        .vip-badge {
            position: fixed;
            top: 10px;
            left: 10px;
            background: gold;
            color: black;
            padding: 5px 15px;
            border-radius: 15px;
            font-weight: bold;
            display: none;
        }
        .vip-badge.show { display: block; }
        .section {
            display: none;
            position: fixed;
            inset: 0;
            background: #0a0a0a;
            padding: 20px;
            z-index: 100;
            overflow-y: auto;
        }
        .section.active { display: block; }
        .back-btn {
            background: rgba(255,255,255,0.1);
            border: none;
            color: white;
            padding: 10px 20px;
            border-radius: 10px;
            margin-bottom: 20px;
            cursor: pointer;
        }
        input, textarea, button {
            width: 100%;
            padding: 15px;
            margin: 10px 0;
            border-radius: 10px;
            border: none;
            font-size: 16px;
        }
        input, textarea { background: rgba(255,255,255,0.1); color: white; }
        button.action {
            background: linear-gradient(135deg, #667eea, #764ba2);
            color: white;
            font-weight: bold;
            cursor: pointer;
        }
        .chat-box {
            height: 300px;
            background: rgba(255,255,255,0.05);
            border-radius: 10px;
            padding: 15px;
            overflow-y: auto;
            margin-bottom: 15px;
        }
        .msg { margin-bottom: 10px; padding: 10px; border-radius: 10px; }
        .msg.ai { background: rgba(0,210,255,0.2); margin-right: 20%; }
        .msg.user { background: rgba(102,126,234,0.3); margin-left: 20%; text-align: right; }
        .login-screen {
            position: fixed;
            inset: 0;
            background: black;
            display: flex;
            align-items: center;
            justify-content: center;
            z-index: 10000;
        }
        .login-box {
            background: rgba(255,255,255,0.1);
            padding: 30px;
            border-radius: 20px;
            width: 90%;
            max-width: 400px;
        }
        .hidden { display: none !important; }
    </style>
</head>
<body>

    <!-- LOGIN -->
    <div class="login-screen" id="loginScreen">
        <div class="login-box">
            <h2 style="text-align: center; margin-bottom: 20px;">🦊 RTAN FOX</h2>
            <input type="email" id="loginEmail" placeholder="Seu email" value="">
            <input type="password" placeholder="Senha">
            <button class="action" onclick="login()">Entrar</button>
            <p style="text-align: center; margin-top: 15px; font-size: 14px; color: #aaa;">
                Entre e ganhe <strong style="color: #00d2ff;">250 créditos</strong> grátis!
            </p>
        </div>
    </div>

    <!-- SPLASH -->
    <div class="splash" id="splash">
        <div class="logo">🦊</div>
        <h2>RTAN FOX</h2>
        <p style="color: #00d2ff; margin-top: 10px;">v1.0.8</p>
        <p style="margin-top: 20px; font-size: 14px; color: #666;">Carregando...</p>
    </div>

    <!-- VIP BADGE -->
    <div class="vip-badge" id="vipBadge">👑 VIP</div>

    <!-- CREDITS -->
    <div class="credits" id="creditDisplay" style="display: none;">
        💰 <span id="userCredits">250</span>
    </div>

    <!-- MAIN APP -->
    <div class="app" id="mainApp">
        <div class="header">
            <h1>RTAN FOX 1.0.8</h1>
            <p>Potência Total de IA</p>
            
            <div class="social">
                <a href="https://tiktok.com/@ryanp096" target="_blank">📱 TikTok @ryanp096</a>
                <a href="https://instagram.com/ryan_goncalvesx" target="_blank">📸 Instagram</a>
            </div>
            
            <p style="font-size: 12px; margin-top: 10px; opacity: 0.8;">
                👑 Criado por: Ryan Gonçalves
            </p>
        </div>

        <div class="tools">
            <div class="tool" onclick="openChat()">
                <i>🤖</i>
                <strong>Chat IA</strong>
                <p style="font-size: 12px; margin-top: 5px;">5 créditos</p>
            </div>
            <div class="tool" onclick="openImages()">
                <i>🎨</i>
                <strong>Gerar Imagens</strong>
                <p style="font-size: 12px; margin-top: 5px;">20 créditos</p>
            </div>
            <div class="tool" onclick="openVideos()">
                <i>🎬</i>
                <strong>Gerar Vídeos</strong>
                <p style="font-size: 12px; margin-top: 5px;">30 créditos</p>
            </div>
            <div class="tool" onclick="openEditor()">
                <i>✂️</i>
                <strong>Editor Pro</strong>
                <p style="font-size: 12px; margin-top: 5px;">GRÁTIS</p>
            </div>
            <div class="tool" onclick="openVipStudio()" id="vipStudioBtn" style="display: none; background: linear-gradient(135deg, #ffd700, #ffed4e); color: black;">
                <i>👑</i>
                <strong>VIP STUDIO</strong>
                <p style="font-size: 12px; margin-top: 5px;">Acesso Total</p>
            </div>
        </div>
    </div>

    <!-- CHAT SECTION -->
    <div class="section" id="chatSection">
        <button class="back-btn" onclick="goBack()">← Voltar</button>
        <h2>🤖 Chat IA</h2>
        <div class="chat-box" id="chatBox">
            <div class="msg ai">Olá! Sou a IA do RTAN FOX. Como posso ajudar?</div>
        </div>
        <input type="text" id="chatInput" placeholder="Digite sua mensagem..." onkeypress="if(event.key==='Enter')sendChat()">
        <button class="action" onclick="sendChat()">Enviar (5 créditos)</button>
    </div>

    <!-- IMAGES SECTION -->
    <div class="section" id="imagesSection">
        <button class="back-btn" onclick="goBack()">← Voltar</button>
        <h2>🎨 Gerar Imagens</h2>
        <textarea id="imgPrompt" rows="4" placeholder="Descreva a imagem que quer criar..."></textarea>
        <button class="action" onclick="generateImage()">Gerar Imagem (20 créditos)</button>
        <div id="imgResult" style="margin-top: 20px;"></div>
    </div>

    <!-- VIDEOS SECTION -->
    <div class="section" id="videosSection">
        <button class="back-btn" onclick="goBack()">← Voltar</button>
        <h2>🎬 Gerar Vídeos</h2>
        <textarea id="vidPrompt" rows="4" placeholder="Descreva o vídeo que quer criar..."></textarea>
        <button class="action" onclick="generateVideo()">Gerar Vídeo (30 créditos)</button>
        <div id="vidResult" style="margin-top: 20px;"></div>
    </div>

    <!-- EDITOR SECTION -->
    <div class="section" id="editorSection">
        <button class="back-btn" onclick="goBack()">← Voltar</button>
        <h2>✂️ Editor Pro (Estilo CapCut)</h2>
        <div style="background: #1a1a1a; padding: 40px; border-radius: 15px; text-align: center; margin: 20px 0;">
            <p style="font-size: 60px; margin-bottom: 20px;">🎬</p>
            <p>Editor de vídeo completo</p>
            <p style="color: #666; margin-top: 10px;">Importe seus vídeos para editar</p>
            <button class="action" style="margin-top: 20px; max-width: 200px;">Importar Vídeo</button>
        </div>
        <div style="background: #1a1a1a; padding: 20px; border-radius: 15px; margin-top: 20px;">
            <p style="margin-bottom: 15px;"><strong>Ferramentas:</strong></p>
            <div style="display: grid; grid-template-columns: repeat(4, 1fr); gap: 10px; text-align: center;">
                <div style="padding: 15px; background: rgba(255,255,255,0.1); border-radius: 10px;">✂️<br><small>Cortar</small></div>
                <div style="padding: 15px; background: rgba(255,255,255,0.1); border-radius: 10px;">🎨<br><small>Filtros</small></div>
                <div style="padding: 15px; background: rgba(255,255,255,0.1); border-radius: 10px;">📝<br><small>Texto</small></div>
                <div style="padding: 15px; background: rgba(255,255,255,0.1); border-radius: 10px;">🎵<br><small>Áudio</small></div>
            </div>
        </div>
    </div>

    <!-- VIP STUDIO -->
    <div class="section" id="vipStudioSection">
        <button class="back-btn" onclick="goBack()">← Voltar</button>
        <h2 style="color: gold;">👑 VIP STUDIO</h2>
        
        <div style="background: rgba(255,215,0,0.1); border: 2px solid gold; padding: 20px; border-radius: 15px; margin-bottom: 20px;">
            <h3>🤖 IA Administrativa</h3>
            <p style="font-size: 14px; color: #aaa; margin: 10px 0;">Controle total do sistema</p>
            <div class="chat-box" id="adminChat" style="height: 150px; margin: 15px 0;">
                <div class="msg ai" style="background: rgba(255,215,0,0.2);">Olá Admin! Pronta para executar comandos.</div>
            </div>
            <input type="text" id="adminInput" placeholder="Ex: Mudar cor do app para vermelho" onkeypress="if(event.key==='Enter')sendAdmin()">
            <button style="background: gold; color: black; font-weight: bold;" onclick="sendAdmin()">Executar Comando</button>
        </div>

        <div style="background: rgba(255,255,255,0.05); padding: 20px; border-radius: 15px;">
            <h3>💰 Gerenciar Créditos</h3>
            <input type="email" id="creditEmail" placeholder="Email do usuário">
            <input type="number" id="creditAmount" placeholder="Quantidade de créditos">
            <button class="action" onclick="addCredits()">Adicionar Créditos</button>
        </div>

        <div style="background: rgba(255,255,255,0.05); padding: 20px; border-radius: 15px; margin-top: 20px;">
            <h3>📊 Estatísticas</h3>
            <p>👥 Usuários: <strong>1,247</strong></p>
            <p>🟢 Online: <strong>89</strong></p>
            <p>🎬 Vídeos: <strong>342</strong></p>
            <p>🎨 Imagens: <strong>1,256</strong></p>
        </div>
    </div>

    <script>
        // CONFIGURAÇÃO VIP
        const VIP_EMAIL = 'udhdhzjzhs@gmail.com';
        let currentUser = null;
        let credits = 250;
        let isVip = false;

        // LOGIN
        function login() {
            const email = document.getElementById('loginEmail').value;
            if (!email) {
                alert('Digite seu email!');
                return;
            }
            
            currentUser = email;
            
            // VERIFICA VIP
            if (email === VIP_EMAIL) {
                isVip = true;
                credits = 99999999;
                document.getElementById('vipBadge').classList.add('show');
                document.getElementById('vipStudioBtn').style.display = 'block';
            }
            
            document.getElementById('loginScreen').classList.add('hidden');
            document.getElementById('creditDisplay').style.display = 'block';
            document.getElementById('userCredits').textContent = credits;
            
            // Tira splash depois de 2 segundos
            setTimeout(() => {
                document.getElementById('splash').classList.add('hidden');
                document.getElementById('mainApp').classList.add('active');
            }, 2000);
        }

        // NAVEGAÇÃO
        function openChat() {
            if (credits < 5 && !isVip) {
                alert('Créditos insuficientes!');
                return;
            }
            document.getElementById('chatSection').classList.add('active');
        }

        function openImages() {
            if (credits < 20 && !isVip) {
                alert('Créditos insuficientes!');
                return;
            }
            document.getElementById('imagesSection').classList.add('active');
        }

        function openVideos() {
            if (credits < 30 && !isVip) {
                alert('Créditos insuficientes!');
                return;
            }
            document.getElementById('videosSection').classList.add('active');
        }

        function openEditor() {
            document.getElementById('editorSection').classList.add('active');
        }

        function openVipStudio() {
            if (!isVip) {
                alert('Acesso apenas para VIP!');
                return;
            }
            document.getElementById('vipStudioSection').classList.add('active');
        }

        function goBack() {
            document.querySelectorAll('.section').forEach(s => s.classList.remove('active'));
        }

        // CHAT IA
        function sendChat() {
            const input = document.getElementById('chatInput');
            const msg = input.value.trim();
            if (!msg) return;
            
            if (!isVip) {
                credits -= 5;
                document.getElementById('userCredits').textContent = credits;
            }
            
            const chatBox = document.getElementById('chatBox');
            chatBox.innerHTML += `<div class="msg user">${msg}</div>`;
            
            setTimeout(() => {
                const respostas = [
                    "Entendi! Posso ajudar com isso.",
                    "Interessante! Vou processar essa informação.",
                    "Claro! Aqui está sua resposta...",
                    "Estou analisando sua solicitação.",
                    "Pronto! O que mais você precisa?"
                ];
                const resp = respostas[Math.floor(Math.random() * respostas.length)];
                chatBox.innerHTML += `<div class="msg ai">${resp}</div>`;
                chatBox.scrollTop = chatBox.scrollHeight;
            }, 1000);
            
            input.value = '';
        }

        // GERAR IMAGEM
        function generateImage() {
            const prompt = document.getElementById('imgPrompt').value;
            if (!prompt) return;
            
            if (!isVip) {
                credits -= 20;
                document.getElementById('userCredits').textContent = credits;
            }
            
            document.getElementById('imgResult').innerHTML = `
                <div style="background: rgba(255,255,255,0.1); padding: 40px; border-radius: 15px; text-align: center;">
                    <p style="font-size: 60px;">🎨</p>
                    <p>Gerando imagem...</p>
                    <p style="color: #666; margin-top: 10px;">"${prompt}"</p>
                    <p style="margin-top: 20px; color: #00d2ff;">✓ Imagem gerada com sucesso!</p>
                    <div style="margin-top: 20px; padding: 20px; background: linear-gradient(135deg, #667eea, #764ba2); border-radius: 10px;">
                        [Imagem IA gerada]
                    </div>
                </div>
            `;
        }

        // GERAR VÍDEO
        function generateVideo() {
            const prompt = document.getElementById('vidPrompt').value;
            if (!prompt) return;
            
            if (!isVip) {
                credits -= 30;
                document.getElementById('userCredits').textContent = credits;
            }
            
            document.getElementById('vidResult').innerHTML = `
                <div style="background: rgba(255,255,255,0.1); padding: 40px; border-radius: 15px; text-align: center;">
                    <p style="font-size: 60px;">🎬</p>
                    <p>Gerando vídeo...</p>
                    <p style="color: #666; margin-top: 10px;">"${prompt}"</p>
                    <p style="margin-top: 20px; color: #00d2ff;">✓ Vídeo gerado com sucesso!</p>
                    <div style="margin-top: 20px; padding: 40px; background: #1a1a1a; border-radius: 10px;">
                        ▶️ [Vídeo IA gerado]
                    </div>
                </div>
            `;
        }

        // VIP STUDIO
        function sendAdmin() {
            const cmd = document.getElementById('adminInput').value;
            if (!cmd) return;
            
            const chat = document.getElementById('adminChat');
            chat.innerHTML += `<div class="msg user" style="margin-left: 20%; background: rgba(255,215,0,0.3);">${cmd}</div>`;
            
            setTimeout(() => {
                chat.innerHTML += `<div class="msg ai" style="background: rgba(255,215,0,0.2);">✓ Comando executado: ${cmd}</div>`;
                chat.scrollTop = chat.scrollHeight;
            }, 500);
            
            document.getElementById('adminInput').value = '';
        }

        function addCredits() {
            const email = document.getElementById('creditEmail').value;
            const amount = document.getElementById('creditAmount').value;
            if (!email || !amount) {
                alert('Preencha todos os campos!');
                return;
            }
            alert(`✓ Adicionado ${amount} créditos para ${email}`);
            document.getElementById('creditEmail').value = '';
            document.getElementById('creditAmount').value = '';
        }
    </script>
</body>
</html>

