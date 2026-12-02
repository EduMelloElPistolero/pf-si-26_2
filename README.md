# PF – Programação (VBA + Python): análise das provas anteriores

Análise de 10 provas (2021_2 a 2026_1) para estudar **o que realmente cai**, e não "tudo".
Fonte: `source/PF_provas_anteriores.pdf` (sem gabaritos; tabelas e figuras são imagens e não foram lidas).

## Resumo (leia só isto se estiver sem tempo)

| Fato | Evidência |
|---|---|
| **VBA vale 4,0 de 10 pontos** (2 questões de 2,0, sempre Q1 e Q2) | 2022_1, 2023_1, 2024_1, 2024_2, 2025_1, 2025_2, 2026_1. Exceções: 2022_2 (2,0) e 2023_2 (3,0) |
| **Uma questão de VBA bem feita (2,0) já passa de 1,5** | Conta direta |
| **O professor reaproveita questões quase literalmente** | 2023_2 = 2025_2 em 3 questões; 2022_1 ≈ 2024_1 em 2 |
| **Pandas aparece em 9 de 10 provas** | Ver `docs/02-padroes.md` |
| **Cuidado:** o plano de aula diz que a PF dá "total ênfase em Python"; por isso a previsão de VBA é ~75%, não 100% | `docs/05-plano-de-aula-vs-provas.md` |
| **Maior armadilha:** usar células quando se exige array, ou ignorar uma restrição = questão zerada | `docs/03-regras-de-correcao.md` |

> Nota mínima real: **1,36** de 10. Usamos **1,5** como meta de estudo, para ter folga.

## Estratégia em uma frase

Garanta o VBA (4,0) escrevendo os esqueletos de memória, depois pegue os pontos baratos de Python
(fórmula com `input`, teste de mesa, Pandas básico, `def`). Ignore gráficos sofisticados.

## Mapa dos arquivos

| Arquivo | Conteúdo |
|---|---|
| `docs/01-estrutura-das-provas.md` | Tabela prova a prova: questão, tema, tipo, pontos |
| `docs/02-padroes.md` | O que se repete, frequência dos temas, questões repetidas |
| `docs/03-regras-de-correcao.md` | O que zera, pegadinhas, o que não sabemos |
| `docs/04-previsao-e-plano.md` | Previsão da prova de hoje e plano de estudo (sem consulta) |
| `docs/05-plano-de-aula-vs-provas.md` | O que foi dado em aula × o que caiu nas provas |
| `cards/vba.md` | Cards (receitas) de VBA |
| `cards/python.md` | Cards (receitas) de Python |
| `practice/exercicios.md` | 10 exercícios no estilo da prova, gabarito no fim |

## O que é um "card"?

Uma receita passo a passo para um tipo de questão que se repete: como é pedido, os passos que dão os
pontos, um exemplo pequeno e a armadilha. Com o card decorado você resolve uma questão nova com
números diferentes.

## Limitações

- Sem gabaritos: não sei como o professor dá nota parcial nas questões de 2,0.
- n = 10 provas, mas só 5 seguem o esqueleto recente. A previsão é inferência, não garantia.
- O código Python dos cards foi testado por mim; o VBA não pôde ser executado aqui, então revise a sintaxe.
- Os cards de VBA usam arrays de tamanho fixo (`Dim x(100)`), como o professor ensina. A versão inicial usava `ReDim`, que não foi dado em aula, e foi corrigida.
- O download do Yahoo não está nos cards (não sei qual biblioteca a turma usou); só a análise depois dele.
