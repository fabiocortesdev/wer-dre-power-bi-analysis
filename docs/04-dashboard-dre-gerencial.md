# 4. Dashboard — DRE Gerencial

🔗 [Relatório publicado](https://app.powerbi.com/view?r=eyJrIjoiMzI1MTFhYjEtNmRkZS00ZWU3LWJmMmMtMzJjNGM3MDY0ZTRjIiwidCI6IjA5MzhlOGExLTYyN2ItNGYyNi05MDA2LTQxZjE3YjM1OGNlYiJ9&pageName=10841dd2e5d2787aa710)

![Página DRE Gerencial](../assets/images/dashboard-dre-gerencial.png)

## 4.1 Estrutura Técnica da Página

| Camada | Elementos | Tipo de visual |
|---|---|---|
| Header | Logo, título, badge de filtro ativo | Imagem + card de texto dinâmico |
| KPIs | 4 cards: Receita Bruta, Custos, EBITIDA, ResultadoFinal | Card |
| Controles | Botões de período (2023/2024/2025), navegação entre páginas, limpar filtros | Botões/bookmarks + slicer |
| Matriz | Conta (hierarquia N1-N3) × Ano, com colunas AV/TOTAL/AH | Matrix visual com hierarquia habilitada |

## 4.2 Comportamento dos Cards de KPI

- Reagem dinamicamente à seleção de período (slicer/bookmark de ano).
- Seleção múltipla soma os valores dos anos selecionados (ex.: 2023+2024+2025).
- Implementados como medidas DAX de Camada 1/2 (ver [03-medidas-dax.md](03-medidas-dax.md)).

## 4.3 Matriz Analítica

**Colunas por ano selecionado:**

| Coluna | Cálculo |
|---|---|
| AV (Análise Vertical) | % da linha em relação à Receita Bruta do respectivo ano |
| TOTAL | Valor absoluto (medida base/hierárquica) |
| AH (Análise Horizontal) | Variação % vs. ano anterior (medida de Camada 4, exibida a partir de 2024) |

**Hierarquia de contas (drill-down nativo do visual Matrix, até N3):**

Receita de Venda de Bens e/ou Serviços

Custo dos Bens e/ou Serviços Vendidos

Resultado Bruto

Despesas/Receitas Operacionais

├─ Despesas com Vendas

│    ├─ (Provisão) reversão ao valor recuperável de ativos

│    └─ Outras Despesas de Vendas

├─ Despesas Gerais e Administrativas

│    ├─ Honorários dos Administradores

│    └─ Outras

├─ Outras Despesas Operacionais

│    └─ Outras

├─ Outras Receitas Operacionais

│    └─ Outras

└─ Resultado de Equivalência Patrimonial

└─ Outras

Resultado Antes do Resultado Financeiro e dos Tributos

Resultado Financeiro

Resultado Antes dos Tributos sobre o Lucro

Imposto de Renda e Contribuição Social sobre o Lucro

Resultado Líquido das Operações Continuadas

Lucro / Prejuízo Consolidado do Período

Interação: clique no `+` de uma linha (ou botão direito → *Expand to next level*) expande a hierarquia até N3, mantendo AV/TOTAL/AH recalculados por nível.

---
⬅️ [Anterior: Medidas DAX](03-medidas-dax.md) | ➡️ [Próximo: Dashboard Simulador](05-dashboard-simulador.md)