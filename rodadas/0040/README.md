[Mini Cabs](../../README.md) / Rodada 0040 · Pesos

# Quatro bytes por símbolo para comparar ordem e duração

**Ganho.** O arquivo de inferência com vocabulário passou de 9.275 para 851 bytes, redução de 90,82%. O controle inteiro com o mesmo filtro ocupou 2.587 bytes. Frente a ele, a projeção reduziu o tamanho em 67,10% e a CPU por resposta em 50,55% na primeira medição e 48,90% na réplica. O estado de geração de ambas as versões inteiras ocupou 16 bytes. Nas 348.480 avaliações sintéticas, a versão projetada reproduziu todas as saídas da referência densa com o mesmo filtro. Nas lacunas de quatro repetições, o acerto de pares passou de zero para 100% também na versão densa filtrada. A passagem aprendida explica essa recuperação.

## O que testamos

Em um classificador local de duas classes e fim, comparamos o leitor denso, a versão inteira com oito pares de coordenadas por grupo e uma projeção com um par por grupo. Treinamos em duas divisões com cinco inicializações cada. No treino, as inversões permitem identificar símbolos que sempre mantêm a posição. Um marcador em seus pesos indica ao leitor que conserve o estado ao atravessá-los.

## Modelo e cálculo

Para cada um dos dois grupos de canais, escolhemos duas linhas de referência com a maior área ponderada em módulo. Cada símbolo é representado por duas coordenadas relativas a essas linhas. As quatro coordenadas são quantizadas em oito bits cada. A leitura calcula um determinante por grupo. O segundo grupo também considera o sinal da mudança de duração.

![Equação testada na rodada 0040](equacao.svg)

K é a soma ponderada das áreas orientadas entre os símbolos i e j de cada grupo. As referências são a e b. A expressão mostra a aproximação antes do arredondamento quando o denominador é diferente de zero. Se todas as áreas forem nulas, o grupo contribui com zero.

<details>
<summary>Expressão em LaTeX</summary>

```tex
\widehat K(i,j)=\frac{K(i,b)K(a,j)-K(a,i)K(j,b)}{K(a,b)}
```

</details>

## Até onde vai o resultado

As avaliações repetem combinações sob várias condições e inicializações. Em 15.600 entradas adicionais sem gabarito, 2.506 respostas mudaram frente à referência filtrada. A projeção é aproximada. Um símbolo fixo pode determinar como interpretar o restante da entrada. Eliminá-lo nesse caso apagaria informação. O treino continuou em precisão original e a compilação acrescentou em média 0,043 milissegundo. Os tempos cobrem a leitura local com os símbolos já identificados. Não medimos ganhos em conversa ou na memória total.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
