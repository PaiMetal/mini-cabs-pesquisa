[Mini Cabs](../../README.md) / Rodada PT08 · Treino

# Escolha adaptativa de temas com recompensas simuladas

**Ganho.** A escolha do tema favorecido na segunda metade subiu de 11,56% para 83,67%. No controle passou de 33,78% para 33,33%. A diferença entre as mudanças foi de 72,56 pontos percentuais. O intervalo de 95% por reamostragem de pares foi de 70,22 a 74,89 pontos.

## O que testamos

Em 30 pares de simulações com três temas, invertemos as probabilidades de recompensa de dois temas após 60 decisões. Cada execução fez 120 escolhas. O controle repôs a expectativa inicial depois de cada resultado. Foram mantidos o ambiente, a exploração e o mecanismo de saturação. Medimos a frequência do novo tema favorecido nas 30 decisões anteriores à inversão e nas 30 finais.

## Modelo e cálculo

A prioridade combina ganho esperado, novidade, saturação e sorteio. Cada resultado move a estimativa do tema escolhido em direção à recompensa. A simulação isolou essa regra, sem pistas de conversa nem vínculos entre temas.

![Equação testada na rodada PT08](equacao.svg)

A escolha usa a maior pontuação S. Cada tema tem expectativa v, contagem de visitas n e saturação h. O sorteio é uniforme entre zero e 0,31. O tema escolhido i recebe o retorno binário r. O controle fixa v em 0,42.

<details>
<summary>Expressão em LaTeX</summary>

```tex
\begin{aligned}\delta_t&=r_t-v_i\\v_i^\prime&=v_i+0.32\,\delta_t\\S_j&=v_j+\frac{0.25}{\sqrt{1+n_j}}-0.83\,h_j+\epsilon_j\end{aligned}
```

</details>

## Até onde vai o resultado

As recompensas são artificiais. Esta simulação mostra adaptação a uma mudança controlada. O resultado não estima a capacidade de aprender fatos, a experiência subjetiva nem o desempenho de uma conversa.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
