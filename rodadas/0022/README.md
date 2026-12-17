[Mini Cabs](../../README.md) / Rodada 0022 · Pesos

# Quando dispensar um marcador de ordem

**Inconclusivo.** Nas tarefas de três escolhas, a regra opcional aumentou os acertos individuais nas 20 comparações. Em uma das réplicas, a média de grupos completos subiu de 4,4 para 6,8 em 30, mas apenas duas das cinco inicializações melhoraram. Nas outras três regras, os 30 modelos coincidiram com os da rodada 0021.

## O que testamos

Comparamos a cópia obrigatória de uma palavra com uma regra de treino que permite suprimi-la quando a ordem já está indicada. Avaliamos respostas individuais e grupos de oito respostas completas.

## Modelo e cálculo

Durante o treino, o filtro elimina a cópia do marcador se isso preservar ou reduzir o número de conflitos. A regra de inferência permanece igual.

![Equação testada na rodada 0022](equacao.svg)

F₀ omite a cópia e F₁ a mantém. C conta pares de entradas que o filtro torna idênticas apesar de exigirem respostas diferentes. A desigualdade autoriza a retirada.

<details>
<summary>Expressão em LaTeX</summary>

```tex
C(F_{0})\leq C(F_{1})
```

</details>

## Até onde vai o resultado

O resultado em grupos ficou inconclusivo. Outras 15 inicializações na mesma divisão melhoraram a média, mas reutilizaram as mesmas combinações de teste.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
