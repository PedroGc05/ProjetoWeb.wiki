```htmml

<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Página de Contato</title>
    <style>
        /* Reset básico */
        * {
            margin: 0;
            padding: 0;
            font-family: Arial, sans-serif;
        }
        
        body {
            background-color: #f7f7ff;
            color: #333;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            padding: 20px;
        }
        
     
        nav {
        width: 100%;
        display: flex;
        align-items: center;    
        padding: 20px;
        background-color: #fff;
        box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
        margin-bottom: 40px;
        position: fixed;
        top: 0;
        left: 0;
        z-index: 100;
        height: 40px; /* Tamanho fixo da barra de navegação */
        }

        nav .logo {
        font-weight: bold;
        font-size: 1.2em;
        color: #29265c;
        margin-right: 20px; /* Espaço entre a logo e o menu */
        display: flex;
        align-items: center; /* Alinha verticalmente a logo */
        }

        nav .logo img {
        height: 60px; /* Aumenta a altura da logo para 60px */
        width: auto;  /* Mantém a proporção da logo */
        }

        nav .menu-container {
            display: flex;
            justify-content: center; /* Centraliza os itens do menu */
            flex-grow: 1; /* Permite que este contêiner cresça e ocupe o espaço disponível */
        }

        nav .menu {
            list-style: none;
            display: flex;
            gap: 20px;
        }

        nav .menu li a {
            text-decoration: none;
            color: #333;
            font-weight: 500;
        }

        nav .menu li a:hover {
            color: #000000;
        }


        nav ul {
            list-style: none;
            display: flex;
            gap: 20px;
        }

        nav ul li a {
            text-decoration: none;
            color: #333;
            font-weight: 500;
        }


        .contact-button {
            padding: 8px 16px;
            border: 2px solid #000000;
            border-radius: 20px;
            color: #6c63ff;
            text-decoration: none;
            font-weight: bold;
        }

        .contact-button:hover {
            background-color: #87887d;
            color: #fff;
        }

        
        /* Container principal */
        .container {
            display: flex;
            justify-content: space-between;
            width: 100%;
            max-width: 1000px;
            margin-top: 120px;
        }

        /* css da seção de introdução */
        .intro {
            flex: 1;
            padding-right: 20px;
        }

        .intro h1 {
            font-size: 2em;
            margin-bottom: 20px;
            color: #333;
        }

        .intro p {
            font-size: 1.1em;
            color: #666;
            margin-bottom: 20px;
        }

        .intro .email-link {
            display: inline-block;
            background-color: #f0f0ff;
            padding: 10px 20px;
            border-radius: 8px;
            color: #2a2a30;
            font-weight: bold;
            text-decoration: none;
            margin-top: 10px;
        }

        /* css do formulário de contato */
        .contact-form {
            flex: 1;
            background-color: #fff;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
        }

        .contact-form h2 {
            font-size: 1.5em;
            margin-bottom: 20px;
            color: #333;
        }

        .contact-form input, .contact-form textarea {
            width: 100%;
            padding: 12px;
            margin-bottom: 15px;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-size: 1em;
        }

        .contact-form button {
            width: 100%;
            padding: 12px;
            background-color: #373561;
            color: #fff;
            border: none;
            border-radius: 5px;
            font-size: 1em;
            font-weight: bold;
            cursor: pointer;
        }

        .contact-form button:hover {
            background-color: #0bff1f;
        }
    </style>
</head>
<body>

    <!-- Navegação -->
    <nav>
        <div class="logo"><img src="img/WBM.png"></div>
        <div class="menu-container">
            <ul class="menu">
                <li><a href="index.html">Home</a></li>
                <li><a href="sobrenos.html">Sobre nós</a></li>
                <li><a href="servicos.html">Serviços</a></li>
                <li><a href="contatotrabalho.html"class="contact-button">Contato</a></li>
            </ul>
        </div>
    </nav>

    <!-- Container principal -->
    <div class="container">
        <!-- Introdução -->
        <div class="intro">
            <h1>Vamos conversar.<br> Ficou com dúvida referente a algo?</h1>
            <p>Vamos criar algo incrível juntos. Entre em contato para saber mais sobre como podemos ajudar você.</p>
            <a href="mailto:seuemail@exemplo.com" class="email-link">Envie um e-mail para email@exemplo.com</a>
        </div>

        <!-- Formulário de contato -->
        <div class="contact-form">
            <h2>Envie-nos uma mensagem</h2>
            <form action="#" method="POST">
                <input type="text" name="name" placeholder="Nome completo*" required>
                <input type="email" name="email" placeholder="Endereço de e-mail*" required>
                <input type="text" name="subject" placeholder="Assunto">
                <textarea name="message" rows="4" placeholder="Conte-nos mais sobre sua dúvida*" required></textarea>
                <button type="submit">Enviar mensagem</button>
            </form>
        </div>
    </div>

    <footer style="
    background-color: #f8f8f8; 
    padding: 10px; 
    text-align: center; 
    width: 100%; 
    position: fixed;
    bottom: 0; 
    left: 0; 
    box-shadow: 0 -2px 8px rgba(0, 0, 0, 0.1);
">
    <p>&copy; <span id="currentYear"></span> WeBMasters Todos os direitos reservados.</p>
    <p>CNPJ:0000000000000/00</p>
</footer>

<script>

    document.getElementById("currentYear").textContent = new Date().getFullYear();
</script>


    

<script src="aparecer.js"></script>
<script src="validador.js"></script>
</body>
</html>