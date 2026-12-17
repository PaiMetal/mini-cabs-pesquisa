[Mini Cabs](../../README.md) / Rodada 0031 · Pesos

# Comprimir e reutilizar os pesos de cada símbolo gerado

**Ganho.** A matriz local em FP16 reduziu o arquivo completo de 8.564 para 7.092 bytes e de 25.012 para 20.468 bytes, economias de 17,19% e 18,17% frente à rodada 0030. O leitor compacto usou de 28,35% a 32,16% menos CPU por resposta na réplica. A economia de tempo veio da implementação. Mantendo os pesos da rodada 0030, o novo leitor poupou de 28,94% a 32,75% e preservou as 36 mil sequências testadas pela escolha de maior pontuação.

## O que testamos

Treinamos vinte redes e outras dez para confirmação. Comparamos a matriz local em 32, 24 e 16 bits e duas formas de escolher os arredondamentos. Cronometramos a geração em quarenta blocos pareados por inicialização, com uma réplica em processos separados. Também testamos o novo cálculo com os pesos intactos da rodada anterior.

## Modelo e cálculo

Cada linha local volta à memória da resposta e participa da ativação. O leitor usa os valores convertidos nas duas operações. O cálculo continua em FP32. O formato escolhido arredonda para o FP16 mais próximo. Em uma variante de calibração, o custo médio relativo dos erros de sequência caiu 20,68% e as divergências frente à rodada 0030 caíram de 33 para quatro. O preparo exigiu mais memória temporária e tempo. A equação mostra essa variante experimental.

![Equação testada na rodada 0031](equacao.svg)

W é a matriz local, Q escolhe um dos arredondamentos vizinhos e e é o erro de cada linha. Em cada sequência de treino s, o custo combina o erro acumulado até a posição t e o da própria posição. Essa aproximação deixa de fora a área orientada e a ativação.

<details>
<summary>Expressão em LaTeX</summary>

```tex
\begin{aligned} e_r&=Q(W_r)-W_r\\ E(Q)&=\sum_s\sum_{t=1}^{\lvert s\rvert}\left(\frac{1}{t}\left\lVert\sum_{i=1}^{t}e_{s_i}\right\rVert_2^2+\lVert e_{s_t}\rVert_2^2\right)\end{aligned}
```

</details>

## Até onde vai o resultado

A versão compacta simples mudou 33 sequências, perdeu quatro acertos e ganhou 25. A diferença líquida veio de duas redes da primeira bateria. Na contraprova a contagem total de acertos permaneceu igual. Com a mesma implementação, a compactação acrescentou de 0,82% a 1,18% ao tempo de CPU da resposta. Frente ao controle vetorial mais forte em duas etapas, o laço conjunto economizou de 1,98% a 3,13%. O código cresceu 848 bytes. Não houve redução clara na RAM total. As avaliações sintéticas repetem entradas entre inicializações e não medem diálogo geral ou entrega pela rede.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
