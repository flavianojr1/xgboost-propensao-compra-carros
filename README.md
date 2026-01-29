# Projeto de Análise de Propensão à Compra de Carros com XGBoost

Este projeto foi desenvolvido como parte do curso da EBAC (Escola Britânica de Artes Criativas e Tecnologia) para demonstrar a aplicação do algoritmo XGBoost na previsão de propensão à compra de veículos por clientes.

## 📋 Visão Geral

O objetivo deste projeto é desenvolver um modelo preditivo que identifique a probabilidade de um cliente adquirir um veículo com base em suas características demográficas e financeiras. O projeto utiliza o algoritmo XGBoost, conhecido por seu alto desempenho em problemas de classificação.

## 📊 Dados

O conjunto de dados contém as seguintes variáveis:
- **Age**: Idade do cliente
- **AnnualSalary**: Salário anual do cliente
- **Gender**: Gênero do cliente (convertido para valores numéricos)
- **Purchased**: Variável alvo (0 = não comprou, 1 = comprou)

## 🛠️ Metodologia

1. **Pré-processamento dos Dados**
   - Remoção de colunas desnecessárias (ID do usuário)
   - Codificação de variáveis categóricas (Label Encoding para gênero)
   - Divisão dos dados em conjuntos de treino e teste (80/20)

2. **Análise Exploratória**
   - Análise de correlação entre as variáveis
   - Identificação das features mais relevantes

3. **Modelagem**
   - Implementação do algoritmo XGBoost
   - Ajuste de hiperparâmetros
   - Treinamento e validação do modelo

4. **Avaliação**
   - Métricas de desempenho: Acurácia, Precisão, Recall, F1-Score, AUC-ROC
   - Análise da matriz de confusão
   - Curva ROC

## 📈 Resultados

O modelo XGBoost obteve os seguintes resultados no conjunto de teste:
- **Acurácia**: 91.00%
- **Precisão**: 88.75%
- **Recall**: 88.75%
- **F1-Score**: 88.75%
- **AUC-ROC**: 96.69%

## 🔍 Principais Descobertas

1. **Fatores mais influentes** na decisão de compra:
   - Idade do cliente (maior importância relativa)
   - Salário anual
   - Gênero (menor influência na decisão)

2. O modelo demonstrou excelente capacidade de generalização, com desempenho consistente entre os conjuntos de treino e teste.

3. A análise de correlação inicial foi validada pelo modelo, que confirmou as mesmas variáveis como mais relevantes para a previsão.

## 🚀 Como Executar

1. Certifique-se de ter as dependências instaladas:
   ```
   pip install -r requirements.txt
   ```

2. Execute o notebook Jupyter `MOD39_EXERCICIO.ipynb` para reproduzir a análise completa.

## 📂 Estrutura do Projeto

```
xgboost-propensao-compra-carros/
├── CARRO_CLIENTES.csv       # Conjunto de dados original
├── MOD39_EXERCICIO.ipynb    # Notebook com a análise completa
└── README.md                # Este arquivo
```

## 📚 Bibliotecas Utilizadas

- pandas
- numpy
- xgboost
- scikit-learn
- matplotlib
- seaborn

## 📝 Licença

Este projeto foi desenvolvido para fins educacionais como parte do curso da EBAC.
