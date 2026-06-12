## Exercício Prático: Consulta DNS em website.thm com nslookup

Para estas consultas, utilizei a ferramenta de terminal `nslookup` para investigar as configurações públicas de DNS do domínio do laboratório.

### 1. CNAME de shop.website.thm
* **Comando:** `nslookup -type=CNAME shop.website.thm`
* **Resultado:** 
  ```text
  shop.website.thm canonical name = shops.myshopify.com
  ```
* **Aprendizado:** O CNAME (Canonical Name) funciona como um apelido. O DNS indica que o endereço aponta para a infraestrutura da Shopify (`shops.myshopify.com`).

### 2. TXT record de website.thm
* **Comando:** `nslookup -type=TXT website.thm`
* **Resultado:** 
  ```text
  website.thm text = "THM{oculto}"
  ```
* **Aprendizado:** Registros TXT armazenam textos e metadados. Neste ambiente de CTF (Capture The Flag), foi utilizado para esconder a Flag do desafio.

### 3. Prioridade do registro MX
* **Comando:** `nslookup -type=MX website.thm`
* **Resultado:** 
  ```text
  website.thm mail exchanger = 30 alt4.aspmx.l.google.com
  ```
* **Aprendizado:** O valor da prioridade retornado foi **30**. Quanto menor esse número, maior a prioridade do servidor de e-mail na fila de recebimento. O servidor apontado é o Google.

### 4. IP do registro A de website.thm
* **Comando:** `nslookup -type=A website.thm`
* **Resultado:** 
  ```text
  Name: website.thm
  Address: 10.10.10.10
  ```
* **Aprendizado:** O registro A mapeou diretamente o nome do domínio principal para o endereço IPv4 interno do laboratório (`10.10.10.10`).

