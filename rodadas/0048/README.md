[Mini Cabs](../../README.md) / Rodada 0048 · Pesos

# Limites inteiros calibrados pelos pesos de saída

**Ganho.** A economia média de CPU por consulta foi de 5,02%, 5,09%, 5,26% e 5,31%. Na última réplica, o intervalo de 95% foi de 4,59% a 6,04%. O ganho foi de 6,95% ante o leitor da rodada 46 e de 1,07% ante a etapa intermediária com margem fixa. Os pesos mantiveram 45.000 bytes, o estado 204 e a pilha até 1.184 bytes. A conferência das oito séries preservou as sequências e o indicador de ordem do leitor integral de 15 bits nas 196.608 trajetórias.

## O que testamos

Medimos o custo de escolher o símbolo de maior escore desde entradas sintéticas, com cinco redes e uma cópia do gerador à parte. Comparamos os leitores por pares de 15, 16 e 32 bits. A versão final foi medida em quatro processos, dois com 80 blocos e dois com 160, com 64 consultas individuais por bloco. Para cada rede, a referência compacta foi o menor tempo entre o leitor da rodada 46, duas máscaras da 47 e o primeiro leitor inteiro desta rodada.

## Modelo e cálculo

Separamos os termos positivos e negativos da ativação inteira para limitar a influência dos bits de peso que ainda não foram lidos. A maior soma dos módulos dos pesos inteiros de uma coluna fixa uma margem para todo o pacote. A triagem usa uma unidade inteira comum e conserva empates. A implementação alarga os limites para o produto de 16 bits e mantém limites próprios para o fundo. Quando várias opções ainda podem vencer, o leitor recalcula seus escores completos.

![Equação testada na rodada 0048](equacao.svg)

Cada q é um peso inteiro de 15 bits e k é o índice da escala da coluna j. D é o produto escalar dos oito bits altos com sinal e das ativações inteiras Y. B cobre o erro da grade de ativação. As duas unidades de folga cobrem os arredondamentos no domínio testado. L e U são os limites inferior e superior antes da redução de precisão.

<details>
<summary>Expressão em LaTeX</summary>

```tex
\begin{aligned}B&=\left\lceil\frac{\max_j\sum_i\lvert q_{ji}\rvert}{256}\right\rceil,\quad n_j=31+4k_j\\ L_j&=n_j\left(D_j+\sum_i\min(0,Y_i)-B-2\right)\\ U_j&=n_j\left(D_j+\sum_i\max(0,Y_i)+B+2\right)\end{aligned}
```

</details>

## Até onde vai o resultado

A troca para inteiros sozinha não atingiu a meta. A média da versão completa passou de 5%, com incerteza em torno desse patamar. Na última réplica, o P15 ainda consumiu 27,62% mais CPU que o controle de 32 bits. Houve 47 sequências diferentes entre as duas precisões. O leitor exige verificar os pesos e compilar uma vez por pacote, em média 0,88 segundo nesta máquina. Os ensaios não avaliam treino, compreensão, sorteio ou entrega pela rede.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
