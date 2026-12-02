# 04 – Previsão e plano de estudo (prova sem consulta)

## Previsão da prova (inferência a partir de n = 5 provas recentes)

| Item | Probabilidade | Base |
|---|---|---|
| Q1 e Q2 em VBA, 2,0 cada | ~85% | 2024_1 → 2026_1 |
| Pelo menos uma questão com matriz 2D | ~80% | 8 de 10 provas |
| Bolha ou diagonal/triângulo/transposta | ~70% | 2025_1, 2025_2, 2026_1 |
| Bloco Pandas (`loc`, retornos, `rolling`) | ~80% | 9 de 10 |
| Questão com `def` | ~70% | 5 de 6 últimas |
| Fórmula com `input` ou teste de mesa | ~60% | 2023_2, 2025_2, 2026_1 |

**Surpresa:** uma estrutura nova (3 questões de VBA, download de ações, múltipla escolha).

## Ordem de estudo (≈ 3 h)

| # | Tema | Tempo | Como |
|---|---|---|---|
| 1 | VBA: cards 1 a 4 | 75 min | Escreva em branco, sem olhar, duas vezes cada |
| 2 | Python: fórmula e teste de mesa | 25 min | Cards A e B |
| 3 | Pandas básico | 40 min | Card C |
| 4 | `def` | 20 min | Card D |
| 5 | Listas e loops | 20 min | Tabuada, filtros, achatar lista |

**Pule:** seaborn `jointplot`, `scipy.norm`, `groupby`, download de ações, `lambda`.

## Memorização (sem consulta)

Você não pode consultar nada, então o que conta é decorar **os esqueletos**, não o programa inteiro.

1. Decore **5 trechos de VBA**: ler com `InputBox` e `ReDim`; achar máximo; bolha; laço duplo de matriz; transposta.
2. Decore **5 linhas de Pandas**: `loc` com `&`, `pct_change()`, `rolling(n).mean()`, `dropna()`, `sort_values()`.
3. Treine cobrindo o card e escrevendo. Se errou, repita só aquele trecho.
4. Antes de cada questão da prova, **sublinhe as restrições** (array, `any n`, proibido ordenar, formato da `MsgBox`).
5. Escreva o esqueleto, depois o miolo. Em questão de 2,0, algo que compile e respeite as restrições vale mais do que tentar acertar tudo.

## Sobre a nota mínima

O mínimo real é 1,36; miramos em 1,5 para ter folga. Com 4,0 em VBA, basta acertar uma questão (2,0) para passar das duas marcas. Duas questões feitas só pela metade
também podem chegar lá, mas isso depende da nota parcial, que não sabemos. Use o Python fácil como reserva.
