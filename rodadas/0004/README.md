[Mini Cabs](../../README.md) / Rodada 0004 · Pesos

# Compressão exata por dicionário de bytes

**Sem ganho.** O arquivo encolheu 6,88% em média. Os 96.384 valores verificados em seis modelos foram reconstruídos bit a bit e os símbolos coincidiram. A CPU até o primeiro símbolo aumentou 4,18% na carga de desenvolvimento e 20,69% na sintética.

## O que testamos

Gravamos os 16 valores mais frequentes do byte superior dos números de entrada em um dicionário. A leitura reconstruiu cada linha sob demanda. Comparamos o método com a leitura direta usando a mesma otimização do compilador.

## Modelo e cálculo

Mudou apenas a representação física dos números de entrada. As linhas fora do dicionário permaneceram no formato original e a matemática do N1 foi preservada.

## Até onde vai o resultado

O teste mediu o núcleo em lotes. O ganho de armazenamento veio acompanhado de leitura mais lenta e de 16 bytes adicionais de pilha na função medida.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
