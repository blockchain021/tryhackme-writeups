# Prática: Completando Requisições HTTP

Neste laboratório do TryHackMe, utilizei a interface web interativa da plataforma — que atua de forma muito semelhante à aba **Repeater** do *Burp Suite* — para forjar, manipular e analisar o fluxo de diferentes requisições e respostas HTTP diretamente com o servidor alvo

## 1. Leitura Básica (GET Request)
* **Objetivo:** Fazer uma requisição GET para a página `/room`.
* **Como resolvi:** Apenas selecionei o método `GET` no painel e defini o *path* (caminho) para `/room`. 
* **Resultado:** *THM{oculto}*
* **Aprendizado:** O método GET é passivo. Ele apenas pede ao servidor para "ler" e devolver o conteúdo daquela rota específica.

## 2. GET com Parâmetros (Query String)
* **Objetivo:** Fazer um GET para a página `/blog` definindo o parâmetro `id` como `1`.
* **Como resolvi:** Configurei o método `GET` para o path `/blog`. Usando o botão de engrenagem (URI parameters), adicionei a variável `id` com o valor `1`. O path final se transformou em `/blog?id=1`.
* **Resultado:** *THM{oculto}*
* **Aprendizado:** Em requisições GET, qualquer dado que eu queira enviar (como uma busca ou filtro) vai exposto diretamente na URL (isso é chamado de *Query String*). 

## 3. Removendo Recursos (DELETE Request)
* **Objetivo:** Fazer uma requisição DELETE para a página `/user/1`.
* **Como resolvi:** Mudei o método HTTP para `DELETE` e apontei o path para `/user/1`.
* **Resultado:** *THM{oculto}*
* **Aprendizado:** O método DELETE instrui o servidor a apagar aquele recurso específico (neste caso, o usuário de ID 1). Se o servidor não tiver as proteções de autenticação e autorização adequadas, qualquer um poderia deletar contas manipulando a requisição.

## 4. Atualizando Dados (PUT Request)
* **Objetivo:** Fazer uma requisição PUT para `/user/2` alterando o parâmetro `username` para `admin`.
* **Como resolvi:** Selecionei o método `PUT` e o path `/user/2`. Como o PUT envia dados no corpo da requisição (e não na URL), usei o botão de engrenagem dos *Body parameters* e adicionei a chave `username` com o valor `admin`.
* **Resultado:** *THM{oculto}*
* **Aprendizado:** O PUT substitui ou atualiza um registro existente. Aqui, explorei uma falha clássica de alteração de privilégios (IDOR/Privilege Escalation), atualizando o nome do usuário 2 para "admin".

## 5. Enviando Dados Sensíveis (POST Request)
* **Objetivo:** Fazer uma requisição POST para a página `/login` com o `username` igual a `thm` e `password` igual a `letmein`.
* **Como resolvi:** Configurei o método como `POST` apontando para `/login`. Fui aos parâmetros de corpo (*Body parameters*) e adicionei duas chaves: `username` com o valor `thm` e `password` com o valor `letmein`.
* **Resultado:** *THM{oculto}*
* **Aprendizado:** Ao contrário do GET, o POST esconde os dados de login no corpo da requisição (*Request Body*). Isso impede que a senha `letmein` fique visível na URL ou salva no histórico do navegador.
