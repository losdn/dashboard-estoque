# 📦 Dashboard — Controle de Estoque

Sistema de controle de estoque com foco em performance financeira, giro de produtos e classificação ABC por SKU.

![Dashboard Preview](assets/preview.png)

---

## 🎯 Objetivo

Centralizar os principais indicadores de estoque para apoiar decisões de reposição, identificar gargalos por fornecedor e monitorar o faturamento ao longo do tempo.

---

## 📊 KPIs Monitorados

| Indicador | Descrição |
|---|---|
| **Faturamento** | R$ 912 Mi — variação YoY de +41% vs. ano anterior |
| **Valor em Estoque** | R$ 23 Mi total armazenado |
| **Ruptura de Estoque** | 6,99% de itens sem disponibilidade |
| **Giro de Estoque** | Índice de 39 rotações |

---

## 🔍 Análises Disponíveis

- **Faturamento ao longo do tempo** — comparativo mensal entre Faturamento e Pedidos
- **Valor em estoque por área de armazenagem** — Mini Rack, Porta Pallet, Precioso e Produção Kits
- **Valor em estoque por fornecedor e SKU** — drill-down por fornecedor (Dell, Acer, Samsung, Lenovo) até o produto
- **Detalhamento por categoria** — Qtd. de Estoque, Valor em Estoque e Classificação ABC por item
- **Filtros** — por Categoria/SKU, Ano (2022/2023) e Classificação ABC (A, B, C)

---

## 🗂️ Modelagem de Dados

Modelo em esquema estrela com 4 tabelas:

| Tabela | Tipo | Campos principais |
|---|---|---|
| **Produtos** | Dimensão | Categoria, Class. ABC Item, Cód. Produto (SKU), Descrição, Fornecedor, Peso (kg), Valor Unitário, Volume (m³) |
| **dCalendario** | Dimensão | Data |
| **Pedidos** | Fato | Cód. Produto (SKU), Data, Nº OV, Qtd. Solicitada, Qtd. Vendida, Valor Total (R$) |
| **Estoque** | Fato | Cód. Produto (SKU), Descrição, Posição Armazenagem, Qtd. Estoque Atual, Valor Total |

---

## 📐 Medidas DAX

| Medida | Descrição |
|---|---|
| `Faturamento` | Receita total do período |
| `Ano Anterior` | Faturamento do ano anterior para comparação YoY |
| `% YoY` | Variação percentual ano a ano |
| `Giro de Estoque` | Índice de rotação do estoque |
| `% Ruptura de Estoque` | Percentual de itens em ruptura |
| `Qtd Solicitada` | Total de itens solicitados |
| `Qtd Vendida` | Total de itens efetivamente vendidos |
| `Valor em Estoque` | Valor financeiro total em estoque |

---

## 🛠️ Tecnologias

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
