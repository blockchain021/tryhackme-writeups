## This room will show you examples of popular websites and services that can be used to gather information for a variety of cyber security purposes, both offensive and defensive.

# 2 Shodan 

<img width="1920" height="868" alt="image" src="https://github.com/user-attachments/assets/5a612068-8a04-441c-b564-10cd7b10af35" />

### Na prática, o **Shodan escaneia qualquer coisa com o IP público e uma porta aberta respondendo**, incluido:

- Roteadores, switches, firewalls (equipamento de rede)
- Sistemas de controle industrial (SCADA/ICS) — tipo sistemas que controlam usinas, estações de tratamento de água, etc.
- Câmeras de trânsito e câmeras de segurança
- Servidores web, FTP, banco de dados expostos
- Dispositivos IoT propriamente ditos (geladeiras, TVs smart, babás eletrônicas...)
- Até coisas mais "assustadoras" tipo painéis de controle de semáforos ou sistemas de automação predial

A definicação mais correta seria: **O shodan é um motor de busca (assim como Google, DuckDuckGo, Bing, Yahoo e etc) para buscar dispositivos conectados à internet**, e o **>IoT<** é só uma fatia desse universo, não quer dizer que seja apenas IoT. 

<span style="color:red;">IMPORTANT:</span> O Shodan deve ser usado na fase de **Passive Recon / Passive Information Gathering**, 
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
Passive Recon. <span style="color:red;" **(essa informação será mudada de lugar a longo prazo)** </span>

# 3 VírusTotal

# 4 Vunerabilites Databases (CVE)

# 5 Technical Documentation (MAN)

# 6 GitHub

