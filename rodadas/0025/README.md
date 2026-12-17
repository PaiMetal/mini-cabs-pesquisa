[Mini Cabs](../../README.md) / Rodada 0025 · Fluxo

# Uma máscara de 64 bits até o primeiro símbolo

**Ganho.** Nas duas séries em processos separados, a CPU até o primeiro símbolo caiu 6,51% e 5,65% frente à leitura linear e 20,56% e 19,61% frente à lista original. Todas as dez inicializações melhoraram frente ao controle linear no teste misto. Os símbolos e a ordem coincidiram nas verificações.

## O que testamos

Comparamos a seleção de posições por uma máscara de bits com uma lista de posições e com uma leitura linear otimizada. Medimos separadamente o núcleo com entradas já codificadas, a interface Python e a entrega HTTP local.

## Modelo e cálculo

Mudou apenas a implementação. Cada bit marca uma posição da entrada e o leitor percorre as marcas em ordem crescente, preservando a sequência de cálculo do N1.

## Até onde vai o resultado

Ao copiar todas as 64 posições, o custo inicial cresceu 1,54% e 2,10% frente à leitura linear. Na resposta inteira, a CPU caiu 1,18% em uma série e subiu 1,14% na outra. O ganho de 5% também não se confirmou em Python ou HTTP.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
