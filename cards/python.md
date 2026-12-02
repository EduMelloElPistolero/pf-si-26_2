# Cards de Python

Os trechos abaixo foram testados (os de `print`, Pandas e fórmula).

---

## Card A – Fórmula com input (2023_2 Q2; 2025_2 Q3)
**Pedido:** "ler x e y e imprimir z = √cos(x/(x+2y))·e^(−x)".
```python
import math
x = float(input()); y = float(input())
z = math.sqrt(math.cos(x/(x + 2*y))) * math.exp(-x)
print(z)
```
**Exemplo:** x = 1, y = 1 → 0,3576.
**Armadilha:** `input()` devolve texto, então converta. Parênteses na divisão. `sqrt` de negativo dá erro.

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
**Armadilha:** `range(4)` é 0 a 3; veja se o `print` está dentro ou fora do laço.

## Card C – Pandas (9 de 10 provas)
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
df['k'] = df['a'].apply(lambda z: z**2 + 1) # lambda
pd.read_excel('prova.xlsx')                 # ler Excel
```
**Exemplo:** `rolling(2).mean()` na coluna a = (2,3,−1,5) dá (NaN, 2,5; 1,0; 2,0).
**Armadilhas:** `&` com parênteses, não `and`. `std()` do Pandas é amostral. A primeira linha de `pct_change` é NaN.
**Gráfico só com Pandas:** `df[['w','k']].plot(subplots=True, title='Prova')`.

## Card D – Funções (5 das 6 últimas provas)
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
**`corresponde(x,y)` (2026_1 Q4):** `i = np.argmax(np.array(x)); return np.array(y)[i]`.
**`pfsi(df, nome)` (2026_1 Q6):** `return df[df[nome] > df[nome].mean()]`.

## Card E – Listas, loops, arrays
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
- **Tabuada (2024_1 Q5):** `for i in range(ini, fim+1): print(f"{n}x{i} = {n*i}")`.
- **Filtrar lista (2023_1 Q3):** `[v for v in L if v % 2 == 0 and v**0.5 >= 2]` ou um `for` com `if`.
- **Achatar lista de listas (2024_2 Q3):** `for sub in L: for v in sub: x.append(v)`.
- **Retornos com slices (2026_1 Q5):** `r = p[1:]/p[:-1] - 1`.

## Card F – Gráficos e regressão (menos frequente)
```python
import matplotlib.pyplot as plt
plt.hist(x, bins=4)                           # histograma
plt.subplot(2, 1, 1); plt.plot(x)             # (linhas, colunas, posição)
a, b, r, p, e = scipy.stats.linregress(x, y)  # reta y = a·x + b
np.polyfit(x, y, 1)                           # coeficientes [a, b]; grau 2 para parábola
```
