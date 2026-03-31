# Conceito Geral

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

## Deploy

### Conceito de entrega vs. deploy

#### Conceito

> Entrega (delivery): artefato já pronto para produção

* tag no Git
* pacote distribuível
* imagem de container
* arquivo compactado

> Deploy: momento em que essa entrega é efetivamente publicada em produção.

Independência de deploy em microsserviços

Cada microsserviço deve possuir:

* pipeline independente
* geração de artefato independente
* versionamento independente
* possibilidade de deploy em momentos diferentes

Mesmo em monorepo, cada serviço precisa ser construído e implantado separadamente.

> Problema do downtime

* parar o sistema
* substituir a versão
* colocar novamente no ar

Por isso, são necessárias estratégias de deploy sem interrupção do serviço.

> Estratégias de deploy apresentadas

* Rolling Upgrade
* Atualização gradual dos servidores:
  * remove um servidor antigo
  * sobe um com a nova versão
  * repete o processo até todos estarem atualizados

> Requer compatibilidade entre versões.
* Blue-Green Deployment
* Uso de dois ambientes:
  * ambiente atual (blue)
  * novo ambiente com a nova versão (green)

O tráfego é redirecionado para o novo ambiente somente após validação.
Permite rollback rápido.

> Feature Toggles
  * Ativação gradual de funcionalidades:
    * apenas alguns usuários recebem a nova feature a funcionalidade é monitorada depois é liberada para todos

Permite deploy contínuo sem liberar imediatamente novas funcionalidades.

> Ideia central do texto

O deploy em microsserviços exige artefatos independentes, pipelines automatizadas e estratégias de atualização sem downtime, como rolling upgrade, blue-green deployment e feature toggles. 🚀

