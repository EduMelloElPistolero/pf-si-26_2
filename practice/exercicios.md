# Exercícios no estilo da prova

Resolva em papel, sem consultar. Gabarito no fim.

1. **VBA (2,0):** leia n e n números com `InputBox` para um array. Ache o menor e o maior e mostre os dois em uma única `MsgBox`. Não pode ordenar.
2. **VBA (2,0):** matriz n×n em array, com `a(i,j) = i*j`. Coloque os elementos abaixo da diagonal principal num vetor e imprima-os na coluna A da Planilha 2.
3. **VBA (2,0):** leia n números e ordene em ordem decrescente com o método da bolha. Imprima na coluna B.
4. **VBA (2,0):** leia uma matriz 3×3 em array, crie a transposta em outro array e imprima as duas nas células.
5. **Python (0,5):** leia x e y e imprima `z = √cos(x/(x+2y))·e^(−x)`.
6. **Python (0,5):** o que o código imprime?
   ```python
   a = [1, 2, 3]
   for v in a:
       if v % 2 == 1:
           print(v * 10)
   print(sum(a))
   ```
7. **Pandas:** dado `df` com colunas a e b, escreva uma linha para cada: (a) linhas com a ≥ 2; (b) coluna `ret` com os retornos de b; (c) coluna `mv` com média móvel de 2 dias de a; (d) remover NaN.
8. **Python (1,0):** escreva `cv(x)` que recebe um array e devolve desvio/média.
9. **Python (2,0):** tabuada de n, começando em ini e terminando em fim, tudo lido com `input`.
10. **Python (1,0):** dada `L = [[1,2],[3],[4,5,6]]`, gere a lista `[1,2,3,4,5,6]` e imprima.

---
## Gabarito

**1.**
```vba
Sub q()
  Dim x(100) As Double
  Dim n As Integer, i As Integer, mn As Double, mx As Double
  n = InputBox("n")
  For i = 1 To n: x(i) = InputBox("x" & i): Next i
  mn = x(1): mx = x(1)
  For i = 2 To n
    If x(i) < mn Then mn = x(i)
    If x(i) > mx Then mx = x(i)
  Next i
  MsgBox "Maior: " & mx & vbCrLf & "Menor: " & mn
End Sub
```
**2.** Preencha `A(i,j) = i*j`; depois `For i..For j: If i > j Then k = k + 1: V(k) = A(i,j)` (declare `Dim V(1000)`) e `Worksheets(2).Cells(m, 1) = V(m)`.
**3.** Card V3 (bolha) com `If x(j) < x(j+1)`; depois `Cells(i, 2) = x(i)`.
**4.** `T(j, i) = A(i, j)`; imprimir `Cells(i, j) = A(i, j)` e `Cells(i, j + 4) = T(i, j)` (duas áreas diferentes).
**5.** Card A.
**6.** `10`, `30`, `6`.
**7.** (a) `df.loc[df['a'] >= 2]` (b) `df['ret'] = df['b'].pct_change()` (c) `df['mv'] = df['a'].rolling(2).mean()` (d) `df = df.dropna()`.
**8.** `def cv(x): return np.std(x) / np.mean(x)`.
**9.**
```python
n = int(input()); ini = int(input()); fim = int(input())
print("Vou montar a tabuada de " + str(n) + " começando em " + str(ini) + " e terminando em " + str(fim) + ":")
for i in range(ini, fim + 1):
    print(str(n) + "x" + str(i) + " = " + str(n*i))
```
**10.** `x = []`, `for sub in L:`, `for v in sub: x.append(v)`, `print(x)`.
