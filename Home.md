Documentação backend

## TaOk. Monitor

Documentação simples informando como a api obtém e trata os dados obtidos no portal da transparência da prefeitura de [Fortaleza/CE.]()

### Arquitetura
Nessa sessão vamos mostrar nossa arquitetura de componentes.

* obtém dados da api
* Normaliza dados
* Persiste na base

**Normalizando dados**

Plataforma desenhada para importar dados de várias api de vários municípios, foi definido uma estrutura básica de dados para que qualquer api possa entregar os dados necessários.

* lancamento
  * id
  * município
  * **identificador**
  * órgão 
  * data lançamento 
  * valor
  * cnpj favorecido
  * nome do favorecido 
  * data da importação 

*Identificador*

Normalmente será o número do empenho que deu origem ao pagamento.

### Consumos

* URL
> http://taok.com.br/taok/inicial/:anomesinicial/:anomesfinal

* Objetivo

API retorna 10 órgão que mais consumiram e os 10 que mais economizaram no período passado como parâmetro

* Exemplo:
> GET: http://taok.com.br/taok/inicial/201901/201902
```javascript
[
  {
    "titulo":"10 Órgão que mais consumiram",
    "labels":["Órgão 1", "Órgão 2", "Órgão 3"],
     "valores":[1500,1900,1200]
  },
  {
    "titulo":"10 Órgão que mais economizaram",
    "labels":["Órgão 1", "Órgão 2", "Órgão 3"],
     "valores":[1500,1900,1200]
  }
]
```

## Carga de dados

Todo dia 01 de cada mês, sistema faz consultas nas API das prefeituras