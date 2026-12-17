[Mini Cabs](../../README.md) / Rodada 0015 · Treino

# Uma avaliação por grupo de regras equivalentes

**Ganho.** A busca passou de 13.440 candidatos para 7.448 representantes. O agrupamento reduziu a CPU da busca em 38,89% e 40,60% nas duas tarefas e em 39,28% na réplica. Com a nova ordem de visita e o agrupamento, a CPU do treino completo caiu 16,40% e 15,76% frente à rodada 0014.

## O que testamos

Na busca conjunta da rodada 0014, agrupamos candidatos com o mesmo comportamento e mantivemos o representante que venceria o desempate. Para isolar o efeito do agrupamento, comparamos buscas na mesma ordem de visita.

## Modelo e cálculo

A implementação reduziu o trabalho de busca, mantendo o critério de seleção e o desempate. Os dez modelos de referência e as respostas verificadas permaneceram idênticos.

## Até onde vai o resultado

Grande parte do ganho total veio da ordem de visita. Frente ao controle já reordenado, o agrupamento economizou 2,01% e 0,29% no treino completo. A biblioteca cresceu 144 bytes. O pico mediano de RAM em C permaneceu igual.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
