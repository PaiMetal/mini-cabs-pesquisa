[Mini Cabs](../../README.md) / Rodada 0012 · Treino

# Menos memória temporária no treino

**Ganho.** A pilha estática da função de treino passou de 52.304 para 18.480 bytes, queda de 64,67%. O pico mediano de RAM do processo isolado em C caiu 32.768 bytes. A economia de CPU foi de 10,11% no cálculo de gradientes longos e 2,56% no treino de três épocas frente ao controle especializado.

## O que testamos

No modo 8 do N1, guardamos só as somas parciais necessárias para calcular o gradiente e aplicamos a rotação inversa durante a acumulação. O controle já era especializado nesse modo.

## Modelo e cálculo

A equação de atualização e suas derivadas permaneceram iguais. A implementação passou a guardar menos estados intermediários.

## Até onde vai o resultado

A queda de 64,67% se refere à pilha de uma função. O teste de gradientes longos exclui o otimizador e a validação. O treino reproduziu seis arquivos byte a byte, preservando também os erros.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
