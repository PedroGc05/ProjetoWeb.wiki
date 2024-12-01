```javascript

let index = 0;  // Começa pela primeira imagem
const larguraImagem = 400;  // Largura de cada imagem (em pixels)
const totalSlides = document.querySelectorAll('.carrossel img').length;  // Número total de imagens (duplicadas)
const totalImagensOriginais = totalSlides / 2; // Considerando que as imagens foram duplicadas

// Função para mover o carrossel
function moverSlide() {
    const carrossel = document.querySelector('.carrossel');

    // Aumenta o índice
    index++;

    // Quando chegar ao final, move o carrossel para a primeira imagem sem transição
    if (index >= totalImagensOriginais) {
        index = 0; // Volta para a primeira imagem
        // Forçar um pequeno atraso para que a transição aconteça suavemente
        setTimeout(() => {
            carrossel.style.transition = 'none';
            carrossel.style.transform = `translateX(-${index * larguraImagem}px)`;
            // Força a transição para o início
            setTimeout(() => {
                carrossel.style.transition = 'transform 0.5s ease-in-out';
            }, 20);
        }, 500); // Pausa de meio segundo
    }

    // Aplica a transformação para mover o carrossel
    carrossel.style.transform = `translateX(-${index * larguraImagem}px)`;
}

// Função para iniciar o movimento automático
function iniciarCarrosselAutomatico() {
    setInterval(() => {
        moverSlide(); // Move para a próxima imagem
    }, 3000); // A cada 3 segundos
}

// Inicia o carrossel automático
iniciarCarrosselAutomatico();
