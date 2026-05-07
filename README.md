# Previsão de Score de Crédito com Machine Learning

## Descrição

Este projeto demonstra como usar inteligência artificial para prever o score de crédito de clientes. Utilizando dados históricos de clientes, treinamos modelos de machine learning para classificar o risco de crédito em categorias como "Bom", "Ok" ou "Ruim".

O projeto inclui:
- Análise exploratória de dados
- Pré-processamento com codificação de variáveis categóricas
- Treinamento de modelos (Random Forest e KNN)
- Avaliação de performance
- Previsão para novos clientes

## Tecnologias Utilizadas

- **Python**: Linguagem principal
- **Pandas**: Manipulação de dados
- **Scikit-learn**: Algoritmos de machine learning
- **Jupyter Notebook**: Ambiente interativo para execução

## Como Executar

1. **Clone o repositório**:
   ```bash
   git clone https://github.com/gideaofigueiredo/previsao-com-machine-learning.git
   cd previsao-com-machine-learning
   ```

2. **Instale as dependências**:
   ```bash
   pip install pandas scikit-learn
   ```

3. **Execute o notebook**:
   - Abra o arquivo `projeto.ipynb` no Jupyter Notebook ou VS Code
   - Execute as células sequencialmente

## Estrutura do Projeto

```
├── clientes.csv          # Dados de treinamento dos clientes
├── novos_clientes.csv    # Dados dos novos clientes para previsão
├── projeto.ipynb         # Notebook principal com todo o código
└── README.md             # Este arquivo
```

## Resultados

- **Random Forest**: Modelo principal com boa acurácia na classificação
- **KNN**: Modelo alternativo para comparação
- As previsões são geradas para novos clientes baseadas no modelo treinado