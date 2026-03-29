# Existem duas formas principais de segurança em redes:

## Segurança em transporte (safety in transit)

É a proteção dos dados enquanto eles estão sendo enviados. Isso é feito principalmente com HTTPS, que criptografa as informações que saem do cliente e passam por toda a arquitetura (API Gateway, microsserviços, service registry etc.). Ou seja, todas as comunicações precisam estar criptografadas para evitar interceptação.

## Segurança em repouso (safety at rest)

É a proteção dos dados quando eles estão armazenados. Isso inclui criptografia de: discos, sistema de arquivos, dados enviados pelos usuários
backups

Além disso, é importante não armazenar dados sensíveis sem necessidade (como número de cartão de crédito). Quando for preciso armazenar informações para métricas ou análise, o ideal é usar anonimização, guardando apenas os dados necessários sem identificar diretamente o usuário.

Outro ponto importante é que os backups também devem ser criptografados, de preferência com chaves diferentes.

# Visão geral

* Segurança no transporte
  * HTTPS
* Segurança no repouso
  * Criptografia
    * Criptografia de disco
    * Banco de dados criptogrados
    * Criptografia em back-ups
  * Anonimização

# Técnicas de Autenticação

* Basic HTTP
* Tokens (JWT)
* OAuth
* OpenID Connect


