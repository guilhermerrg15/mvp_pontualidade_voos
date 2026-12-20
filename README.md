# MVP — Pontualidade dos voos domésticos regulares no Brasil em 2025

Este repositório tem a análise exploratória e a preparação da base **Voo Regular Ativo (VRA)** da ANAC, com as etapas de 2025.

O arquivo principal é "MVP_Pontualidade_Voos_Domesticos_2025.ipynb".

## Problema

A ideia é ver se o atraso da partida diminui até a chegada, se a pontualidade piora ao longo do dia e se cancelamento e atraso mudam conforme o aeroporto de origem.

Cada linha da base é uma etapa de voo.

## Dados

- Fonte: ANAC, VRA
- Período: janeiro a dezembro de 2025
- Arquivos: "data/raw/VRA_2025{mes}.csv.gz"
- Atualização registrada nos arquivos: 2026-11-28
- Repositório: https://github.com/guilhermerrg15/mvp_pontualidade_voos

Os CSVs originais foram só compactados.

## Como executar

1. Abra o notebook no Google Colab.
2. Execute todas as células, em ordem.
3. Se os arquivos já estiverem em "data/raw", o notebook lê essa cópia primeiro. Se não estiverem, o notebook lê:
   "https://raw.githubusercontent.com/guilhermerrg15/mvp_pontualidade_voos/main/data/raw"

Com o repositório público, não é preciso token nem conta extra.

## Dependências

As versões usadas estão em "requirements.txt". O notebook também mostra as versões do ambiente em que for rodado.
