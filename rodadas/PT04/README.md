[Mini Cabs](../../README.md) / Rodada PT04 · Saída

# Leitura nativa de blocos compactos na geração em português

**Ganho.** Os pesos em memória passaram de 4.205.188 para 392.889 bytes. As medianas de CPU por resposta caíram de 1,084 para 0,471 ms sem histórico, de 1,962 para 1,316 ms com 15 trocas e de 12,010 para 9,170 ms com 205 trocas. As 538 comparações reproduziram o mesmo texto e os mesmos eventos de geração.

## O que testamos

Comparamos o leitor anterior em PyTorch com o leitor nativo em CPU Apple M1, em três processos por configuração e onze amostras por processo e cenário. Medimos CPU para a resposta completa com fluxo local, sem HTTP. Os históricos de zero, 15 e 205 trocas usaram respectivamente 24, 12 e 3 consultas por amostra. Também medimos o leitor nativo com o pacote anterior.

## Modelo e cálculo

O leitor mantém três matrizes de contexto expandidas. Para os produtos escalares compactos, combina o índice de nível e o índice de escala em uma tabela de dezesseis inteiros. A unidade da matriz é aplicada à soma na via vetorial ARM. O restante do ganho inclui operações combinadas em C e reaproveitamento dos códigos de palavras dentro de uma única consulta.

![Equação testada na rodada PT04](equacao.svg)

A expressão vale para as projeções densas compactas em blocos de 16. A unidade u é comum à matriz. O retorno de símbolos usa outra grade. Pequenas diferenças de arredondamento podem ocorrer ao mudar a ordem da soma.

<details>
<summary>Expressão em LaTeX</summary>

```tex
\begin{aligned}T_{4k+q}&=(5+3k)(2q-3)\\ y_j&=u\sum_i T_{4k_{B(i)}+q_i}\,x_i\end{aligned}
```

</details>

## Até onde vai o resultado

São 480 casos separados para comparação, 48 perguntas reservadas e dez casos de borda. Preservar erros não melhora a linguagem. No mesmo leitor nativo, a abertura passou de 0,94 para 6,23 ms de CPU com o novo formato. O ganho de geração veio da implementação do leitor. O ensaio exclui compilação, treino e rede. Falta medir em celulares e outras CPUs.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
