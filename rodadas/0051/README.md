[Mini Cabs](../../README.md) / Rodada 0051 · Pesos

# Redistribuição dos bits na leitura da entrada

**Ganho.** A segunda candidata poupou 8,13% e 8,59% de CPU na entrada. Na última série a média passou de 108,63 para 99,29 nanossegundos por consulta, com intervalo descritivo de 95% de 7,50% a 9,67% para a economia. Até o primeiro símbolo a economia foi de 2,06% e 1,83%. As quatro séries preservaram as escolhas, o fim e o indicador de ordem de 98.304 trajetórias de 15 bits. Os pesos mantiveram 45.000 bytes e a pilha própria do gerador passou de 1.072 para 1.040 bytes.

## O que testamos

Comparamos três organizações de 60 bytes para cada grupo de 32 pesos de entrada e realimentação do N1. O teste principal mediu a CPU para ler a entrada e atualizar o estado. A primeira candidata acelerou essa etapa, mas aumentou o custo até o primeiro símbolo em 16,61% e 17,06%. Descartamos essa via e escolhemos outra para duas novas séries com 120 blocos de 64 consultas. Comparamos cinco redes com o melhor controle de 15 bits por rede e conferimos a cópia do gerador em separado.

## Modelo e cálculo

A nova distribuição dos bits permite ler os dois primeiros operandos de um par do N1 nas duas primeiras palavras. Os outros dois são recompostos com os campos restantes e um byte final. Cada inteiro conserva também seu bit inferior no plano de paridade da rodada 46. A escala, o cálculo do neurônio e a seleção de saída da rodada 50 permanecem iguais.

![Equação testada na rodada 0051](equacao.svg)

A, B, C e D são os padrões de 15 bits de quatro pesos, lidos como inteiros sem sinal para a reorganização. Cada W ocupa 16 bits e U ocupa oito. A operação de resto separa os campos inferiores. O esquema se repete oito vezes. Com os quatro bytes dos bits de paridade, o grupo conserva os 60 bytes originais.

<details>
<summary>Expressão em LaTeX</summary>

```tex
\begin{aligned}T_m(x)&=\left\lfloor x/2^m\right\rfloor\\ W_1&=4T_1(A)+(T_1(B)\bmod 4)\\ W_2&=4T_1(C)+(T_1(D)\bmod 4)\\ W_3&=16T_3(B)+(T_3(D)\bmod 16)\\ U&=T_7(D)\end{aligned}
```

</details>

## Até onde vai o resultado

O ganho se restringe à entrada. O custo da resposta individual completa subiu 0,71% em uma confirmação e caiu 0,74% na outra. Na última série ficou 27,38% acima da via de 32 bits. Houve 22 trajetórias diferentes entre as precisões nas quatro séries. Em oito posições de memória na cópia do gerador, a economia na entrada variou de uma perda de 0,45% a um ganho de 9,44%. A medição local não inclui treino, qualidade de linguagem ou entrega pela rede.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
