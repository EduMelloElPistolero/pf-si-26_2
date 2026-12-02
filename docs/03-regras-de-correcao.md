# 03 – Regras de correção e pegadinhas

> **Aviso:** não há gabaritos no PDF. Tudo abaixo vem dos avisos escritos nos enunciados.
> Não sei como o professor dá nota parcial nas questões de 2,0.

## O que ZERA ou ANULA a questão

| Regra | Onde está escrito |
|---|---|
| Usar células em vez de array → "valor zero" | 2022_2 Q1, 2023_1 Q2, 2026_1 Q1 ("considerada errada") |
| Usar Excel quando se pede VBA → "zerada" | 2021_2 Q2 |
| Ordenar quando é proibido → "anulada" | 2025_1 Q1 |
| Alterar os dados originais da planilha → "anulada" | 2025_1 Q2 |
| Programa só funciona para n = 4 → "anulada" | 2025_1 Q2 |

## Restrições que mudam a resposta

- Lista **ou** array, nunca os dois (2022_1 Q3 e Q4; 2026_1 Q5).
- Só Pandas, sem matplotlib (2024_2 Q5 g; 2025_1 Q4).
- Só numpy (2024_1 Q4).
- Só matplotlib, sem Pandas (2026_1 Q5 b).
- Usar `loc`, ou **não** usar `loc` (2022_2 Q3).
- `while` obrigatório (2025_1 Q5; 2022_2 Q2).
- Função **deve receber** o array/DataFrame do programa principal (2025_1 Q5; 2023_2 Q4).
- Formato exato da `MsgBox` (2025_1 Q1) e casas decimais pedidas.

## Pegadinhas recorrentes

1. **Array × célula:** carregue tudo em array, e só escreva nas células **no final**.
2. **Funciona para qualquer n:** nunca fixe 4 ou 5. Use a variável.
3. **Desvio padrão:** Pandas `.std()` é **amostral**; numpy `np.std` e `statistics.pstdev` são **populacionais**.
   Se pedirem populacional no Pandas: `.std(ddof=0)`.
4. **Índice × coluna:** "nomes como índice" significa `index=` ou `set_index`.
5. **Diagonais:** principal é `i = j`; secundária é `i + j = n + 1`.
6. **`range`:** começa em 0 e não inclui o último.
7. **Arredondar × truncar:** quando pedem "sem arredondar" (2021_2), corte, não use `round`.
8. **VBA, arrays:** declare com tamanho fixo e grande, como `Dim x(100) As Double` (é o que o professor ensina). Nunca `Dim x(n)`, que não compila. Os laços vão até `n`, não até 100.
9. **VBA, filtros:** se só alguns elementos entram no vetor (pares, positivos), conte com `k` e ordene ou percorra até `k`, não até `n`.
10. **VBA:** `InputBox` devolve texto, então declare as variáveis numéricas (`As Double` ou `As Integer`).
