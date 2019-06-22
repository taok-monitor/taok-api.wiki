Documentação backend

![](https://drive.google.com/file/d/1jlmqb80f5WlqAbCIy2vFZggPvw-EIGms/view?usp=drivesdk)
## TaOk. Monitor

Área com todas as APIS disponíveis  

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