[Mini Cabs](../../README.md) / Rodada 0018 · Treino

# Menos passagens na atualização do treino

**Ganho.** A CPU até o alvo caiu de 26,33 para 22,91 ms frente à rodada 0012, economia pareada de 12,98%. Frente ao Adam em C por etapas, a economia foi de 0,67%. O pico de alocações rastreadas no ajuste caiu 16,3% e o pico de RAM do processo caiu entre 0,70% e 0,83%.

## O que testamos

No modo 8 do N1, reunimos em uma passagem em C a atualização Adam e a limpeza do gradiente. Também liberamos a matriz de exemplos ao fim de cada época. O alvo foi atingir uma perda de 0,80 bit por símbolo no conjunto de desenvolvimento.

## Modelo e cálculo

O otimizador Adam e os arredondamentos foram preservados. Mudaram a implementação e o tempo de retenção das matrizes. Seis modelos foram reproduzidos byte a byte.

## Até onde vai o resultado

A seção de instruções cresceu 400 bytes frente à rodada 0012. Com orçamento de 40 ms, a versão em etapas alcançou em média 23,40 acertos de 69, contra 23,31 na versão combinada. Esses resultados de desenvolvimento não medem generalização.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
