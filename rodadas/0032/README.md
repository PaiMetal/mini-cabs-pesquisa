[Mini Cabs](../../README.md) / Rodada 0032 · Saída

# Compactar a projeção de saída e medir a evolução desde o piloto

**Ganho.** O controle FP16 por linhas reduziu o arquivo completo de 20,76% a 22,30% frente à rodada 0031, com três mudanças e um acerto a mais em 36 mil avaliações pela maior pontuação. Frente à base da rodada 0001, o núcleo atual usou 85,73% menos CPU até o primeiro símbolo, 79,52% menos por resposta e 74,84% menos por passo. O treino usou 17,86% menos CPU e o arquivo de inferência ficou de 47,11% a 47,17% menor. Em 24 mil avaliações sintéticas, os acertos exatos com fim passaram de 0,18% a 69,39%. As médias são pareadas. Reutilizar valores no cálculo do estado e da ativação poupou 31,48% de CPU por resposta em um contraste separado com os mesmos pesos.

## O que testamos

Comparamos a projeção em FP32, em FP16 por linhas e em painéis de oito colunas. Uma variante manteve em FP32 só o painel mais solicitado no treino. Outra preservou o menos solicitado. Foram trinta redes em seis séries sintéticas. Também retreinamos a base da primeira rodada e o modelo atual com os mesmos exemplos, valores iniciais e orçamento de cem épocas por par. Nesse confronto histórico usamos vinte pares, cinco inicializações por série e quarenta blocos por par na réplica de inferência com processos separados.

## Modelo e cálculo

O formato escolhido guarda também a projeção de saída em FP16, com acumulação em FP32. A equação descreve a hipótese alternativa de proteger o painel mais usado. Essa escolha exigiu de 516 a 580 bytes extras frente ao controle por linhas e não melhorou o suficiente a velocidade ou a qualidade.

![Equação testada na rodada 0032](equacao.svg)

Para cada prefixo de treino t, a máscara autoriza os painéis de saída do conjunto M. Cada painel b recebe uma contagem c de acessos. O primeiro painel h com contagem máxima preserva seus pesos W em FP32. A função Q arredonda os outros painéis para FP16.

<details>
<summary>Expressão em LaTeX</summary>

```tex
\begin{aligned} c_b&=\sum_t \mathbf{1}\{b\in M_t\},\quad h=\min\{b\colon c_b=\max_j c_j\}\\ \widehat W_b&=\begin{cases} W_b & b=h \\ Q_{16}(W_b)&b\ne h \end{cases}\end{aligned}
```

</details>

## Até onde vai o resultado

O primeiro símbolo custou de 3,18% a 4,34% mais CPU que na rodada 0031 e o código cresceu 184 bytes. A compactação não demonstrou ganho consistente de velocidade. Na amostragem houve três acertos perdidos e três recuperados. Frente ao modelo atual integral em FP32, o compacto perdeu um acerto em 24 mil avaliações pela maior pontuação. O confronto histórico inclui mudanças de filtro, ativação, código e extensão das respostas. As tarefas favorecem o filtro atual e repetem 4.800 casos entre inicializações. O núcleo recebeu entradas já codificadas. As medidas de uma máquina não estimam diálogo geral ou entrega pela rede.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
