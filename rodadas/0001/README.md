[Mini Cabs](../../README.md) / Rodada 0001 · Saída

# Escolha do próximo símbolo por blocos

**Sem ganho.** A economia de CPU caiu de 6,11% por lote para 1,78% por entrada em fluxo e 0,74% na geração simples. As sequências e a ordem coincidiram nos testes. O código cresceu 640 bytes e a pilha da função de emissão aumentou 32 bytes.

## O que testamos

Comparamos a seleção original com uma versão que atualiza o melhor candidato ao terminar cada bloco de até oito símbolos. Medimos lotes de 69 entradas e depois a geração individual em cinco modelos.

## Modelo e cálculo

Mudou apenas a implementação da seleção pelo maior valor. A regra de desempate e o cálculo das pontuações foram preservados.

## Até onde vai o resultado

No modelo de uso, o tempo médio até o primeiro símbolo aumentou 7,21%, embora a mediana das diferenças pareadas favorecesse a variante. O teste individual não confirmou o ganho observado em lote.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
