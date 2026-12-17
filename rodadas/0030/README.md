[Mini Cabs](../../README.md) / Rodada 0030 · Neurônio

# Pesos de entrada em 16 bits e acumulação em 32 bits

**Ganho.** O controle com pesos de entrada FP16, instruções em bytes separados e cálculo FP32 reduziu o arquivo de 10.640 para 8.564 bytes e de 30.112 para 25.012 bytes. As economias foram de 19,51% e 16,94%. Esse controle e a referência FP32 acertaram os mesmos 24.370 casos em 36.000 avaliações sintéticas por escolha do símbolo de maior pontuação. Uma resposta incorreta mudou para outra incorreta.

## O que testamos

Treinamos vinte redes de referência e outras dez para confirmação. Na leitura da pergunta, comparamos a precisão de 32 bits com duas formas de guardar as instruções e três precisões de cálculo. Para medir a CPU, usamos quarenta blocos pareados por inicialização e repetimos os testes em processos isolados.

## Modelo e cálculo

O N1 acumula duas somas e uma área orientada por par de coordenadas. Na versão compacta de referência, cada entrada ocupa dois bytes por coordenada. A instrução da linha ocupa um byte separado. A ativação, a memória da resposta, a projeção de saída e o treino permanecem em FP32.

![Equação testada na rodada 0030](equacao.svg)

Q arredonda cada coordenada de entrada para FP16. O motor recupera u e v em FP32 antes de fazer as operações. A e B são as somas anteriores e D é a área anterior. A linha com D usa as somas antes da atualização. As operações aritméticas arredondam em FP32.

<details>
<summary>Expressão em LaTeX</summary>

```tex
\begin{aligned}(u,v)&=(Q_{16}(x),Q_{16}(y))\\ D'&=D+(A v-B u)\\ (A',B')&=(A+u,B+v)\end{aligned}
```

</details>

## Até onde vai o resultado

A economia veio da quantização convencional da entrada. Embutir a instrução no primeiro peso poupou apenas mais 0,42% e 0,34% frente ao controle compacto. A versão embutida com acumulação em FP16 perdeu cinco acertos no ensaio principal e ganhou três na contraprova. Na geração por amostragem, o controle compacto mudou 30 de 24.000 sequências. A exportação consumiu mais CPU e a geração não acelerou de forma consistente. O pico de RAM caiu 5,90% e 5,88% em uma carga artificial que replicou 33 linhas em 65.536 endereços. As redes pequenas não mostraram queda clara de RAM. Os testes repetem entradas entre inicializações e não avaliam diálogo geral.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
