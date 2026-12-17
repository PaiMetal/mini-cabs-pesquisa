[Mini Cabs](../../README.md) / Rodada 0026 · Pesos

# Agrupar os bytes que contêm instruções

**Sem ganho.** Com três posições retidas e acessos dispersos, o agrupamento reduziu a CPU até o primeiro símbolo em 19,86% e 18,63% nas duas séries em processos separados. Na resposta inteira, a economia caiu para 2,18% e 3,26%. Na prova principal com 64 cópias por entrada, o custo inicial aumentou 68,84% e 56,23%.

## O que testamos

Comparamos duas organizações de uma tabela com 65.536 endereços. Uma mantém cada vetor em uma linha. A outra reúne os primeiros bytes das linhas e guarda os 127 bytes restantes de cada linha em outra região. Ambas usam a mesma atualização vetorial.

## Modelo e cálculo

Mudou apenas a disposição física dos bytes e a forma de leitura. O arquivo manteve o mesmo tamanho e as previsões verificadas coincidiram.

## Até onde vai o resultado

A tabela grande repete vetores de 33 palavras para variar os endereços. A regressão nas cópias densas impediu a adoção geral. O teste não mediu a entrega HTTP.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
