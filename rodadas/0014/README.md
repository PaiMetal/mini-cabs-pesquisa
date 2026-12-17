[Mini Cabs](../../README.md) / Rodada 0014 · Neurônio

# Aprender a pista e sua operação em conjunto

**Sem ganho.** A busca separada acertou zero de 48 quartetos nas duas tarefas. A conjunta acertou em média 46,2 e 48, mas a CPU de treino subiu de 341,68 para 388,42 ms e de 334,97 para 383,66 ms. Num teste isolado de escolha binária, a conjunta acertou 2.048 de 2.048 decisões e a separada acertou 1.026.

## O que testamos

Comparamos escolher primeiro as palavras e depois suas operações com avaliar as duas escolhas juntas. Duas tarefas sintéticas exigiam aplicar cadeias de quatro a sete pistas.

## Modelo e cálculo

Cada uma das duas pistas pode manter, inverter, ligar ou zerar o bit. O treino escolhe uma função para cada pista. A busca conjunta avalia 13.440 combinações possíveis.

![Equação testada na rodada 0014](equacao.svg)

h e h′ são os estados binários antes e depois da pista i. A função aprendida para essa pista especifica o próximo valor para cada estado de entrada.

<details>
<summary>Expressão em LaTeX</summary>

```tex
h'=(1-h)f_i(0)+h f_i(1)
```

</details>

## Até onde vai o resultado

A hipótese de acelerar o treino separando as etapas falhou. A escolha binária isolada mede apenas o filtro. A busca ficou restrita a oito palavras candidatas e quatro operações predefinidas.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
