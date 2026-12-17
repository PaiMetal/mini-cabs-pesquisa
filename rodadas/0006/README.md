[Mini Cabs](../../README.md) / Rodada 0006 · Memória

# Escala da memória de ordem em sequências longas

**Sem ganho.** Nos casos curtos, a média caiu de 40 para 36,8 quartetos completos em 64. Nos longos, tanto a leitura original como a candidata acertaram zero de 64. Na réplica, ambas completaram zero de 80 quartetos longos acumulados.

## O que testamos

Alteramos a escala da área que registra a ordem dos vetores. Cada quarteto exigia acertar quatro variações da mesma tarefa, com trocas de ações e inversões de ordem. Comparamos sequências curtas e longas em cinco inicializações.

## Modelo e cálculo

A leitura passou a multiplicar a área pelo quadrado da escala aplicada à soma. O termo de ordem entra com sinais opostos nas duas componentes do par. A derivada foi ajustada junto com a leitura.

![Equação testada na rodada 0006](equacao.svg)

O contador t indica quantos termos foram processados. A soma usa a escala a. A área orientada acumulada D passa a contribuir com o valor d.

<details>
<summary>Expressão em LaTeX</summary>

```tex
a_t=\frac{1}{\sqrt{t}},\qquad d_t=a_t^2D_t=\frac{D_t}{t}
```

</details>

## Até onde vai o resultado

A CPU para gerar um lote de 64 respostas longas passou de 149,04 para 163,23 microssegundos. Os comprimentos gerados variaram. O ensaio não isolou o custo por símbolo.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
