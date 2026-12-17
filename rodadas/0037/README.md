[Mini Cabs](../../README.md) / Rodada 0037 · Memória

# Estados diferentes para sequências que o N1 confundia

**Sem ganho.** Nos comprimentos conhecidos, a mistura produziu estados diferentes nos 21.120 pares avaliados nas duas tarefas. Acertou as duas respostas de apenas 12 pares. O acerto por pergunta ficou em 50%, igual ao N1 original. O controle de posição resolveu 10.244 dos 10.560 pares da primeira tarefa e nenhum dos 10.560 da segunda. Na repetição sem substituir palavras aleatoriamente durante o treino, a mistura também resolveu só 12 pares.

## O que testamos

Testamos uma memória que conserva a área final em oito pares de coordenadas e a média das áreas dos prefixos nos outros oito. Em duas tarefas sintéticas, cada par de perguntas exigia duas respostas opostas e o sinal de fim. Comparamos a mistura com o N1 original, um controle de posição quadrática, desconto, recorrência e versões com partes do cálculo desligadas. Usamos duas divisões com cinco inicializações cada.

## Modelo e cálculo

Em cada um dos oito pares modificados, o determinante recebe um fator que depende da posição e do comprimento da pergunta. A soma ponderada calcula a média das áreas dos prefixos em uma passagem. A geração da resposta mantém a atualização original.

![Equação testada na rodada 0037](equacao.svg)

A é a soma acumulada dos vetores de entrada, x é o vetor atual e o símbolo de cunha indica o determinante de duas coordenadas. D é a área acumulada até a posição r. C é a média dessas áreas para uma pergunta de comprimento n conhecido.

<details>
<summary>Expressão em LaTeX</summary>

```tex
\begin{aligned}q_t&=A_{t-1}\wedge x_t,\qquad D_r=\sum_{t=1}^{r}q_t\\ C_n&=\frac{1}{n}\sum_{r=1}^{n}D_r=\sum_{t=1}^{n}\frac{n-t+1}{n}\,q_t\end{aligned}
```

</details>

## Até onde vai o resultado

As contagens incluem reapresentações dos mesmos grupos com molduras e inicializações diferentes. O controle posicional resolveu só um par na avaliação com molduras longas. A economia de CPU por resposta de 9,17% a 12,90% frente ao N1 no segundo teste do leitor de treino desapareceu contra o controle de fatores constantes. O tamanho dos pesos permaneceu igual e a pilha estática do treino cresceu 16 bytes. O ensaio não mede conversa ou o serviço em uso.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
