# Google Dorking se encaixa em **OSINT / Passive Recon** 

- você coleta informações sem interagir diretamente com o alvo.

## Como o google funciona por baixo

O Google não busca a internet em tempo real. Ele usa **Crawlers/Spiders** — bots que ficam navegando pela web automaticamente, seguindo links e coletando conteúdo — e armazena tudo isso num índice próprio. Quando você pesquisa algo, o Google busca nesse índice, não na internet diretamente.


## Por que isso importa para Pentest?

Tudo que um Crawler indexou fica armazenado nos servidores do Google — incluindo coisas que não deveriam ser públicas, como arquivos expostos, painéis de login, câmeras abertas e dados vazados.
O Google Dorking usa **operadores avançados de busca** para encontrar exatamente essas informações — algo que uma wordlist comum de ataque não conseguiria, pois dependeria de você já saber onde procurar.

----

## Relevância

Como o alvo nunca sabe que você está pesquisando sobre ele, o Google Dorking é **Passive Recon puro** — uma das ferramentas mais poderosas na fase de reconhecimento de um pentest.

# Lets Learn About Crawlers (Como os crawlers funcionam)

## **Primeiro fluxo - passo a passo**

<img width="671" height="260" alt="image" src="https://github.com/user-attachments/assets/3fadc695-ff65-4c2e-9dac-78ebeb6e72ac" />

## Como eles descobrem conteúdo?
1. Pure Discovery
O crawler visita uma URL e coleta informações sobre o tipo de conteúdo daquele site — texto, imagens, vídeos, etc.
2. Seguindo links
O crawler pega todos os links encontrados num site e vai visitando um por um — e nos sites desses links, encontra mais links, e vai seguindo infinitamente.
  > O texto compara com um vírus (**eu prefiro comparar com um worm, já que ele que se espalha de máquina em máquina sozinho**) — e é uma analogia perfeita. Um vírus se espalha de máquina em máquina, **o crawler se espalha de link em link**.

## O que ele faz ao chegar num site?
Ao chegar em **ex:**`mywebsite.com´ ele:

Lê todo o conteúdo da página
Extrai **keywords** (palavras-chave)
Registra imagens e outros dados
Manda tudo de volta pro Search Engine pra ser indexado

Por que isso importa pro Google Dorking?
Tudo que o crawler indexou fica guardado — **inclusive conteúdo sensível** que o dono do site talvez nem soubesse que estava exposto.

# Continuação do fluxo anterior — agora do lado do usuário pesquisando:

<img width="675" height="358" alt="image" src="https://github.com/user-attachments/assets/34afaa48-231e-4ecb-8f45-1db583d2750f" />

## O ponto principal

O Google não vai na internet quando você pesquisa — ele **consulta o índice que os crawlers** já montaram.

**Por isso:**
- Se um site foi **crawleado** e tinha "**Pears**" → aparece no resultado
- Se um site **nunca foi crawleado** → não aparece, mesmo existindo

**Então o caminho fica:**

Crawler  →  coleta tudo  →  manda pro Google
Google  →  armazena no próprio índice
Usuário pesquisa  →  Google busca no índice dele

> O Crawler é só o "guardinha coletor" — quem guarda de fato é o **Google/Search Engine.**

## Por que isso importa pro Dorking?

> Se um arquivo sensível foi crawleado pelo Google **UMA VEZ — ele fica no índice. Mesmo que o dono do site delete depois, pode ainda aparecer no cache do Google.**

## O ponto chave

O crawler não para em `mywebsite.com` — qualquer link que ele encontrar, ele vai seguir e indexar também.

**Outro exemplo**:

mywebsite.com colocou um link pra anotherwebsite.com
        ↓
Crawler seguiu esse link automaticamente
        ↓
anotherwebsite.com foi indexado sem o dono saber
        ↓
Agora qualquer pessoa no mundo pode achar via Google

> E se anotherwebsite.com tiver um painel de admin exposto, arquivos sensíveis, câmeras abertas — tudo isso agora é encontrável pelo Google Dorking, mesmo que o dono jure que "ninguém sabe que esse site existe".

<img width="421" height="341" alt="image" src="https://github.com/user-attachments/assets/9de639b8-b10b-4b09-810b-77c01f440756" />

-----

#  Problema da hierarquia

Usuário pesquisa "Tomatoes"
        ↓
Google encontra 3 sites com essa keyword
        ↓
Qual aparece primeiro? Qual aparece por último?

**Por que não é simples?**

Sites na vida real não se chamam `website1.com`, `website2.com` — não tem uma ordem lógica de nome pra seguir.
E muitos sites podem ter a **mesma keyword** — então quem decide a hierarquia?

Isso é o famoso **SEO (Search Engine Optimization)** — e o Google usa um algoritmo chamado PageRank pra decidir quem aparece primeiro, baseado em fatores como:

- Quantos outros sites linkam pra aquele site
- Relevância do conteúdo
- Autoridade do domínio

-----

# SEO — Search Engine Optimisation

## O que é?

SEO é o conjunto de fatores que determina qual site aparece primeiro no Google quando **vários sites têm a mesma keyword**.
Funciona como um **sistema de pontuação** — quanto mais pontos, **mais alto na hierarquia**.

----

**O que influencia a pontuação?**

- **Responsividade** → o site funciona bem em Chrome, Firefox, celular?
- **Facilidade de crawling** → o crawler consegue navegar facilmente pelo site? Tem Sitemap?
- **Keywords relevantes** → o site tem as palavras que as pessoas pesquisam?

----

**Pontos importantes**

- Os algoritmos são **secretos** — Google não revela exatamente como pontua
- Mas você pode **pagar** pra aparecer primeiro — links patrocinados (**Com Google ADS**)
- Existem ferramentas que analisam o SEO do seu site — a imagem mostra o Google **PageSpeed**
<img width="1258" height="308" alt="image" src="https://github.com/user-attachments/assets/3ab10222-d6dd-47b6-ad2e-7df3ea2db8ef" />

> Sites mal otimizados, esquecidos ou mal configurados podem **ter conteúdo sensível indexado** que nunca apareceria numa busca normal — mas com os operadores certos do Google Dorking, a gente encontra.

----

# Robots.txt — Quem regula os Crawlers?

**O problema**
O Crawler quer indexar **tudo** — mas nem tudo deve ser indexado.

Exemplo clássico:
/admin
/login
/painel-secreto
/backup

Se o Google indexar essas páginas, qualquer pessoa pode achar via busca.

---

**A solução — Robots.txt**
É um arquivo que o dono do site coloca no servidor dizendo pro Crawler:

>_"Você pode indexar isso, mas NÃO pode indexar aquilo."_

-----

### **Por que isso importa pro Google Dorking?**

Aqui fica bizarro — o ´robots.txt´ **é um arquivo público, qualquer um pode ler**.
Então quando um pentester acha o ´robots.txt´ de um site, ele encontra justamente a lista de coisas que o dono não quer que ninguém ache — um mapa do que está sendo escondido.

site.com/robots.txt  →  lista de páginas "proibidas"
                     →  mapa de áreas sensíveis do site

----

# Beepboop - Robots.txt - Explicação do arquivo

<img width="451" height="118" alt="image" src="https://github.com/user-attachments/assets/6d4ca303-1c16-422f-b7ea-fd0a97d850bb" />

**Linha por linha**
User-agent:``*`` 
Define qual crawler essa regra se aplica.
O ``*`` **significa todos** — **Google, Bing, DuckDuckGo,** todos obedecem essa regra.

Poderia ser específico:

User-agent: Googlebot ← só pro crawler do Google
User-agent: Bingbot ← só pro crawler do Bing

`Allow: /`
Permite que o crawler indexe tudo a partir da raiz do site.
`Sitemap: http://mywebsite.com/sitemap.xml`
Aponta pro arquivo **Sitemap** — que é basicamente um mapa de todas as páginas do site, facilitando o trabalho do crawler.

---

## O oposto — bloqueando páginas

User-agent: `*`
Disallow: /admin
Disallow: /backup

 E como vimos antes — esse ``Disallow`` é justamente o mapa do tesouro pro pentester. O dono tenta esconder, mas acaba revelando que essas pastas existem.

Allow: /        ← "pode indexar tudo aqui"
Disallow: /admin    ← "não mexa aqui"

---

## Robots.txt — Exemplos avançados

<img width="405" height="141" alt="image" src="https://github.com/user-attachments/assets/8a96bc70-bf05-4336-b64e-f4b3bac8bc34" />

O que acontece:

- Todo crawler pode acessar o site
- /super-secret-directory/ → **bloqueado completamente**
- /not-a-secret/ → **liberado**, mas /not-a-secret/but-this-is/ → **bloqueado**

> O crawler entende hierarquia de pastas — bloqueando uma subpasta, a pasta pai continua acessível.

- /not-a-secret/          ✅ indexado
- /not-a-secret/arquivo   ✅ indexado
- /not-a-secret/but-this-is/   ❌ bloqueado

<img width="327" height="143" alt="image" src="https://github.com/user-attachments/assets/d270646e-14f2-4b3e-8623-b2dd3056362e" />

User-agent: Googlebot

Allow: /

-----

User-agent: msnbot

Disallow: /

O que acontece:

**Googlebot** → pode indexar tudo ✅
**msnbot** (Bing) → bloqueado completamente ❌

OBS: O crawler lê o caminho da esquerda pra direita — e só para onde você mandar parar. **(Por isso no recon, quando você vê um Disallow com um caminho longo assim, você sabe exatamente qual subdiretório o dono está tentando esconder — não a pasta pai, mas aquele caminho específico.)**
----

**Conceito importante — Blacklisting**
O Robots.txt funciona por **blacklist** — por padrão o crawler indexa tudo. Você só lista o que quer bloquear.

Pro pentester isso é ouro — qualquer ``Disallow`` é uma pista de onde estão as coisas interessantes.

----

# Bloqueando arquivos por extensão com Regex

<img width="389" height="140" alt="image" src="https://github.com/user-attachments/assets/a0a0da65-f6d2-4be8-9c05-11cf2e632bbb" />

> Disallow: /*.ini$

**Quebrando isso:**
/*      ← qualquer diretório ou subdiretório
.ini    ← com essa extensão
$       ← fim do nome do arquivo (regex)

Ou seja — nenhum arquivo ``.ini`` em lugar nenhum do site será indexado.

----

Por que ``.ini`` é sensível?
Arquivos ``.ini`` são arquivos de configuração — podem conter:

**- Senhas de banco de dados
- chaves de API
- configurações do servidor
- credenciais de acesso**

**Outros formatos sensíveis que você pode pensar?**

.env        ← variáveis de ambiente, chaves, senhas
.config     ← configurações
.sql        ← dump de banco de dados
.bak        ← arquivos de backup
.log        ← logs do sistema
.xml        ← configurações
.json       ← pode conter chaves de API

 No Google Dorking, a gente usa justamente ``filetype:`` pra procurar esses arquivos expostos:
- filetype:env password
- filetype:sql site:alvo.com

Exemplos: 

Disallow: ``/*.env$``     ← não indexa variáveis de ambiente = O .env é um dos arquivos mais visados em pentest e bug bounty — é onde desenvolvedores guardam: **( DB_PASSWORD=senha123
API_KEY=chave-secreta
SECRET_KEY=token-privado) **

- Disallow: ``/*.env$``     ← variáveis de ambiente (senhas, chaves de API)
- Disallow: ``/*.sql$``     ← dumps de banco de dados
- Disallow: ``/*.log$``     ← logs do sistema
- Disallow: ``/*.bak$``     ← arquivos de backup
- Disallow: ``/*.conf$``    ← configurações de sistema Unix/Linux
- Disallow: ``/*.ini$``    ← configurações de sistema Windows
- Disallow: ``/*.xml$``     ← arquivos de configuração XML
- Disallow: ``/*.json$``    ← pode conter chaves de API e tokens

> O robots.txt é público por definição — tem que estar na raiz do site pra o crawler encontrar. Ou seja, qualquer pessoa, não só crawlers, pode acessar diretamente pelo navegador.
> O robots.txt é público por definição — tem que estar na raiz do site pra o crawler encontrar. Ou seja, qualquer pessoa, não só crawlers, pode acessar diretamente pelo navegador.
> O robots.txt é público por definição — tem que estar na raiz do site pra o crawler encontrar. Ou seja, qualquer pessoa, não só crawlers, pode acessar diretamente pelo navegador.

# EXEMPLO: 
``https://alvo.com/robots.txt`` Puxa o arquivo, lê os ``Disallow`` e já tem um mapa do que o dono está tentando esconder.

---

# Sitemaps — Explicação

**O que é?** 

É literalmente um mapa do site — **lista todas as páginas e rotas do site em formato XML**

facilitando o trabalho do crawler. Ou seja, o Sitemap é um arquivo XML que fica na raiz do site.**Basicamente uma lista de URLs que o dono quer que o crawler visite.**

A analogia do texto é boa:

- Sem Sitemap  →  Crawler adivinha, segue links, pode perder páginas
- Com Sitemap  →  Crawler já tem o mapa completo, só precisa scraping

O texto compara com **wordlist** — em vez de ficar tentando adivinhar URLs, você já tem a lista pronta.


Estrutura visual do Sitemap:


```text
Home/
├── Sobre
├── Contato
└── Produtos/           <-- [Diretório Exposto]
    ├── Produto A
    └── Produto B
```

**Por que importa pro SEO?**

Quanto mais fácil pro crawler navegar, maior a pontuação SEO — o site aparece mais alto nos resultados.

**Por que importa pro recon?**

O sitemap.xml é público e te entrega todas as páginas do site de bandeja — incluindo páginas que não estão linkadas em lugar nenhum visível.

https://alvo.com/sitemap.xml
Uma das primeiras coisas a verificar num recon. ✅


sitemap.xml  →  guia o crawler  →  crawler indexa tudo certinho → site bem indexado → SEO mais alto → aparece primeiro no Google

"**search engines são preguiçosos**" — quanto menos trabalho o crawler tiver pra achar o conteúdo, mais o Google recompensa o site com uma posição melhor nos resultados.

-----

# Task 6 - What is Google Dorking? 

É o uso de **operadores avançados** no Google para fazer buscas** muito mais específicas e poderosas** do que uma pesquisa normal.

### Operadores Úteis para Google Hacking / OSINT

| Operador | Função | Exemplo |
| :--- | :--- | :--- |
| `" "` | **Busca exata:** Encontra a frase exatamente como foi digitada. | `"admin login"` |
| `site:` | **Filtro de domínio:** Restringe os resultados a um site ou domínio específico. | `site:alvo.com` |
| `filetype:` | **Tipo de arquivo:** Filtra os resultados por extensões específicas (pdf, txt, xml, log). | `filetype:pdf` |
| `inurl:` | **Termo na URL:** Procura por palavras específicas contidas no endereço web. | `inurl:admin` |
| `intitle:` | **Termo no título:** Busca por palavras que aparecem no título da página web. | `intitle:"index of"` |
| `-` | **Exclusão:** Remove termos específicos dos resultados da busca. | `python -snake` |

### Por que o Google Hacking é poderoso no Pentest?

A combinação desses operadores permite expor superfícies de ataque e falhas de configuração que nunca apareceriam em uma busca comum. Isso transforma o motor de busca em uma ferramenta passiva de reconhecimento (OSINT).

#### Exemplos Práticos de Exploração:

*   **`site:alvo.com filetype:env`**
    *   **Impacto:** Vazamento de credenciais brutas. Arquivos `.env` costumam armazenar chaves de API, senhas de bancos de dados e chaves criptográficas em texto plano. ( E caso nesse caso termos um Disallow: /*.env$  →  Google NÃO indexou ) logo filetype:env site:alvo.com  →  NÃO acha nada), apenas se o ``dono`` esquecer de botar no ``robots.txt``
*   **`site:alvo.com inurl:admin`**
    *   **Impacto:** Descoberta de painéis de gerenciamento. Facilita ataques de força bruta, bypass de autenticação ou exploração de credenciais padrão (default).
*   **`site:alvo.com intitle:"index of"`**
    *   **Impacto:** Listagem de diretórios exposta (Directory Listing). Permite navegar pela estrutura de pastas do servidor e baixar arquivos internos que deveriam estar ocultos.

> O Google Dorking não é ilegal por si só — você está usando o índice público do Google. O que importa é o que você faz com a informação encontrada. E por isso ele é tão poderoso, ele expõe os erros e esquecimentos dos administradores. Ninguém configura tudo perfeitamente — e o Dorking encontra essas brechas.

----

## 🔍 Refinando Buscas com Google Dorking

### ⚡ O Poder do Operador `site:`
Mudar de uma busca genérica para uma busca cirúrgica reduz drasticamente o ruído de falsos positivos:

*   **`gchq news`** ──> 🔴 ~1.060.000 resultados (tudo misturado e sem foco)
*   **`site:bbc.co.uk gchq`** ──> 🟢 Apenas resultados indexados dentro do domínio da BBC.

> Você passa de 1 milhão de resultados irrelevantes para exatamente o que você precisa.

---

### 🛠️ Operadores Essenciais

| Operador | Função | Exemplo |
| :--- | :--- | :--- |
| `site:` | Limita a busca a um domínio ou subdomínio específico. | `site:bbc.co.uk` |
| `filetype:` | Filtra os resultados por extensões de arquivo específicas. | `filetype:pdf` |
| `cache:` | Exibe a versão da página salva nos servidores do Google (útil se o site original caiu). | `cache:alvo.com` |
| `intitle:` | Busca por palavras específicas contidas no título (`<title>`) da página. | `intitle:"index of"` |

#### 🔀 Combinando Operadores
A força do Dorking está na combinação lógica de termos:
*   **`site:bbc.co.uk filetype:pdf`**
    *   *Resultado:* Encontra todos os documentos PDF públicos da BBC, revelando relatórios e arquivos que não possuem links diretos na página principal.

---

### ⚠️ Arquivos Sensíveis Expostos (Exemplos Reais)

Abaixo estão as dorks utilizadas para encontrar arquivos que nunca deveriam estar públicos, acompanhadas do risco técnico que representam:

*   **`filetype:env` (Variáveis de Ambiente)**
    *   *Risco:* Contém credenciais em texto plano. É comum expor chaves de API (AWS, Stripe), senhas de banco de dados e chaves criptográficas (`APP_KEY`).
*   **`filetype:sql` (Banco de Dados)**
    *   *Risco:* Dumps de tabelas inteiras. Pode expor dados sensíveis de usuários (PII), hashes de senhas e estruturas internas de tabelas do sistema.
*   **`filetype:log` (Logs do Sistema)**
    *   *Risco:* Histórico de erros e tráfego. Frequentemente vazam tokens de sessão de usuários ativos, caminhos internos do servidor (`Full Path Disclosure`) e dados de debug.
*   **`filetype:bak` (Backups Antigos)**
    *   *Risco:* Cópias de segurança de códigos-fonte ou scripts (`index.php.bak`). Permite que o atacante baixe o código para analisar vulnerabilidades offline.
*   **`filetype:conf` (Configurações Linux/Servidores)**
    *   *Risco:* Arquivos como `httpd.conf` ou `nginx.conf`. Revelam a arquitetura interna do servidor, módulos ativos e portas ocultas.
*   **`filetype:xml` (Configurações XML)**
    *   *Risco:* Frequentemente usado em sistemas legados ou Java (`pom.xml`, `web.xml`). Expõe dependências desatualizadas vulneráveis e mapeamento de rotas internas.

---

### Aspectos Legais e Ética

O Google Dorking faz uso de **informações públicas e publicamente indexadas** pelos robôs de busca. A técnica em si é 100% legal e faz parte da fase de reconhecimento passivo (OSINT).

O limite da legalidade é definido pela sua **ação pós-descoberta**:
*   🟢 **Legal/Ético:** Identificar a exposição, documentar no relatório de Pentest e notificar o proprietário para correção (Responsible Disclosure).
*   🔴 **Ilegal:** Utilizar as credenciais encontradas no arquivo `.env` para acessar o banco de dados da empresa, baixar informações confidenciais ou pivotar para dentro da rede.

