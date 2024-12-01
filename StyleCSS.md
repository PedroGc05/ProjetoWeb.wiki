```CSS

* {
    margin: 0;
    padding: 0;
    font-family: Arial, sans-serif;
}

body {
    background-color: #f7f7ff;
    color: #000000;
    display: flex;
    justify-content: center;
    flex-direction: column;
    margin-top: 20px;
}

.con-box {
    display: inline-flex;
    margin-top: 80px;
    justify-content: center;
}

/* CSS da barra de navegação */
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

/* Menu */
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
    flex-direction: column;
    justify-content: center;
    width: 100%;
    max-width: 1200px;
    font-size: 2em;
    margin-bottom: 20px;
    color: #000000;
    text-align: center;
    padding-top: 25px;
    
}
.container h2 {
    font-size: 0.4em;
    margin-bottom: 20px;
    color: #636363;
    text-align: center;
    padding-top: 40px;
    letter-spacing: 0.5em;
}

/* css da seção de introdução */
.intro {
    flex: 1;
    margin: 40px;
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
    border-radius: 20px;
    height: 300px;
}

.intro h1 {
    
    margin-bottom: 20px;
    color: #000000;
    text-align: center;
    padding-top: 40px;
}
.intro h2 {
    
    margin-bottom: 20px;
    color: #555555;
    text-align: center;
    padding-top: 40px;
}

.intro p {
    font-size: 0.7em;
    color: #000000;
    margin-bottom: 20px;
    padding: 20px;
    font-weight: 500;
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

.box_info { 
    width: 350px; 
    height: 400px; 
    margin: 50px auto; /* Centraliza a box com espaçamento entre elas */
    border-radius: 10px;
    text-align: center;
    background-color: white;
    box-shadow: 2px 2px 5px rgba(0, 0, 0, 0.3);
}

.box_info img { 
    width: 90%;
    height: 50%;
    margin: 15px;
    border-radius: 12px;
}

/* Layout de Grid para 3 colunas */
.grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr); /* 3 colunas iguais */
    gap: 20px;
    margin: 0 auto;
    justify-content: center;
    margin-top: -200px;
}

@media (max-width: 768px) {
    .grid {
        grid-template-columns: 1fr 1fr;
        gap: 15px; /* Menor espaço entre as caixas */
    }
}

@media (max-width: 480px) {
    .grid {
        grid-template-columns: 1fr;
        gap: 10px; /* Espaço menor entre as caixas */
    }
}

.item {
    display: flex;
    justify-content: center;
    align-items: center;
}

.servicos article.servicos-center {
    align-items: center;
    margin-left: 21%;
}

/* Ajusta a margem superior da seção de topo da página de serviços */
.servico-top {
    margin-top: -150px;
}

/* Card de serviços, usado para cada item de serviço na página de serviços */
.servico-card {
    width: 750px;
    height: 400px;
    margin: 20px;
    border-radius: 10px;
    text-align: center;
    background-color: white;
    box-shadow: 2px 2px 5px rgba(0, 0, 0, 0.3);
    padding: 1rem;
}

.servico-card img {
    width: 100%;
    height: 60%;
}

.txt {
    padding-top: 2.5rem;
}

/* Área de texto central, com fundo colorido para destacar */
.texto {
    padding-top: 1rem;
    text-align: center;
    width: 100%;
    background-color: rgb(0, 0, 0);
    color: #f3f1f1;
    height: 300px;
}

.texto h1 {
    margin-top: 85px;
}

.texto p {
    text-align: center;
    color: #d3d3d3;
}
#container {
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
}
.carrossel-container {
    position: relative;
    width: 1200;
    max-width: 100%;
    overflow: hidden;
    border-radius: 12px;
}

.carrossel {
    display: flex;
    transition: transform 0.5s ease-in-out;
}

.carrossel img {
    width: 100%;
    height: auto;
    display: block;
    width: 400px; /* Largura de cada imagem */
}



.prev {
    left: 0;
}

.next {
    right: 0;
}
img {
    border-radius: 12px;
}
  #servicos {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: flex-start;
    min-height: 100vh;
    background-color: #f7f7ff;
    color: #000000;
    padding-bottom: 70px;
}

/* Garantir que a seção .texto tenha o espaçamento correto */
#servicos .texto {
    padding-top: 0px;  /* Espaço adicional caso precise */
    width: 100%;
    text-align: center;
}

#servicos .container {
    max-width: 1200px;
    width: 100%;
    padding: 20px;
    text-align: center;
}

/* Outros estilos da página... */
#servicos .servicos-center {
    display: flex;
    justify-content: center;
    margin: 20px;
    flex-wrap: wrap;
}

/* Estilos de navegação */
#servicos nav {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    z-index: 1000;
    background-color: white;
    padding: 20px;
}

.scroll-suave a#goToUp {
    text-decoration: none; /* Remove o underline */
    background-color: #e3f2fd; /* Azul claro, clean */
    color: #333; /* Texto preto ou cinza-escuro */
    padding: 10px 20px; /* Ajuste no tamanho do botão */
    border-radius: 25px; /* Borda arredondada */
    font-weight: bold; /* Deixa o texto mais visível */
    box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1); /* Leve sombra */
    transition: all 0.3s ease-in-out; /* Animação para o hover */
    margin-bottom: 30px; /* Espaço extra em relação ao rodapé */
}

.scroll-suave a#goToUp:hover {
    background-color: #bbdefb; /* Azul mais intenso no hover */
    color: #000; /* Texto mais escuro no hover */
    box-shadow: 0 6px 10px rgba(0, 0, 0, 0.2); /* Realce maior no hover */
    transform: translateY(-2px); /* Efeito de elevação */
}
.espaco-final{
    height: 100px;
}
.pricing-table {
    text-align: center;
    padding: 50px 20px;
}

.pricing-table h1 {
    font-size: 2.5em;
    margin-bottom: 20px;
}

.plans {
    display: flex;
    justify-content: center;
    gap: 20px;
    flex-wrap: wrap;
}

.plan {
    background-color: #fff;
    border: 1px solid #ddd;
    border-radius: 8px;
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
    width: 300px;
    padding: 20px;
    display: flex;
    flex-direction: column; /* Garante que os elementos fiquem empilhados */
    justify-content: space-between; /* Mantém espaço entre o conteúdo e o botão */
    transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.plan:hover {
    transform: scale(1.05);
    box-shadow: 0 6px 12px rgba(0, 0, 0, 0.2);
}

.plan h2 {
    font-size: 1.8em;
    margin-bottom: 10px;
    color: blueviolet;
}

.plan .price {
    font-size: 2em;
    color: #000000;
    margin: 15px 0;
}

.plan ul {
    list-style: none;
    padding: 0;
    text-align: left;
}

.plan ul li {
    margin: 10px 0;
    font-size: 1em;
}

.plan ul li.not-included {
    color: #ccc;
    text-decoration: line-through;
}

/* Botão dentro do plano */
.plan button {
    background-color: blueviolet;
    color: white;
    border: none;
    border-radius: 5px;
    padding: 10px 20px;
    font-size: 1em;
    cursor: pointer;
    margin-top: 15px;
    transition: background-color 0.3s ease;
    align-self: center; /* Centraliza o botão */
}

.plan button:hover {
    background-color: #0056b3;
}

/* Inicial: elementos invisíveis e deslocados */
.intro, .box_info, .servico-card, .plan {
    opacity: 0;
    transform: translateY(50px);
    transition: opacity 0.6s ease, transform 1.0s ease;
}

/* Quando a classe 'appear' é adicionada */
.intro.appear, 
.box_info.appear, 
.servico-card.appear, 
.plan.appear {
    opacity: 1;
    transform: translateY(0);
}
.error-message {
    color: red;
    font-size: 0.85em;
    margin-top: 5px;
  }
  
  .input-error {
    border-color: red;
    outline-color: red;
  }