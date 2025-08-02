# Análise de Dados Meteorológicos Espaciais da NASA

Este projeto realiza uma análise exploratória de dados (EDA) sobre eventos CME (Ejeções de Massa Coronal) registrados pela NASA. O objetivo é entender padrões, tendências e características dos eventos, utilizando Python e bibliotecas de ciência de dados.

## Bibliotecas Utilizadas

- **pandas**: manipulação e análise de dados
- **numpy**: operações numéricas
- **matplotlib**: visualização de dados
- **seaborn**: visualização estatística

## Etapas da Análise

### 1. Importação dos Dados

Os dados são carregados a partir do arquivo `cme_events_2year.csv`. Caso o arquivo não seja encontrado, uma mensagem de erro é exibida.

### 2. Visualização Inicial

- Exibição das primeiras linhas do DataFrame para garantir que os dados foram carregados corretamente.
- Verificação das colunas e dos tipos de dados presentes.

### 3. Tratamento de Dados

- Conversão das colunas de data e hora para o formato `datetime`.
- Verificação e remoção de colunas com valores ausentes.
- Renomeação das colunas para nomes em português, facilitando a análise.

### 4. Análise Exploratória

- **Estatísticas descritivas**: uso do método `describe()` para obter média, desvio padrão, valores mínimos, máximos e quartis das variáveis numéricas.
- **Frequência das categorias**: contagem dos valores únicos nas colunas categóricas, como catálogo e instrumentos.

### 5. Análise Temporal

- Visualização da quantidade de eventos por mês, identificando tendências e sazonalidades.

### 6. Análise Geográfica

- Gráfico de dispersão (scatterplot) mostrando a distribuição dos eventos por latitude e longitude.

### 7. Correlação entre Variáveis

- Cálculo e visualização da matriz de correlação entre variáveis numéricas, como velocidade, meio ângulo, latitude e longitude.

### 8. Eventos Potencialmente Geoefetivos

- Quantificação dos eventos classificados como potencialmente geoefetivos.
- Comparação da velocidade média entre eventos geoefetivos e não geoefetivos.

### 9. Visualizações Adicionais

- Histograma da distribuição da velocidade dos eventos.
- Boxplot da velocidade por categoria de velocidade.

## Como Executar

1. Certifique-se de ter o arquivo `cme_events_2year.csv` no mesmo diretório do notebook.
2. Instale as dependências necessárias: