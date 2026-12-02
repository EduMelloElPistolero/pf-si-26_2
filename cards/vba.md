# Cards de VBA

**Regras do estilo da turma** (plano de aula + provas):
- Arrays com **tamanho fixo grande**: `Dim x(100) As Double`. Sem `ReDim`. Você usa só de 1 até n.
- Leia tudo, faça tudo em array, escreva nas células **só no fim**.
- Declare com constante, **nunca** `Dim x(n)` (com variável não compila).
- Cuidado: laços vão até `n` (ou até o contador `k`), nunca até 100.

A sintaxe não foi executada aqui, então revise.

---

## Card V1 – Vetor 1D: ler, máximo, novo vetor B
**Pedido (2022_1 Q2, 2024_1 Q2, 2024_2 Q1, 2025_1 Q1):** "ler com InputBox os n elementos de um vetor (não é célula), achar o máximo, gerar B, imprimir X na linha 1 e B na linha 2."

```vba
Sub q()
  Dim x(100) As Double, b(100) As Double
  Dim n As Integer, i As Integer, mx As Double
  n = InputBox("n")
  For i = 1 To n
    x(i) = InputBox("x" & i)
    Cells(1, i) = x(i)
  Next i
  mx = x(1)
  For i = 2 To n
    If x(i) > mx Then mx = x(i)
  Next i
  For i = 1 To n
    b(i) = x(i) / (2 * x(i) - mx) ^ 2
    Cells(2, i) = b(i)
  Next i
End Sub
```
**Exemplo (2022_1):** X = (2, −1, 3, 2), Max = 3 → B = (2; −0,04; 0,333; 2).
**Mínimo:** o mesmo laço com `<`. **Os 3 maiores (2024_1):** ache o maior; depois o maior dos que sobraram (compare índices para não repetir).
**MsgBox (2025_1 Q1):** `MsgBox "Maior: " & mx & vbCrLf & "Menor: " & mn` (copie o formato do enunciado).
**Armadilha:** o `If` de máximo começa com `mx = x(1)`, não com 0 (falha com números negativos).

---

## Card V2 – Matriz 2D: ler, média, matriz B
**Pedido (2022_1 Q1, 2024_1 Q1, 2022_2 Q1, 2023_1 Q2):** "matriz n×m em array, média em MsgBox, B a partir de A, imprimir B."

```vba
Sub q()
  Dim A(100, 100) As Double, B(100, 100) As Double
  Dim n As Integer, m As Integer, i As Integer, j As Integer
  Dim s As Double, med As Double
  n = InputBox("linhas"): m = InputBox("colunas")
  For i = 1 To n
    For j = 1 To m
      A(i, j) = InputBox("a" & i & "," & j)
      s = s + A(i, j)
    Next j
  Next i
  med = s / (n * m)
  MsgBox med
  For i = 1 To n
    For j = 1 To m
      B(i, j) = A(i, j) - med          'ou 2 * A(i, j) / med
      Cells(i, j) = B(i, j)
    Next j
  Next i
End Sub
```
**Exemplo (2024_1):** A = (2 −1 3 2 / 5 4 −2 1), média 1,75; B = 2·a/1,75 → 2,28; −1,14; 3,42...
**Variantes:**
- Soma i+j par: `If (i + j) Mod 2 = 0 Then s = s + A(i, j): c = c + 1`, e depois `s / c`.
- Aleatório entre L e U: `Randomize` uma vez, e `A(i, j) = L + (U - L) * Rnd`.
- Média de cada linha (2022_2): some a linha dentro do laço de `j`, divida por `n` e guarde em `V(i)`.
**Armadilha:** zere o acumulador (`s = 0`) antes de cada linha se for a média por linha. Não escreva em células antes do fim.

---

## Card V3 – Método da bolha
**Pedido (2023_2 Q5, 2025_1 Q2, 2026_1 Q2).** Foi dado em aula (21/09), com números e strings.

```vba
For i = 1 To n - 1
  For j = 1 To n - i
    If x(j) < x(j + 1) Then          'decrescente; use > para crescente
      t = x(j): x(j) = x(j + 1): x(j + 1) = t
    End If
  Next j
Next i
```
**Exemplo:** x = (3, 1, 2) decrescente → (3, 2, 1).
**Variantes:**
- Só pares positivos (2023_2): ao ler, `If v > 0 And v Mod 2 = 0 Then k = k + 1: V(k) = v`. A bolha usa **k** no lugar de n.
- Ordenar uma linha da matriz (2026_1): copie `A(r, j)` para `x(j)`, ordene, devolva para `A(r, j)`.
- Strings: o mesmo código funciona, com `x` declarada `As String`.
**Armadilha:** no 2025_1 Q1 **proibiram ordenar**, então ache máx/mín com um laço normal. A variável auxiliar `t` precisa ser do mesmo tipo.

---

## Card V4 – Transposta, diagonais, A × I
**Pedido (2024_2 Q2, 2025_1 Q2, 2025_2 Q1 e Q2, 2026_1 Q1).**

| O quê | Condição ou comando |
|---|---|
| Transposta | `B(j, i) = A(i, j)` |
| Diagonal principal | `i = j` |
| Acima da principal | `j > i` (com a diagonal: `j >= i`) |
| Abaixo da principal | `i > j` |
| Diagonal secundária | `i + j = n + 1` |
| Acima da secundária | `i + j < n + 1` |
| Ler da planilha | `A(i, j) = Cells(i, j).Value` |
| Outra planilha | `Sheets(2).Cells(i, j) = ...` |

**Identidade e produto (2025_2 Q2):**
```vba
For i = 1 To 5
  For j = 1 To 5
    If i = j Then Id(i, j) = 1 Else Id(i, j) = 0
  Next j
Next i
For i = 1 To 5
  For j = 1 To 5
    C(i, j) = 0
    For k = 1 To 5
      C(i, j) = C(i, j) + A(i, k) * Id(k, j)
    Next k
    Cells(5 + i, j) = C(i, j)          'a partir da linha 6
  Next j
Next i
```
**Triângulo para vetor, sem buracos (2025_2 Q1):** use um contador `k = k + 1` a cada elemento copiado e depois conte `If X(m) >= 0 And X(m) <= 0.2 Then c = c + 1`. Use `X(1000)` se o triângulo for grande.
**Exemplo (diagonais, n = 3):** acima da principal são os pares (1,2), (1,3), (2,3).
**Armadilha:** não altere os dados originais da planilha e não fixe n = 4 ou 5. Só A×I pode fixar 5 (o enunciado diz 5×5).

---

## Card V5 – Function em VBA (dado em aula em 23/09, nunca caiu na PF)
```vba
Function dobro(x As Double) As Double
  dobro = x * 2              'o retorno é a atribuição ao nome da função
End Function

Sub q()
  MsgBox dobro(3)            '6
End Sub
```
**Baixa prioridade:** só estude se sobrar tempo.
