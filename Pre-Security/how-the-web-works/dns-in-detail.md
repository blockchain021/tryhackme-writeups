# DNS (Domain Name System) - Guia de Referência

## 1. Conceito Fundamental
O DNS funciona como a "tradudor" da Internet, traduzindo nomes legíveis (ex: tryhackme.com) para endereços IP (ex: 104.26.10.229), endereço esse que se você botar na aba da URL, vai ser a mesma coisa que escrever (tryhackme.com), porém, para facilidade no dia a dia, podemos apenas escrever os nomes legíveis que da certo.

> **Nota:** Não oferece anonimato ou bypass de geobloqueio por padrão.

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
