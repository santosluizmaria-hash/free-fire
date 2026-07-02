<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Free Fire - Fan Base</title>
    <style>
        /* Estilos Gerais */
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #121214;
            color: #fff;
            margin: 0;
            padding: 0;
        }

        header {
            background-color: #050505;
            padding: 20px;
            text-align: center;
            border-bottom: 3px solid #ff4a00;
        }

        header h1 {
            color: #ff4a00;
            margin: 0;
            font-size: 2.5rem;
            text-transform: uppercase;
            letter-spacing: 2px;
        }

        nav {
            margin-top: 10px;
        }

        nav a {
            color: #bbb;
            text-decoration: none;
            margin: 0 15px;
            font-weight: bold;
            transition: color 0.3s;
        }

        nav a:hover {
            color: #ff4a00;
        }

        /* Banner Principal */
        .hero {
            background: linear-gradient(rgba(0, 0, 0, 0.6), rgba(0, 0, 0, 0.8)), url('https://via.placeholder.com/1200x400') no-repeat center center/cover;
            height: 350px;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 0 20px;
        }

        .hero h2 {
            font-size: 3rem;
            margin-bottom: 10px;
            color: #fff;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.8);
        }

        .hero p {
            font-size: 1.2rem;
            margin-bottom: 20px;
            color: #ddd;
        }

        .btn-download {
            background-color: #ff4a00;
            color: white;
            padding: 12px 30px;
            text-decoration: none;
            font-weight: bold;
            border-radius: 5px;
            text-transform: uppercase;
            transition: background 0.3s;
        }

        .btn-download:hover {
            background-color: #e04200;
        }

        /* Conteúdo Principal */
        .container {
            max-width: 1000px;
            margin: 40px auto;
            padding: 0 20px;
        }

        /* Seção de Novidades */
        .news-section {
            margin-bottom: 5px;
        }

        .news-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 20px;
            margin-top: 20px;
        }

        .news-card {
            background-color: #1a1a1e;
            border: 1px solid #29292e;
            border-radius: 8px;
            padding: 20px;
            transition: transform 0.3s;
        }

        .news-card:hover {
            transform: translateY(-5px);
            border-color: #ff4a00;
        }

        .news-card h3 {
            color: #ff4a00;
            margin-top: 0;
        }

        /* Tabela de Personagens */
        .chars-section {
            margin-top: 50px;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 20px;
            background-color: #1a1a1e;
            border-radius: 8px;
            overflow: hidden;
        }

        th, td {
            padding: 15px;
            text-align: left;
        }

        th {
            background-color: #ff4a00;
            color: white;
            text-transform: uppercase;
            font-size: 0.9rem;
        }

        tr {
            border-bottom: 1px solid #29292e;
        }

        tr:last-child {
            border-bottom: none;
        }

        tr:hover {
            background-color: #222226;
        }

        /* Rodapé */
        footer {
            background-color: #050505;
            text-align: center;
            padding: 20px;
            margin-top: 60px;
            color: #666;
            font-size: 0.9rem;
            border-top: 1px solid #1a1a1e;
        }
    </style>
</head>
<body>

    <header>
        <h1>Free Fire</h1>
        <nav>
            <a href="#inicio">Início</a>
            <a href="#novidades">Novidades</a>
            <a href="#personagens">Personagens</a>
        </nav>
    </header>

    <section class="hero" id="inicio">
        <h2>SOBREVIVA ATÉ O FIM</h2>
        <p>Prepare-se para o Drop, escolha sua estratégia e conquiste o Booyah!</p>
        <a href="https://ff.garena.com/" target="_blank" class="btn-download">Baixar Jogo</a>
    </section>

    <div class="container">

        <section class="news-section" id="novidades">
            <h2>Últimos Eventos e Novidades</h2>
            <div class="news-grid">
                <div class="news-card">
                    <h3>Novo Passe de Elite</h3>
                    <p>Confira as novas skins e recompensas exclusivas que acabaram de chegar na nova temporada do passe.</p>
                </div>
                <div class="news-card">
                    <h3>Campeonato de Guildas</h3>
                    <p>Reúna seu squad! As inscrições para o próximo torneio comunitário já estão abertas. Não perca!</p>
                </div>
                <div class="news-card">
                    <h3>Atualização do Mapa</h3>
                    <p>Bermuda recebeu ajustes táticos em várias localizações para balancear ainda mais as trocas de tiro.</p>
                </div>
            </div>
        </section>

        <section class="chars-section" id="personagens">
            <h2>Personagens em Destaque</h2>
            <table>
                <thead>
                    <tr>
                        <th>Nome</th>
                        <th>Habilidade Especial</th>
                        <th>Tipo de Habilidade</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td><strong>Alok</strong></td>
                        <td>Som na Caixa (Cria aura que cura e aumenta velocidade)</td>
                        <td>Ativa</td>
                    </tr>
                    <tr>
                        <td><strong>Chrono</strong></td>
                        <td>Escudo Tunado (Cria um campo de força protetor)</td>
                        <td>Ativa</td>
                    </tr>
                    <tr>
                        <td><strong>Kelly</strong></td>
                        <td>Corrida (Aumenta a velocidade de corrida)</td>
                        <td>Passiva</td>
                    </tr>
                    <tr>
                        <td><strong>Moco</strong></td>
                        <td>Olho Hacker (Marca inimigos atingidos no mapa)</td>
                        <td>Passiva</td>
                    </tr>
                </tbody>
            </table>
        </section>

    </div>

    <footer>
        <p>&copy; 2026 Free Fire Fan Page. Desenvolvido para fins demonstrativos.</p>
    </footer>

</body>
</html>
