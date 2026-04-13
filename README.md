# Análise de Custos Logísticos — R$200k/mês em Savings

> Case real recriado com dados sintéticos para fins de portfólio.

## Contexto

Em operações logísticas de alto volume, a falta de visibilidade sobre **custo por kg transportado** e **performance de SLA por transportadora** gera desperdício invisível — e oportunidades enormes de otimização.

Este projeto replica a metodologia aplicada em um ambiente real, que resultou em **savings recorrentes superiores a R$200k/mês**.

## Problema

- Custos de frete sem rastreabilidade por transportadora, região e tipo de carga
- SLA não monitorado de forma sistemática
- Dimensionamento de operadores logísticos feito sem base analítica
- Decisões de negociação com transportadoras sem dados de suporte

## Solução

Construção de uma camada analítica completa com:

1. **Dataset gerado** simulando 2.000 operações logísticas reais
2. **Queries SQL** para análise de custo, SLA e saving potencial
3. **Análise exploratória em Python** com classificação de eficiência e visualizações
4. **Estimativa de saving** baseada em benchmark de custo/kg por percentil

## Resultados simulados

| Métrica | Valor |
|---|---|
| Saving potencial anual identificado | ~R$1.2M |
| Saving mensal estimado | ~R$100k |
| Transportadoras classificadas para revisão | 2 de 5 |
| Operações analisadas | 2.000 |

## Estrutura do projeto

```
logistica-savings/
├── data/
│   ├── generate_data.py          # Gerador de dados sintéticos
│   └── operacoes_logisticas.csv  # Dataset gerado
├── sql/
│   └── analise_custos_logisticos.sql  # Queries de análise
├── notebooks/
│   └── analise_exploratoria.py   # EDA com Python + matplotlib
├── reports/
│   └── analise_custos_logisticos.png  # Visualizações geradas
└── README.md
```

## Como rodar

```bash
# 1. Instalar dependências
pip install pandas numpy matplotlib

# 2. Gerar o dataset
cd data && python generate_data.py

# 3. Rodar a análise exploratória
cd ../notebooks && python analise_exploratoria.py
```

## Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)

## Aprendizados

- Classificar transportadoras por quadrante (custo x SLA) é mais eficaz do que analisar cada métrica isoladamente
- O custo por kg é um KPI mais justo do que o custo absoluto, pois normaliza operações de diferentes volumes
- Saving potencial calculado com benchmark de percentil evita comparações com outliers
