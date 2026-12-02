# 04 – Previsão e plano de estudo (prova sem consulta)

## Previsão da prova (inferência: provas recentes + plano de aula)

| Item | Probabilidade | Base |
|---|---|---|
| Duas questões de VBA, 2,0 cada | ~75% | 5 de 5 provas recentes; mas o plano diz "total ênfase em Python" |
| Pelo menos uma questão com matriz 2D ou vetor | ~75% | 8 de 10 provas; dado em aula em 05/10 e 07/10 |
| Bolha, diagonal, triângulo ou transposta | ~65% | 2025_1, 2025_2, 2026_1 |
| Bloco Pandas (`loc`, retornos, `rolling`) | ~80% | 9 de 10 provas; dado em 09/11 e 11/11 |
| Questão com `def` | ~75% | 5 de 6 últimas; foi a última matéria (18/11) |
| Fórmula com `input` ou teste de mesa | ~60% | 2023_2, 2025_2, 2026_1 |
| Análise com dados do Yahoo | ~20% | 2021_2, 2024_1; foi dado em 16/11 |

**Surpresa:** mais de 2 questões de VBA, múltipla escolha, ou Python com bibliotecas que não vimos.

## Ordem de estudo (≈ 3 h)

| # | Tema | Tempo | Como |
|---|---|---|---|
| 1 | VBA: cards V1 a V4 | 70 min | Escreva em branco, sem olhar, duas vezes cada |
| 2 | Python: fórmula, teste de mesa, tabuada | 20 min | Cards A, B, E |
| 3 | Pandas básico | 40 min | Card C |
| 4 | `def` | 20 min | Card D |
| 5 | Yahoo (parte de Pandas depois do download) | 10 min | Card G |
| 6 | Listas, loops, numpy, histograma, `polyfit` | 20 min | Cards E, F |

**Pule:** `scipy`, seaborn, `groupby`, `lambda`, VBA Function (V5), detrend, boxplot.

## Memorização (sem consulta)

Você não pode consultar nada, então decore **os esqueletos**, não o programa inteiro.

1. **VBA, 5 trechos:** `Dim x(100) As Double` e ler n com `InputBox`; achar o máximo; a bolha; o laço duplo de matriz; a transposta `B(j,i) = A(i,j)`.
2. **Pandas, 5 linhas:** `loc` com `&`, `pct_change()`, `rolling(n).mean()`, `dropna()`, `sort_values()`.
3. Treine cobrindo o card e escrevendo. Se errou, repita só aquele trecho.
4. Antes de cada questão, **sublinhe as restrições** (array, qualquer n, proibido ordenar, formato da MsgBox).
5. Escreva o esqueleto primeiro, depois o miolo. Algo que respeite as restrições vale mais do que tentar acertar tudo.

## Sobre a nota mínima

O mínimo real é 1,36; miramos em 1,5 para ter folga. Com 4,0 em VBA, basta acertar uma questão (2,0) para passar das duas marcas.
Duas questões feitas só pela metade também podem chegar lá, mas depende da nota parcial, que não sabemos.
Se o VBA vier com menos peso do que o previsto, o Python fácil (fórmula, teste de mesa, tabuada, listas, `def`) é a reserva.
