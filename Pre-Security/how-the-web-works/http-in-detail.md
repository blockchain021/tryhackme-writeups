# HTTP in Detail - Guia de Referência (Tasks 1 a 3)

## 1. O Conceito Base (O Caminhão e a Carga)
* **HTTP (HyperText Transfer Protocol):** É o idioma de comunicação. Ele é o "caminhão" que faz a entrega.
* **HTML/CSS/JS:** É o conteúdo real da página. É a "carga" dentro do caminhão.
* **HTTPS:** É o mesmo protocolo, mas criptografado (o "S" é de Secure). É um caminhão blindado.

> **Nota mental:** O DNS só resolve o IP. Uma vez que tenho o IP, o DNS sai de cena e a conversa HTTP acontece direto entre meu navegador (Cliente) e o Servidor.

## 2. Anatomia de uma URL
URL é o endereço completo de um recurso. Exemplo: `http://tryhackme.com:80/view-room?id=1#task3`

| Parte | O que é / Exemplo |
| :--- | :--- |
| **Scheme** | O protocolo (`http` ou `https`). |
| **Host** | O domínio ou IP (`tryhackme.com`). |
| **Port** | A porta da conexão (`80` para HTTP, `443` para HTTPS). Fica oculta por padrão. |
| **Path** | O recurso exato no servidor (`/view-room`). |
| **Query** | Parâmetros extras passados na URL (`?id=1`). |
| **Fragment** | Âncora que leva a uma parte específica da página (`#task3`). |

## 3. A Conversa: Request & Response
A web funciona na base de pedido e resposta.

### A. O meu Request (Requisição)
Se eu não pedir, o servidor não manda nada. A primeira linha dita as regras do pedido.
*Estrutura:* `[MÉTODO] [PATH] [VERSÃO DO PROTOCOLO]`

Exemplo prático:
`GET / HTTP/1.1` 
*Tradução: "Quero buscar (GET) a página inicial (/) usando a comunicação na versão HTTP/1.1".*

Abaixo dessa linha vêm os **Headers** (Cabeçalhos), como o `Host:` (qual site quero) e `User-Agent:` (meu navegador). Uma **linha vazia** no final avisa o servidor que terminei meu pedido.

### B. O Response (Resposta)
É a devolução do servidor. A primeira linha já me diz se deu certo ou não.

Exemplo prático:
`HTTP/1.1 200 OK`
*Tradução: "Estou respondendo via HTTP/1.1 e aviso que deu tudo certo (Status 200)".*

Nos headers da resposta, o `Content-Type` me avisa qual o formato da carga (ex: `text/html`).

## 4. HTTP Methods (As Ações)
Os métodos definem a minha intenção. O que eu quero que o servidor faça?

1. **GET (Buscar/Ler):** Pede informações. Os dados do meu pedido ficam visíveis na URL.
   * *Exemplo:* `GET /posts HTTP/1.1` (Traz a lista de postagens).
2. **POST (Enviar/Criar):** Envia dados para o servidor de forma oculta no "corpo" da requisição. Não aparece na URL.
   * *Exemplo:* `POST /login HTTP/1.1` (Envia usuário e senha no corpo para logar com segurança).
3. **PUT (Atualizar):** Envia dados para substituir ou atualizar um registro que já existe no servidor.
   * *Exemplo:* `PUT /perfil HTTP/1.1` (Atualiza minha bio do perfil).
4. **DELETE (Deletar):** Pede para o servidor apagar um recurso específico.
   * *Exemplo:* `DELETE /post/5 HTTP/1.1` (Apaga a postagem número 5).

---
## Visão Pentest (Por que isso importa?)
A maioria dos ataques web consiste em manipular essas requisições legítimas para ver como o servidor "quebra".
* **SQLi / XSS:** Modificar parâmetros no corpo de um POST ou num GET.
* **IDOR:** Mudar o número de um ID na URL (de `/user/5` para `/user/6`).
* O **Burp Suite** existe justamente para interceptar esse fluxo e me permitir alterar um request antes dele chegar no servidor.
