[Mini Cabs](../../README.md) / Rodada 0020 · Memória

# Duas decisões pendentes em dois bits

**Sem ganho.** Em duas tarefas, a média de acertos passou de zero para 21,4 e 22,0 grupos em 30. Na tarefa em que era preciso cancelar uma decisão, caiu de 24,2 para zero. Nessa tarefa, a geração em lote também consumiu 10,7% mais CPU que a referência de um bit.

## O que testamos

Em três tarefas sintéticas, comparamos um filtro com memória de dois bits ao filtro de um bit da rodada 0015 e a outros cinco controles. Cada grupo exige oito respostas completas corretas.

## Modelo e cálculo

O filtro de entrada passou de dois para quatro estados. A cada ponto de escolha, usa um bit para selecionar o vizinho e desloca a decisão seguinte para a primeira posição. O gerador N1 permaneceu igual.

![Equação testada na rodada 0020](equacao.svg)

O estado h varia de 0 a 3. O bit p escolhe a esquerda quando vale 1 e a direita quando vale 0. O estado após a escolha é h′.

<details>
<summary>Expressão em LaTeX</summary>

```tex
p=h\bmod 2,\qquad h'=\lfloor h/2\rfloor
```

</details>

## Até onde vai o resultado

A perda na terceira tarefa impediu a substituição geral. Cada regra foi treinada separadamente com cinco inicializações.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
