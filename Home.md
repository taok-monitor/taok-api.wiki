Documentação backend

## API

Área com todas as APIS disponíveis  

### Órgão que mais Consomem

* URL
> http://taok.com.br/taok/consumidor/:anomesinicial/:anomesfinal

* Objetivo

Api retorna 10 órgão que mais consumiram no período passado como parâmetro

* Exemplo:
> GET: http://taok.com.br/taok/start/201901/201902


|Campo | Tipo | Obrigatório ?|Descrição|
|------|-------|--------------|---------|
|Identificar | int| sim|Identificador Único da conta dentro da API|
|CNPJ-CPF Beneficiário | text | sim | CPF ou CNPJ do Beneficiário do pagamento|
|Nome Beneficiário | text | sim | Nome do Beneficiário do pagamento|
|Data | data | sim | data exata do pagamento|
|valor | decimal | sim | valor do pagamento|
