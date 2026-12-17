[Mini Cabs](../../README.md) / Rodada 0028 · Saída

# Projetar juntos os três últimos blocos de saída

**Sem ganho.** Com 23 símbolos no vocabulário, a CPU por resposta completa caiu 3,47% e 4,08% nas duas séries da réplica frente ao seletor da rodada 0027. Contra o controle que já calculava os candidatos restantes em uma passagem, a economia foi de 1,23% e 2,66%. As duas séries ficaram abaixo da meta de 5%.

## O que testamos

Um bloco incompleto pode deixar até três candidatos para cálculos individuais. Testamos uma leitura vetorial que cobre essas posições e ignora as colunas repetidas. A versão mais rápida também reúne os dois blocos completos anteriores no mesmo laço. Usamos 40 redes sintéticas com vocabulários de 21 a 24 símbolos e repetimos a prova principal em processos separados.

## Modelo e cálculo

A regra matemática de seleção e o tamanho dos pesos permaneceram iguais. A implementação reorganizou as leituras e manteve a ordem das somas de cada candidato. Os índices e os estados do gerador aleatório coincidiram em 207.240 casos por versão. As 48 mil combinações de pergunta e modelo preservaram as saídas verificadas, inclusive os erros.

## Até onde vai o resultado

Quando todos os 23 símbolos disputavam a escolha, o seletor isolado economizou 44,95% e 44,76% frente à referência. Essa condição ocorreu em cerca de 15,4% dos passos das redes testadas. Até o primeiro símbolo, a CPU aumentou 4,86% e 1,50% na réplica. A seção de código cresceu 1.280 bytes. Não medimos a entrega HTTP.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
