# 02 – Padrões e repetições

**Hipótese:** "O professor repete a estrutura e o tipo de pedido em toda prova."
**Veredito: CONFIRMADA** (n = 10; confiança alta para a estrutura, média para temas exatos).

## 1. Estrutura repetida

Desde 2024_1, as cinco provas começam com 2 questões de VBA de 2,0, e o resto é Python (6,0).
Antes disso a divisão varia (2022_2: VBA 2,0; 2023_2: VBA 3,0).

## 2. Questões repetidas (quase literais)

| Original | Repetição | O que mudou |
|---|---|---|
| 2023_2 Q2 | 2025_2 Q3 | Nada, fórmula `z = √cos(x/(x+2y))·e^(−x)`; só a pontuação (0,5 → 2,0) |
| 2023_2 Q3 | 2025_2 Q4 | Lista `[1,2,1,1,1,3,3,5,1,2,5,3]`, `x²+cos(x)`; troca média móvel por `z = x*(1+ret)` e histogramas |
| 2023_2 Q4 | 2025_2 Q5 | DataFrame (a=3, b=2), `estat` e `ordena`; muda a nomenclatura |
| 2023_1 Q6 | 2025_1 Q5 | Coeficiente de variação; a segunda exige `while`, `input`, array |
| 2022_1 Q1 | 2024_1 Q1 | Mesma matriz de exemplo; B = A − média vira B = 2·a/média |
| 2022_1 Q2 | 2024_1 Q2 | Máximo vira soma dos 3 maiores |
| 2023_2 Q1 | 2026_1 Q3 | Teste de mesa (mesmo tipo, código diferente) |

**Consequência:** treinar as questões antigas é a melhor estratégia. Resolva as de 2024_1 a 2026_1.

## 3. Frequência dos temas

### VBA

| Tema | Provas |
|---|---|
| Matriz 2D em array | 2021, 2022_1, 2022_2, 2023_1, 2024_1, 2025_1, 2025_2, 2026_1 |
| Vetor 1D com `InputBox` | 2022_1, 2023_1, 2024_1, 2024_2, 2025_1 |
| Método da bolha | 2023_2, 2025_1, 2026_1 |
| Diagonais / triângulos | 2024_2, 2025_2, 2026_1 |
| Transposta | 2021, 2025_1, 2026_1 |
| Aleatório `L+(U−L)*Rnd` | 2023_1, 2025_1 (a fórmula vem no enunciado) |
| `MsgBox` / escrita em células | quase todas |

### Python

| Tema | Provas | Observação |
|---|---|---|
| Pandas (DataFrame, `loc`, retornos, `rolling`) | 9 de 10 (todas menos 2021_2) | O tema que mais cai |
| `def` / functions | 2023_1, 2023_2, 2025_1, 2025_2, 2026_1 | Cinco das últimas seis provas |
| Listas / loops / `input` | 2022_1, 2022_2, 2023_1, 2024_1, 2024_2, 2025_1, 2026_1 | Pontos mais fáceis |
| Histograma | 2022_2, 2025_1, 2025_2, 2026_1 | |
| Regressão (`linregress`, `polyfit`) | 2021, 2022_1, 2022_2, 2023_1, 2026_1 | |
| Teste de mesa | 2023_2, 2026_1 | Uma linha de dificuldade |
| Download de ações | 2021_2, 2024_1 Q6 (CPLE6) | Raro, mas foi dado em aula em 16/11; estude só a parte de Pandas depois do download (card G) |

## 4. O que muda entre provas

- **Cosmético:** números, nomes das variáveis, o contexto.
- **Estrutural:** as restrições (array × células, proibir ordenação, proibir matplotlib, "usar apenas Pandas").
  As restrições mudam, e é onde o aluno perde pontos.
