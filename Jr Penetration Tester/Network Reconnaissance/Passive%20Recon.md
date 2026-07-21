
# 3 Whois
# É um protocolo que retorna informações de registro de um domínio — **quem registrou, quando, onde, nameservers, etc**.

### O que você pode encontrar num WHOIS?

- ``Registrar``       ← empresa que registrou (Namecheap, GoDaddy)
- ``Datas``            ← criação, atualização, expiração
- ``Name Servers``    ← servidores DNS do domínio
- ``Status``           ← se o domínio está bloqueado ou não
- ``Contato``          ← (raramente visível hoje por causa do GDPR)

## Conclusão da task 3 

whois tryhackme.com

> Preferido via terminal — mais rápido, direto e scriptável do que sites web. (Ação executada via Kali Linux)

<img width="250" height="42" alt="Screenshot_1" src="https://github.com/user-attachments/assets/f4954795-510c-4ac2-8781-dbc73f054b00" />

> Output via terminal Linux
<img width="766" height="244" alt="Screenshot_2" src="https://github.com/user-attachments/assets/cb97e131-0d23-4bdc-9ab6-ed7b6e94700a" />

Durante a fase de coleta de informações passiva sobre o alvo `tryhackme.com`, utilizando o foram levantados os seguintes dados de registro através de consultas WHOIS:

*   **Data de Registro:** `20180705` (5 de Julho de 2018)
*   **Provedor de Registro (Registrar):** `namecheap.com`
*   **Servidores de Nome (Name Servers):** `cloudflare.com`

> Identificar o uso da Cloudflare indica que o alvo possui proteção contra ataques DDoS e mascaramento de IP real (WAF/Proxy), o que exige técnicas de bypass caso o escopo do teste permita o mapeamento do servidor de origem.

| Campo | Valor | O que revela |
| :--- | :--- | :--- |
| **Creation Date** | 2018-07-05 | Domínio existe desde 2018 |
| **Expiry Date** | 2034-07-05 | Tempo de renovação e se foi ou não renovado por muito tempo, nesse caso renovado por longo prazo |
| **Registrar** | NameCheap, Inc. | Empresa que registrou o domínio |
| **Name Servers** | Cloudflare | DNS gerenciado pelo Cloudflare |
| **Status** | clientTransferProhibited | Domínio bloqueado contra transferências não autorizadas |

### Datas

- A data de criação estima a idade da empresa/projeto
- A data de expiração pode indicar janelas para phishing de renovação

### Registrar

- Identifica padrões de registro que podem ser usados em engenharia social

### Name Servers — Cloudflare

- O IP real do servidor está escondido atrás do Cloudflare
- Dificulta encontrar a infraestrutura real do alvo
- É um ponto de atenção no mapeamento da infraestrutura

### Status — clientTransferProhibited

- Domínio bloqueado contra transferências não autorizadas
- Mais difícil de sequestrar

------

-----

