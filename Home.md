"Index"

<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sobre</title>
    <link rel="stylesheet" href="style.css">
    <style>
        * {
            font-family: Arial, sans-serif;
        }
    </style>
</head>
<body id="sobre">
    <nav>
        <div class="logo"><img src="img/WBM.png"></div>
        <div class="menu-container">
            <ul class="menu">
                <li><a href="index.html">Home</a></li>
                <li><a href="sobrenos.html" class="contact-button">Sobre nós</a></li>
                <li><a href="servicos.html">Serviços</a></li>
                <li><a href="contatotrabalho.html">Contato</a></li>
            </ul>
        </div>
    </nav>

    <div class="texto">
        <h1>Sobre nós</h1>
    </div>

    <div id="container">
        <section class="grid">
            <div class="item">
                <div class="box_info">
                    <img src="img/inovacao.jpeg" alt="Representação do conceito de inovação">
                    <h3>Inovação</h3>
                    <p style="margin: 10px; text-align: center;">Estamos sempre em busca de novas tecnologias e práticas para oferecer as melhores soluções digitais.</p>
                </div>
            </div>
            <div class="item">
                <div class="box_info">
                    <img src="img/qualidade.webp" alt="Representação do conceito de qualidade">
                    <h3>Qualidade</h3>
                    <p style="margin: 10px; text-align: center;">Cada projeto é realizado com um rigoroso padrão de qualidade, garantindo uma entrega que reflete o profissionalismo de nossa equipe.</p>
                </div>
            </div>
            <div class="item">
                <div class="box_info">
                    <img src="img/transparencia.webp" alt="Representação do conceito de transparência">
                    <h3>Transparência</h3>
                    <p style="margin: 10px; text-align: center;">Valorizamos a comunicação clara e direta, criando uma relação de confiança com nossos clientes.</p>
                </div>
            </div>
        </section>
        <aside class="aside">
            <h2 style="text-align: center;">Valores</h2><br>
            <p style="margin: 10px; text-align: center; margin-left: auto; margin-right: auto; max-width: 70%;">
                Transformamos ideias em experiências digitais únicas e impactantes. Com paixão por tecnologia e foco no usuário, criamos websites e soluções sob medida que elevam marcas e destacam empresas no ambiente digital. Nossa equipe reúne especialistas dedicados a projetar, desenvolver e promover o crescimento sustentável de cada negócio.
            </p>
        </aside>
    </div>

    <section class="pricing-table">
        <h1>Tabela de Preços</h1>
        <div class="plans">
            <!-- Plano Básico -->
            <div class="plan">
                <h2>Básico</h2>
                <p class="price">R$ 500</p>
                <ul>
                    <li>Design Responsivo</li>
                    <li>1 Página</li>
                    <li>Formulário de Contato</li>
                    <li class="not-included">Suporte Técnico</li>
                    <li class="not-included">Otimização SEO</li>
                    <li class="not-included">Integração com Redes Sociais</li>
                </ul>
                <button>Contratar</button>
            </div>
            

            <!-- Plano Intermediário -->
            <div class="plan">
                <h2>Intermediário</h2>
                <p class="price">R$ 1.000</p>
                <ul>
                    <li>Design Responsivo</li>
                    <li>Até 5 Páginas</li>
                    <li>Formulário de Contato</li>
                    <li>Suporte Técnico (6 meses)</li>
                    <li>Otimização SEO Básica</li>
                    <li class="not-included">Integração com Redes Sociais</li>
                </ul>
                <button>Contratar</button>
            </div>

            <!-- Plano Avançado -->
            <div class="plan">
                <h2>Avançado</h2>
                <p class="price">R$ 2.500</p>
                <ul>
                    <li>Design Responsivo</li>
                    <li>Até 10 Páginas</li>
                    <li>Formulário de Contato</li>
                    <li>Suporte Técnico (1 ano)</li>
                    <li>Otimização SEO Completa</li>
                    <li>Integração com Redes Sociais</li>
                </ul>
                <button>Contratar</button>
            </div>
        </div>
    </section>

    <div class="espaco-final"></div>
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
        // Atualiza o ano automaticamente
        document.getElementById("currentYear").textContent = new Date().getFullYear();
    </script>

    <script src="aparecer.js"></script>
</body>
</html>


