## Exercício: Consulta DNS em website.thm

Para estas consultas, utilizei a ferramenta de interface web do TryHackMe, que também fornece o equivalente no terminal Linux (`dig`).

### 1. CNAME de shop.website.thm
* **Comando:** `dig shop.website.thm CNAME`
* **Resultado:** O registro CNAME aponta para `shops.myshopify.com`.
* **Aprendizado:** O CNAME (Canonical Name) funciona como um apelido. O DNS precisa resolver esse novo endereço para encontrar o IP final.

### 2. TXT record de website.thm
* **Comando:** `dig website.thm TXT`
* **Resultado:** O conteúdo do registro apontou para `THM{oculto}`.
* **Aprendizado:** Registros TXT são usados para metadados, validações de domínio (SPF, DKIM) e, frequentemente, para esconder flags em CTFs.

### 3. Prioridade do registro MX
* **Comando:** `dig website.thm MX`
* **Resultado:** O valor da prioridade é `[30]`.
* **Aprendizado:** Quanto menor o número, maior a prioridade do servidor de e-mail.

### 4. IP do registro A de www.website.thm
* **Comando:** `dig www.website.thm A`
* **Resultado:** O endereço IP é `[10.10.10.10]`.
* **Aprendizado:** Registro A mapeia diretamente um nome de host para um endereço IPv4.
