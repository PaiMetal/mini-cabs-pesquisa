[Mini Cabs](../../README.md) / Rodada 0009 · Treino

# Busca exata com interrupção antecipada

**Ganho.** A CPU da seleção caiu 89,61% com posição fixa e 64,12% com posição variável. A réplica economizou 82,58% frente à poda simples. Os dez treinamentos reproduziram os arquivos originais byte a byte, inclusive os erros nas respostas.

## O que testamos

Durante o treino, testamos primeiro as instruções que cobriam mais entradas. Interrompemos cada candidato assim que seu melhor resultado possível já não podia vencer. Comparamos a ordenação com a mesma poda e os mesmos índices em cinco permutações por tarefa.

## Modelo e cálculo

Mudou apenas o algoritmo de busca do treinamento. A função de custo, os desempates, a seleção final e a geração permaneceram iguais.

## Até onde vai o resultado

O ganho confirmado vale para a seleção de instruções. Frente à poda simples, o treino completo caiu apenas 1,44% e 2,83% em medições descritivas. A mediana do pico de RAM foi igual e a biblioteca de treino cresceu 8 bytes.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
