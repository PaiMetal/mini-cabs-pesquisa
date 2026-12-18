[Mini Cabs](../../README.md) / Rodada 0052 · Fluxo

# Primeira emissão e entrega incremental

**Sem ganho.** Um cursor de 204 bytes permitiu entregar um símbolo por chamada. Nas duas séries, o cliente recebeu a primeira linha antes de liberar o servidor para calcular a segunda. Em 49.152 trajetórias de 15 bits, todas as escolhas e os indicadores de ordem coincidiram com a referência integral. A rotina especializada consumiu 0,28% mais CPU até o primeiro símbolo na primeira série e 0,61% menos na réplica. Os limites superiores dos intervalos de 95% para a economia foram 0,68% e 1,99%.

## O que testamos

Comparamos o cursor geral com uma rotina separada para o primeiro símbolo. Ela aproveita as 64 colunas ativas da primeira instrução nos seis pacotes. Usamos cinco redes e uma cópia do gerador à parte, com duas séries independentes de 60 blocos de 64 consultas. Medimos em separado o núcleo, a integração em Python e a entrega HTTP local.

## Modelo e cálculo

O cálculo do N1, os pesos e as regras de escolha da saída permaneceram iguais. O cursor guarda as somas, as áreas orientadas, o último símbolo, o tamanho da entrada e o número de emissões. O primeiro avanço produz um símbolo. Cada chamada posterior continua a partir do estado guardado até chegar ao fim ou ao limite de 24 símbolos.

## Até onde vai o resultado

A especialização não confirmou economia de 5% e quase dobrou a seção de instruções. O custo até o primeiro símbolo parecia cair cerca de 25% frente ao laço anterior, que verificava as instruções a cada consulta. Nos dois cursores essa verificação ocorre na abertura do pacote. A comparação com validação equivalente não sustentou o ganho. O tempo até a primeira linha HTTP caiu 0,77% em uma série e aumentou 3,19% na outra. O cliente e o servidor temporário usaram o mesmo processo na máquina local.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
