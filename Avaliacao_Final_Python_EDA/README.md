# Avaliação Final — Análise Exploratória de Dados (EDA) com Python

Projeto de conclusão da unidade de Python do Bootcamp de Análise de Dados (**Generation Brasil**), focado na limpeza, exploração visual e geração de insights estratégicos a partir de uma base de vendas de e-commerce.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/15jyte45v6hL9ouhCqZ_gycAgySVaoBe8)

## Etapas Desenvolvidas

1. **Inspeção Inicial:** Carregamento dos dados com Pandas e análise estatística descritiva (`.head()` e `.describe()`).
2. **Diagnóstico de Anomalias:** Identificação de valores ausentes (`NaN`) e registros duplicados.
3. **Limpeza e Tratamento:** Imputação de valores ausentes pela mediana, remoção de duplicatas e filtragem de outliers pelo método do Intervalo Interquartil (**IQR**).
4. **Exploração Visual:** Criação de histograma (distribuição de vendas) e gráfico de barras (ticket médio por quantidade de itens) com Matplotlib e Seaborn.
5. **Engenharia de Atributos:** Criação da métrica `vendas_por_unidade` e agregação por categoria de produto.
6. **Insights Acionáveis:** Recomendações de precificação, promoções progressivas e estratégias comerciais baseadas nos dados.

## Tecnologias Utilizadas

- **Python** (Pandas, Matplotlib, Seaborn)
- **Google Colab**
