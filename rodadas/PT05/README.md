[Mini Cabs](../../README.md) / Rodada PT05 · Saída

# Desempate consistente para nomes repetidos em históricos longos

**Ganho.** A versão PT04 divergiu em 54 dos 90 casos extras. O novo particionamento preservou os eventos do motor de referência em 628 de 628 casos. O pacote permaneceu em 266.736 bytes e os pesos residentes em 392.889 bytes. As medianas de CPU foram 0,469, 1,317 e 9,178 ms por resposta contra 1,074, 1,982 e 12,083 ms com o leitor original, em históricos de zero, 15 e 205 trocas.

## O que testamos

Adicionamos 90 casos ao controle de 538 comparações. Cada diálogo repete um nome fictício com grafias em maiúsculas e minúsculas. As chaves normalizadas ficam iguais. Variamos o comprimento da entrada, com ênfase em sobras de um a três itens em blocos de 96. Também repetimos o ensaio de tempo da PT04.

## Modelo e cálculo

Quando a última fatia tinha menos de quatro palavras, a multiplicação passava a usar um produto escalar com ordem diferente de acumulação. O arredondamento podia desempatar pontuações iguais. Movemos quatro palavras da penúltima fatia para a última nesses casos. Todas as fatias de uma consulta longa passam pelo mesmo caminho de cálculo.

![Equação testada na rodada PT05](equacao.svg)

Cada par dá os tamanhos das duas últimas fatias. A soma permanece constante. A mudança preserva as posições, a ordem e a quantidade de palavras.

<details>
<summary>Expressão em LaTeX</summary>

```tex
(96,r)\ \longmapsto\ (92,r+4),\qquad r\in\{1,2,3\}
```

</details>

## Até onde vai o resultado

O resultado vale para os testes realizados em um Apple M1. A leitura com os códigos compactos pode arredondar valores de forma diferente do leitor de referência. A igualdade entre os pesos decodificados é exata. A equivalência em toda conversa possível permanece sem demonstração.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
