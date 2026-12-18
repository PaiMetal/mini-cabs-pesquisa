[Mini Cabs](../../README.md) / Rodada 0047 · Saída

# Seleção por blocos e cálculo vetorial das escalas

**Sem ganho.** O filtro pelo máximo permitiu pular a verificação individual de 75,55% dos grupos após o cálculo dos intervalos, mas o custo total subiu 0,70% na réplica. A combinação de escalas vetoriais com uma máscara para os grupos iniciais poupou 1,48% e 1,67% por resposta. Na réplica, o intervalo de 95% foi de 0,74% a 2,60%. Uma máscara menor poupou 2,10% e 1,99% nas séries adicionais e elevou a pilha de 1.184 para 1.200 bytes. A primeira combinação preservou as sequências e o indicador de ordem da referência de 15 bits em 98.304 trajetórias.

## O que testamos

Testamos dez variantes da escolha do símbolo de maior escore com pesos de 15 bits. A métrica principal foi a CPU do núcleo por resposta individual, com entradas sintéticas em cinco redes e uma cópia do gerador. Comparamos com os leitores por pares de 15, 16 e 32 bits. Usamos duas séries de 40 blocos e duas adicionais de 80 blocos por condição.

## Modelo e cálculo

Calculamos as escalas aproximadas de várias colunas em paralelo. A aproximação serve apenas para calcular intervalos. Um grupo pode ser descartado se todos os limites superiores estiverem abaixo do maior limite inferior. A comparação conserva empates. Se várias opções ainda puderem vencer, a soma é refeita com as escalas originais.

![Equação testada na rodada 0047](equacao.svg)

O índice k de cada coluna j vai de 0 a 31. RN indica arredondamento para 32 bits. A escala aproximada entra nos intervalos da triagem. G é um grupo de colunas, U é o limite superior, M é o maior piso incluindo o fundo quando aplicável e ρ arredonda os dois lados para 16 bits. A desigualdade autoriza descartar o grupo.

<details>
<summary>Expressão em LaTeX</summary>

```tex
c=\operatorname{RN}_{32}\!\left(\frac{0{,}6}{31\cdot 16383}\right),\qquad s'_j=\operatorname{RN}_{32}\!\left((31+4k_j)c\right),\qquad \max_{j\in G}\rho(U_j)\lt\rho(M)
```

</details>

## Até onde vai o resultado

O descarte ocorre depois dos produtos inteiros e da construção dos intervalos. Nenhuma via alcançou o critério de economia de 5% por resposta. Na réplica principal, a combinação de escalas vetoriais e máscara ainda gastou 34,83% mais CPU que o controle de 32 bits. Houve 20 sequências distintas entre as precisões de 15 e 32 bits. Os 45.000 bytes dos pesos foram mantidos. O ensaio não mede compreensão, treinamento, sorteio ou transmissão pela rede.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
