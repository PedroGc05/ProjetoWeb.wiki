```javascript

document.addEventListener("DOMContentLoaded", function () {
    const form = document.querySelector(".contact-form form");
  
    form.addEventListener("submit", function (event) {
      event.preventDefault(); // Evita o envio do formulário até a validação
  
      const name = form.name;
      const email = form.email;
      const subject = form.subject;
      const message = form.message;
  
      let isValid = true;
  
      // Limpa mensagens de erro anteriores
      clearErrors();
  
      // Validações
      if (!name.value.trim()) {
        showError(name, "Por favor, insira seu nome completo.");
        isValid = false;
      }
  
      if (!email.value.trim() || !isValidEmail(email.value)) {
        showError(email, "Por favor, insira um e-mail válido.");
        isValid = false;
      }
  
      if (!message.value.trim()) {
        showError(message, "Por favor, insira sua mensagem.");
        isValid = false;
      }
  
      if (isValid) {
        alert("Formulário enviado com sucesso!");
        form.submit(); // Envia o formulário se for válido
      }
    });
  
    // Função para validar o formato de e-mail
    function isValidEmail(email) {
      const emailPattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
      return emailPattern.test(email);
    }
  
    // Função para exibir mensagens de erro
    function showError(input, message) {
      const error = document.createElement("div");
      error.className = "error-message";
      error.textContent = message;
      input.parentElement.appendChild(error);
      input.classList.add("input-error");
    }
  
    // Função para limpar mensagens de erro anteriores
    function clearErrors() {
      const errors = document.querySelectorAll(".error-message");
      errors.forEach((error) => error.remove());
  
      const inputs = document.querySelectorAll(".input-error");
      inputs.forEach((input) => input.classList.remove("input-error"));
    }
  });