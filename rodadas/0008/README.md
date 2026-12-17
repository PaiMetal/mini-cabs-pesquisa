[Mini Cabs](../../README.md) / Rodada 0008 · Neurônio

# Seleção com um passo de contexto

**Sem ganho.** Quando a ação vinha imediatamente depois do marcador, a porta completou em média 45,6 de 48 quartetos, ante zero dos dois controles. Com distância variável, completou zero de 48. Na réplica com dois marcadores alternativos, completou zero de 16.

## O que testamos

Testamos se duas instruções por palavra bastariam para o N1 reconhecer uma ação pelo termo anterior. Comparamos a decisão contextual com a leitura completa e o filtro fixo em cinco inicializações por tarefa.

## Modelo e cálculo

Dois bits da primeira coordenada registram a retenção da palavra atual e a autorização para a próxima. A memória só atualiza soma, área e contador quando a decisão de retenção está ativa.

![Equação testada na rodada 0008](equacao.svg)

Na posição t, x é a palavra atual. O bit r retém a própria palavra e p autoriza a seguinte. O estado h guarda essa autorização. A decisão g aceita qualquer uma das duas condições.

<details>
<summary>Expressão em LaTeX</summary>

```tex
g_t=r(x_t)\lor h_{t-1},\qquad h_t=p(x_t),\qquad h_0=0
```

</details>

## Até onde vai o resultado

Na primeira tarefa, o treino passou de 171,34 para 394,11 milissegundos de CPU. A busca pelas instruções consumiu 228,39 milissegundos. O acerto ficou restrito à posição aprendida.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
