[Mini Cabs](../../README.md) / Rodada 0019 · Treino

# Menos memória ao preparar o treino

**Ganho.** Nas duas séries, o pico de alocações rastreadas durante o ajuste caiu 60,24% e 60,15%. O pico de RAM do processo inteiro caiu 2,63% e 2,21%. As 54 reconstruções reproduziram os resultados de referência.

## O que testamos

Comparamos o preparo da época inteira da rodada 0018 com a montagem de até 32 entradas por vez. A versão compacta guarda apenas os campos necessários para reconstruir o lote.

## Modelo e cálculo

Mudou apenas a implementação. A ordem dos exemplos, os sorteios e a atualização dos parâmetros permaneceram iguais.

## Até onde vai o resultado

A CPU do ajuste caiu 1,28% e 1,24%, abaixo da meta de 5%. Uma versão mais simples também poupou quase 60% das alocações rastreadas, mas consumiu 1,62% e 1,30% mais CPU nas duas séries adicionais.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
