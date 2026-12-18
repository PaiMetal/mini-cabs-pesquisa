[Mini Cabs](../../README.md) / Rodada PT02 · Pesos

# Onze tentativas de reduzir níveis e escalas sem retreinar

**Sem ganho.** Todas as onze alternativas mudaram respostas. A conversão ternária integral manteve 57 de 57 termos e reduziu o pacote de 294.486 para 242.014 bytes, mas mudou 262 de 354 textos. A conversão binária mudou 304. Retirar o maior ganho apenas da entrada alterou dois textos e economizou 1.103 bytes.

## O que testamos

Recodificamos as matrizes da PT01 já calibrada e reabrimos os pacotes com o mesmo cálculo em 32 bits. Variamos o número de ganhos, o tamanho dos blocos e o conjunto de níveis. Comparamos a sequência completa em 354 entradas de desenvolvimento com histórico fixo e a presença dos termos esperados em 57 verificações.

## Modelo e cálculo

Para cada bloco escolhemos os códigos e o ganho de menor erro quadrático. A variante ternária integral usa três níveis por coeficiente e preserva a amplitude externa do bloco original. Cinco códigos ternários cabem em um byte. Os ganhos são contabilizados à parte no pacote.

![Equação testada na rodada PT02](equacao.svg)

A escala original é s. O índice k seleciona um ganho por bloco B. O valor b guarda cinco símbolos, com valores possíveis de zero a 242.

<details>
<summary>Expressão em LaTeX</summary>

```tex
\begin{aligned}t_i&\in\{-1,0,1\},\qquad \widehat{w}_i=3s_k t_i\\(k^*,t^*)&=\arg\min_{k,t}\sum_{i\in B}(w_i-3s_k t_i)^2\\b&=\sum_{j=0}^{4}(1+t_j)\,3^j\end{aligned}
```

</details>

## Até onde vai o resultado

A igualdade de textos é um critério de preservação. Uma resposta diferente poderia ser melhor ou pior. A triagem eliminou as onze hipóteses antes do teste de velocidade. Treinar desde o início em outra grade continua uma questão aberta.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
