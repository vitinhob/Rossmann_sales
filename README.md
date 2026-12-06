# Rossmann | Análise de Promoções e Previsão de Vendas

## Sobre o projeto

Este projeto foi desenvolvido como Trabalho de Conclusão de Curso (TCC) da pós-graduação em Tecnologia para Negócios: AI, Data Science e Big Data.

O trabalho apresenta a aplicação integrada de Ciência de Dados (Data Science), Business Intelligence (BI) e Marketing na análise dos dados históricos de vendas da rede Rossmann.

O projeto busca identificar padrões de vendas, analisar a relação entre as ações promocionais e o desempenho comercial, desenvolver modelos preditivos e disponibilizar indicadores que auxiliem na tomada de decisão empresarial.

## Objetivos

- Realizar a limpeza, preparação e análise exploratória dos dados.
- Identificar padrões e tendências de vendas.
- Analisar a relação entre vendas, clientes e promoções.
- Desenvolver modelos de Regressão Linear para previsão de vendas.
- Comparar o desempenho dos modelos com estimativas baseadas na média histórica.
- Avaliar os resultados comerciais associados às ações promocionais.
- Desenvolver dashboards interativos no Power BI.

## Tecnologias utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab
- Microsoft Power BI
- Git e GitHub

## Base de dados

A base utilizada neste projeto é a Rossmann Store Sales, disponibilizada na plataforma Kaggle.

O conjunto de dados apresenta informações históricas de vendas, clientes, promoções, funcionamento e características das lojas.

| Indicador | Quantidade |
|---|---:|
| Registros históricos de vendas | 1.017.209 |
| Total de lojas | 1.115 |
| Lojas selecionadas para previsão agregada | 934 |
| Dias do período histórico | 942 |

**Período analisado:** janeiro de 2013 a julho de 2015.

**Fonte dos dados:**

[Rossmann Store Sales - Kaggle](https://www.kaggle.com/competitions/rossmann-store-sales/data)

## Metodologia

O desenvolvimento do projeto foi dividido nas seguintes etapas:

1. Importação e exploração inicial dos dados.
2. Verificação da qualidade e consistência dos registros.
3. Limpeza e preparação dos dados.
4. Análise exploratória das vendas e promoções.
5. Análise de correlação de Pearson.
6. Seleção das lojas com cobertura histórica completa.
7. Construção da série histórica e das variáveis preditoras.
8. Desenvolvimento da previsão agregada de vendas.
9. Comparação dos métodos preditivos.
10. Desenvolvimento da previsão individual da Loja 1.
11. Análise de Marketing e estratégias promocionais.
12. Exportação dos dados e desenvolvimento dos dashboards no Power BI.

## Data Science — Previsão de vendas

Foram desenvolvidas duas abordagens preditivas utilizando Regressão Linear:

- Previsão agregada de vendas de 934 lojas.
- Previsão individual de vendas da Loja 1.

Os modelos foram avaliados utilizando as métricas MAE (Mean Absolute Error) e RMSE (Root Mean Squared Error), com divisão cronológica dos dados em treinamento e teste.

### Previsão agregada — 934 lojas

| Modelo | MAE | RMSE |
|---|---:|---:|
| Regressão Linear Original | 447.263,71 | 660.668,41 |
| Regressão Linear Ajustada | 438.721,22 | 656.264,55 |
| Média Histórica | 957.418,11 | 1.261.393,31 |

A Regressão Linear Ajustada apresentou os menores erros de previsão entre os métodos avaliados.

### Previsão individual — Loja 1

| Modelo | MAE | RMSE |
|---|---:|---:|
| Regressão Linear | 573,59 | 699,19 |
| Média Histórica | 724,83 | 868,71 |

A Regressão Linear apresentou uma redução de aproximadamente:

- 20,87% no MAE.
- 19,51% no RMSE.

Os resultados demonstram o potencial da utilização de modelos preditivos como ferramentas de apoio ao planejamento comercial.

## Marketing — Análise das ações promocionais

A análise de Marketing foi desenvolvida com foco na Loja 1, buscando compreender a relação entre as promoções, o faturamento e o fluxo de clientes.

| Indicador | Sem promoção | Com promoção |
|---|---:|---:|
| Faturamento médio diário | 4.319,76 | 5.300,11 |
| Média diária de clientes | 539,71 | 594,02 |

### Principais resultados

- Faturamento médio 22,69% superior em dias promocionais.
- Média de clientes 10,06% superior em dias promocionais.

Os resultados indicam uma associação positiva entre a realização de promoções e o desempenho comercial da Loja 1.

Entretanto, a análise não estabelece uma relação direta de causa e efeito.

## Business Intelligence — Power BI

Foram desenvolvidos dashboards interativos no Microsoft Power BI para apresentação dos principais indicadores e resultados do projeto.

As visualizações contemplam:

- Indicadores gerais de vendas.
- Quantidade de clientes.
- Evolução histórica do faturamento.
- Análise de sazonalidade.
- Comparação entre vendas reais e previstas.
- Análise de desempenho promocional.
- Indicadores comerciais da Loja 1.

A integração entre Python e Power BI permite transformar os dados processados em informações visuais que auxiliam na interpretação dos resultados e na tomada de decisão.

## Como executar o projeto

1. Baixe o notebook disponibilizado neste repositório.
2. Acesse o Google Colab.
3. Importe o arquivo no formato `.ipynb`.
4. Baixe as bases `train.csv` e `store.csv` através do Kaggle.
5. Realize o upload das bases no Google Colab.
6. Execute as células do notebook na ordem apresentada.
7. Exporte os arquivos CSV gerados para utilização no Power BI.

O notebook contém comentários, documentação em Markdown, gráficos e explicações sobre as etapas desenvolvidas.

## Limitações do estudo

- Utilização de dados históricos entre 2013 e 2015.
- Seleção de 934 lojas com registros históricos completos para a previsão agregada.
- Utilização da Regressão Linear como principal técnica preditiva.
- Análise promocional detalhada restrita à Loja 1.
- Dependência de informações sobre funcionamento e promoções para realizar previsões futuras.
- Ausência de comprovação de causalidade entre promoções e aumento das vendas.

## Conclusão

O projeto demonstrou o potencial da aplicação integrada de Ciência de Dados, Business Intelligence e Marketing no contexto empresarial.

Os modelos preditivos apresentaram desempenho superior aos métodos de referência baseados na média histórica, enquanto as análises promocionais permitiram identificar informações relevantes sobre o comportamento comercial.

A utilização do Power BI complementou o projeto, proporcionando uma apresentação visual dos resultados e facilitando a interpretação dos indicadores.

## Autor

**Vitor Bordin**

- Graduado em Tecnologia em Banco de Dados.
- Concluindo Pós-graduação em Tecnologia para Negócios: AI, Data Science e Big Data.
- Interesse nas áreas de Ciência de Dados, Business Intelligence e Análise de Dados.

**Projeto acadêmico desenvolvido em 2026.**
