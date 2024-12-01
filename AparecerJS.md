```javascrip

document.addEventListener("DOMContentLoaded", () => {
    // Seleciona todos os elementos que devem ter animação
    const elements = document.querySelectorAll(
      ".intro, .box_info, .servico-card, .plan" // Classes que devem aparecer gradualmente
    );
  
    // Configuração do Intersection Observer
    const observer = new IntersectionObserver(
      (entries, observer) => {
        entries.forEach((entry) => {
          if (entry.isIntersecting) {
            entry.target.classList.add("appear"); // Adiciona a classe 'appear'
            observer.unobserve(entry.target); // Para observar o elemento (já animado)
          }
        });
      },
      { threshold: 0.2 } // Elemento precisa de 20% visível para ativar
    );
  
    // Aplica o observer em cada elemento
    elements.forEach((element) => observer.observe(element));
  });