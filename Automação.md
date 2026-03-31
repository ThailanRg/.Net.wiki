# Necessidade de automação nas entregas

Em aplicações monolíticas, ainda é possível realizar releases manualmente. Entretanto, em arquiteturas de microsserviços:

* Existem múltiplos serviços independentes
* Cada serviço pode ter deploy em momentos diferentes
* As atualizações tendem a ser mais frequentes

> Por isso, a automação do processo de entrega torna-se obrigatória.

## Pipeline de entrega (release pipeline)

O conteúdo introduz o conceito de pipeline de entrega, que representa uma sequência automatizada de etapas responsáveis por gerar um artefato pronto para produção.

## Essa pipeline pode gerar

* artefatos de build
* imagens Docker
* tags de versão no Git
* pacotes de deploy

## Etapas principais da pipeline

O processo automatizado normalmente inclui

* Build do projeto (compilação ou análise estática)
* Validações automáticas
* Execução de testes automatizados
* Geração do artefato de entrega
* Deploy automatizado

Testes automatizados não são opcionais em microsserviços, pois a validação manual torna-se inviável.

## Relação com DevOps e CI/CD

* Integração contínua (CI)
* Entrega contínua (CD)
* Qualidade e confiabilidade de software
* Automação de build e deploy
## Ideia central

A entrega de microsserviços exige pipeline automatizada, testes automatizados e integração contínua, pois o alto número de serviços e a frequência de deploy tornam o processo manual impraticável.