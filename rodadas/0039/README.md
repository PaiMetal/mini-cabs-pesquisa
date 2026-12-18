[Mini Cabs](../../README.md) / Rodada 0039 · Neurônio

# Quando a duração das repetições ajuda a distinguir a ordem

**Sem ganho.** Na confirmação, a leitura em duas escalas acertou os 21.120 pares principais de espelhos e ciclos. O N1 misto acertou 56,34% e a convolução 98,45%. Na média das três tarefas, incluindo a prova direta, a economia de CPU em cem épocas foi de 26,61% sobre o misto e 37,00% sobre a convolução. Na réplica da geração local, a economia por resposta foi de 70,56% e 51,00%, respectivamente. Todos os arquivos de pesos mantiveram 9.275 bytes. O estado de geração passou de 576 bytes no misto para 80, igual ao da convolução.

## O que testamos

Testamos uma leitura local em duas escalas. Cada entrada precisa gerar a classe correta e o fim. Um par conta como acerto se as duas ordens forem resolvidas separadamente. Comparamos o N1 misto, uma convolução de três posições e leituras de uma e duas escalas. Usamos tarefas sintéticas, duas divisões iniciais e duas novas para confirmar o custo, com cinco inicializações por divisão.

## Modelo e cálculo

Somamos áreas orientadas entre trechos consecutivos de símbolos iguais. Metade dos canais pondera a área pela direção da mudança de duração. A leitura final reúne a sequência inteira e os percursos pelas posições pares e ímpares, com os mesmos pesos. Cada grupo divide a soma pelo número de contribuições com coeficiente diferente de zero, respeitando o mínimo de um.

![Equação testada na rodada 0039](equacao.svg)

Cada fronteira e liga trechos de comprimentos l e r. Os vetores u e v contêm as duas coordenadas aprendidas de cada lado no canal j. O coeficiente a vale um na primeira metade dos canais e o sinal s na segunda. O estado z reúne as contribuições dos três percursos.

<details>
<summary>Expressão em LaTeX</summary>

```tex
\begin{aligned}q_{ej}&=u_{ej,1}v_{ej,2}-u_{ej,2}v_{ej,1}\\ s_e&=\operatorname{sgn}(r_e-l_e),\qquad a_{ej}\in\{1,s_e\}\\ z_j&=\frac{\sum_e a_{ej}q_{ej}}{\max(1,\sum_e \lvert a_{ej}\rvert)}\end{aligned}
```

</details>

## Até onde vai o resultado

Com um neutro intercalado, as duas escalas recuperaram todos os espelhos que a leitura simples errava. O custo por resposta cresceu 54,04% em relação a essa leitura simples. Em um teste adicional com quatro neutros em cada lacuna e nas pontas, a ordem se perdeu. A nova leitura e a convolução acertaram zero dos 15.840 pares. O misto acertou 2.210 e o N1 original, 2.895. Essa regressão impediu a adoção. As contagens repetem combinações sob várias inicializações. As medições cobrem um classificador local de duas classes e fim. Não estimam desempenho em conversa nem memória total.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
