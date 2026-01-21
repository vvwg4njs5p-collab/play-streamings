<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Play Streamings - Streaming Premium</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <style>
        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background: #0b0b0b;
            color: #fff;
        }
        header {
            background: linear-gradient(90deg, #7b2cff, #3a0ca3);
            padding: 20px;
            text-align: center;
        }
        header h1 {
            margin: 0;
            font-size: 32px;
        }
        header p {
            margin-top: 5px;
            font-size: 16px;
        }
        .container {
            padding: 20px;
            max-width: 1100px;
            margin: auto;
        }
        .plans {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
        }
        .plan {
            background: #151515;
            border-radius: 10px;
            padding: 20px;
            text-align: center;
            box-shadow: 0 0 10px rgba(0,0,0,0.5);
        }
        .plan h2 {
            color: #9d4edd;
        }
        .price {
            font-size: 28px;
            margin: 15px 0;
            color: #fff;
        }
        .plan ul {
            list-style: none;
            padding: 0;
            font-size: 14px;
        }
        .plan ul li {
            margin: 8px 0;
        }
        .btn {
            display: inline-block;
            margin-top: 15px;
            padding: 12px 20px;
            background: #9d4edd;
            color: #fff;
            text-decoration: none;
            border-radius: 5px;
            font-weight: bold;
        }
        .btn:hover {
            background: #7b2cff;
        }
        footer {
            text-align: center;
            padding: 15px;
            background: #0f0f0f;
            font-size: 13px;
            color: #aaa;
        }
        .whatsapp {
            position: fixed;
            bottom: 20px;
            right: 20px;
            background: #25d366;
            color: #fff;
            padding: 15px;
            border-radius: 50%;
            font-size: 20px;
            text-decoration: none;
        }
    </style>
</head>
<body>

<header>
    <h1>Play Streamings</h1>
    <p>Streaming Premium • Qualidade • Suporte Rápido</p>
</header>

<div class="container">
    <h2 style="text-align:center;">Nossos Planos</h2>

    <div class="plans">
        <div class="plan">
            <h2>Plano Mensal</h2>
            <div class="price">R$ 25,00</div>
            <ul>
                <li>✔ Canais, Filmes e Séries</li>
                <li>✔ Qualidade HD / FHD</li>
                <li>✔ Suporte via WhatsApp</li>
            </ul>
            <a class="btn" href="https://wa.me/5599999999999" target="_blank">Comprar</a>
        </div>

        <div class="plan">
            <h2>Plano Trimestral</h2>
            <div class="price">R$ 65,00</div>
            <ul>
                <li>✔ Todos os conteúdos</li>
                <li>✔ Melhor custo-benefício</li>
                <li>✔ Suporte Prioritário</li>
            </ul>
            <a class="btn" href="https://wa.me/5599999999999" target="_blank">Comprar</a>
        </div>

        <div class="plan">
            <h2>Plano Anual</h2>
            <div class="price">R$ 220,00</div>
            <ul>
                <li>✔ Acesso completo</li>
                <li>✔ Economia máxima</li>
                <li>✔ Suporte VIP</li>
            </ul>
            <a class="btn" href="https://wa.me/5599999999999" target="_blank">Comprar</a>
        </div>
    </div>
</div>

<a class="whatsapp" href="https://wa.me/5599999999999" target="_blank">💬</a>

<footer>
    © 2026 Play Streamings • Todos os direitos reservados
</footer>

</body>
</html>
