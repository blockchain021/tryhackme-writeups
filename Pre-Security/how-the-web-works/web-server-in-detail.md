# Web Server in Detail

## O que é um servidor web?

Um servidor web é um software que fica escutando em portas específicas (80 para 
HTTP, 443 para HTTPS) esperando requisições chegarem, e responde devolvendo 
conteúdo (HTML, CSS, JS, etc.).

## Fluxo completo de uma requisição

[aquele fluxo de 6 passos que já montamos: domínio → DNS → IP → TCP handshake → 
requisição HTTP → resposta]

## Principais servidores web

| Servidor | Características |
|---|---|
| Apache | Open source, gratuito, padrão em cPanel/WHM, fácil de configurar |
| Nginx | Leve, ótimo desempenho, requer mais conhecimento técnico |
| Microsoft IIS | Exclusivo Windows Server, flexível e gerenciável |
| LiteSpeed | Pago, alta performance, compatível com painéis populares |

> Todos eles implementam o mesmo protocolo (HTTP/HTTPS) — a diferença está em 
> arquitetura, performance, facilidade de configuração e custo.

## Por que a versão do servidor importa (contexto pentest/Shodan)

O servidor se identifica no header HTTP `Server:`, incluindo a versão 
(ex: `Server: Apache/2.4.1`). Versões desatualizadas podem ter CVEs conhecidas, 
permitindo buscar exploits específicos.

## Termos importantes

- **Cliente**: quem faz a requisição (ex: navegador)
- **Servidor**: quem responde a requisição
- Não confundir "servidor" (software) com "servidor" (hardware/máquina física)
