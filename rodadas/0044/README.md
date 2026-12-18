[Mini Cabs](../../README.md) / Rodada 0044 · Saída

# Uma exponencial comum para os símbolos fora da máscara

**Ganho.** Nos pesos de 15 bits, a economia de CPU por resposta com sorteio foi de 34,10% e 33,94% frente ao leitor anterior. Na réplica, o intervalo de 95% entre cinco redes foi de 32,87% a 35,00%. A vantagem adicional frente ao controle de soma separada foi de 3,82%. As sequências e o sinal de ordem foram preservados em 294.912 trajetórias por via, somadas as três representações testadas. A auditoria isolada cobriu as 81 máscaras legais.

## O que testamos

Medimos a geração com sorteio em cinco redes e uma cópia separada do gerador, com duas séries de entradas e 40 blocos pareados por condição. Os controles foram o leitor em painéis anterior, o reuso por comparação de valores e a transformação por máscara seguida de soma separada. O candidato percorre os intervalos da máscara e acumula na ordem original.

## Modelo e cálculo

A distribuição permanece igual. Cada intervalo de símbolos inativos recebe a mesma exponencial de fundo. A implementação calcula esse valor uma vez por passo e mantém a ordem das adições e subtrações para evitar trocas de símbolo por arredondamento.

## Até onde vai o resultado

A mesma otimização também beneficiou o formato de 32 bits. Frente a ele, a amostragem com 15 bits ainda gastou 33,73% mais CPU na réplica. Na escolha sem sorteio, o custo em 15 bits cresceu 0,87% frente à própria referência. A seção de código cresceu 1.492 bytes. O cursor e os pesos não mudaram. Tempos de núcleo em lote. Sem medida de qualidade, treino ou rede HTTP.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
