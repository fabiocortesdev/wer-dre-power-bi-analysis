# 1. Modelo de Dados

## 1.1 Visão Geral

Modelo dimensional **Star Schema** composto por:

- 2 tabelas de dimensão: `dPlanoContas`, `dCalendario`
- 1 tabela de fato: `fLancamentos`

![Diagrama relacional](../assets/images/diagrama-star-schema.png)

## 1.2 `dPlanoContas` (Dimensão de Contas)

Estrutura hierárquica do plano de contas contábil, com três níveis de profundidade (`N1`, `N2`, `N3`).

**Campos-chave:**

| Campo | Tipo | Chave |
|---|---|---|
| `IdConta` | VARCHAR | Chave Primária (PK) |

**Regras de validação:**

| Regra | Descrição |
|---|---|
| Chave primária | `IdConta` único e nunca nulo |
| Comprimento do código | Sempre 4, 7 ou 10 caracteres (conforme nível hierárquico) |
| Preenchimento hierárquico | `N1` obrigatório em toda linha, aplicado via *Fill Down* |
| Coerência hierárquica | Se `N2` existe, seu `CodN1` deve existir como `N1` válido |
| Exclusividade de tipo | Uma conta não pode ter `lancamento = 1` e `Calculado = 1` simultaneamente |

## 1.3 `dCalendario` (Dimensão de Tempo)

Tabela de períodos fiscais, usada para análises Year-over-Year (YoY).

**Campos-chave:**

| Campo | Tipo | Chave |
|---|---|---|
| `Data` | DATE | Chave Primária (PK) |

- Tamanho: < 1 KB.
- Granularidade atual: anual.
- Extensível para granularidade mensal/trimestral, se necessário.

## 1.4 `fLancamentos` (Tabela de Fato)

Armazena os lançamentos contábeis consolidados, relacionados a `dPlanoContas` (via `IdConta`) e `dCalendario` (via `Data`).

**Campos-chave:**

| Campo | Tipo | Chave | Referência |
|---|---|---|---|
| `IdFato` | VARCHAR | Chave Primária (PK) | — |
| `IdConta` | VARCHAR | Chave Estrangeira (FK) | `dPlanoContas.IdConta` |
| `Data` | DATE | Chave Estrangeira (FK) | `dCalendario.Data` |

---
⬅️ [Voltar ao README](../README.md) | ➡️ [Próximo: ETL — Power Query](02-etl-power-query.md)