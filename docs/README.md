# 📊 WEG DRE — Power BI (Documentação Técnica)

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-informational)
![Power Query](https://img.shields.io/badge/Power%20Query-M-blue)

Documentação técnica de um projeto de Business Intelligence em Power BI para consolidação, modelagem e análise da DRE (Demonstração do Resultado) da WEG S.A.

> 📝 Contexto de negócio, objetivos e racional estratégico do projeto estão detalhados neste [artigo no LinkedIn](https://www.linkedin.com/pulse/an%C3%A1lise-da-demonstra%C3%A7%C3%A3o-do-resultado-dre-com-power-bi-cortes-lima-4nege/).
>
> 🔗 <a href="https://app.powerbi.com/view?r=eyJrIjoiMzI1MTFhYjEtNmRkZS00ZWU3LWJmMmMtMzJjNGM3MDY0ZTRjIiwidCI6IjA5MzhlOGExLTYyN2ItNGYyNi05MDA2LTQxZjE3YjM1OGNlYiJ9&pageName=10841dd2e5d2787aa710" target="_blank">[Acessar o relatório publicado no Power BI]</a>


## 🧭 Documentação

| Seção | Conteúdo |
|---|---|
| [1. Modelo de Dados](docs/01-modelo-de-dados.md) | Star Schema, dimensões, fato e regras de validação |
| [2. ETL — Power Query](docs/02-etl-power-query.md) | Pipelines de extração e transformação (M) |
| [3. Medidas DAX](docs/03-medidas-dax.md) | Arquitetura em camadas e dicionário de medidas |
| [4. Dashboard — DRE Gerencial](docs/04-dashboard-dre-gerencial.md) | Estrutura técnica da página e interações |
| [5. Dashboard — Simulador de Resultado](docs/05-dashboard-simulador.md) | Estrutura técnica do simulador What-If |

## 🛠️ Stack Técnico

| Camada | Ferramenta |
|---|---|
| Fonte de dados | Excel (plano de contas) + CSV (lançamentos contábeis) |
| ETL | Power Query (M) |
| Modelagem | Power BI Desktop — modelo dimensional Star Schema |
| Cálculo | DAX |
| Visualização | Power BI Service (relatório publicado) |

## 🗂️ Modelo de Dados (resumo)

dPlanoContas (dimensão) ──┐

├──> fLancamentos (fato)

dCalendario (dimensão) ───┘

Detalhes completos em [docs/01-modelo-de-dados.md](docs/01-modelo-de-dados.md).

## 📁 Estrutura do Repositório



weg-dre-powerbi-analysis/
├── README.md
├── docs/
│   ├── 01-modelo-de-dados.md
│   ├── 02-etl-power-query.md
│   ├── 03-medidas-dax.md
│   ├── 04-dashboard-dre-gerencial.md
│   └── 05-dashboard-simulador.md
└── assets/
    └── images/



## 🚀 Como Explorar

1. Consulte o [modelo de dados](docs/01-modelo-de-dados.md) para entender as tabelas e relacionamentos.
2. Veja os [pipelines de ETL](docs/02-etl-power-query.md) para entender como os dados brutos chegam ao modelo.
3. Consulte as [medidas DAX](docs/03-medidas-dax.md) para a lógica de cálculo.
4. Veja a documentação de cada [dashboard](docs/04-dashboard-dre-gerencial.md) para entender a construção dos visuais e interações.

## 👤 Autor

**Fabio Cortes Lima** — <a href="https://www.linkedin.com/in/fabiocortesdev/" target="_blank">[LinkedIn]</a>