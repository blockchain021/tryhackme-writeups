# DNS (Domain Name System) - Guia de Referência

## 1. Conceito Fundamental

DNS = *Domain Name System*, o sistema que traduz nomes (ex: `tryhackme.com`) em endereços IP (ex: `104.26.10.229`).

Antes de qualquer coisa acontecer com o servidor web, existe uma consulta a um **servidor DNS** pra descobrir o IP correspondente àquele domínio. Esse processo é super rápido (milissegundos), e ainda conta com cache pra acelerar mais.

Sempre que um sistema, programa ou comando tenta se comunicar usando um nome legível (hostname/domínio) em vez do IP direto, o sistema operacional é **obrigado** a fazer uma requisição DNS antes de enviar qualquer dado de rede.

**Fluxo em duas fases:**
1. **Resolução DNS** — o navegador pergunta "qual o IP de `tryhackme.com`?", o DNS responde o IP, e essa conversa **termina ali**.
2. **Requisição web (HTTP/HTTPS)** — só depois disso o navegador abre uma conexão **diretamente** com o servidor que tem aquele IP (rodando Nginx, Apache, etc.) e baixa HTML, CSS, JS.

> O DNS não intercepta nem participa da troca de dados em si — ele só entrega o IP e "sai de cena". É mais correto dizer que ele fica **antes** da requisição web, não **no meio** dela (isso daria a entender que ele atua como um proxy durante o tráfego, o que não é o caso).

> Não oferece anonimato ou bypass de geobloqueio por padrão.

---

## 2. Registros vs. Requisição

- **Requisição DNS** é a ação genérica de perguntar algo ao DNS — existe independente do tipo de registro.
- **Registro DNS** é o tipo específico de dado armazenado/pedido nessa consulta (o `QTYPE`).

> O servidor DNS é sempre o mesmo; o sistema de nomes é um só. A diferença é a "gaveta" (o tipo de registro) que você abre dentro dele pra pegar a informação que precisa.

Cada domínio configura seus registros de forma independente — não existe regra de "se tem A, tem os outros também". É preciso consultar/saber especificamente o que cada domínio possui.

---

## 3. Hierarquia de Domínios

- **TLD (Top-Level Domain):** a última parte (`.com`, `.org`, `.br`).
  - *gTLD:* genéricos (comercial, organização).
  - *ccTLD:* geográficos (país de origem).
- **SLD (Second-Level Domain):** o nome do domínio propriamente dito (ex: `tryhackme` em `tryhackme.com`).
- **Subdomínio:** prefixo que segmenta o domínio (ex: `admin` em `admin.tryhackme.com`).
  - *Regra:* até 253 caracteres totais.

---

## 4. Principais Tipos de Registro

| Registro | Função | Exemplo prático |
| :--- | :--- | :--- |
| **A** | Endereço IPv4 | `tryhackme.com` → `104.26.10.229` |
| **AAAA** | Endereço IPv6 | Mesma função do A, versão IPv6 |
| **CNAME** | Aponta um domínio pra **outro nome** (alias), não pra um IP direto | `blog.loja.com` → `servidores.wix.com` |
| **MX** | Servidor responsável pelo **e-mail** do domínio (com prioridade) | Envio pra `contato@loja.com` consulta o MX antes de entregar |
| **NS** | Diz quem é a **autoridade** responsável por responder qualquer pergunta sobre o domínio | `loja.com` → `ana.ns.cloudflare.com` |
| **TXT** | Informações de texto livre — verificação de domínio, SPF/DKIM/DMARC (anti-spoofing de e-mail) | `v=spf1 include:_spf.google.com ~all` |
| **SOA** | Metadados administrativos da zona (servidor primário, e-mail do admin, versão/refresh) | Usado por servidores secundários pra saber quando sincronizar |
| **PTR** | O "reverso" do A — traduz IP → nome | Servidor de e-mail confere a origem de uma conexão |
| **SRV** | Aponta onde está um serviço específico, incluindo porta | `sip.loja.com:5061` |

**Regra importante:** um nome que tem CNAME **não pode** ter nenhum outro registro (A, MX, etc.) ao mesmo tempo. Por isso o domínio raiz (`loja.com`) normalmente usa **A**, não CNAME — CNAME costuma aparecer em subdomínios que dependem de serviços terceiros (Wix, CDN, e-mail terceirizado).

---

## 5. O Fluxo de Resolução

Quando você digita uma URL, a consulta segue esta ordem até achar o servidor autoritativo:

1. **Cache local** — memória do próprio SO.
2. **Servidor recursivo** — geralmente do ISP ou DNS público (`8.8.8.8`).
3. **Servidor raiz (root)** — direciona pro TLD correto.
4. **Servidor TLD** — direciona pro nameserver do domínio.
5. **Servidor autoritativo** — o "dono" do registro, que retorna o dado final.

---

## 6. Passive Recon x Active Recon

O critério não é se a informação é pública ou não — é **pra quem a requisição é enviada**.

- **Passivo:** a informação já está catalogada em uma fonte terceira (crt.sh, Shodan, VirusTotal...). O alvo nunca recebe nenhuma requisição sua e não sabe que você está olhando.
- **Ativo:** a requisição chega fisicamente até a infraestrutura do alvo (ex: `dig` direto no DNS autoritativo dele, ou uma conexão HTTP real). Gera log no alvo, mesmo que o dado obtido seja público.

### Ferramentas (ProjectDiscovery)

**Subfinder — enumeração passiva de subdomínios**
- Não testa nomes por força bruta contra o alvo; consulta fontes externas que já catalogaram esses dados:
  - **Certificate Transparency Logs** (crt.sh, Censys) — todo certificado SSL emitido fica registrado publicamente.
  - **OSINT/motores de busca** (Shodan, VirusTotal, SecurityTrails).
  - **Arquivos históricos** (Wayback Machine, Common Crawl).
- Resultado: lista de subdomínios candidatos, sem gerar tráfego no alvo.

**httpx — probing ativo de hosts**
- Testa, host por host, se há um servidor HTTP/HTTPS respondendo de verdade.
- Coleta: status code, título da página, tecnologia detectada, tamanho da resposta, IP, dados de certificado.
- É **ativo** porque conecta diretamente na infraestrutura do alvo (gera log, mesmo sendo uma requisição simples).

**Pipeline típico (passivo → ativo):**
```bash
subfinder -d loja.com -silent | httpx -silent -status-code -title
```

> httpx gera tráfego real no alvo — só rodar contra domínios com autorização explícita (ambiente próprio, TryHackMe/HackTheBox, ou escopo de bug bounty).

---

## Dicas de Estudo/Exploração
- **Ferramentas úteis:** `dig`, `nslookup`, `host`.
- **Conceitos de segurança:** DNS Cache Poisoning; enumeração de subdomínios (crucial para Pre-Security/Pentest).
- Conteúdo mais profundo de `dig` & `nslookup` em [Módulo de Passive Recon](/Jr%20Penetration%20Tester/Network%20Reconnaissance/Passive%20Recon.md), seguido de resolução da ROOM.
