# 🏦 Bank Marketing Analytics & Machine Learning

<div align="center">

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-yellow)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)
![License](https://img.shields.io/badge/License-MIT-green)

Projeto de análise exploratória, classificação supervisionada e segmentação de clientes utilizando o dataset Bank Marketing.

</div>

---

# 📌 Sobre o Projeto

Este projeto aplica técnicas de:

* Data Analysis
* Exploratory Data Analysis (EDA)
* Machine Learning
* Clustering
* Customer Segmentation

utilizando o famoso dataset **Bank Marketing**, amplamente empregado em estudos de Ciência de Dados e Machine Learning.

O objetivo é analisar o comportamento dos clientes de campanhas de marketing bancário e construir modelos capazes de:

✅ Prever adesão a campanhas

✅ Identificar padrões de comportamento

✅ Segmentar clientes automaticamente

✅ Extrair insights relevantes para negócios

---

# 🚀 Funcionalidades

## 📊 Análise Exploratória de Dados (EDA)

* Estatísticas descritivas
* Distribuição das variáveis
* Heatmaps de correlação
* Balanceamento de classes
* Visualizações gráficas

---

## 🤖 Machine Learning Supervisionado

Modelo utilizado:

* Random Forest Classifier

Objetivos:

* Prever se o cliente irá aderir à campanha
* Avaliar métricas de desempenho
* Interpretar importância das variáveis

---

## 🧠 Segmentação de Clientes

Algoritmo utilizado:

* K-Means Clustering

Objetivos:

* Agrupar clientes semelhantes
* Detectar padrões de comportamento
* Auxiliar estratégias de marketing

---

# 📂 Estrutura do Projeto

```bash
.
├── bank_marketing/
│   ├── bank.csv
│   ├── bank-full.csv
│   ├── bank-additional.csv
│   ├── bank-additional-full.csv
│   ├── bank-names.txt
│   └── bank-additional-names.txt
│
├── EDA.ipynb
├── Respostas.ipynb
├── README.md
└── requirements.txt
```

---

# 📁 Dataset

## Bank Marketing Dataset

O dataset contém informações de campanhas de marketing direto realizadas por instituições bancárias.

### Principais Variáveis

| Variável  | Descrição                     |
| --------- | ----------------------------- |
| age       | Idade do cliente              |
| job       | Profissão                     |
| marital   | Estado civil                  |
| education | Escolaridade                  |
| balance   | Saldo bancário                |
| housing   | Financiamento imobiliário     |
| loan      | Empréstimo pessoal            |
| contact   | Tipo de contato               |
| duration  | Duração da ligação            |
| campaign  | Número de contatos realizados |
| y         | Resultado da campanha         |

---

# 🛠️ Tecnologias Utilizadas

## Linguagem

* Python 3

## Bibliotecas

* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn

## Ambiente

* Jupyter Notebook
* VS Code
* Google Colab

---

# 📈 Etapas do Projeto

# 1️⃣ Exploratory Data Analysis (EDA)

Arquivo:

```bash
EDA.ipynb
```

## Análises Realizadas

### ✔️ Estrutura dos Dados

* Tipos de dados
* Valores ausentes
* Estatísticas descritivas

---

### ✔️ Distribuição da Variável Alvo

Análise da variável:

```python
'y'
```

Objetivo:

* Verificar desbalanceamento entre classes
* Entender distribuição de respostas positivas e negativas

---

### ✔️ Visualizações

Foram utilizados:

* Histogramas
* Heatmaps
* Countplots
* Scatterplots
* Boxplots

---

# 2️⃣ Machine Learning Supervisionado

Arquivo:

```bash
Respostas.ipynb
```

---

## Modelo Utilizado

# 🌲 Random Forest Classifier

O modelo Random Forest foi escolhido devido à sua:

* Robustez
* Boa generalização
* Capacidade de lidar com dados mistos
* Resistência a overfitting

---

## ⚙️ Pré-processamento

### Transformação de Variáveis Categóricas

```python
LabelEncoder()
```

---

### Divisão Treino/Teste

```python
train_test_split()
```

---

### Padronização de Dados

```python
StandardScaler()
```

---

# 📊 Métricas de Avaliação

## Accuracy

genui{"math_block_widget_always_prefetch_v2":{"content":"Accuracy = \frac{TP + TN}{TP + TN + FP + FN}"}}

---

## Precision

genui{"math_block_widget_always_prefetch_v2":{"content":"Precision = \frac{TP}{TP + FP}"}}

---

## Recall

genui{"math_block_widget_always_prefetch_v2":{"content":"Recall = \frac{TP}{TP + FN}"}}

---

## F1-Score

genui{"math_block_widget_always_prefetch_v2":{"content":"F1 = 2 \cdot \frac{Precision \cdot Recall}{Precision + Recall}"}}

---

# 🔍 Principais Insights

## 📌 Classificação

* O modelo apresentou melhor desempenho na classe negativa (`no`)
* Existe desbalanceamento significativo entre as classes
* Algumas variáveis possuem forte impacto preditivo

---

## 📌 Variáveis Mais Importantes

As features com maior relevância foram:

* `duration`
* `balance`
* `age`

---

# 3️⃣ Segmentação de Clientes

## Técnica Utilizada

# 🧩 K-Means Clustering

O algoritmo K-Means foi utilizado para identificar grupos de clientes com comportamentos semelhantes.

---

## Objetivos da Segmentação

* Melhorar campanhas de marketing
* Identificar perfis de clientes
* Personalizar estratégias comerciais
* Detectar padrões de comportamento

---

## Número de Clusters

```python
n_clusters = 3
```

---

# 📉 Visualizações

O projeto inclui gráficos para:

* Distribuição de classes
* Correlação entre variáveis
* Importância das features
* Clusters de clientes
* Matrizes de confusão

---

# 🧠 Conceitos Demonstrados

* Data Science
* Machine Learning
* Supervised Learning
* Classification
* Clustering
* Feature Engineering
* Data Visualization
* Customer Segmentation
* Predictive Analytics

---

# ▶️ Como Executar

## 1. Clone o Repositório

```bash
git clone https://github.com/seu-usuario/seu-repositorio.git
```

---

## 2. Acesse a Pasta

```bash
cd seu-repositorio
```

---

## 3. Instale as Dependências

```bash
pip install -r requirements.txt
```

Ou:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

---

## 4. Execute os Notebooks

### EDA

```bash
EDA.ipynb
```

### Machine Learning

```bash
Respostas.ipynb
```

---

# 📦 Exemplo de requirements.txt

```txt
pandas
numpy
matplotlib
seaborn
scikit-learn
jupyter
```

---

# 💼 Aplicações Reais

As técnicas utilizadas neste projeto podem ser aplicadas em:

* CRM
* Marketing Bancário
* Segmentação de Clientes
* Business Intelligence
* Sistemas de Recomendação
* Detecção de padrões comportamentais
* Previsão de conversão de clientes

---

# 📚 Aprendizados Demonstrados

Este projeto demonstra conhecimentos em:

✅ Ciência de Dados

✅ Pré-processamento de dados

✅ Machine Learning supervisionado

✅ Segmentação de clientes

✅ Avaliação de modelos

✅ Visualização de dados

✅ Interpretação de resultados

---

# 📌 Melhorias Futuras

* Implementar XGBoost e LightGBM
* Ajuste de hiperparâmetros
* Cross Validation
* Deploy do modelo
* Dashboard interativo
* API para predição

---

# 🤝 Contribuição

Contribuições são bem-vindas.

Sinta-se livre para abrir:

* Issues
* Pull Requests
* Sugestões de melhorias

---

# 📄 Licença

Este projeto está sob a licença MIT.

---

# 👨‍💻 Autor

Desenvolvido para estudos de:

* Data Science
* Machine Learning
* Customer Analytics
* Segmentação de Clientes
* Inteligência de Negócios

---

<div align="center">

⭐ Se este projeto foi útil para você, considere dar uma estrela no repositório.

<
