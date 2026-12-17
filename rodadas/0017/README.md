[Mini Cabs](../../README.md) / Rodada 0017 · Fluxo

# O custo de entregar a resposta em fluxo

**Sem ganho.** A codificação manual gastou 0,60% e 0,76% mais CPU que o controle genérico em C. Reutilizar um codificador por pedido poupou 28,74% e 29,51% frente a criar um por evento, mas só 0,60% e 0,22% frente ao controle em C. Na série HTTP correspondente, a economia frente ao JSON por evento foi de 0,07% até a primeira linha e 4,90% até a última.

## O que testamos

Comparamos a codificação manual dos campos de cada símbolo com codificadores JSON reutilizados. Medimos separadamente a CPU do emissor e o tempo do cliente em 63.360 pedidos HTTP locais.

## Modelo e cálculo

Mudou apenas a forma de preparar cada evento para transmissão. Os dados conferidos coincidiram após excluir os campos de tempo.

## Até onde vai o resultado

O pico de alocações temporárias aumentou em 152 de 2.880 pares, em até 176 bytes. O transporte foi local, com conexões novas e sem interface gráfica.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
