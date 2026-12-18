[Mini Cabs](../../README.md) / Rodada 0046 · Neurônio

# Leitura dos pesos de 15 bits durante a atualização do N1

**Ganho.** Frente ao leitor de 15 bits da rodada anterior, a economia por consulta individual foi de 20,76% e 21,32%. Na última série, o intervalo de 95% foi de 20,55% a 22,10%. Até o primeiro símbolo, a economia foi de 41,98%. Em lote, a resposta inteira poupou 22,27%. A maior contribuição veio de atualizar os pares durante a leitura. A extração polinomial acrescentou 3,96% de economia individual ante o melhor dos outros leitores por pares. Os pesos mantiveram 45.000 bytes e a pilha do núcleo caiu de 1.200 para 1.184 bytes. Preservamos as sequências e o sinal de ordem do leitor integral de 15 bits nas 147.456 trajetórias.

## O que testamos

Medimos a CPU do núcleo em seis séries com cinco redes congeladas e uma cópia do gerador. Usamos entradas sintéticas e escolha pelo maior escore. Nas duas últimas séries, com 80 blocos por rede, comparamos lotes de 64 consultas e chamadas individuais. Também aplicamos a atualização por pares aos controles de 32 e 16 bits.

## Modelo e cálculo

Em cada linha de entrada e realimentação, separamos os 14 bits altos de cada inteiro e permutamos os 32 bits baixos do grupo. Um produto polinomial sem transporte recupera o mesmo índice de escala por paridade. Os pares alimentam diretamente a soma e a área orientada do N1. Na triagem da saída, o mesmo arredondamento de 16 bits nos dois lados da comparação pode aumentar a lista de recálculos sem eliminar um vencedor. A função do neurônio foi preservada.

![Equação testada na rodada 0046](equacao.svg)

C vale 183270610. Os bits de C, do menos ao mais significativo, são os coeficientes de C(X). A permutação π define a posição de cada bit baixo dos inteiros q. Os coeficientes do produto são calculados módulo dois. Os de graus 27 a 31 formam o índice k, igual ao XOR dos índices dos inteiros ímpares.

<details>
<summary>Expressão em LaTeX</summary>

```tex
\pi(i)=\left\lfloor\frac{C\,2^i}{2^{27}}\right\rfloor\bmod 32,\quad B(X)=\sum_{i=0}^{31}(q_{\pi(i)}\bmod 2)X^i,\quad k=\sum_{r=0}^{4}2^r[X^{27+r}]\bigl(B(X)C(X)\bigr)
```

</details>

## Até onde vai o resultado

Na última série individual, a via compacta ainda consumiu 37,12% mais CPU que o controle de 32 bits por pares. A quantização resultou em 49 sequências diferentes das de 32 bits. O pico de alocação na abertura caiu com a conversão prévia do arquivo. A variação entre processos impede concluir que a RAM total diminuiu. O ensaio não avalia compreensão, treinamento, amostragem aleatória ou entrega pela rede.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
