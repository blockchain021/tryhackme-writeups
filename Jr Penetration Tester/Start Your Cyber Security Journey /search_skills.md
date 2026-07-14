# 1 This room will show you examples of popular websites and services that can be used to gather information for a variety of cyber security purposes, both offensive and defensive.

# 2 Shodan 

<img width="1920" height="868" alt="image" src="https://github.com/user-attachments/assets/5a612068-8a04-441c-b564-10cd7b10af35" />

### Na prática, o **Shodan escaneia qualquer coisa com o IP público e uma porta aberta respondendo**, incluido:

- Roteadores, switches, firewalls (equipamento de rede)
- Sistemas de controle industrial (SCADA/ICS) — tipo sistemas que controlam usinas, estações de tratamento de água, etc.
- Câmeras de trânsito e câmeras de segurança
- Servidores web, FTP, banco de dados expostos
- Dispositivos IoT propriamente ditos (geladeiras, TVs smart, babás eletrônicas...)
- Até coisas mais "assustadoras" tipo painéis de controle de semáforos ou sistemas de automação predial

## Shodan Filtros e Exemplos

**country:IE**
>IE é o código de país ISO 3166-1 alpha-2 para Ireland (Irlanda). Cada país tem um código de 2 letras padronizado internacionalmente:
>- US = Estados Unidos
>- BR = Brasil
>- IE = Irlanda
>- GB = Reino Unido
>- DE = Alemanha

- **port**
>É a porta específica. O exemplo deles foi port:22, que é a porta padrão do SSH (acesso remoto/administração de servidores) — não é HTTP/HTTPS nesse caso. Mas sim, poderia ser port:80, port:443, port:21 (FTP), etc.

- **hostname**
>Quando você usa **hostname:empresa.com** no Shodan, você tá buscando por tudo relacionado àquele domínio — incluindo o domínio raiz e possíveis subdomínios que o Shodan tenha indexado.
Então sim: usar hostname: = buscar pelo domínio da empresa, é exatamente essa a ideia.

- **org**
>Refere-se à organização dona daquele range de IP — ou seja, a empresa/entidade que "possui" aqueles endereços IP. Isso geralmente é registrado num identificador chamado ASN (Autonomous System Number).
>
>No exemplo, AS7224 é o ASN da Amazon Web Services. Ou seja, se você buscar org:"Amazon Web Services" ou usar o ASN diretamente, o Shodan te retorna apenas dispositivos/servidores hospedados dentro da infraestrutura da AWS.
>
>  Isso é super útil em pentest porque, se você tá investigando uma empresa que hospeda tudo na AWS, você consegue escopar a busca só pra dentro dos ranges de IP daquele provedor específico (embora isso ainda inclua outros clientes da AWS, então você combinaria com outros filtros pra refinar mais, tipo hostname).

A definicação mais correta seria: **O shodan é um motor de busca (assim como Google, DuckDuckGo, Bing, Yahoo e etc) para buscar dispositivos conectados à internet**, e o **>IoT<** é só uma fatia desse universo, não quer dizer que seja apenas IoT. 

##**IMPORTANT**## O Shodan deve ser usado na fase de **Passive Recon / Passive Information Gathering**, 
mesmo que pareça "ativo" por mostrar portas e serviços abertos. Isso porque, ao usar 
o Shodan, você está consultando um **banco de dados de terceiros** que já fez o scan 
anteriormente — o tráfego nunca sai da sua máquina em direção ao alvo diretamente.

**Fluxo de uma consulta no Shodan:**

Você → Shodan (banco de dados já indexado) → resultado

**Fluxo de Active Recon (ex: Nmap direto no alvo):**
Você → Alvo diretamente → resultado

### Casos de uso práticos:

- Descobrir serviços/portas expostos de um alvo **sem gerar tráfego direto** nele
- Encontrar dispositivos esquecidos ou "shadow IT" (infraestrutura que a empresa nem 
  sabe que está exposta)
- Identificar sistemas desatualizados ou vulneráveis pelo banner do serviço 
  (versão de software, por exemplo)
- Mapear a superfície de ataque de um alvo antes de partir pra active recon
- Buscar por vazamentos de configuração (bancos de dados sem autenticação, 
  paineis administrativos expostos, etc.)

### Por que classificar como Passive e não Active:

O que define passive vs active **não é o tipo de informação encontrada**, e sim 
**como ela foi obtida**. Como quem gerou o tráfego pro alvo foi o crawler do Shodan 
(não você, e não em tempo real), o alvo não tem como saber que você fez aquela 
consulta — não fica log, não fica rastro. Isso é a característica central de 
Passive Recon. ## **(essa informação será mudada de lugar a longo prazo)** ##

# 3 VírusTotal

O VirusTotal reúne resultados de mais de 70 mecanismos de antivírus e scanners de sites em uma única interface

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/ab277956-78ae-4778-8e98-027f69c95bb0" />

#### Resumindo o que ele faz: 

Podemos submeter 4 tipos de coisa: 
- **Arquivo** (upload direto)
- **URL** (link suspeito)
- **Domínio**
- **Hash de arquivo** (uma "impressão digital" única do arquivo, tipo MD5/SHA256 — isso é útil quando você não quer/pode upar o arquivo inteiro, só verificar se aquele hash específico já foi visto antes)

Apesar disso, não é uma interface para ser usada como muleta. O porquê:
1. **Falsos positivos** → às vezes um arquivo legítimo é marcado como malicioso por engines mais "paranoicas" ou por heurística ruim
2. **Falsos negativos** → malware novo ou muito bem ofuscado pode passar batido por todas as engines, especialmente ameaças "zero-day" que ninguém documentou ainda
3. **Não é definitivo, é um "consenso"** → como o próprio texto do THM disse, é uma general consensus (consenso geral), não uma verdade absoluta. Se 2 de 70 engines marcarem como malicioso, pode ser falso positivo. Se 60 de 70 marcarem, é bem mais confiável que seja malicioso de fato.

## Onde ele se encaixa no OSINT/Passive Recon:

- Sim, é Passive Recon também — você está consultando um banco de dados/serviço de terceiros (assim como o Shodan), sem interagir diretamente com o "alvo" (seja lá o arquivo, domínio ou URL que você tá analisando).
  
- Um detalhe interessante: o VirusTotal é usado tanto em contexto ofensivo (pentest — verificar se um domínio/IP do alvo já foi flagado como malicioso, por exemplo) quanto em contexto defensivo/blue team (analisar um arquivo suspeito recebido por e-mail antes de abrir, verificar um link de phishing, etc.). É uma ferramenta bem versátil nesse sentido.

- Curiosidade: quando você submete um arquivo pro VirusTotal, ele fica público no banco de dados deles (outras pessoas podem ver que aquele hash foi submetido). Por isso, em pentest profissional, muita gente evita subir arquivos sensíveis/proprietários diretamente lá — prefere calcular o hash localmente e buscar só pelo hash, sem upar o arquivo em si. Isso evita vazar informação sobre arquivos internos de uma empresa-alvo (ou até vazar seu próprio payload de teste, alertando o alvo).

# 4 Vunerabilites Databases (CVE)

**O CVE (Common Vulnerabilites and Exposures)** é descrito como o mais próximo que a indústria tem de um **"dicionário universal"** de v**ulnerabilidades conhecidas. **

<img width="768" height="1024" alt="image" src="https://github.com/user-attachments/assets/2afbf9a1-fe3c-4d8a-a9c0-535e2b488026" />

**Formato do Identificador:**

Cada vulnerabilidade confirmada recebe um ID único no formato **CVE-ANO-NÚMERO**, como no exemplo dado: **CVE-2025-55182**.

**Apelidos (monikers):**
Se a vulnerabilidade for impactante o suficiente, ela pode ganhar um nome próprio além do código — o texto cita como exemplos Heartbleed, React2Shell e Log4Shell.

**CVSS (a pontuação):**
Essas vulnerabilidades recebem uma nota (CVSS) baseada em fatores como:

**Impact (Impacto)** → que estrago a vulnerabilidade pode causar
**Complexity (Complexidade)** → se é fácil ou difícil de explorar
**Availability (Disponibilidade)** → qual a probabilidade de alguém conseguir explorar

Organizações usam essa pontuação pra **priorizar riscos**, corrigindo primeiro o que tem nota mais alta.

<img width="456" height="537" alt="image" src="https://github.com/user-attachments/assets/99024ded-f6f1-4a5d-a754-cadef7d4e960" />

Veja aqui os detalhes sobre: [Análise Técnica de Vulnerabilidades: Do Registro CVE ao Exploit Prático (Estudo de Caso Log4Shell)](log4shell-writeup.md) para entender a falha detalhadamente.

## **A importância do CVE:**

Os identificadores servem como um **ponto de referência** comum entre fornecedores, pesquisadores, ferramentas de segurança e documentação — garantindo que todo mundo, ao discutir uma vulnerabilidade, esteja falando exatamente da **mesma coisa.**

**ExploitDB:**
Sites como o **ExploitDB** reúnem essas informações junto com **PoCs (Proof of Concepts)** — scripts capazes de **demonstrar na prática** que aquela vulnerabilidade existe e pode ser explorada.
<img width="2244" height="500" alt="image" src="https://github.com/user-attachments/assets/f87821d7-4828-49de-954c-9a145c072181" />

## Se encaixa como OSINT/Passive Recon

Consultar CVE, CVSS, ExploitDB — tudo isso é Passive Recon/OSINT, pelo mesmo motivo de sempre: você está consultando bases de dados públicas já existentes, sem gerar nenhuma interação direta com o alvo.

- Buscar CVE/CVSS/PoC de uma vulnerabilidade → 100% Passive Recon (você só está pesquisando informação pública)
- Executar o PoC (o exploit) contra o alvo de verdade → isso já vira Active Recon (ou até "exploitation", uma fase seguinte), porque aí sim você está gerando tráfego direto e interagindo com o sistema do alvo

# 5 Technical Documentation (MAN)

# 6 GitHub

