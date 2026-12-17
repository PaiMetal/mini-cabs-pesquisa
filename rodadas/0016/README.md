[Mini Cabs](../../README.md) / Rodada 0016 · Saída

# Selecionar o próximo símbolo em dois blocos

**Ganho.** Frente à versão original, a CPU por resposta curta e longa caiu 39,4% e 36,6% no núcleo em C e 8,8% e 7,3% na interface Python. Em processos separados, a economia foi de 38,05% frente à versão original e 6,96% frente a um bloco já vetorizado.

## O que testamos

Em Apple Silicon, calculamos pontuações de dois blocos de candidatos ao mesmo tempo e acompanhamos quatro máximos em paralelo. A cada passo, o gerador escolhe o símbolo com maior pontuação.

## Modelo e cálculo

Mudou a execução da seleção gulosa. A ordem das somas e a preferência pelo menor índice em caso de empate foram mantidas. O verificador independente encontrou zero divergências em 192.024 casos por versão.

## Até onde vai o resultado

A biblioteca cresceu 32 bytes em disco e a seção de instruções cresceu 1.864 bytes. O pico mediano de RAM permaneceu igual. A medição excluiu HTTP e exibição na tela.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
