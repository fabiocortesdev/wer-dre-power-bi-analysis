# 5. Dashboard — Simulador de Resultado

🔗 [Relatório publicado](https://app.powerbi.com/view?r=eyJrIjoiMzI1MTFhYjEtNmRkZS00ZWU3LWJmMmMtMzJjNGM3MDY0ZTRjIiwidCI6IjA5MzhlOGExLTYyN2ItNGYyNi05MDA2LTQxZjE3YjM1OGNlYiJ9&pageName=10841dd2e5d2787aa710)

![Página Simulador de Resultado](../assets/images/dashboard-simulador.png)

## 5.1 Estrutura Técnica da Página

| Seção | Elementos | Tipo de visual |
|---|---|---|
| Header | Logo, título, badge de ano em simulação, navegação | Imagem + card dinâmico |
| KPIs simulados | Receita WIF, Custo WIF, Despesa WIF, EBIT WIF | Card, atualizado por medidas de Camada 6 |
| Histórico | Tabela 2023/2024/2025/Total (Receita Bruta, Margem Bruta, Custos, Despesas, EBIT) | Table |
| Gráfico comparativo | Margem Bruta (fixa) vs. Margem Simulada (WIF) | Bar chart |
| Parâmetros | Seletor de período + 3 sliders (`WIFReceita`, `WIFCusto`, `WIFDespesas`) | Slicers do tipo "What-If Parameter" |
| Resultado da simulação | 2 tabelas: valores simulados (WIF) e variações absolutas | Table |

## 5.2 Parâmetros What-If

Implementados via **What-If Parameters** nativos do Power BI (geram tabela de cenário + medida de seleção):

| Parâmetro | Exemplo de valor testado |
|---|---|
| `WIFReceita` | +15,00% |
| `WIFCusto` | -5,00% |
| `WIFDespesas` | -5,00% |

**Comportamento técnico:**
- Ao mover um slider, a medida correspondente recalcula em tempo real (contexto de filtro do parâmetro).
- Ao trocar o período selecionado, os 3 sliders resetam para 0% (reinício do cenário).
- Cards, gráfico e tabelas de resultado são recalculados automaticamente (medidas de Camada 6 dependem das medidas base/resultado das camadas 1-2).

## 5.3 Painel "Resultado da Simulação"

Duas tabelas lado a lado, alimentadas por medidas derivadas:

| Bloco | Métricas |
|---|---|
| Valores simulados (WIF) | Receita WIF, Margem WIF, Custo WIF, Despesa WIF, EBIT WIF |
| Variações (impacto em R$) | Var Receitas, Var Custos, Var Margem, Var Despesas, Var EBIT |



---
⬅️ [Anterior: Dashboard DRE Gerencial](04-dashboard-dre-gerencial.md) | ⬆️ [Voltar ao README](../README.md)