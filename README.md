# 2-AV-FRONT# 🛥️ Projeto Luxo - Aluguel de Iates (Consumo de API REST)

Este projeto é uma aplicação web desenvolvida para a disciplina de Programação. O objetivo principal foi consumir uma API RESTful utilizando **HTML, CSS, JavaScript e jQuery**, realizando operações de inserção de dados, autenticação e listagem dinâmica.

Além dos requisitos básicos solicitados, **fui além e implementei recursos extras de segurança, usabilidade e a descoberta de uma rota não documentada na API.**

## 🎯 Implementações Obrigatórias Realizadas

1. **Página de Contato (POST):**
   - Captura dos dados do formulário (Nome, E-mail, Mensagem).
   - Validação de campos vazios.
   - Envio dos dados estruturados em JSON para a API utilizando a função `inserirMensagem()`.

2. **Sistema de Login (POST):**
   - Criação da página `admin.html`.
   - Consumo da rota de validação de usuários utilizando a função `validarUsuario()`.
   - Redirecionamento condicional (Sucesso -> Painel / Erro -> Alerta).

3. **Painel de Mensagens (GET):**
   - Criação da página `mensagens.html`.
   - Geração de uma tabela 100% dinâmica iterando sobre o Array de objetos retornado pela API utilizando `obterMensagens()`.

---

## 🚀 Recursos Extras e Melhorias (Diferenciais do Projeto)

Para deixar a aplicação com um comportamento de sistema real, implementei as seguintes melhorias:

* 🔐 **Proteção de Rotas com SessionStorage:**
  A página `mensagens.html` está protegida. Se um usuário tentar acessar a URL diretamente sem ter feito o login, o sistema bloqueia o acesso e o redireciona de volta para a tela de autenticação.

* 🧭 **Menu de Navegação Dinâmico:**
  A barra de navegação superior (Navbar) reage ao estado do usuário. 
  - **Deslogado:** Exibe a opção "Admin".
  - **Logado:** Esconde o "Admin" e exibe as opções "Mensagens" e "Sair" em todas as páginas do site.

* 🛠️ **Implementação do DELETE:**
  Durante o desenvolvimento, notei que o script fornecido (`api.js`) não possuía uma função para apagar mensagens. Realizei testes de requisições HTTP e **descobri que a API possuía uma rota (`DELETE /mensagens/:id`) que realizava a exclusão real no banco de dados.**
  - Adicionei uma nova coluna "Ação" na tabela.
  - Criei botões de exclusão que capturam o ID da mensagem.
  - Implementei uma requisição Ajax `DELETE` que apaga a mensagem do servidor permanentemente, acompanhada de um efeito visual (`fadeOut`) suave no frontend.

* 🎨 **Ajustes de UI/UX:**
  - Aplicação de `white-space: nowrap` no CSS do menu para evitar quebra de layout ao adicionar os novos botões.
  - Feedback visual (alertas e reset automático de formulário após envio).

## 💻 Tecnologias Utilizadas
- HTML5 & CSS3
- JavaScript (ES6)
- jQuery (v3.6.4)
- Ajax (Comunicação Assíncrona com API REST)
- SessionStorage (Gerenciamento de Sessão no Client-side)

---
**Desenvolvido com muita curiosidade e dedicação! ☕**
