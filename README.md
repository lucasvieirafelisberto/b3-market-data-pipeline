# B3 Market Data Pipeline

Pipeline de Engenharia de Dados desenvolvido com **Python**, **Apache Spark**, **PySpark** e **Databricks**, utilizando a API **Alpha Vantage** para ingestão de dados financeiros da Bolsa de Valores Brasileira (B3), armazenamento em **Delta Lake** e disponibilização de informações para consultas analíticas.

---

## 📌 Sobre o projeto

O **B3 Market Data Pipeline** é um projeto prático de Engenharia de Dados desenvolvido no contexto de uma pós-graduação em Engenharia de Dados e Inteligência Artificial.

O objetivo é construir um pipeline de dados financeiros capaz de consumir cotações de ações da B3 por meio de uma API REST, realizar a preparação dos dados e armazená-los utilizando Delta Lake no ambiente Databricks.

O projeto contempla desde a extração dos dados até sua disponibilização em uma camada analítica, aplicando conceitos fundamentais de Engenharia de Dados e processamento distribuído.

Principais conceitos aplicados:

* Integração e consumo de APIs REST;
* Ingestão e transformação de dados;
* ETL (Extração, Transformação e Carga);
* Manipulação de dados com Python e Pandas;
* Processamento com Apache Spark e PySpark;
* Armazenamento utilizando Delta Lake;
* Organização de dados com Unity Catalog;
* Consultas analíticas utilizando Spark SQL;
* Criação de Views para disponibilização dos dados;
* Versionamento e organização de pipelines.

---

## 🏗️ Arquitetura

O projeto utiliza o Databricks como ambiente de desenvolvimento e processamento, organizando os dados em duas estruturas principais: Bronze e Analytics.

### Fluxo implementado

```text
             ┌──────────────────────┐
             │   Alpha Vantage API  │
             │   Dados financeiros │
             └──────────┬───────────┘
                        │
                        ▼
             ┌──────────────────────┐
             │      Python API      │
             │ Extração e tratamento│
             └──────────┬───────────┘
                        │
                        ▼
             ┌──────────────────────┐
             │    Spark DataFrame   │
             │   Processamento      │
             └──────────┬───────────┘
                        │
                        ▼
             ┌──────────────────────┐
             │       BRONZE         │
             │      Delta Lake      │
             │   cotacoes_alpha     │
             └──────────┬───────────┘
                        │
                        ▼
             ┌──────────────────────┐
             │      ANALYTICS       │
             │       Spark SQL      │
             │   vw_cotacoes_resumo │
             └──────────┬───────────┘
                        │
                        ▼
             ┌──────────────────────┐
             │  Consultas analíticas│
             └──────────────────────┘
```

### Fluxo de dados

```text
ALPHA VANTAGE API
       │
       ▼
PYTHON + PANDAS
       │
       ▼
SPARK DATAFRAME
       │
       ▼
BRONZE
workspace.bronze_api.cotacoes_alpha
       │
       ▼
ANALYTICS
workspace.analytics_api.vw_cotacoes_resumo
       │
       ▼
CONSULTAS SQL
```

---

## 🔄 Fluxo de dados

### 🟤 Bronze — Ingestão e armazenamento

A camada Bronze é responsável pela ingestão e persistência dos dados financeiros provenientes da Alpha Vantage API.

O processo utiliza a função `TIME_SERIES_DAILY` para consultar o histórico diário de cotações dos ativos configurados.

Durante o processamento são realizadas as seguintes operações:

* Requisição HTTP à Alpha Vantage API;
* Validação de erros e mensagens de limite da API;
* Conversão da resposta JSON em DataFrame Pandas;
* Padronização dos nomes das colunas;
* Conversão dos tipos de dados;
* Inclusão do ticker correspondente ao ativo;
* Registro da data e horário da ingestão;
* Conversão para Spark DataFrame;
* Persistência no formato Delta Lake.

Tabela criada no Unity Catalog:

```text
workspace.bronze_api.cotacoes_alpha
```

Principais campos:

```text
data
abertura
alta
baixa
fechamento
volume
ticker
data_ingestao
```

Essa camada armazena os registros recebidos da API e permite sua utilização nas etapas analíticas.

---

### 🔵 Analytics — Consultas e disponibilização analítica

A camada Analytics disponibiliza informações consolidadas a partir dos dados armazenados na camada Bronze.

Nesta etapa é utilizada a linguagem Spark SQL para criação de uma View analítica, agrupando os registros por ticker.

Schema:

```text
workspace.analytics_api
```

View implementada:

```text
vw_cotacoes_resumo
```

Indicadores calculados:

* Última data disponível por ativo;
* Maior cotação máxima registrada no período;
* Menor cotação mínima registrada no período;
* Preço médio de fechamento;
* Volume total;
* Data e horário da última ingestão.

A View facilita a consulta das informações consolidadas por ativo, sem necessidade de executar novamente o processo de ingestão.

---

## 📊 Ativos financeiros

O pipeline foi configurado inicialmente para consumir cotações de cinco empresas negociadas na B3:

| Ticker | Empresa |
|---|---|
| PETR4.SA | Petrobras |
| VALE3.SA | Vale |
| ITUB4.SA | Itaú Unibanco |
| BBDC4.SA | Bradesco |
| ABEV3.SA | Ambev |

O sufixo `.SA` identifica os ativos negociados na bolsa brasileira nas consultas à Alpha Vantage.

---

## 🛠️ Tecnologias utilizadas

| Tecnologia | Utilização |
|---|---|
| **Databricks Free Edition** | Ambiente de desenvolvimento e execução |
| **Python** | Desenvolvimento da lógica de ingestão |
| **Apache Spark** | Processamento de dados |
| **PySpark** | Manipulação de DataFrames com Spark |
| **Pandas** | Preparação e tratamento inicial |
| **Requests** | Consumo da API REST |
| **Alpha Vantage API** | Fonte de dados financeiros |
| **Delta Lake** | Armazenamento dos dados |
| **Unity Catalog** | Organização dos dados |
| **Spark SQL** | Consultas e criação de Views |
| **Git** | Controle de versão |
| **GitHub** | Hospedagem e documentação |

---

## 📂 Estrutura do projeto

```text
b3-market-data-pipeline/
│
├── README.md
├── config
├── api
└── viewdata
```

### Notebooks

**config**

Centraliza as configurações utilizadas pelo pipeline:

* Catálogo do Unity Catalog;
* URL da Alpha Vantage API;
* Lista de ativos financeiros;
* Schema e tabela da camada Bronze;
* Criação automática do schema.

**api**

Responsável pelo processo de ingestão:

* Consumo da Alpha Vantage API;
* Validação das respostas;
* Tratamento e conversão dos dados;
* Preparação dos DataFrames;
* Persistência no Delta Lake.

**viewdata**

Responsável pela disponibilização analítica:

* Criação do schema Analytics;
* Criação da View `vw_cotacoes_resumo`;
* Consolidação dos indicadores por ticker;
* Execução de consultas SQL para validação dos resultados.

---

## ▶️ Como executar

### 1. Clone o repositório

```bash
git clone https://github.com/lucasvieirafelisberto/b3-market-data-pipeline.git
```

### 2. Acesse o projeto

```bash
cd b3-market-data-pipeline
```

### 3. Configure o ambiente Databricks

O projeto foi desenvolvido utilizando o Databricks Free Edition.

Para executar o pipeline:

1. Acesse seu workspace Databricks.
2. Importe ou sincronize os notebooks do repositório.
3. Verifique a disponibilidade do catálogo `workspace` no Unity Catalog.
4. Configure o acesso à Alpha Vantage API.

### 4. Configure a API Key

É necessário possuir uma chave de acesso da Alpha Vantage API.

A chave deve ser configurada de forma segura no ambiente Databricks, preferencialmente utilizando Databricks Secrets.

**Importante:** não armazene chaves reais, tokens ou credenciais diretamente nos notebooks versionados no GitHub.

### 5. Execute os notebooks

Os notebooks devem ser executados na seguinte ordem:

```text
1. config
2. api
3. viewdata
```

O notebook `config` centraliza os parâmetros utilizados pelas demais etapas.

O notebook `api` realiza a ingestão e gravação dos dados na camada Bronze.

O notebook `viewdata` cria e consulta a View analítica.

---

## 🧠 Conceitos de Engenharia de Dados aplicados

### Integração de APIs

Consumo de dados financeiros por meio de requisições HTTP, utilizando Python e Requests.

### ETL

Extração dos dados da API, transformação das estruturas recebidas e carga no ambiente de armazenamento.

### Processamento de dados

Conversão de DataFrames Pandas para Spark DataFrames, permitindo utilizar os recursos do Apache Spark.

### Delta Lake

Persistência dos dados no formato Delta, utilizando a integração com Unity Catalog.

### Organização dos dados

Utilização do Unity Catalog para organização em catálogos, schemas e tabelas.

### Consultas analíticas

Utilização de Spark SQL para agregações e criação de Views que facilitam o consumo das informações.

---

## 🚀 Evolução do projeto

O projeto foi desenvolvido de forma incremental, contemplando inicialmente a ingestão, persistência e disponibilização analítica dos dados.

Como possibilidades de evolução, podem ser exploradas:

* Implementação das camadas Silver e Gold;
* Aplicação de regras de qualidade de dados;
* Implementação de cargas incrementais;
* Prevenção de registros duplicados;
* Orquestração e agendamento do pipeline;
* Monitoramento e tratamento de falhas;
* Integração com ferramentas de visualização e Business Intelligence.

---

## 🎯 Objetivo profissional

Este projeto faz parte do meu portfólio de **Engenharia de Dados** e tem como objetivo demonstrar conhecimentos práticos na construção de pipelines utilizando tecnologias do ecossistema Databricks.

A implementação explora conceitos de integração de APIs, ETL, processamento de dados, armazenamento em Delta Lake, organização com Unity Catalog e disponibilização de informações para análise.

O desenvolvimento também faz parte da minha jornada de aprofundamento em tecnologias utilizadas no mercado de Engenharia de Dados.

---

## 👨‍💻 Autor

**Lucas Vieira Felisberto**

📌 **GitHub:**  
https://github.com/lucasvieirafelisberto

📌 **LinkedIn:**  
https://www.linkedin.com/in/lucasvieirafelisberto/