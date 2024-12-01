```html

<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Serviços</title>
    <link rel="stylesheet" href="style.css">
    <style>
        * {
            font-family: Arial, sans-serif;
        }
    </style>
</head>
<body id="servicos">

    <nav>
        <div class="logo"><img src="img/WBM.png"></div>
        <div class="menu-container">
            <ul class="menu">
                <li><a href="index.html">Home</a></li>
                <li><a href="sobrenos.html">Sobre nós</a></li>
                <li><a href="servicos.html" class="contact-button">Serviços</a></li>
                <li><a href="contatotrabalho.html">Contato</a></li>
            </ul>
        </div>
    </nav>

    <div class="texto">
        <h1 style="margin-top: 100px; background-color: black; height: 215px;">O que fazemos</h1>
    </div>

    <div id="container">
        <section class="servicos">
            <article class="servicos-center">
                <div class="servico-top">
                    <div class="servico-card">
                        <img src="img/desenvolvimento.webp" alt="Representação do conceito de Desenvolvimento de Websites">
                        <div class="txt">
                            <h3>Desenvolvimento de Websites</h3>
                            <br>
                            <p style="text-align: center;">Criação de sites responsivos e otimizados para SEO, que se adaptam a qualquer dispositivo e garantem uma navegação agradável.</p>
                        </div>
                    </div>
                </div>
            </article>

            <article class="servicos-center">
                <div class="servico-card">
                    <img src="img/ui_ux.webp" alt="Representação do conceito de Design UI/UX">
                    <div class="txt">
                        <h3>Design UI/UX</h3>
                        <br>
                        <p style="text-align: center;">Projetos de interface intuitiva e com design atraente para melhorar a experiência do usuário e fortalecer a imagem da marca.</p>
                    </div>
                </div>
            </article>

            <article class="servicos-center">
                <div class="servico-card">
                    <img src="img/e-comerce.webp" alt="Representação do conceito de E-commerce">
                    <div class="txt">
                        <h3>E-commerce</h3>
                        <br>
                        <p style="text-align: center;">Desenvolvimento de plataformas de comércio eletrônico que garantem uma experiência de compra fácil e segura, com integração de métodos de pagamento.</p>
                    </div>
                </div>
            </article>

            <article class="servicos-center">
                <div class="servico-card">
                    <img src="img/manutencao.webp" alt="Representação do conceito de Manutenção e Suporte Técnico">
                    <div class="txt">
                        <h3>Manutenção e Suporte Técnico</h3>
                        <br>
                        <p style="text-align: center;">Serviços contínuos de manutenção e atualização para manter o site seguro, rápido e funcionando corretamente.</p>
                    </div>
                </div>
            </article>
        </section>
    </div> <!-- Fechamento correto da div container -->

    <div class="scroll-suave">
        <a href="#" id="goToUp">Voltar ao topo</a>
    </div>
    <script src="servico.js"></script>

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
        <p>CNPJ: 0000000000000/00</p>
    </footer>

    <script>
        // Atualiza o ano automaticamente
        document.getElementById("currentYear").textContent = new Date().getFullYear();
    </script>

    <script src="aparecer.js"></script>
</body>
</html>