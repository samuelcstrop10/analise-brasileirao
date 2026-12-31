Minhas notas

===============================================================================

Ambiente

python -m venv .venv cria o ambiente virtual do projeto

.venv\Scripts\activate ativa o ambiente

pip install pandas matplotlib ipykernel instala as bibliotecas

===============================================================================

Carregar e explorar

import pandas as pd importa o pandas com o apelido pd

df = pd.read_csv(url) lê o CSV e guarda a tabela com o nome df

df.head() mostra as primeiras linhas

df.shape mostra o número de linhas e colunas

df.info() mostra tipos e valores preenchidos

===============================================================================

Limpar e preparar

pd.to_datetime() converte texto em data

.dt.year pega o ano de uma data

df.loc[linhas, "coluna"] = valor altera só as linhas escolhidas

===============================================================================

Analisar

df["a"] == df["b"] compara as colunas e responde True ou False em cada linha

df["vencedor"] == "-" compara uma coluna com um texto

.mean() calcula a média. Em True e False, dá a proporção de True

df.groupby("temporada") separa os dados em grupos, um por temporada

Aproveitamento é (3 x vitórias + empates) / 3

===============================================================================

Gráficos

import matplotlib.pyplot as plt importa a ferramenta de gráficos

plt.plot() desenha uma linha, e label dá nome a ela

plt.title(), plt.xlabel() e plt.ylabel() escrevem os textos

plt.ylim() define o limite do eixo vertical

plt.legend() mostra a legenda

plt.savefig() salva a imagem e plt.show() mostra o gráfico

===============================================================================

Erros e dúvidas

NameError: usei uma variável antes de rodar a célula que a cria.

KeyError: pedi uma coluna que não existe.

A data continuava como texto: o df.info() estava antes da conversão.

Na conta, sem parênteses, o Python faz a divisão primeiro.

Gráficos com escalas diferentes enganam. Melhor juntar as linhas no mesmo gráfico.

===============================================================================