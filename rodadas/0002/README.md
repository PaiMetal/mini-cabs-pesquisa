[Mini Cabs](../../README.md) / Rodada 0002 · Neurônio

# Ativação por contraste entre duas entradas

**Sem ganho.** Em cinco inicializações, a porta de contraste consumiu em média 5,31% mais CPU por lote com gradiente que a Hard-Swish e 13,02% menos que a SiLU. Na geração em lote, economizou 1,28% frente à Hard-Swish.

## O que testamos

Testamos uma única porta que distribui o ganho entre duas entradas do N1. Para isolar o custo da ativação, repetimos o ensaio com os mesmos laços e especializações para contraste, Hard-Swish e SiLU.

## Modelo e cálculo

O contraste determina dois ganhos complementares, equivalentes à aplicação de sparsemax ao par de entradas dividido por três. A porta multiplica cada entrada pelo ganho correspondente.

![Equação testada na rodada 0002](../../equacoes/contraste.svg)

As pré-ativações p e q formam um par. O ganho g varia de zero a um e y contém as duas saídas.

<details>
<summary>Expressão em LaTeX</summary>

```tex
g=\min\left(1,\max\left(0,\frac{1}{2}+\frac{p-q}{6}\right)\right),\quad y=(pg,q(1-g))
```

</details>

## Até onde vai o resultado

A porta chegou a 0,1 bit por símbolo na validação com 33,49% menos CPU de treino que a Hard-Swish. Essa medição excluiu o custo da validação e não verificou os acertos na época de parada.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
