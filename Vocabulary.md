# Trade-off
Quando você precisa escolher entre duas coisas e não dá para ter as duas ao mesmo tempo.

**Exemplo** 
Tivemos que fazer um trade-off entre desempenho e segurança

# Downstream
Algo que vem depois em um fluxo.
Quando falamos em downstream, estamos falando de: um sistema que recebe uma requisição de outro sistema

**Exemplo**

Frontend → API Gateway → Serviço de pagamento → Banco de dados

**Nesse caso**

O serviço de pagamento é downstream do API Gateway. O banco de dados é downstream do serviço de pagamento

**Ou seja**

downstream = o que está depois na cadeia de execução.

# Downtime
O tempo em que um sistema fica fora do ar ou indisponível.

**Exemplo**

Se um site para de funcionar por 10 minutos:
isso é 10 minutos de downtime.

ceários reais
* app não abre
* site não carrega
* API não responde
* servidor caiu
* banco de dados parou

**Exemplo prático (bem comum em entrevistas)**

Se um sistema funciona 24 horas por dia e fica fora do ar 1 hora:

uptime = 23 horas
downtime = 1 hora

