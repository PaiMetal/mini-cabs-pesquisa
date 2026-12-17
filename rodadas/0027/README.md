[Mini Cabs](../../README.md) / Rodada 0027 · Fluxo

# Antecipar a leitura das posições escolhidas

**Ganho.** No teste de 64 cópias, agrupar os bytes de instrução e antecipar as linhas economizou de 22,03% a 24,46% da CPU até o primeiro símbolo frente às linhas convencionais também antecipadas. Quando três pontos da entrada exigiam escolher entre vizinhos, antecipar também o vizinho escolhido poupou 10,66% e 8,01% sobre antecipar só as cópias. São médias de comparações pareadas em processos separados.

## O que testamos

O motor pediu à CPU as linhas dos pesos assim que o filtro decidiu quais posições usar. Testamos seis combinações de leitura em quatro séries de cinco inicializações. Cada comparação usou 20 ou 40 blocos em ordens cruzadas. Separamos o custo até o primeiro símbolo do tempo para terminar a resposta.

## Modelo e cálculo

Mudou o momento em que o motor pede os dados à CPU. As equações, os tamanhos dos pesos e os 576 bytes de estado de geração foram preservados. A seção de código cresceu 92 bytes na variante completa. A verificação de 24 mil combinações de pergunta e modelo preservou as sequências, inclusive os erros.

## Até onde vai o resultado

Os 65.536 endereços repetem vetores de apenas 33 entradas. No teste com três escolhas, a economia até o fim caiu para 7,2% e 4,8% frente às linhas convencionais sem antecipação. Nos modelos pequenos, 40.480 pedidos HTTP locais não mostraram ganho consistente. O teste mede uma tarefa sintética em uma máquina.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
