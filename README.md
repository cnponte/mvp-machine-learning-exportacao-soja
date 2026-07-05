# mvp-machine-learning-exportacao-soja

MVP de Machine Learning para previsão da exportação mensal brasileira de soja utilizando Python e Prophet

# Automação e Previsão de Indicadores Econômicos Sazonais Utilizando Python e Machine Learning

## Sobre o Projeto

Este projeto foi desenvolvido como MVP para a disciplina de Machine Learning & Analytics da pós-graduação.

O objetivo é demonstrar o desenvolvimento completo de um projeto de aprendizado de máquina aplicado à previsão de séries temporais, utilizando dados públicos das exportações brasileiras de soja disponibilizados pelo Comex Stat.

O projeto contempla todas as etapas fundamentais de um fluxo de Machine Learning, incluindo preparação dos dados, análise exploratória, treinamento de modelos, avaliação dos resultados e discussão das limitações da solução proposta.

## Objetivo do Projeto

Desenvolver um MVP capaz de analisar e prever a exportação mensal brasileira de soja a partir de dados públicos do Comex Stat, utilizando técnicas de Machine Learning aplicadas a séries temporais.

O projeto busca demonstrar como a automação da preparação dos dados e a utilização de modelos preditivos podem apoiar a análise de indicadores econômicos e a tomada de decisão baseada em dados.

## Dataset

O conjunto de dados utilizado corresponde às exportações mensais brasileiras de soja (NCM 12019000), obtidas por meio do Comex Stat, plataforma oficial do Ministério do Desenvolvimento, Indústria, Comércio e Serviços (MDIC).

**Período analisado:**
- 2022
- 2023
- 2024
- 2025

**Variável analisada:**
- Quilograma Líquido exportado por mês.

Os dados foram exportados em formato Excel e utilizados para construção da série temporal empregada na modelagem.
## Dataset

O conjunto de dados utilizado corresponde às exportações mensais brasileiras de soja (NCM 12019000), obtidas por meio do **Comex Stat**, plataforma oficial do Ministério do Desenvolvimento, Indústria, Comércio e Serviços (MDIC).

Os dados foram exportados em formato Excel e utilizados na construção da série temporal empregada na modelagem.

### Fonte dos dados

Comex Stat (MDIC):
https://comexstat.mdic.gov.br/pt/geral/155521

### Arquivo utilizado

O arquivo Excel utilizado nesta análise encontra-se disponível neste repositório para garantir a reprodução completa do notebook.

## Tecnologias Utilizadas

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Prophet
- Scikit-Learn

## Fluxo do Projeto

O desenvolvimento do MVP seguiu as seguintes etapas:

1. Coleta dos dados no Comex Stat.
2. Importação e organização da base de dados.
3. Preparação da série temporal.
4. Análise exploratória dos dados.
5. Treinamento dos modelos de Machine Learning.
6. Avaliação dos resultados.
7. Comparação entre os modelos.
8. Geração de previsões futuras.

## Modelos de Machine Learning

Foram avaliados dois modelos para a previsão da série temporal:

### Prophet

O Prophet foi utilizado como principal modelo de previsão por ser uma ferramenta desenvolvida especificamente para séries temporais, sendo capaz de identificar tendências e sazonalidades presentes nos dados.

### Regressão Linear

A Regressão Linear foi utilizada como modelo baseline, permitindo comparar seu desempenho com um modelo especializado em séries temporais.

## Principais Resultados

Os modelos foram avaliados utilizando as métricas MAE (Erro Absoluto Médio), RMSE (Raiz do Erro Quadrático Médio) e MAPE (Erro Percentual Absoluto Médio).

A comparação demonstrou que o modelo Prophet apresentou desempenho superior ao modelo de Regressão Linear, sendo mais eficiente para representar o comportamento sazonal da série temporal.

Entre os resultados observados destacam-se:

- Identificação clara da sazonalidade das exportações brasileiras de soja.
- Geração de previsões para períodos futuros.
- Comparação entre valores reais e previstos.
- Avaliação quantitativa do desempenho dos modelos.

## Como Executar o Projeto

1. Clone este repositório.
2. Abra o notebook no Google Colab.
3. Certifique-se de que o arquivo Excel esteja disponível conforme a estrutura do projeto.
4. Execute as células na ordem em que aparecem no notebook.
5. Ao final, serão gerados os gráficos, métricas e previsões do modelo.

## Limitações do Projeto

Este MVP foi desenvolvido com fins acadêmicos e apresenta algumas limitações:

- A série histórica utilizada contempla apenas quatro anos de dados.
- Foram consideradas apenas informações de volume exportado, sem variáveis externas como câmbio, preços internacionais, clima ou produção agrícola.
- O modelo pode apresentar maior erro em meses com comportamento atípico ou eventos excepcionais.

## Possíveis Evoluções

Este projeto pode ser expandido com diversas melhorias, entre elas:

- Automatização da coleta dos dados diretamente do Comex Stat.
- Inclusão de variáveis econômicas e climáticas como fatores explicativos.
- Comparação com outros modelos de séries temporais, como ARIMA e LSTM.
- Geração automática de dashboards e relatórios gerenciais.
- Atualização periódica das previsões utilizando novos dados disponibilizados pelo Comex Stat.

## Autor

**Cássio Ponte**

Projeto desenvolvido como parte do MVP da disciplina de Machine Learning & Analytics da Pós-Graduação.

## Considerações Finais

Este projeto demonstra a aplicação prática de técnicas de Ciência de Dados e Machine Learning na análise de indicadores econômicos, desde a preparação dos dados até a avaliação de modelos preditivos. Além de atender aos requisitos acadêmicos do MVP, o trabalho estabelece uma base que pode ser evoluída para aplicações profissionais voltadas ao monitoramento e à previsão de indicadores do comércio exterior brasileiro.
