# 3. Medidas DAX

## 3.1 Arquitetura em Camadas

As medidas são organizadas em **6 camadas**, cada uma dependente da anterior:

| Camada | Categoria | Função técnica |
|---|---|---|
| 1 | Indicadores Base | Medidas fundamentais (ex.: soma de valores da fato), alimentam as demais camadas |
| 2 | Indicadores de Resultado | Decompõem o P&L em estrutura hierárquica (Receita, Custo, Resultado Bruto etc.) |
| 3 | Indicadores de Rentabilidade | Normalizam resultados em percentuais (margens) |
| 4 | Análises Comparativas | Cálculos de variação YoY (Análise Horizontal) |
| 5 | Medidas Hierárquicas | Navegação dinâmica pela árvore de contas (N1/N2/N3) na matriz |
| 6 | Indicadores de Simulação | Medidas What-If, ligadas a parâmetros de simulação (sliders) |

**Benefícios da arquitetura em camadas:**
- Modularidade: cada camada depende apenas da anterior.
- Reuso: medidas base alimentam múltiplas medidas derivadas.
- Manutenção: alterações em medidas base propagam automaticamente.
- Performance: filtros progressivos reduzem custo de cálculo.

## 3.2 Dicionário de Medidas

| Grupo | Conteúdo | Qtd. de medidas |
|---|---|---|
| Medidas DRE | Base (1), Resultado (4), Rentabilidade (1), Comparativas (2), Hierárquicas (3), Rótulos Dinâmicos (1) | 13 |
| Medidas Simulador | Tabelas de Cenário (3), Seletores (3), Medidas Simuladas (3), Variações Absolutas (4), Resultados Simulados (2), Comparativas (1) | 16 |
| **Total** | | **29** |

## 3.3 Medidas Identificadas no Relatório Publicado

Com base nos visuais do relatório, as seguintes medidas/rótulos estão implementados:

**Página DRE Gerencial:** `Receita Bruta`, `Custos`, `EBITIDA`¹, `ResultadoFinal`¹, além das medidas de AV (Análise Vertical) e AH (Análise Horizontal) por conta/nível hierárquico.

**Página Simulador:** `Receita WIF`, `Custo WIF`, `Despesa WIF`, `EBIT WIF`, `Margem WIF`, `Var Receitas`, `Var Custos`, `Var Margem`, `Var Despesas`, `Var EBIT`, além dos parâmetros `WIFReceita`, `WIFCusto`, `WIFDespesas` (tabelas de parâmetro / What-If).


> 📁 Dicionário DAX exportado via **DAX Studio** em: [`docs/dax-dicionario.csv`](dax-dicionario.csv)

---
⬅️ [Anterior: ETL — Power Query](02-etl-power-query.md) | ➡️ [Próximo: Dashboard DRE Gerencial](04-dashboard-dre-gerencial.md)