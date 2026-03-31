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

## OBO (On behalf of - "Em nome de") 

É usado quando um microsserviço chama outro microsserviço.
O serviço precisa enviar a requisição em nome do usuário original.
Assim, o segundo serviço sabe quem realmente está fazendo a ação.

Quando usar: arquitetura de microsserviços.

<img width="762" height="377" alt="image" src="https://github.com/user-attachments/assets/8e1dfc6d-ac1f-4c6d-ab2e-312786b63d1b" />


# Quando microsserviços não precisam ser acessados externamente

<img width="1002" height="589" alt="image" src="https://github.com/user-attachments/assets/efebf2cc-17ce-4aae-8dce-43e447bb7ece" />


> A melhor estratégia

Colocá-los dentro de uma rede virtual privada
Permitir somente comunicação interna entre serviços
Bloquear completamente acessos externos

Isso reduz significativamente a superfície de ataque e mitiga tentativas de invasão. 🔐

> Uso do API Gateway como ponto único de entrada

Quando algum cliente externo precisa acessar os microsserviços: O acesso não deve ser direto. Deve existir um API Gateway como ponto central de comunicação

> Esse gateway permite

* Controle de autenticação
* Monitoramento de tráfego
* Centralização das políticas de segurança

> Proteções implementadas no nível de rede

O API Gateway pode trabalhar junto com ferramentas de segurança, como:

* Firewall
* Proteção contra SQL Injection
* Mitigação de ataques DoS e DDoS
* Controle de acesso por IP

Isso significa que muitos ataques podem ser bloqueados antes mesmo de chegar à aplicação.

> Estratégias adicionais de segurança

Outras práticas

* Lista de IPs permitidos (whitelist) para serviços internos
* Restrição de acesso para sistemas administrativos
* Uso de VPN ou rede corporativa para proteger áreas críticas
* Combinação de múltiplas técnicas de proteção

> Conceito principal

A ideia central é que a segurança de microsserviços não depende apenas do código, mas sim da integração entre arquitetura, infraestrutura e rede, preparando o terreno para o conceito de defense in depth (segurança em múltiplas camadas).

## defense in depth (defesa em profundidade)

> Princípio fundamental da segurança

* Nenhum sistema é 100% seguro
* O objetivo da segurança não é impedir ataques totalmente
* O objetivo é reduzir a probabilidade de ataques e dificultar a exploração

Isso significa que a segurança deve ser tratada como camadas de proteção, e não como uma única solução.

> Conceito de Defense in Depth

Defense in depth consiste em utilizar múltiplos mecanismos de segurança ao mesmo tempo, mesmo que alguns sejam redundantes.

Exemplo de camadas:

* Rede virtual privada para microsserviços
* Restrição de acesso por IP
* API Gateway como ponto único de entrada
* Firewall
* Autenticação
* Autorização
* HTTPS para proteção de dados em trânsito

A ideia é que, se uma camada falhar, outra camada ainda protege o sistema.

> Redundância como estratégia de segurança

* Ter apenas um mecanismo de segurança é insuficiente
* Redundância aumenta a resiliência do sistema
* Segurança exige trade-off com praticidade e desempenho

Sistemas com dados sensíveis precisam de mais camadas e mais validações, mesmo que isso aumente a complexidade.

> Práticas recomendadas de segurança

* Testar ataques conhecidos, como SQL Injection
* Tenha uma equipe infosec
* Realizar pen tests (testes de invasão) periódicos
* Automatizar testes de segurança
* Monitorar a aplicação em tempo real
* Ter uma equipe de segurança para resposta a incidentes

A segurança em microsserviços deve ser tratada como uma arquitetura de múltiplas camadas, envolvendo rede, autenticação, infraestrutura, testes e monitoramento

