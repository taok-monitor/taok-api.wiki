Documentação backend

## API

Área com todas as APIS disponíveis  

### Started
Para iniciar com uma consulta inicial que retornar os seguintes dados:

* http://taok.com.br/taok/start/:anomes

Exemplo:
> GET: http://taok.com.br/taok/start/201901


|Campo | Tipo | Obrigatório ?|Descrição|
|------|-------|--------------|---------|
|Identificar | int| sim|Identificador Único da conta dentro da API|
|CNPJ-CPF Beneficiário | text | sim | CPF ou CNPJ do Beneficiário do pagamento|

