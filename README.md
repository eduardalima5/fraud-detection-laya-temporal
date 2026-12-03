
# Detecção de Fraudes com LAYA e Aprendizado de Máquina

Este repositório contém os experimentos desenvolvidos para o Trabalho de Conclusão de Curso em Ciência da Computação na Universidade Federal do Ceará (UFC), Campus Quixadá.

O projeto investiga a detecção de fraudes em transações de comércio eletrônico por meio da comparação entre algoritmos clássicos de aprendizado de máquina e o modelo de decisão **LAYA**, pertencente à família System One.

## Objetivo

Comparar o desempenho de Regressão Logística, Random Forest, XGBoost e LAYA na identificação de transações fraudulentas, considerando o desbalanceamento das classes e a capacidade de generalização para transações posteriores às utilizadas no treinamento.

## Conjunto de dados

Foi utilizado o **IEEE-CIS Fraud Detection**, disponibilizado na plataforma Kaggle.

- 590.540 transações rotuladas;
- Aproximadamente 3,5% de fraudes;
- Informações transacionais e de identidade;
- Atributo `TransactionDT` utilizado para ordenação temporal.

Dataset: https://www.kaggle.com/c/ieee-fraud-detection

Os arquivos originais não estão incluídos neste repositório.

## Metodologia

### Divisão temporal

As transações foram divididas cronologicamente, sem embaralhamento entre as partições:

- Treinamento: 70%
- Validação: 15%
- Teste: 15%

### Modelos avaliados

**Algoritmos clássicos:**
- Logistic Regression
- Random Forest
- XGBoost

Os classificadores foram avaliados com a distribuição original e com Random Under-Sampling (RUS), na proporção de 1:4 entre fraudes e transações legítimas.

A seleção de hiperparâmetros utilizou Optuna, com cinco tentativas por configuração e validação cruzada estratificada de cinco dobras dentro do treinamento.

**LAYA (System One):**
- Zero-shot, sem fine-tuning;
- Fine-tuning supervisionado, durante uma época, com dados submetidos ao RUS.

Os classificadores clássicos receberam atributos numéricos diretamente. O LAYA recebeu uma representação textual compacta desses valores, sem os nomes dos atributos.

### Avaliação

Os limiares de decisão foram selecionados na validação temporal, buscando maximizar o F1-score da classe fraudulenta.

A avaliação final utilizou o conjunto de teste temporal, considerando métricas como:

- F1-score
- Precision e Recall
- Average Precision (AP)
- ROC-AUC
- Matriz de confusão

## Organização do repositório

- `modelos_classicos.ipynb` — treinamento, otimização e avaliação dos classificadores clássicos.
- `laya.ipynb` — experimentos zero-shot e fine-tuning do LAYA.

## Ambiente de execução

Os experimentos foram desenvolvidos em Python, utilizando notebooks Jupyter no Google Colab com GPU NVIDIA A100.

As principais dependências incluem Scikit-learn, XGBoost, Optuna, Imbalanced-learn, Category Encoders, PyTorch, Transformers e LAYA.

As versões das bibliotecas e as condições de execução devem ser verificadas nos respectivos notebooks, pois atualizações do ambiente podem afetar a reprodução dos resultados.

## Como executar

1. Baixar o conjunto IEEE-CIS Fraud Detection no Kaggle.
2. Abrir os notebooks no Google Colab.
3. Configurar o acesso aos arquivos de dados.
4. Instalar as dependências indicadas nos notebooks.
5. Executar as células na ordem apresentada.

A execução integral dos experimentos pode exigir recursos computacionais elevados, especialmente durante o fine-tuning do LAYA.

## Limitações

Os experimentos compartilham o mesmo conjunto de teste temporal, mas utilizam diferentes representações de entrada e condições de treinamento. Portanto, os resultados caracterizam as configurações implementadas, não permitindo atribuir todas as diferenças exclusivamente às arquiteturas dos modelos.

Além disso, a validação cruzada interna dos classificadores clássicos utiliza embaralhamento, diferentemente da divisão temporal principal.

## Autoria

Projeto desenvolvido no âmbito de um Trabalho de Conclusão de Curso em Ciência da Computação — Universidade Federal do Ceará, Campus Quixadá.
