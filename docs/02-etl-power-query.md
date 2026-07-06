# 2. ETL — Power Query

## 2.1 Fontes de Dados

| Fonte | Formato | Alimenta |
|---|---|---|
| Plano de contas | Excel | `dPlanoContas` |
| Lançamentos contábeis | CSV | `fLancamentos` |

## 2.2 Pipeline — `dPlanoContas`

**Objetivo:** transformar o plano de contas bruto (Excel) em dimensão hierárquica normalizada.

![Pipeline dPlanoContas](../assets/images/pipeline-dplanocontas.png)

**Etapas do fluxo:**
1. Extração do arquivo Excel de origem.
2. Padronização e limpeza de colunas.
3. Estruturação hierárquica (`N1`, `N2`, `N3`) com preenchimento de nulos (*Fill Down*).
4. Aplicação das regras de validação descritas em [01-modelo-de-dados.md](01-modelo-de-dados.md).

## 2.3 Pipeline — `fLancamentos`

**Objetivo:** carregar lançamentos consolidados a partir de CSV, enriquecendo-os com hierarquia contábil e contexto temporal.

![Pipeline fLancamentos](../assets/images/pipeline-flancamentos.png)

**Etapas do fluxo:**
1. Extração dos arquivos CSV de lançamentos.
2. Tratamento de tipos de dados e limpeza.
3. Enriquecimento via relacionamento com `dPlanoContas` e `dCalendario`.
4. Carga na tabela de fato do modelo.

---
⬅️ [Anterior: Modelo de Dados](01-modelo-de-dados.md) | ➡️ [Próximo: Medidas DAX](03-medidas-dax.md)