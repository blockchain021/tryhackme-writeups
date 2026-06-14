# HTTP in Detail - Guia de Referência

## 1. O Conceito Base
* **HTTP (HyperText Transfer Protocol):** É o idioma de comunicação. Ele é o "caminhão" que faz a entrega.
* **HTML/CSS/JS:** É o conteúdo real da página.
* **HTTPS:** É o mesmo protocolo, mas criptografado (o "S" é de Secure).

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

## 3. Request & Response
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
## Para Pentest
A maioria dos ataques web consiste em manipular essas requisições legítimas para ver como o servidor "quebra".
* **SQLi / XSS:** Modificar parâmetros no corpo de um POST ou num GET.
* **IDOR:** Mudar o número de um ID na URL (de `/user/5` para `/user/6`).
* **Burp Suite** existe justamente para interceptar esse fluxo e me permitir alterar um request antes dele chegar no servidor.
  
## Para Blue Team 
Se os atacantes manipulam as requisições, o meu trabalho na defesa é monitorar e filtrar esse tráfego. Eu faço isso analisando os logs do servidor Web (como Apache ou Nginx) ou usando um WAF (Web Application Firewall).

* **Monitoramento de Status Codes:** Se eu vejo um único IP gerando centenas de erros `404 Not Found` em poucos segundos, não é um usuário perdido. É um atacante usando ferramentas (como Gobuster ou Dirb) para mapear meus diretórios ocultos.
* **Análise de User-Agent:** Muitas ferramentas automatizadas de ataque (como Nmap, Nikto ou SQLmap) deixam suas "assinaturas" no cabeçalho `User-Agent`. Se eu não filtrar isso, o atacante entra pela porta da frente.
* **Bloqueio de Métodos Inesperados:** Se a minha página é apenas um blog de leitura, não há motivo para o servidor aceitar requisições `PUT` ou `DELETE`. Eu desabilito esses métodos na configuração para reduzir a superfície de ataque.
* **Rate Limiting no POST:** Se eu notar 50 requisições `POST /login` em 1 minuto vindas da mesma origem, é um ataque de Força Bruta (Brute Force). O WAF deve ser configurado para bloquear temporariamente esse IP.
  
---

* ## 5. HTTP Status Codes 
Sempre que o servidor responde a um *Request*, a primeira linha contém um número de 3 dígitos. Esse é o **Status Code**. Ele te diz imediatamente o resultado do seu pedido.

Eles são divididos em 5 "famílias" (ranges) principais:

| Família | Significado | O que quer dizer na prática? |
| :--- | :--- | :--- |
| **100-199** | Informativo | "Recebi o começo do pedido, pode continuar mandando." (Raro de ver no dia a dia). |
| **200-299** | Sucesso | "Deu tudo certo! Seu pedido foi aceito e concluído." |
| **300-399** | Redirecionamento | "O que você quer não está mais aqui, vá para esse outro endereço." |
| **400-499** | Erro do Cliente | "Você fez besteira." (Pediu página que não existe, faltou senha, tentou algo proibido). |
| **500-599** | Erro do Servidor | "Eu (servidor) fiz besteira ou quebrei." (O erro está na infraestrutura deles). |

Saber as faixas (200 = sucesso, 400 = erro seu, 500 = erro do servidor)
---

### Códigos Mais Comuns (Cheat Sheet)

#### Sucesso e Redirecionamento
* **200 OK:** O clássico. Requisição concluída com sucesso.
* **201 Created:** Sucesso, e um novo recurso foi criado no banco de dados (ex: conta registrada).
* **301 Moved Permanently:** Redirecionamento permanente. A página mudou de endereço para sempre.
* **302 Found:** Redirecionamento temporário. "Vá para esse outro link só por enquanto".

#### Erros (Onde a caçada começa)
* **400 Bad Request:** Seu pedido estava mal formatado, faltando parâmetros ou corrompido.
* **401 Unauthorized:** Você precisa fazer login / se autenticar para ver isso.
* **403 Forbidden:** Você não tem permissão para ver isso, *mesmo se estiver logado* (ex: você é usuário comum tentando acessar painel de Admin).
* **404 Not Found:** A clássica página não encontrada. O recurso não existe.
* **405 Method Not Allowed:** Você usou o método HTTP errado (ex: mandou um `GET` num formulário que só aceitava `POST`).
* **500 Internal Server Error:** O servidor não soube lidar com seu pedido e o código "quebrou" internamente.
* **503 Service Unavailable:** O servidor caiu, está sobrecarregado ou em manutenção.

---

**Para Pentest:**
* Achar um **403 Forbidden** é um prato cheio. Significa que o diretório *existe*, só está protegido. O objetivo passa a ser tentar burlar essa proteção (*Bypass*).
* Causar um **500 Internal Server Error** é uma excelente notícia. Significa que você enviou um dado inesperado (como um caractere estranho num formulário) que o servidor não filtrou, quebrando a aplicação. Muitas vezes esse erro exibe na tela informações sensíveis do banco de dados (o que leva a um *SQL Injection*).

**Para Blue Team:**
* Uma chuva de erros **404 Not Found** vindo do mesmo IP em questão de segundos é um alerta vermelho. É sinal claro de *Directory Bruteforce* (um atacante rodando ferramentas automatizadas para adivinhar pastas escondidas no seu site).
* Monitorar picos de erros **500** nos logs é vital. Pode indicar que alguém está testando ativamente os limites da sua aplicação web ou que um ataque de negação de serviço (DoS) está começando a sobrecarregar a infraestrutura.
