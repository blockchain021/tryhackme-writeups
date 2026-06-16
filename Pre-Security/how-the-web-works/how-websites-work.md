# TryHackMe: How Websites Work

Neste módulo, explorei a arquitetura básica de como os sites funcionam e fui introduzido aos conceitos fundamentais de segurança em aplicações web, focando em como a má implementação de tecnologias no lado do cliente (Client-Side) pode gerar vulnerabilidades críticas.

## 1. Arquitetura Básica da Web

Quando você visita um site, seu navegador faz uma requisição (Request) a um servidor web. O servidor web é um computador dedicado que processa essa requisição e devolve os dados (Response) para o navegador exibir a página.

Os sites são divididos em dois componentes principais:
* **Front-End (Client-Side):** É o que o seu navegador renderiza e o que você vê e interage na tela. Construído com HTML (estrutura), CSS (estilo) e JavaScript (interatividade).
* **Back-End (Server-Side):** É a lógica do servidor, banco de dados e APIs que processam as requisições por trás dos panos.

## 2. JavaScript e os Riscos no Client-Side

JavaScript (JS) é a linguagem que dá vida e comportamento às páginas. Sem ele, a web seria estática. Ele permite coisas como validação de formulários antes do envio ou notificações que aparecem sem recarregar a página inteira.

**Visão Ofensiva (Por que isso importa em segurança?):**
Como o JavaScript roda inteiramente no navegador do usuário (Client-Side), ele traz riscos inerentes:
* Qualquer pessoa pode visualizar, pausar e modificar o código JS de uma página.
* **Bypass de Validação:** Regras de segurança ou filtros feitos *apenas* em JavaScript podem ser facilmente ignorados por um atacante alterando o código no navegador.
* **XSS (Cross-Site Scripting):** Código JavaScript mal escrito ou sem tratamento adequado de *inputs* pode permitir que um atacante injete scripts maliciosos que serão executados nos navegadores de outros usuários.

## 3. Vulnerabilidades Comuns no Front-End

### A. Exposição de Dados Sensíveis (Sensitive Data Exposure)
Ocorre quando desenvolvedores esquecem informações confidenciais no código de produção. 
Apertando `CTRL+U` (Exibir Código-Fonte da Página), é possível encontrar comentários HTML que revelam caminhos ocultos, lógica de negócio ou até mesmo senhas:

---

## 5. Prática: JavaScript, Exposição de Dados e Injeção

Nesta seção, explorei a interatividade do lado do cliente e como a falta de tratamento de dados cria brechas graves de segurança.

### Task 3: Manipulação de DOM com JavaScript
* **Objetivo 1:** Adicionar um código JS que altera o conteúdo de um elemento HTML para "Hack the Planet".
* **Como resolvi:** Utilizei a função nativa do JS para manipular o Document Object Model (DOM) da página, inserindo a instrução:
  `document.getElementById("demo").innerHTML = "Hack the Planet";`
* **Resultado:** `JSISFUN`

* **Objetivo 2:** Criar um botão HTML que executa um script ao ser clicado.
* **Como resolvi:** Adicionei a tag de botão especificando o evento:
  ```html
  <button onclick='document.getElementById("demo").innerHTML = "Button Clicked";'>Click Me!</button>

### Task 4: Sensitive Data Exposure (Pesquisa direta no Front-End)
* **Objetivo:** Inspecionar o código-fonte de um site em busca de senhas ocultas.

* **Como resolvi:** Acessei a aplicação vulnerável e utilizei o recurso de inspeção do navegador (CTRL+U / View Page Source). Analisando a estrutura bruta do HTML, encontrei credenciais que foram esquecidas em texto claro (clear-text) pelos desenvolvedores logo abaixo do formulário de login:

```
html 
<form method="post" id="form" autocomplete="off">
    <div class="form-field">
        <input class="input-text" type="text" name="username" placeholder="Username..">
    </div>
    <div class="form-field">
        <input class="input-text" type="password" name="password" placeholder="Password..">
    </div>
    <button onclick="login()" type="button" class="login">Login</button>
    
    </form>
```
### Task 5: HTML Injection (Falta de Sanitização)
* **Objetivo:** Explorar um campo de input vulnerável para exibir um link malicioso direcionado para `http://hacker.com`.
* **Como resolvi:** A aplicação possuía um formulário que pegava a entrada do usuário e refletia na tela sem nenhuma sanitização ou filtro. Em vez de digitar um texto normal, eu digitei diretamente o código HTML do link: `<a href="http://hacker.com">http://hacker.com</a>`. 
* **Resultado:** `[HTML_INJ3CTI0Ni]`
* **Aprendizado:** Como o servidor confiou cegamente no que eu digitei (regra número 1 de segurança: nunca confie no input do usuário), o navegador interpretou meu texto como código legítimo e criou o link na página em vez de apenas mostrar um texto. Essa falha básica é a porta de entrada para ataques de Phishing ou XSS (se eu tivesse tentado inserir uma tag `<script>`, por exemplo).
