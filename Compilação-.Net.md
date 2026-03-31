# Processo de execução de um programa .NET

A execução ocorre em duas etapas principais:

## 1 - Compilação

O código C# é transformado em IL (Intermediate Language) utilizando o comando: dotnet build

Durante essa etapa são criadas duas pastas:

* obj → contém arquivos intermediários usados para acelerar novas compilações
* bin → contém os arquivos finais gerados para execução

## 2 - Execução

Depois da compilação, o programa é executado com: dotnet run

Nesse momento, o código intermediário é executado dentro da CLR (Common Language Runtime).

> Função da CLR (Common Language Runtime)

A CLR é uma máquina virtual responsável por:

* gerenciamento de memória
* segurança da aplicação
* tratamento de exceções
* gerenciamento de threads
* execução do código

Ela transforma o código IL em código nativo da máquina utilizando o Just-In-Time Compiler (JIT).

> Estrutura de build do .NET

Dentro da pasta bin, o sistema organiza os arquivos por:

* versão do .NET (ex: .NET 7, .NET 8)
* tipo de compilação

> Existem dois modos principais

* Debug → usado durante o desenvolvimento (mais informações para depuração)
* Release → usado para entrega ao cliente (mais otimizado)

> Problema de compatibilidade de versão

O programa só pode ser executado se a máquina possuir a versão correta do .NET Runtime.

Se o framework configurado no projeto não estiver instalado, a execução falha até que a versão correta seja ajustada.

> Ideia central do conteúdo

A execução de um programa C# não acontece diretamente a partir do código-fonte. Ela envolve:

* compilação para linguagem intermediária
* execução dentro da CLR
* compilação dinâmica para código nativo via JIT

Ou seja, o .NET utiliza um modelo baseado em máquina virtual + compilação em tempo de execução.