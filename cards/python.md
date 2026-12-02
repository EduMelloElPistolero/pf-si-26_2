# Cards de Python

Os trechos de `print`, fórmula, Pandas e tabuada foram testados. Cada card indica quando a matéria foi dada (plano de aula).

---

## Card A – Fórmula com input (2023_2 Q2; 2025_2 Q3) [aula 14/10]
**Pedido:** "ler x e y e imprimir z = √cos(x/(x+2y))·e^(−x)".
```python
import math
x = float(input()); y = float(input())
z = math.sqrt(math.cos(x/(x + 2*y))) * math.exp(-x)
print(z)
```
**Exemplo:** x = 1, y = 1 → 0,3576.
**Armadilha:** `input()` devolve texto, então converta. Parênteses na divisão.

## Card B – Teste de mesa (2023_2 Q1; 2026_1 Q3)
**Pedido:** "escreva o que aparece no console".
```python
n = 4; a = []
for i in range(n):
    print(i**2); a.append(i)
print(sum(a))
```
**Saída:** `0`, `1`, `4`, `9`, `6` (cada um em uma linha).
**Passos:** execute linha a linha, anote as variáveis, só escreva o que tiver `print`.
**Armadilha:** `range(4)` é 0 a 3. Veja se o `print` está dentro ou fora do laço.

## Card C – Pandas (9 de 10 provas) [aulas 28/10, 09/11, 11/11]
```python
import pandas as pd
df = pd.DataFrame({'a':[2,3,-1,5], 'b':[1,1,-4,10]}, index=['p','s','t','q'])
df['a'].mean()                              # média da coluna
df['a'].max(); df['a'].idxmax()             # maior valor e o índice dele
df.loc[df['a'] >= 2]                        # filtro
df.loc[(df['a'] > 2) & (df['b'] < 50), 'a'] # dois filtros, uma coluna
df['ret'] = df['b'].pct_change()            # retornos
df['mv']  = df['a'].rolling(2).mean()       # média móvel
df = df.dropna()                            # limpar NaN
df.sort_values('a')                         # ordenar
df.head(2); df.tail(2)                      # primeiras e últimas linhas
df.set_index('nome')                        # coluna vira índice
df['b'].std(ddof=0)                         # desvio populacional
pd.read_excel('prova.xlsx')                 # ler Excel
```
**Exemplo:** `rolling(2).mean()` na coluna a = (2, 3, −1, 5) dá (NaN; 2,5; 1,0; 2,0).
**Armadilhas:** `&` com parênteses, não `and`. `std()` do Pandas é amostral. A primeira linha de `pct_change` é NaN.
**Gráfico só com Pandas:** `df[['w','k']].plot(subplots=True, title='Prova')`.
**Pouco provável, só se sobrar tempo:** `df['k'] = df['a'].apply(lambda z: z**2 + 1)` (2024_1 e 2024_2; não consta no plano deste semestre) e `groupby`.

## Card D – Funções (5 das 6 últimas provas) [aula 18/11]
```python
import numpy as np
def cv(x):
    return np.std(x) / np.mean(x)           # np.std = populacional

def estat(df):
    return df['valor'].mean(), df['valor'].std(), df['valor'].max(), df['valor'].min()

def ordena(df):
    return df.sort_values('valor')

# programa principal
df = pd.DataFrame({'nome':['a','b'], 'valor':[3,2]})
print(estat(df)); print(ordena(df))
```
**Armadilha:** a função deve **receber** o DataFrame/array, e o programa principal deve imprimir o que ela retornou.
**`corresponde(x,y)` (2026_1 Q4):** `i = np.argmax(np.array(x)); return np.array(y)[i]` (testado: x=[3,9,2], y=[1,2,3] → 2).
**`pfsi(df, nome)` (2026_1 Q6):** `return df[df[nome] > df[nome].mean()]`.

## Card E – Listas, loops, arrays [aulas 19/10, 26/10, 28/10, 04/11]
```python
n = int(input())
lista = []
i = 0
while i < n:                                  # while obrigatório em alguns
    lista.append(float(input())); i += 1
x = np.array(lista)
np.mean(x); np.std(x)                         # populacional
import statistics; statistics.pstdev(lista)  # populacional
```
- **Tabuada (2024_1 Q5):**
  ```python
  n = int(input()); ini = int(input()); fim = int(input())
  print("Vou montar a tabuada de " + str(n) + " começando em " + str(ini) + " e terminando em " + str(fim) + ":")
  for i in range(ini, fim + 1):
      print(str(n) + "x" + str(i) + " = " + str(n*i))
  ```
- **Filtrar lista (2023_1 Q3):**
  ```python
  nova = []
  for v in L:
      if v % 2 == 0 and v**0.5 >= 2:
          nova.append(v)
  print(nova)        # com a lista da prova: [4]
  ```
- **Achatar lista de listas (2024_2 Q3):** `for sub in L:` e dentro `for v in sub: x.append(v)`.
- **Retornos com slices (2026_1 Q5):** `r = p[1:]/p[:-1] - 1`.

## Card F – Gráficos e tendência [aula 04/11]
```python
import matplotlib.pyplot as plt
plt.hist(x, bins=4)                           # histograma
plt.subplot(2, 1, 1); plt.plot(x)             # (linhas, colunas, posição)
np.polyfit(x, y, 1)                           # coeficientes [a, b]; grau 2 para parábola
```
**Fora do plano:** `scipy.stats.linregress` (2021_2, 2022_2) e `scipy.stats.norm` (2026_1 Q5 b) não aparecem no plano de aula. Estude por último.

## Card G – Yahoo Finance (dado em 16/11; caiu em 2021_2 e 2024_1)
Não sei qual biblioteca a turma usou (Yahoo-Fin ou outra), então **use a sintaxe de download que você viu em aula**. O que dá pontos é a parte depois do download, que é Pandas puro (testada com dados de exemplo):
```python
ret = precos.pct_change().dropna()       # retornos diários (só colunas de retorno)
ret['PETR4.SA'].min()                    # menor retorno
ret['VALE3.SA'].idxmax()                 # data do maior retorno
ret.corr()                               # matriz de correlação
precos.loc['2024-02-19', 'close']        # preço numa data
```
**Armadilhas:** "sem arredondar" significa truncar (`int(v*100)/100`), não `round`. O formato de data ddmmaa vem de `.strftime('%d%m%Y')`.
