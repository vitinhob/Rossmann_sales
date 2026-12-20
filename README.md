# SmartPromo Analytics | Inteligência Comercial e Planejamento Promocional

## Sobre o projeto

Este projeto foi desenvolvido como parte do Trabalho de Conclusão de Curso (TCC), na modalidade de Modelagem de Negócio, da pós-graduação em Tecnologia para Negócios: AI, Data Science e Big Data da PUCRS.

A SmartPromo Analytics é uma proposta de empresa especializada em soluções de inteligência comercial, utilizando Ciência de Dados (Data Science), Business Intelligence (BI) e Machine Learning aplicados ao marketing e às vendas.

O projeto utiliza a base de dados Rossmann Store Sales como prova de conceito, demonstrando a aplicabilidade das tecnologias e dos serviços que a empresa pretende oferecer ao mercado.

A solução busca identificar padrões de vendas, analisar o desempenho das campanhas promocionais, desenvolver modelos preditivos e disponibilizar indicadores que auxiliem na tomada de decisão empresarial.

## Proposta de negócio

A SmartPromo Analytics tem como objetivo transformar dados históricos de vendas em informações estratégicas, auxiliando empresas no planejamento comercial e promocional.

### Público-alvo

Pequenas e médias empresas do setor varejista, com foco inicial no segmento de farmácias e drogarias que buscam melhorar suas estratégias de marketing e vendas por meio da análise de dados.

### Serviços propostos

- Análise de desempenho comercial.
- Identificação de tendências e sazonalidades.
- Análise de campanhas promocionais.
- Previsão de vendas utilizando Machine Learning.
- Desenvolvimento de dashboards personalizados.
- Suporte ao planejamento estratégico de marketing e vendas.

### Modelo de negócio

A empresa adotará um modelo de prestação de serviços B2B (Business to Business), baseado na cobrança de uma taxa inicial de implantação e mensalidades referentes à atualização das análises, manutenção dos dashboards e suporte técnico.

A SmartPromo Analytics representa uma proposta acadêmica de empreendimento, ainda não implantada comercialmente.

## Objetivos do protótipo

- Realizar a limpeza, preparação e análise exploratória dos dados.
- Identificar padrões, tendências e sazonalidades das vendas.
- Analisar a relação entre vendas, clientes e promoções.
- Desenvolver modelos de Regressão Linear e Random Forest para previsão de vendas.
- Comparar o desempenho dos modelos com estimativas baseadas na média histórica.
- Avaliar os resultados comerciais associados às ações promocionais.
- Desenvolver dashboards interativos no Power BI.
- Demonstrar o potencial técnico dos serviços propostos pela SmartPromo Analytics.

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

A base utilizada no desenvolvimento do protótipo é a Rossmann Store Sales, disponibilizada na plataforma Kaggle.

O conjunto de dados apresenta informações históricas de vendas, quantidade de clientes, promoções, funcionamento e características das lojas.

| Indicador | Quantidade |
|---|---:|
| Registros históricos de vendas | 1.017.209 |
| Total de lojas analisadas | 1.115 |
| Lojas selecionadas para previsão agregada | 934 |
| Dias do período histórico | 942 |

**Período analisado:** janeiro de 2013 a julho de 2015.

**Fonte dos dados:**

[Rossmann Store Sales - Kaggle](https://www.kaggle.com/competitions/rossmann-store-sales/data)

## Metodologia

O desenvolvimento do protótipo foi dividido nas seguintes etapas:

1. Importação e exploração inicial dos dados.
2. Verificação da qualidade e consistência dos registros.
3. Limpeza e preparação dos dados.
4. Análise exploratória das vendas e promoções.
5. Análise de correlação de Pearson.
6. Seleção das lojas com cobertura histórica completa.
7. Construção da série histórica e das variáveis preditoras.
8. Desenvolvimento da previsão agregada de vendas.
9. Aplicação e comparação dos modelos preditivos.
10. Desenvolvimento da previsão individual da Loja 1.
11. Análise de marketing e desempenho promocional.
12. Exportação dos dados e desenvolvimento dos dashboards no Power BI.

Essas etapas representam parte das atividades técnicas previstas pela SmartPromo Analytics durante a prestação dos serviços aos futuros clientes.

## Data Science — Previsão de vendas

Foram desenvolvidas duas abordagens preditivas utilizando Regressão Linear e Random Forest:

- Previsão agregada de vendas de 934 lojas.
- Previsão individual de vendas da Loja 1.

Os modelos foram avaliados utilizando as métricas MAE (Mean Absolute Error), RMSE (Root Mean Squared Error) e MAPE (Mean Absolute Percentage Error), com divisão cronológica dos dados em treinamento e teste.

### Previsão agregada — 934 lojas

| Modelo | MAE | RMSE | MAPE |
|---|---:|---:|---:|
| Regressão Linear Original | 447.263,71 | 660.668,41 | 22,11% |
| Regressão Linear Ajustada | 438.721,22 | 656.264,55 | 17,00% |
| Média Histórica | 957.418,11 | 1.261.393,31 | 17,98% |
| **Random Forest** | **366.468,36** | **540.263,69** | **6,91%** |

O Random Forest apresentou o melhor desempenho entre os métodos avaliados, registrando os menores erros de previsão.

Em comparação com a média histórica, o modelo apresentou uma redução de aproximadamente:

- 61,72% no MAE.
- 57,17% no RMSE.
- 61,58% no MAPE.

### Previsão individual — Loja 1

| Modelo | MAE | RMSE | MAPE |
|---|---:|---:|---:|
| Regressão Linear | 573,59 | 699,19 | 13,27% |
| Média Histórica | 724,83 | 868,71 | 17,29% |
| **Random Forest** | **513,03** | **655,54** | **11,63%** |

Na previsão individual da Loja 1, o Random Forest também apresentou o melhor desempenho, com redução aproximada de:

- 29,22% no MAE em comparação com a média histórica.
- 24,52% no RMSE em comparação com a média histórica.
- 12,31% no MAPE em comparação com a Regressão Linear.

Os resultados demonstram o potencial da utilização de modelos preditivos como ferramentas de apoio ao planejamento comercial e à redução de incertezas relacionadas às vendas futuras.

## Marketing — Análise das ações promocionais

A análise de marketing foi desenvolvida com foco na Loja 1, buscando compreender a relação entre as promoções, o faturamento e o fluxo de clientes.

| Indicador | Sem promoção | Com promoção | Variação |
|---|---:|---:|---:|
| Faturamento médio diário | 4.319,76 | 5.300,11 | +22,69% |
| Média diária de clientes | 539,71 | 594,02 | +10,06% |

### Principais resultados

- Faturamento médio 22,69% superior em dias promocionais.
- Média de clientes 10,06% superior em dias promocionais.

Os resultados indicam uma associação positiva entre a realização de promoções e o desempenho comercial da Loja 1.

No contexto da SmartPromo Analytics, esse tipo de análise poderá auxiliar os gestores na avaliação do desempenho promocional e no planejamento de futuras campanhas de marketing.

Entretanto, a análise não estabelece uma relação direta de causa e efeito entre as promoções e o aumento das vendas.

## Business Intelligence — Power BI

Foram desenvolvidos dois dashboards interativos no Microsoft Power BI para apresentar os principais indicadores e resultados do protótipo.

### Dashboard 1 — Análise comercial das lojas Rossmann

O primeiro dashboard apresenta uma visão geral do desempenho comercial das 1.115 lojas da rede Rossmann.

Principais visualizações:

- Faturamento total.
- Quantidade de lojas.
- Média de vendas das lojas abertas.
- Evolução mensal das vendas médias.
- Identificação de sazonalidades.
- Comparação das vendas médias com e sem promoção.
- Ranking das dez lojas com maior média de vendas.

### Dashboard 2 — Previsão de vendas e análise promocional

O segundo dashboard apresenta os resultados da previsão agregada de vendas das 934 lojas e da análise promocional da Loja 1.

Principais visualizações:

- Indicadores de avaliação dos modelos preditivos (MAE e RMSE).
- Comparação entre vendas reais e previstas.
- Comparação entre os modelos de previsão e a média histórica.
- Faturamento médio da Loja 1 com e sem promoção.

A integração entre Python e Power BI permite transformar os dados processados em informações visuais, facilitando a interpretação dos resultados e a tomada de decisão empresarial.

## Proposta de valor

A SmartPromo Analytics pretende oferecer soluções personalizadas de inteligência comercial, permitindo que pequenas e médias empresas utilizem seus dados históricos de maneira estratégica.

| Funcionalidade | Benefício esperado para o cliente |
|---|---|
| Análise de vendas | Melhor compreensão do desempenho comercial. |
| Identificação de sazonalidade | Planejamento antecipado de campanhas. |
| Análise de promoções | Avaliação do desempenho comercial em períodos promocionais. |
| Previsão de vendas | Redução de incertezas no planejamento comercial. |
| Ranking de lojas | Identificação das unidades com maior desempenho. |
| Indicadores gerenciais | Agilidade no acesso às informações. |
| Dashboards interativos | Facilidade na interpretação dos dados. |

O diferencial proposto consiste na integração entre Ciência de Dados, Business Intelligence e Marketing em uma solução complementar aos sistemas de gestão já utilizados pelas empresas.

## Como executar o projeto

1. Baixe o notebook disponibilizado neste repositório.
2. Acesse o Google Colab.
3. Importe o arquivo no formato `.ipynb`.
4. Baixe as bases `train.csv` e `store.csv` através do Kaggle.
5. Realize o upload das bases no Google Colab.
6. Execute as células do notebook na ordem apresentada.
7. Exporte os arquivos CSV gerados para utilização no Power BI.
8. Abra o arquivo `.pbix` disponibilizado no repositório e ajuste os caminhos das fontes de dados, caso necessário.

O notebook contém comentários, documentação em Markdown, gráficos e explicações sobre as etapas desenvolvidas.

### Arquivos do projeto

- [Notebook Python — Análise e previsão de vendas](Rossmann_previsão_vendas.ipynb)
- [Dashboard Power BI — Projeto Rossmann](power_bi/Dashboard_rossmann.pbix)
- [Pasta de imagens dos dashboards](imagens/)

## Limitações do estudo

- Utilização de dados históricos entre 2013 e 2015.
- Seleção de 934 lojas com registros históricos completos para a previsão agregada.
- Utilização de Regressão Linear e Random Forest nas abordagens preditivas.
- Análise promocional detalhada restrita à Loja 1.
- Dependência de informações sobre funcionamento e promoções para realizar previsões futuras.
- Ausência de comprovação de causalidade entre promoções e aumento das vendas.
- Necessidade de adaptação da solução às características dos dados de cada cliente.
- Ausência de validação comercial em empresas contratantes.

## Possibilidades de evolução

Como possibilidades de desenvolvimento futuro da SmartPromo Analytics, destacam-se:

- Automatização dos processos de ETL.
- Integração com sistemas de gestão empresarial (ERP).
- Desenvolvimento de simuladores de cenários promocionais.
- Avaliação de outros modelos de Machine Learning.
- Automatização das atualizações dos dashboards.
- Expansão dos serviços para outros segmentos do varejo.

## Conclusão

O desenvolvimento do protótipo utilizando a base Rossmann Store Sales demonstrou o potencial da aplicação integrada de Ciência de Dados, Business Intelligence e Marketing no contexto empresarial.

Os modelos preditivos apresentaram desempenho superior aos métodos de referência baseados na média histórica, com destaque para o Random Forest, que registrou os menores erros nas previsões agregada e individual.

As análises promocionais permitiram identificar informações relevantes sobre o comportamento comercial da Loja 1, enquanto os dashboards desenvolvidos no Power BI proporcionaram uma apresentação visual dos resultados e facilitaram a interpretação dos indicadores.

Os resultados obtidos representam uma demonstração técnica dos serviços propostos pela SmartPromo Analytics, evidenciando como a utilização estratégica dos dados poderá contribuir para o planejamento comercial e promocional das empresas varejistas.

A implantação e a viabilidade comercial do negócio ainda dependerão de validação junto ao mercado e aos potenciais clientes.

## Autor

**Vitor Bordin**

- Graduado em Tecnologia em Banco de Dados.
- Concluindo pós-graduação em Tecnologia para Negócios: AI, Data Science e Big Data — PUCRS.
- Conhecimentos em Python, SQL, Power BI, Ciência de Dados e Machine Learning.
- Interesse na aplicação da tecnologia e da análise de dados para solucionar problemas empresariais.

## Finalidade do projeto

Projeto acadêmico desenvolvido para fins educacionais, como demonstração da aplicação de Ciência de Dados, Business Intelligence e Machine Learning na modelagem de um negócio voltado ao marketing e às vendas.

A SmartPromo Analytics é uma proposta de empresa fictícia, sem vínculo comercial com a rede Rossmann.
