[Mini Cabs](../../README.md) / Rodada 0003 · Treino

# Parada do treino por perda de validação

**Sem ganho.** A porta de contraste economizou 22,15% de CPU frente à Hard-Swish com entradas de tamanho fixo, 39,85% com tamanhos variáveis e 35,45% na réplica independente. Com tamanhos variáveis, acertou em média 53 de 64 respostas, ante 55,4 da Hard-Swish.

## O que testamos

Comparamos as ativações na primeira época em que a perda de validação chegou a 0,1 bit por símbolo ou menos, com limite de 100 épocas. Incluímos o custo da validação e avaliamos as respostas geradas livremente na parada.

## Modelo e cálculo

Mantivemos as ativações da rodada anterior e mudamos a regra de parada do treinamento. O primeiro cruzamento do limiar define a época escolhida, salvo quando o treino atinge o teto antes disso.

![Equação testada na rodada 0003](equacao.svg)

Cada e representa uma época concluída. L é a perda média de validação em bits por símbolo e o asterisco indica a época escolhida.

<details>
<summary>Expressão em LaTeX</summary>

```tex
e_* = \min\left(\{e\ge 1\mid L_e\le 0{,}1\}\cup\{100\}\right)
```

</details>

## Até onde vai o resultado

A perda com prefixos corretos não garantiu a mesma qualidade em geração livre. A queda observada impediu a adoção da regra conjunta, embora a amostra seja pequena para afirmar uma desvantagem geral.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
