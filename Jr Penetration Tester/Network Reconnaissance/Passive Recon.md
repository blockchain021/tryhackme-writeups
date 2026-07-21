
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

# 4 Nslookup and Dig

### Pergunta:
Check the TXT records of thmlabs.com. What is the flag there?

**Execução no Terminal**:
Para encontrar a flag armazenada no registro de texto (TXT) do domínio de teste, executei a consultia via `nslookup`:

nslookup -type=TXT thmlabs.com


Server:         192.0.2.53
Address:        192.0.2.53#53

Non-authoritative answer:

thmlabs.com     text = "THM{oculto}"

### Flag Encontrada:
**THM{oculto}**

-----

### Sobre a atividade: 

Diferença entre `Nslookup` e `Dig`

Embora ambos sirvam para consultar os servidores DNS, o `Dig` a ferramenta padrão moderna recomendada para Red Team e Pentesting:

| Funcionalidade | `nslookup` | `dig` |
| :--- | :--- | :--- |
| **Padrão em Sistemas** | Nativo no Windows e Legado | Padrão no Linux e Distribuições Security |
| **Exibição do TTL** | Oculto por padrão | Visível na seção `ANSWER SECTION` |
| **Saída para Scripts** | Verbosa e menos estruturada | Limpa e fácil de filtrar (`grep`, `awk`, `+short`) |
| **Confiabilidade** | Consultas simples/básicas | Excelente para consultas complexas e automação |

---

Guia de Comandos & Exemplos Práticos

### 1. `nslookup` (Name Server Lookup)
Sintaxe básica: `nslookup -type=TIPO DOMINIO [SERVIDOR_RESOLVER]`

`bash`

- Consultar IP direto (IPv4)
nslookup -type=A alvo.com

- Consultar Servidores de E-mail
nslookup -type=MX alvo.com

- Consultar Registros de Texto (SPF, DMARC, Verificações SaaS)
nslookup -type=TXT alvo.com

- Consultar Servidores de Autoridade do Domínio
nslookup -type=NS alvo.com

- Consultar Apelidos/Redirecionamentos
nslookup -type=CNAME subdominio.alvo.com

- Tentar trazer múltiplos registros de uma vez (sujeito a suporte do servidor)
nslookup -type=ANY alvo.com


---

`dig` (Domain Information Groper)
Sintaxe básica: dig [@SERVIDOR_RESOLVER] DOMINIO [TIPO]

- Consultar IPv4 usando um resolver público específico (ex: Cloudflare 1.1.1.1)
dig @1.1.1.1 alvo.com A
- Consultar Servidores de E-mail (MX)
dig @1.1.1.1 alvo.com MX
- Consultar Registros TXT com exibição limpa de TTL
dig alvo.com TXT
- Consultar Servidores de Nome (NS)
dig alvo.com NS
- Exibir apenas a resposta direta (ideal para usar em scripts de automação)
dig alvo.com TXT +short
- Fazer a varredura completa de todos os registros disponíveis
dig alvo.com ANY

-----

### Dicas de Segurança & Reconhecimento Passivo
- Privacidade nas Consultas: Sempre que possível, utilize resolvers públicos como `1.1.1.1` (Cloudflare) ou `8.8.8.8` (Google) durante as pesquisas para evitar que o seu provedor de internet (ISP) registre todo o histórico das suas consultas de reconhecimento.

- Visão de Defesa **(Blue Team)**: Monitorar alterações inesperadas em registros TXT ou CNAME é fundamental para evitar falhas como o **Subdomain Takeover** ou o uso indevido de domínios em campanhas de e-mail maliciosas.

----

# 5 DNS Dumpster

O dig e o nslookup são ferramentas de interrogação direta: você precisa já saber o endereço exato para perguntar ao servidor DNS "quem é esse cara e qual é o IP dele?". Eles não "adivinham" e nem listam o catálogo inteiro do domínio.

E aqui entra o DNS Dumpster, que é para falar de algo que falta no `dig` e no `dslookup` que é essa falta que podemos encontrar em ferramentas como subfinder, o `crt.sh`, o `DNSDumpster` e o Google Dorking atuam na fase de **descoberta/mapeamento.**

### 1. DNSDumpster

O DNSDumpster é um agregador público de dados DNS. Ele pesquisa em caches de buscadores, bases de dados históricas e registros de certificados para levantar a estrutura do alvo.

**O que ele entrega:**

- Lista de subdomínios descobertos e seus respectivos endereços IP.
- Geolocalização dos servidores.
- Registros adicionais (MX, TXT, CNAME).
- Mapeamento Visual: Gera um gráfico interativo mostrando a relação entre os subdomínios, IPs e servidores de e-mail.
- Vantagem: É 100% passivo — **ele não faz brute-force** na rede do alvo, **apenas consulta bases de dados** existentes.

## 2. Certificate Transparency (CT) Logs (crt.sh)
Atualmente, o método passivo mais poderoso para descoberta de subdomínios.

**Como funciona:**

- Desde ~2015, toda Autoridade Certificadora (CA) é obrigada a registrar publicamente qualquer certificado SSL/TLS (HTTPS) emitido para um site. Esse registro fica em logs públicos auditáveis.

- O "Pulo do Gato" (SAN Field):
Dentro do certificado existe o campo Subject Alternative Name (SAN), que lista todos os subdomínios cobertos por aquele certificado (ex: `blog.tryhackme.com`, `store.tryhackme.com`).

- Como consultar no crt.sh:
Acesse [https://crt.sh](https://crt.sh) e busque utilizando o caractere coringa `%`:

%.tryhackme.com

(O `%` funciona como wildcard para trazer qualquer subdomínio atrelado a esse nome).

----

# Task 6 Shodan.io (TryhHackMe)

> **Conceito Chave:** O **Shodan.io** é um mecanismo de busca voltado para dispositivos conectados à Internet. Ele permite mapear servidores, portas abertas, banners de serviços e tecnologias de um alvo de forma 100% passiva, sem disparar nenhum pacote diretamente contra a infraestrutura investigada.

---

## O que é o Shodan e como ele funciona?

Diferente de buscadores tradicionais como o Google (que indexam o conteúdo HTML de páginas web), o Shodan **varre a internet pública** continuamente coletando **banners e respostas de portas e serviços abertos** em dispositivos (servidores, roteadores, câmeras, sistemas industriais e dispositivos IoT).

### Informações extraídas de um Host no Shodan:
* **Endereço IP e ASN (Autonomous System Number):** Identifica o bloco de rede e a topologia.
* **Provedor de Hospedagem / Organização:** Revela a infraestrutura por trás do domínio (ex: Cloudflare, AWS, DigitalOcean).
* **Localização Geográfica:** País e cidade aproximada do servidor.
* **Portas Abertas & Banners:** Detalhes do serviço ativo e versões de software (ex: versão do Apache, Nginx, SSH).
* **Tags:** Identificadores como `cdn` ou `vuln` (quando há vulnerabilidades conhecidas associadas à versão detectada).

---

## Filtros de Busca Essenciais (Search Query Fundamentals)

Para refinar as pesquisas no Shodan, utiliza-se sintaxes de filtros específicos:

| Filtro | Descrição | Exemplo de Uso |
| :--- | :--- | :--- |
| `hostname:` | Filtra por um nome de host específico | `hostname:tryhackme.com` |
| `org:` | Filtra pelo nome da organização proprietária | `org:"TryHackMe"` |
| `port:` / `country:` | Combina portas específicas e localização geográfica | `port:443 country:US` |
| `http.component:` | Identifica componentes da stack de tecnologia | `http.component:"wordpress"` |

---

## Estatísticas e Mapeamento de Serviços

Na barra lateral esquerda do Shodan, o menu de estatísticas permite analisar o cenário global de serviços expostos:

* **Top Countries:** Ranking dos países com maior número de hosts ativos para determinado serviço/tecnologia.
* **Top Ports:** As portas mais comuns em que um serviço específico (como Apache ou Nginx) está operando.

---

## Visão de Defesa (Blue Team Perspective)

A monitoria contínua no Shodan é uma prática essencial para equipes de defesa:
* **Identificação de Shadow IT:** Localização de servidores de teste esquecidos ou máquinas não autorizadas criadas na nuvem.
* **Mitigação de Exposição:** Detecção prévia de portas críticas expostas publicamente (ex: RDP, SSH, Bancos de Dados) e serviços desatualizados antes que sejam explorados.

---

## Alternativa de Fonte Passiva
* **Censys.io:** Plataforma similar ao Shodan que fornece dados detalhados de hosts e certificados digitais, ideal para cruzamento de dados na fase de reconhecimento.
