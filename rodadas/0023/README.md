[Mini Cabs](../../README.md) / Rodada 0023 · Treino

# O efeito do marcador e da escolha da época

**Ganho.** Com a seleção pela menor perda, o marcador opcional elevou a proporção de grupos completos em 15,3 a 26,7 pontos percentuais nas quatro novas divisões com três escolhas. Foram 35 vitórias, três empates e duas derrotas em 40 comparações. A variação média da CPU de treino ficou abaixo de 1% em módulo por divisão.

## O que testamos

Cruzamos o marcador obrigatório e o opcional com três critérios de escolha da época de treino. Os critérios foram menor perda, mais respostas corretas ou mais grupos de oito respostas completas.

## Modelo e cálculo

A fórmula mostra o critério experimental descartado. A seleção priorizava os grupos corretos, depois a menor perda e por último a primeira época entre as empatadas.

![Equação testada na rodada 0023](equacao.svg)

Na época e, G conta grupos completos corretos e L mede a perda no conjunto de desenvolvimento. A comparação segue da esquerda para a direita. A época escolhida é e*.

<details>
<summary>Expressão em LaTeX</summary>

```tex
e^*=\arg\max_e\left(G_e,-L_e,-e\right)
```

</details>

## Até onde vai o resultado

Escolher a época pelos grupos reduziu a média de acertos em 1,6 e 1,8 grupo em 30 nas duas divisões de uma das regras. Na outra regra, os intervalos de 95% incluíram zero ao variar também as combinações de ações. O ganho confirmado se restringe ao marcador opcional com seleção pela perda nas divisões testadas.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
