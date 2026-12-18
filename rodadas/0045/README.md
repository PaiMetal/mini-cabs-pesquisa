[Mini Cabs](../../README.md) / Rodada 0045 · Pesos

# Escolha do símbolo pelos bits altos dos pesos

**Ganho.** A economia de CPU por resposta ante o leitor anterior de 15 bits foi de 48,07% e 47,98%. Com um filtro vetorial adicional, foi de 50,03% e 50,59%. O último intervalo de 95% foi de 49,13% a 52,06%. O novo leitor resolveu 78,27% das escolhas sem reconstruir nenhuma coluna completa e recalculou 1,39% dos escores ativos. A conferência de 98.304 trajetórias preservou as sequências e o indicador de ordem da referência de 15 bits. Os pesos continuaram com 45.000 bytes.

## O que testamos

Separamos cada peso de saída de 15 bits em oito bits altos e sete de detalhe, sem aumentar o modelo. A triagem usa produtos inteiros e intervalos de erro. O controle de 32 bits também recebeu uma via rápida com somas independentes e recálculo se necessário. Medimos a escolha pelo maior escore em cópias de cinco redes e do gerador, com quatro séries e 40 blocos pareados por série.

## Modelo e cálculo

O índice da escala ocupa cinco posições recuperáveis por paridade. O byte alto permite estimar o escore antes de abrir os detalhes. Para cada opção, calculamos um intervalo que contém o escore de referência. Se apenas uma opção ainda puder vencer, ela é escolhida. Havendo dúvida, refazemos a soma original só para as candidatas restantes, mantendo o desempate.

![Equação testada na rodada 0045](equacao.svg)

Em cada coluna, H contém os bytes altos com sinal, L os sete bits baixos e s é a escala. O vetor Y resulta do arredondamento da ativação y dividida pela potência de dois α. A é a estimativa e B é o raio de erro para 32 coordenadas no domínio verificado. Mantemos as opções cujo limite superior alcança o maior limite inferior, incluindo o escore constante dos símbolos inativos quando houver.

<details>
<summary>Expressão em LaTeX</summary>

```tex
q=128H+L,\quad A=s\left(128\alpha\,H^\top Y+63{,}5\sum_i y_i\right),\quad B=s\left(16384\sum_i\lvert y_i-\alpha Y_i\rvert +64\sum_i\lvert y_i\rvert \right)+2^{-100}
```

</details>

## Até onde vai o resultado

Na réplica suplementar, o leitor compacto usou 20,54% menos CPU que o controle anterior de 32 bits. Frente ao melhor controle de 32 bits, ainda gastou 48,57% a mais. O teste de núcleo usa lotes de 64 e entradas sintéticas. A igualdade com o leitor de 15 bits não desfaz diferenças anteriores de quantização. O atalho não se aplica ao sorteio de símbolos. Sem avaliação de compreensão, treinamento, entrega pela rede ou implantação.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
