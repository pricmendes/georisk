# GeoRisk Compliance Engine

> **Prévia pública em desenvolvimento.** O GeoRisk é um projeto de portfólio com cobertura parcial. Os resultados servem para triagem e devem ser conferidos nas fontes oficiais antes de embasar uma decisão sobre um imóvel.

O GeoRisk é um projeto de **engenharia de dados geoespaciais**. Com um código do Cadastro Ambiental Rural (CAR), o portal apresenta os cruzamentos disponíveis com áreas de embargo do Ibama, unidades de conservação e zonas de amortecimento do Cadastro Nacional de Unidades de Conservação (CNUC).

[Consultar um CAR no GeoRisk](https://georisk.pmcdados.com.br/) · [Ver o monitoramento público da aplicação GeoRisk](https://grafana.pmcdados.com.br/)

## O problema

A análise de um imóvel rural pode exigir consultas a fontes diferentes. O projeto reúne esses cruzamentos em uma consulta e mostra quais evidências foram encontradas, de onde vieram os dados e até onde a análise alcança.

## Como implementei

- **Engenharia de dados.** Organizei a coleta, a validação e o processamento das bases, com registro de origem e data dos dados.
- **Análise geoespacial.** Usei PostgreSQL e PostGIS para cruzar os perímetros declarados no CAR com as camadas ambientais processadas.
- **Publicação.** Usei Python e FastAPI para entregar os resultados em um formulário de consulta.
- **Observabilidade.** Configurei Prometheus e Grafana para acompanhar disponibilidade, requisições e latência. A vitrine pública exibe indicadores selecionados.

## Cobertura da prévia

A consulta oferece resultados processados para um lote de **Mato Grosso do Sul** e uma amostra de imóveis de **Poconé (MT)**. Em Poconé, o portal também exibe a situação cadastral do SICAR para códigos presentes na coleta validada. Quando um cadastro é localizado no SICAR e o imóvel ainda não foi analisado, a página informa esse estado.

A ausência de cruzamentos nas bases processadas é insuficiente para atestar a regularidade ambiental do imóvel.

## Autoria

[Priscila Mendes Cardoso no LinkedIn](https://www.linkedin.com/in/priscila-mendes-sp/)

E-mail: [pricdados@gmail.com](mailto:pricdados@gmail.com)
