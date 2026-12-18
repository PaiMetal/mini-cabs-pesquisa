[Mini Cabs](../../README.md) / Rodada 0050 · Saída

# Segunda triagem com o último bit adiado

**Ganho.** O custo por consulta individual caiu 16,29% e 16,64% ante o melhor controle de uma etapa. Na réplica, o intervalo descritivo de 95% foi de 15,37% a 17,91%. A economia foi de 20,51% sobre a rodada 49 e de 13,47% até o primeiro símbolo ante o controle atualizado. A parcela dos passos que exigiram recálculo integral caiu de 23,77% para 0,72%. O leitor manteve as decisões e os indicadores de ordem de 49.152 sequências da referência de 15 bits.

## O que testamos

Comparamos a seleção de símbolos em duas etapas com a rodada 49 e com o controle de uma etapa mais rápido para cada rede. Usamos cinco redes, uma cópia separada do gerador e duas séries de entradas sintéticas em processos independentes. Cada condição teve 40 blocos de 64 consultas. Medimos a CPU desde os identificadores até a escolha de até 24 símbolos. Também testamos ler todos os bits na segunda etapa.

## Modelo e cálculo

Quando os oito bits altos de cada peso não resolvem a escolha, lemos mais seis bits só nas colunas ainda em disputa. Mantemos a escala original e usamos a ativação provisória da rodada 49. Se a diferença entre os primeiros colocados superar a margem de erro pelo critério abaixo, aceitamos o líder. Nos demais casos refazemos o cálculo original entre todos os sobreviventes da primeira etapa. O bit inferior permanece armazenado.

![Equação testada na rodada 0050](equacao.svg)

Cada q é um inteiro de 15 bits, s é a escala da coluna e f a ativação provisória. A é o escore aproximado antes dos arredondamentos. A condição usa o maior e o segundo maior escore elegíveis e arredonda o corte em ponto flutuante de 32 bits. A margem pressupõe os limites numéricos verificados na bancada.

<details>
<summary>Expressão em LaTeX</summary>

```tex
\begin{aligned}Q_{ji}&=2\left\lfloor q_{ji}/2\right\rfloor,\quad A_j=s_j\sum_i Q_{ji} f_i\\Y&=\max\left(2^{-40},\max_i\lvert f_i\rvert\right)\\A_{(2)}&\lt \operatorname{RN}_{32}\left(A_{(1)}-Y/64\right)\end{aligned}
```

</details>

## Até onde vai o resultado

Na réplica, o custo de CPU ainda ficou 26,95% acima do leitor de 32 bits e 10,13% acima do de 16 bits. Houve 13 sequências diferentes entre as versões de 15 e 32 bits. Os pesos continuaram com 45.000 bytes. A pilha própria passou de 1.168 para 1.072 bytes, 16 acima do melhor controle atualizado de uma etapa. Com os mesmos 1.056 bytes desse controle, outra variante poupou 16,04%. O teste abrange escolha pelo maior escore no ambiente local. Treino, qualidade de linguagem e entrega pela rede ficaram fora da medição.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
