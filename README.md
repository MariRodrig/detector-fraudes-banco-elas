# Detector de Fraudes — Banco Elas

## Sobre o projeto

Projeto desenvolvido individualmente a partir de um desafio
do bootcamp Elas Tech, realizado pelo PagBank e pela SoulCode.

Após a atividade em grupo, decidi desenvolver novamente o projeto
do zero para consolidar meus conhecimentos em Python,
análise de dados e Machine Learning.

O objetivo é identificar transações bancárias suspeitas
a partir de padrões encontrados em uma base de dados simulada.

## Tecnologias utilizadas

- Python
- Pandas
- NumPy
- Scikit-learn
- Joblib
- Google Colab
- Git e GitHub

## Etapas do projeto

- Diagnóstico e limpeza dos dados.
- Análise exploratória.
- Identificação de padrões de fraude.
- Criação de novas variáveis.
- Treinamento e comparação de modelos.
- Avaliação por meio de métricas e validação cruzada.
- Persistência do modelo treinado.
- Implementação de uma função de previsão.

## Resultados

| Modelo | Precisão média | Recall médio |
|---|---:|---:|
| Árvore de Decisão | 91,6% | 82,4% |
| Random Forest | 100% | 78,5% |
| Regressão Logística | 82,9% | 68,5% |
| Random Forest balanceada | 100% | 68,5% |

A Árvore de Decisão foi escolhida por apresentar o maior
recall médio entre os modelos avaliados, além de permitir
uma interpretação mais clara das regras de classificação.

## Como executar

Instale as dependências:

```bash
pip install -r requirements.txt
```

Abra o notebook `ml/detector_fraudes.ipynb` no Google Colab
ou no VS Code com a extensão Jupyter.

Execute as células em sequência, mantendo o arquivo CSV
acessível no diretório de trabalho do notebook.

## Considerações finais

O projeto possui finalidade educacional e utiliza dados simulados.

Como evolução futura, pretendo explorar a integração do modelo
com uma API REST.

## Autora

Mariana Rodrigues