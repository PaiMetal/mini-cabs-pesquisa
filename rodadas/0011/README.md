[Mini Cabs](../../README.md) / Rodada 0011 · Pesos

# Dois pesos em sete bytes

**Sem ganho.** O arquivo encolheu 6,76% com o índice simples e 7,68% com máscaras de exceções. Na carga sintética, a CPU até o primeiro símbolo aumentou 20,65% e 29,96%, respectivamente. A pilha da função medida passou de 1.200 para 1.744 e 1.760 bytes.

## O que testamos

Agrupamos pares de valores de 32 bits que compartilhavam quatro bits de padrão fixo. Comparamos dois índices de acesso com a leitura vetorial direta em cinco arquivos de confirmação.

## Modelo e cálculo

Mudaram o formato de armazenamento e a leitura. As linhas incompatíveis mantiveram o formato original. A equação do neurônio permaneceu igual.

## Até onde vai o resultado

Os 96.384 valores de entrada verificados foram reconstruídos bit a bit. A economia de espaço veio com mais trabalho de leitura. Os tempos são médias por pergunta em lote.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
