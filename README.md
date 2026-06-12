<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Flashcard: Sustentar é Preciso</title>
    <style>
        /* Configurações Globais */
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background-color: #f0f7f4;
            color: #2d4a22;
        }

        /* Container do Flashcard */
        .flashcard-container {
            width: 350px;
            height: 450px;
            perspective: 1000px; /* Cria o efeito de profundidade 3D */
            cursor: pointer;
        }

        /* O Card em si (que vai girar) */
        .flashcard {
            width: 100%;
            height: 100%;
            position: relative;
            transform-style: preserve-3d;
            transition: transform 0.6s cubic-bezier(0.4, 0, 0.2, 1);
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
            border-radius: 20px;
        }

        /* Efeito de Giro ao passar o mouse ou focar */
        .flashcard-container:hover .flashcard,
        .flashcard-container:focus .flashcard {
            transform: rotateY(180deg);
        }

        /* Estilo comum para as duas faces */
        .face {
            position: absolute;
            width: 100%;
            height: 100%;
            backface-visibility: hidden; /* Esconde a face inversa */
            border-radius: 20px;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            padding: 30px;
            text-align: center;
        }

        /* Face da Frente (Pergunta/Conceito) */
        .front {
            background: linear-gradient(135deg, #a3b899, #4d7c0f);
            color: #ffffff;
        }

        .front h2 {
            font-size: 1.8rem;
            margin-bottom: 15px;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .front p {
            font-size: 1.1rem;
            opacity: 0.9;
        }

        .hint {
            margin-top: 40px;
            font-size: 0.85rem;
            background-color: rgba(255, 255, 255, 0.2);
            padding: 8px 15px;
            border-radius: 20px;
            animation: pulse 2s infinite;
        }

        /* Face de Trás (Resposta/Explicação) */
        .back {
            background-color: #ffffff;
            color: #1e293b;
            transform: rotateY(180deg); /* Já começa invertida */
            border: 3px solid #4d7c0f;
        }

        .back h3 {
            color: #4d7c0f;
            font-size: 1.5rem;
            margin-bottom: 20px;
        }

        .back ul {
            text-align: left;
            list-style-type: none;
            width: 100%;
        }

        .back li {
            margin-bottom: 12px;
            font-size: 0.95rem;
            position: relative;
            padding-left: 25px;
            line-height: 1.4;
        }

        /* Ícone customizado para a lista */
        .back li::before {
            content: "🌱";
            position: absolute;
            left: 0;
            top: 0;
        }

        /* Animação simples para a dica */
        @keyframes pulse {
            0% { opacity: 0.7; }
            50% { opacity: 1; }
            100% { opacity: 0.7; }
        }
    </style>
</head>
<body>

    <div class="flashcard-container" tabindex="0">
        <div class="flashcard">
            
            <div class="face front">
                <h2>Sustentar é Preciso</h2>
                <p>O que significa este pilar e por que ele é vital para o nosso futuro?</p>
                <span class="hint">Passe o mouse para virar</span>
            </div>
            
            <div class="face back">
                <h3>O Conceito</h3>
                <ul>
                    <li><strong>Equilíbrio:</strong> Suprir as necessidades do presente sem comprometer as gerações futuras.</li>
                    <li><strong>Os 3 Pilares (Triple Bottom Line):</strong> Integração entre o Social, o Ambiental e o Econômico.</li>
                    <li><strong>Ação Coletiva:</strong> Consumo consciente, redução de resíduos e preservação da biodiversidade.</li>
                </ul>
            </div>

        </div>
    </div>

</body>
</html>
