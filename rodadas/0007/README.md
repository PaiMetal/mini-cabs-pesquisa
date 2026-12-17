[Mini Cabs](../../README.md) / Rodada 0007 · Memória

# Filtro de palavras pela magnitude dos vetores

**Sem ganho.** Com preenchimento exclusivo, a média de quartetos longos corretos subiu de 0,4 para 18,6 em 48. Nos curtos, caiu de 32 para 18,6. Com palavras de dupla função, o filtro acertou zero quartetos curtos e longos.

## O que testamos

Após 20 épocas, separamos as palavras em dois grupos pela norma dos vetores. A memória passou a ignorar o grupo de menor norma. Comparamos o filtro com a leitura completa em tarefas com preenchimento exclusivo e com palavras que também podiam indicar uma ação.

## Modelo e cálculo

O treino escolheu o corte que minimiza a soma dos desvios quadráticos dentro dos dois grupos de normas. A decisão ficou fixa por palavra e passou a controlar em conjunto a soma, a área e o contador. O símbolo de desconhecido continuou disponível.

![Equação testada na rodada 0007](equacao.svg)

Para a palavra conhecida x, o vetor w é o da época 20. O limiar τ separa as duas faixas de norma. O indicador g vale um para as palavras retidas e zero para as demais.

<details>
<summary>Expressão em LaTeX</summary>

```tex
g(x)=\mathbf{1}\left[\Vert w_x^{(20)}\Vert_2\gt \tau\right]
```

</details>

## Até onde vai o resultado

Em três das cinco inicializações da primeira tarefa, o filtro descartou os dois marcadores de ordem. Entradas que exigiam respostas diferentes se tornaram idênticas. O arquivo do modelo manteve o mesmo tamanho.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
