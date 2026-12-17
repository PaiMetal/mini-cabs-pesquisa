[Mini Cabs](../../README.md) / Rodada 0036 · Treino

# Menos memória na pilha ao calcular o gradiente do N1

**Ganho.** A pilha observada durante o cálculo do gradiente ocupou 52.408 bytes com o histórico completo, 17.384 com o controle especializado e 7.256 com a reconstrução por trechos. A queda frente ao controle especializado foi de 58,26%. A auditoria de 90 mil minilotes por implementação confirmou os mesmos gradientes. Cada rede gerou arquivos de pesos idênticos nas três versões. As 36 mil previsões coincidiram, inclusive nos 12.971 erros.

## O que testamos

Comparamos três formas de treinar o N1 no modo 6. A primeira guarda o histórico completo. A segunda já conserva só as somas necessárias para a volta do gradiente. A terceira guarda algumas somas e refaz as demais por trechos. Medimos 30 redes sintéticas em seis séries de cinco inicializações, com três medições de cem épocas por rede. Em dez redes, todos os exemplos exigiam reconstrução.

## Modelo e cálculo

A equação do neurônio, a atualização dos pesos e a função de perda permaneceram iguais. Na volta do gradiente, a implementação reutiliza o espaço das derivadas já consumidas para reconstruir somas na ordem original. Quando a sequência cabe nas 32 linhas de memória temporária, todas as somas ficam disponíveis diretamente.

## Até onde vai o resultado

A economia se restringe à pilha do cálculo. A RAM total do processo não apresentou queda confirmada. O código de máquina cresceu 752 bytes frente ao controle especializado. Contra esse mesmo controle, as médias de CPU em cem épocas caíram entre 0,57% e 0,70% nas séries curtas e subiram entre 0,80% e 1,25% nas longas. No teste isolado de gradientes com sequências de comprimento máximo, o acréscimo médio por série chegou a 4,19%. O estudo se limita a uma máquina e a tarefas sintéticas.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
