[Mini Cabs](../../README.md) / Rodada 0054 · Saída

# Escala de saída pelo expoente do máximo

**Ganho.** Frente ao controle de 15 bits de menor custo por rede, a economia média de CPU no núcleo por resposta foi de 6,67%, 5,87%, 6,18% e 5,96%. As cinco redes melhoraram nas quatro séries. Na cópia do gerador, a economia ficou entre 5,99% e 6,38%. As 98.304 trajetórias de 15 bits preservaram as escolhas e o indicador de ordem da referência de mesma precisão. Os pesos continuaram em 45.000 bytes. A estimativa de pilha mais cursor ficou em 796 bytes nas duas vias de mesmo formato.

## O que testamos

Comparamos 14 formas de preparar as ativações para a projeção inteira com 13 controles de 15 bits e referências de 16 e 32 bits. Usamos cinco redes congeladas e uma cópia separada do gerador. Escolhemos a variante na primeira série e mantivemos a escolha nas outras três. As duas primeiras séries tiveram 60 blocos de 64 consultas por rede. As duas seguintes tiveram 120 blocos cada.

## Modelo e cálculo

Para preparar as ativações, buscamos a menor potência de dois que, multiplicada por 127, comporte o maior módulo, com piso de dois elevado a menos 24. A variante combina máximos por pares e calcula o inverso da escala diretamente pelos bits desse módulo. A escala e o inverso coincidiram com o controle nos 1.174.405.121 padrões de 32 bits de zero positivo a 8.192 inclusive. A regra do N1 permaneceu igual.

![Equação testada na rodada 0054](equacao.svg)

A letra u representa os bits do maior módulo das ativações em ponto flutuante de 32 bits, lidos como inteiro sem sinal. B é a unidade do campo de expoente, r é o expoente com viés do inverso e a é a escala.

<details>
<summary>Expressão em LaTeX</summary>

```tex
B=2^{23},\qquad r=\min\left(151,\left\lfloor\frac{261B-131072-u}{B}\right\rfloor\right),\qquad a^{-1}=2^{r-127}
```

</details>

## Até onde vai o resultado

A economia até a primeira emissão ficou entre 1,74% e 2,65%. A entrega por HTTP local não melhorou de forma consistente. O núcleo ainda consumiu de 12,99% a 15,15% mais CPU por resposta que o melhor controle de 32 bits. A diferença para 16 bits ficou dentro da incerteza. As referências de 15 e 32 bits divergiram em 15 trajetórias. Este teste local não avaliou treinamento nem qualidade de linguagem.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
