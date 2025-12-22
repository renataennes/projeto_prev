# Análise de Custos de Planos de Saúde (Insurance Cost Analysis)

Este projeto realiza uma análise exploratória de dados (EDA) em um conjunto de dados de seguros de saúde para identificar os principais fatores que influenciam os custos médicos individuais.

## 📌 Objetivo
O objetivo principal é entender como variáveis como idade, IMC (BMI), região e hábitos (tabagismo) impactam o valor final cobrado pela seguradora (`charges`), fornecendo insights que poderiam auxiliar na precificação de planos ou em estratégias de saúde preventiva.

## 📊 Principais Insights
![Análise de Custos por Idade e Tabagismo](dispersao.png)
* **O impacto do tabagismo:** O status de fumante é a variável com maior correlação com custos elevados. Fumantes apresentam uma média de gastos significativamente superior a não-fumantes, independentemente da idade.
* **Idade e Tendência Linear:** Existe uma progressão clara de aumento de custos conforme a idade avança, porém, essa progressão é segmentada por grupos de risco.
* **Limitação do Modelo Linear:** Observou-se que para custos acima de $20.000, as variáveis param de seguir uma tendência linear simples, sugerindo a necessidade de modelos de Machine Learning mais complexos (como árvores de decisão ou modelos não-lineares) para previsões precisas.

## 🛠️ Tecnologias Utilizadas
* **Python 3.x**
* **Pandas**: Manipulação e limpeza de dados.
* **Seaborn/Matplotlib**: Visualização de dados e exploração estatística.
* **Numpy**: Operações matemáticas.

## 📁 Estrutura do Repositório
* `insurance.csv`: Base de dados original.
* `scripts.ipynb`: Notebook com todo o código e visualizações.
* `requirements.txt`: Lista de dependências para rodar o projeto.

## 🚀 Como rodar o projeto
1. Clone o repositório.
2. Instale as dependências: `pip install -r requirements.txt`.
3. Abra o Jupyter Notebook ou VS Code para executar o arquivo `.ipynb`.
