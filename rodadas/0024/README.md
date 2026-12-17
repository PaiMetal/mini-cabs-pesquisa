[Mini Cabs](../../README.md) / Rodada 0024 · Treino

# Interromper a validação de uma época

**Sem ganho.** O corte dispensou 16.731 das 72.000 linhas de validação e preservou as 1.000 decisões avaliadas e os dez modelos finais. O treino completo gastou 1,28% e 0,32% mais CPU nas duas séries.

## O que testamos

Quando a soma parcial das perdas já alcançava o melhor valor anterior, interrompemos a avaliação daquela época. Comparamos o treino completo ao mesmo treinador com validação especializada integral em 1.360 execuções cronometradas.

## Modelo e cálculo

Mudou apenas a execução da validação. Com perdas finitas e não negativas, a soma parcial permite descartar uma época que já não pode vencer. A seleção pela menor perda e o desempate pela primeira época permanecem iguais.

## Até onde vai o resultado

A validação consumia cerca de 2% do tempo de CPU do treino. Mesmo eliminar todo esse custo, mantendo os demais, ficaria aquém da meta de 5%.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
