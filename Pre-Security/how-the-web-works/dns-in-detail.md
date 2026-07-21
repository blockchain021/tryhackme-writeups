# DNS (Domain Name System) - Guia de Referência

## 1. Conceito Fundamental
- DNS = Domain Name System, é o sistema que traduz nomes (ex= tryhackme.com) em endereços IP, nesse caso (ex= 104.26.10.229).
Você digita a URL, e antes de qualquer coisa acontecer com o servidor web, existe uma consulta a um servidor DNS pra descobrir o IP correspondente àquele domínio.
- Esse processo é super rápido (geralmente na casa de milissegundos, e ainda tem cache pra acelerar mais).

> Sempre — sem exceção — que um sistema, programa ou comando tentar se comunicar usando um nome legível (hostname ou domínio) em vez de digitar o endereço IP direto, o sistema operacional é obrigado a fazer uma requisição DNS antes de enviar qualquer dado de rede.

> **Nota:** Não oferece anonimato ou bypass de geobloqueio por padrão.

1. Fase de resolução DNS — o navegador pergunta "qual é o IP de google.com?", o servidor DNS responde o IP, e essa "conversa" com o DNS termina ali.
2. **Fase de requisição web** (HTTP/HTTPS) — só depois disso o navegador abre uma conexão diretamente com o servidor que tem aquele IP, e aí sim baixa o HTML, CSS, JS, etc.

O DNS não intercepta nem participa da troca de dados em si — ele só entrega o IP e "sai de cena". É mais preciso dizer que ele fica antes da requisição web, não no meio dela. "No meio" dá a entender que ele continua ali atuando durante o tráfego, tipo um proxy, e não é isso que acontece.

## 2. Hierarquia de Domínios
* **TLD (Top-Level Domain):** A última parte (.com, .org, .br).
    * *gTLD:* Genéricos (comercial, organização).
    * *ccTLD:* Geográficos (país de origem).
* **SLD (Second-Level Domain):** O nome do domínio propriamente dito (ex: `tryhackme` em tryhackme.com).
* **Subdomínio:** Prefixo que segmenta o domínio (ex: `admin` em admin.tryhackme.com).
    * *Regra:* Até 253 caracteres totais.

## 3. Principais Tipos de Registro (Cheat Sheet)
| Registro | Função |
| :--- | :--- |
| **A** | Endereço IPv4 |
| **AAAA** | Endereço IPv6 |
| **CNAME** | Aponta um domínio para outro nome (Alias) |
| **MX** | Servidores de E-mail (com prioridade) |
| **TXT** | Informações de texto/verificação (SPF, DKIM, DMARC) |

## 4. O Fluxo de Resolução (Requisição)
Quando você digita uma URL, o processo segue esta ordem até encontrar o servidor autoritativo:
1. **Cache Local:** Memória do próprio SO.
2. **Servidor Recursivo:** Geralmente do ISP ou DNS público (8.8.8.8).
3. **Servidor Raiz (Root):** Direciona para o TLD correto.
4. **Servidor TLD:** Direciona para o Nameserver do domínio.
5. **Servidor Autoritativo:** O "dono" do registro que retorna o IP final.

---
## Dicas de Estudo/Exploração
* *Ferramentas úteis:* `dig`, `nslookup`, `host`.
* *Conceito de Segurança:* DNS envenenado (Cache Poisoning) ou enumeração de subdomínios (crucial para o seu aprendizado em Pre-Security/Pentest).
* Conteúdo mais profundo de `dig` & `nslookup` em [Módulo-de-Passive-Recon](/Jr%20Penetration%20Tester/Network%20Reconnaissance/Passive%20Recon.md) seguido de resolução de ROOM
