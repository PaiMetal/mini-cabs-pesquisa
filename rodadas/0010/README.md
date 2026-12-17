[Mini Cabs](../../README.md) / Rodada 0010 · Neurônio

# A posição da ação muda o resultado

**Sem ganho.** Com a ação no fim, o novo filtro acertou em média 46,8 de 48 quartetos longos, contra zero do anterior. Com palavras após a ação, o placar se inverteu para zero contra 48. Em cinco inicializações, a diferença média de CPU na geração ficou abaixo de 2% em cada cenário.

## O que testamos

Comparamos dois filtros que escolhem quais palavras conservar. Um consulta a palavra anterior. O outro consulta a seguinte e sempre conserva a última. Para acertar um quarteto, o modelo precisava resolver as quatro variações de ordem e papéis.

## Modelo e cálculo

O filtro aprende dois sinais por palavra. Um conserva a própria palavra e o outro conserva a que vem antes. A última posição é uma exceção fixa.

![Equação testada na rodada 0010](equacao.svg)

A palavra na posição t é xₜ. Quando mₜ vale 1, o filtro a conserva. Os sinais a e b se combinam por OU. T é a última posição, onde o sinal da palavra seguinte vale zero por convenção.

<details>
<summary>Expressão em LaTeX</summary>

```tex
m_t=a(x_t)\vee b(x_{t+1})\vee[t=T]
```

</details>

## Até onde vai o resultado

Na mistura das duas posições, todos os filtros acertaram zero de 20 quartetos longos com interpretação única. A regra depende da posição da ação.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
