[Mini Cabs](../../README.md) / Rodada 0038 · Treino

# O efeito de treinar sequências inversas no mesmo minilote

**Sem ganho.** Em duas divisões, a penalidade acrescentou 0,13 ponto percentual ao acerto de pares sobre o agrupamento simples. Em três novas divisões com cinco inicializações cada, o agrupamento com a perda habitual resolveu 17.990 de 31.680 pares nos comprimentos conhecidos, ou 56,79%. O melhor controle resolveu 50,23%. A mesma rede com exemplos embaralhados individualmente resolveu 0,05%. O agrupamento acertou 99,95% dos pares de espelho e 13,62% dos pares com três blocos. Os pesos mantiveram o mesmo tamanho e o tempo de ajuste ficou próximo ao do embaralhamento individual.

## O que testamos

Testamos uma penalidade para ensinar a diferença entre pontuações de perguntas com ordens opostas. Cada resposta precisava gerar sozinha a classe correta e o sinal de fim. O par só participou do treino e da contagem posterior dos acertos. Separamos o efeito da penalidade do efeito de manter as duas orientações na mesma atualização de pesos.

## Modelo e cálculo

A parcela logística testada atua sobre a diferença das margens do primeiro símbolo. Na confirmação do efeito de agrupamento, usamos somente a soma das duas perdas de geração, mantendo os exemplos opostos no mesmo minilote. A geração recebe uma entrada por vez.

![Equação testada na rodada 0038](equacao.svg)

As margens m são diferenças de pontuação entre duas classes. O sinal da primeira classe correta é y₁, com valor mais um ou menos um. O comprimento comum das perguntas é n. Cada perda individual L inclui o símbolo da classe e o fim.

<details>
<summary>Expressão em LaTeX</summary>

```tex
\begin{aligned}d&=\tfrac12 y_1(m_1-m_2),\qquad\kappa=\tfrac16 n^2(n-1)\\ L&=L_1+L_2+2\log(1+\exp(-\kappa d))\end{aligned}
```

</details>

## Até onde vai o resultado

Em entradas alongadas com termos neutros, o agrupamento resolveu apenas 89 dos 15.840 pares dessas duas tarefas, ou 0,56%. Em outra prova longa houve perda de 7,80 pontos frente ao embaralhamento com ruído na última divisão. Essa queda variou entre divisões. Os testes são sintéticos e repetem os mesmos grupos em diferentes inicializações. O resultado não justifica uma mudança geral no treinamento.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
