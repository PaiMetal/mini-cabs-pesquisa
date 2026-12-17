[Mini Cabs](../../README.md) / Rodada 0029 · Pesos

# Agrupar os pesos de oito símbolos na saída

**Sem ganho.** Na réplica com 71 símbolos, agrupar todos os blocos aumentou o custo de CPU por resposta em 0,03% em uma série e poupou 2,01% na outra, frente à leitura por linhas. Com o atalho, o custo aumentou 0,29% e caiu 0,28%, respectivamente. Os arquivos mantiveram o tamanho. Os leitores reproduziram as sequências em 24 mil avaliações. A referência experimental continua sendo a rodada 0027.

## O que testamos

Comparamos a matriz por linhas com duas disposições que mantêm juntos os pesos usados na mesma etapa. Testamos também um atalho para o primeiro bloco. Usamos vinte redes sintéticas de 23 ou 71 símbolos e repetimos o teste principal de 71 símbolos em processos separados. Em um estudo adicional, recompilamos a base da rodada 0001 e retreinamos as duas gerações com as mesmas entradas, inicializações e 100 épocas.

## Modelo e cálculo

A rodada 0029 variou a localização dos coeficientes na memória. As equações do N1, as instruções de entrada e a precisão de quatro bytes por peso foram preservadas.

## Até onde vai o resultado

Na comparação histórica separada, a referência da 0027 gastou em média 86,27% menos CPU até o primeiro símbolo e 66,37% menos por resposta que a base da 0001. Produziu 18,51% menos passos. A economia por passo foi de 58,73%. Trocar apenas o seletor antigo pelo atual na mesma rede poupou 35,31% por resposta. Na réplica, o treino consumiu 23,60% menos CPU. O pico de alocações rastreadas caiu 54,42%, mas a queda média de 1,76% na RAM total variou entre processos. O acerto exato passou de 0,21% para 70,10% em 24 mil avaliações com repetição entre inicializações. As tarefas sintéticas favorecem as regras do filtro. O estudo combina mudanças de arquitetura e implementação e não mede diálogo geral ou tempo de entrega pela rede.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
