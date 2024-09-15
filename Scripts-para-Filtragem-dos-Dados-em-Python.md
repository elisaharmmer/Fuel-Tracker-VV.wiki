<h1>SCRIPTS.PY 🐍 </h1>

# Introdução 💻 

<p>A análise de dados relacionados aos valores de combustíveis, especificamente nos postos da cidade de Vila Velha, exige um tratamento rigoroso e eficiente, devido ao grande volume de informações e à necessidade de padronização dos dados. Neste projeto, trabalhamos com **109 planilhas** extraídas do site do governo brasileiro – Gov.br – contendo os seguintes dados: valores de combustíveis, cnpj, razão social, nome fantasia, cep, endereço e bairro. O processo de filtragem e limpeza foi realizado utilizando a linguagem Python no ambiente de desenvolvimento PyCharm. Este documento descreve em detalhes o procedimento adotado para garantir a qualidade e a integridade dos dados antes de serem utilizados para análises e insights aos usuários.

# Objetivo 🎯 

<p>O objetivo principal foi limpar, filtrar e organizar os dados das planilhas, transformando informações brutas e desorganizadas em um conjunto de dados limpo, coerente e adequado para análises posteriores. Para isso, realizamos:</p>

* Remoção de dados irrelevantes ou inconsistentes.
* Padronização de colunas e tipos de dados.
* Transformação dos dados para adequá-los às necessidades específicas do projeto.
* Validação e correção de dados faltantes ou inconsistentes.

# Ferramentas Utilizadas 🛠️ 

* Python: Linguagem de programação principal para o processamento e limpeza dos dados.
* PyCharm: Ambiente de desenvolvimento integrado (IDE) utilizado para desenvolver e rodar os scripts Python.
* Bibliotecas Python: Utilizamos várias bibliotecas populares para manipulação de dados, incluindo: Pandas, Para a manipulação de estruturas de dados (DataFrames); NumPy, para operações matemáticas e de array e OpenPyXL, para ler e escrever arquivos Excel. 📂

# Etapas do Processo ⚙️ 

## 1. Carregamento e Pré-visualização dos Dados

<p>O primeiro passo no processo foi carregar as 109 planilhas utilizando a biblioteca Pandas, que permite a leitura de arquivos Excel com grande facilidade. Cada planilha foi lida e armazenada em um DataFrame.
</p>

```ls
import pandas as pd

# Carregar uma das planilhas como exemplo
df = pd.read_excel('caminho_para_planilha.xlsx')

# Exibir as primeiras linhas para ver a estrutura dos dados
print(df.head())
```

<p>Nesta fase inicial, fizemos uma análise exploratória dos dados, visualizando as colunas, identificando a presença de valores ausentes (NaN), e verificando a qualidade dos dados.</p>

## 2. Limpeza de Dados

<p>Após a pré-visualização, realizamos a limpeza dos dados. Isso incluiu:

Remoção de colunas irrelevantes: Muitas colunas nas planilhas continham informações que não eram relevantes para a análise. Essas colunas foram eliminadas para simplificar o DataFrame e focar nas informações essenciais.</p>

```ls
colunas_irrelevantes = ['Coluna1', 'Coluna2']
df.drop(columns=colunas_irrelevantes, inplace=True)
```

<p>Tratamento de valores ausentes: Dados faltantes (NaN) podem comprometer a análise, então adotamos uma estratégia de preenchimento ou remoção dependendo da importância da coluna. Para valores numéricos, utilizamos a média ou mediana, enquanto para valores categóricos optamos por preencher com a moda ou remover a linha.</p>

```ls
# Exemplo de preenchimento de valores ausentes com a média
df['preco_combustivel'].fillna(df['preco_combustivel'].mean(), inplace=True)
```

<p>Conversão de tipos de dados: Em alguns casos, os dados estavam no formato inadequado (ex: strings ao invés de números). Fizemos a conversão necessária para garantir que todos os dados estavam no tipo correto.</p>

```ls
df['preco_combustivel'] = pd.to_numeric(df['preco_combustivel'], errors='coerce')
```

## 3. Padronização dos Dados
Com os dados limpos, o próximo passo foi padronizá-los. Isso envolveu:

* Renomeação de colunas para garantir que os nomes fossem consistentes em todas as planilhas.

* Formatação de datas: Alguns dados de datas estavam em formatos diferentes, então foi necessário unificar para um padrão adequado.

```ls
df['data'] = pd.to_datetime(df['data'], format='%d/%m/%Y')
```

* Normalização de valores categóricos: Em algumas colunas, como a de estados ou cidades, encontramos variações na forma de escrever os mesmos valores. Para evitar inconsistências, fizemos a normalização, padronizando essas entradas.

```ls
df['estado'] = df['estado'].str.upper()  # Exemplo de padronização para maiúsculas
```
## 4. Validação e Armazenamento dos Dados Limpos

* Após a limpeza e padronização, foi feita uma validação dos dados. Aqui, verificamos novamente a presença de possíveis inconsistências e confirmamos que os dados estavam prontos para serem armazenados e analisados.

* Exportação dos dados limpos: Após o processo de filtragem e limpeza, os dados foram exportados para novos arquivos Excel ou CSV.

```ls
df.to_csv('dados_limpados.csv', index=False)
```

Esses arquivos processados foram então prontos para serem utilizados no banco de dados ou em análises subsequentes.


***

# Considerações Finais ⚡ 

<p>A limpeza e a padronização dos dados de combustíveis foram cruciais para garantir que a análise posterior fosse baseada em dados confiáveis e consistentes. A utilização de Python, junto com suas poderosas bibliotecas, permitiu realizar esse trabalho de maneira eficiente, mesmo com um grande volume de dados. Com o dataset devidamente tratado, estamos prontos para realizar análises mais aprofundadas e tirar insights valiosos para o projeto.</p>