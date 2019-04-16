Documentação backend

## API

Área com todas as APIS disponíveis  

### Started
Para iniciar com uma consulta inicial que retornar os seguintes dados:

* http://taok.com.br/taok/start/:anomesinicial/:anomesfinal

Exemplo:
> GET: http://taok.com.br/taok/start/201901/201902


|Campo | Tipo | Obrigatório ?|Descrição|
|------|-------|--------------|---------|
|Identificar | int| sim|Identificador Único da conta dentro da API|
|CNPJ-CPF Beneficiário | text | sim | CPF ou CNPJ do Beneficiário do pagamento|
|Nome Beneficiário | text | sim | Nome do Beneficiário do pagamento|
|Data | data | sim | data exata do pagamento|
|valor | decimal | sim | valor do pagamento|
