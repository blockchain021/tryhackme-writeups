## Servidor Web (ex: Apache)

Um **servidor web** é um **software** que fica escutando em portas específicas — 
geralmente **80 (HTTP)** ou **443 (HTTPS, versão criptografada do HTTP)** — esperando 
requisições chegarem.

O **Apache** é um dos softwares de servidor web mais usados, mas **não é o único**: 
existem outros como Nginx, IIS (Microsoft) e LiteSpeed, entre outros.

### Fluxo completo de uma requisição:

1. Usuário digita um domínio (ex: `exemplo.com`) no navegador
2. O domínio precisa ser **resolvido para um IP** via DNS (registro **A** para 
   IPv4 ou **AAAA** para IPv6)
3. Com o IP em mãos, o navegador estabelece uma conexão (TCP handshake) com o 
   servidor naquele IP
4. A requisição HTTP/HTTPS chega até a porta 80/443, onde o servidor web 
   (Apache, Nginx, etc.) está escutando
5. O servidor web processa a requisição e devolve o conteúdo (HTML, CSS, JS, etc.)
6. O navegador renderiza a página pro usuário

> **Importante:** "Servidor" aqui se refere ao **software**, não ao hardware/máquina 
> física. Não confundir os dois conceitos.

### Por que a versão do servidor importa (contexto Shodan/pentest):

O servidor web geralmente se identifica no **header HTTP `Server:`**, incluindo até 
a versão (ex: `Server: Apache/2.4.1`). Isso é valioso em pentest porque versões 
desatualizadas podem ter **CVEs conhecidas**, permitindo buscar exploits específicos 
pra aquela versão.
