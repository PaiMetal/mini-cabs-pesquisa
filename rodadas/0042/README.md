[Mini Cabs](../../README.md) / Rodada 0042 · Fluxo

# Entrega incremental no gerador de conversa

**Ganho.** Na réplica, a CPU até a última linha caiu 18,73% e 17,96% sobre o melhor controle. Os intervalos de 95% entre cinco redes foram de 18,33% a 19,12% e de 17,40% a 18,51%. A economia até o primeiro símbolo foi de 7,53% e 4,29%. As quatro vias produziram os mesmos eventos em 7.680 pares de consulta e modelo, fora os tempos. O cursor ficou em 576 bytes.

## O que testamos

Comparamos quatro caminhos de entrega em cópias de cinco redes e do gerador local. O controle mais veloz usa um iterador nativo e formatação especializada em Python. O candidato forma os bytes de cada evento no próprio iterador. Duas cargas, duas medições, 40 blocos pareados por rede e carga. A entrega por HTTP foi avaliada separadamente.

## Modelo e cálculo

O cálculo do N1 e os pesos de 32 bits permanecem iguais. O iterador codifica um evento por avanço e reutiliza o texto já escapado do símbolo ao montar o trecho de resposta.

## Até onde vai o resultado

Em 11.520 pedidos HTTP, a economia até o fim foi de 12,29% e 12,07% sobre a via do serviço, mas de 3,89% e menos 0,53% sobre o controle especializado. A vantagem sobre este último não se confirmou por HTTP. A seção de código cresceu 180 bytes. A memória total do processo foi medida em conjunto. Um computador. Sem avaliação de qualidade, treino ou implantação.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
