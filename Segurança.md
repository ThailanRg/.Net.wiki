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

## Basic HTTP

É a forma mais simples de autenticação.
Funciona enviando usuário e senha em todas as requisições.
Esses dados vão no cabeçalho HTTP.
O problema é que o cliente precisa armazenar usuário e senha, o que pode ser inseguro.

Quando usar: sistemas simples ou quando não há necessidade de segurança mais avançada.

## Tokens (JWT)

A aplicação gera um token depois que o usuário faz login uma vez.
O usuário envia usuário e senha apenas na primeira requisição.
Depois disso, todas as requisições usam apenas o token.
Se o token for perdido, basta fazer login novamente.

Quando usar: sistemas web modernos, principalmente APIs e microsserviços.

<img width="763" height="331" alt="image" src="https://github.com/user-attachments/assets/8477bb18-3e12-4f9a-b68e-20ca6180d981" />

<img width="557" height="386" alt="image" src="https://github.com/user-attachments/assets/94f72b89-e3a9-46ab-b0c0-fd133fea9dda" />


## OAuth

É uma técnica mais robusta de autenticação.
Permite fazer login usando serviços externos, como Google ou GitHub.
Você não precisa armazenar usuário e senha do cliente.
A autenticação é delegada para um serviço maior.

Quando usar: login com Google, login com GitHub, login com redes sociais ou serviços externos.

## OpenID Connect

Funciona de forma parecida com o OAuth.
Usa certificados e um servidor externo de autenticação.
Permite garantir que o usuário está realmente identificado.

Quando usar: sistemas mais seguros ou integrações com serviços externos de identidade.

# Técnicas de Autorização

## ACL (Access control list)

Funciona com listas de usuários que podem fazer determinadas ações.
Exemplo: uma lista de administradores pode editar cursos.

Quando usar: quando o sistema precisa definir permissões específicas para grupos de usuários.

##  RBAC (Role-based access control)

Funciona com papéis (roles), como:
aluno
instrutor
administrador
Um usuário pode ter mais de um papel ao mesmo tempo.

Quando usar: sistemas grandes, principalmente com muitos tipos de usuários.

* On behalf of

É usado quando um microsserviço chama outro microsserviço.
O serviço precisa enviar a requisição em nome do usuário original.
Assim, o segundo serviço sabe quem realmente está fazendo a ação.

Quando usar: arquitetura de microsserviços.

## Perguntas para entrevista
