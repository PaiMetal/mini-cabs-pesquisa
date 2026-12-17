[Mini Cabs](../../README.md) / Rodada 0005 · Fluxo

# Soma e área em uma única passagem

**Sem ganho.** Frente à versão original, a CPU na abertura do núcleo caiu 10,19% na carga de desenvolvimento e 35,76% nas entradas longas. Na réplica em Python, o tempo decorrido caiu 1,68% nas curtas e 4,49% nas longas. As saídas coincidiram em 10.109 passos verificados.

## O que testamos

Unimos as atualizações de soma e área do N1 em um laço. Medimos o primeiro símbolo no núcleo em C, o primeiro evento em Python e a primeira linha recebida por HTTP local.

## Modelo e cálculo

A implementação passou a calcular a área antes de atualizar a soma no mesmo laço, preservando as equações do N1 e a ordem das operações.

## Até onde vai o resultado

No HTTP, a vantagem média sobre o controle com a rotina genérica incorporada pelo compilador foi de 0,03%, com 16 vitórias em 30 blocos. A versão especializada acrescentou 716 bytes de instruções frente à original.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
