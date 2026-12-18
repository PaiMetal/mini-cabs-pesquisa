[Mini Cabs](../../README.md) / Rodada 0041 · Saída

# Escolha do próximo símbolo por fronteiras entre escores

**Ganho.** O arquivo médio caiu de 3.024,5 para 2.372,3 bytes frente ao controle que calcula apenas as retas ativas. A economia pareada foi de 21,56%. As 4.916.000 escolhas verificadas nos estados das dez redes coincidiram. Na réplica, a CPU até o primeiro símbolo caiu 30,93% e a CPU da resposta completa caiu 1,98%. O cursor manteve 16 bytes. Todas as sequências da prova padrão foram exatas. Fixando o contexto inicial, o acerto caiu para 6,25%.

## O que testamos

Em uma tarefa sintética de trajetórias, treinamos uma saída com 65 opções, incluindo o fim. O primeiro passo recebe um contexto explícito. Os seguintes usam o último símbolo emitido. Comparamos uma projeção densa, uma que só calcula escores de candidatos capazes de vencer e duas formas de consultar as fronteiras de decisão. Cada chamada emite um único símbolo.

## Modelo e cálculo

Em cada estado, a pontuação de um símbolo é uma reta. Antes da geração, identificamos o primeiro vencedor e as posições inteiras em que outro símbolo passa a vencer. Durante a geração, a leitura compara o sinal da pergunta com as fronteiras e emite o vencedor. Empates favorecem o menor índice.

![Equação testada na rodada 0041](equacao.svg)

O índice h identifica o estado e j identifica um símbolo. Os coeficientes a e b vêm do treinamento. O sinal inteiro z combina três comparações de ordem. A compilação mantém a escolha y para todos os 6.145 valores permitidos desse sinal.

<details>
<summary>Expressão em LaTeX</summary>

```tex
L_{hj}(z)=a_{hj}z+1024b_{hj},\qquad y_h(z)=\min\operatorname*{arg\,max}_{j} L_{hj}(z)
```

</details>

## Até onde vai o resultado

Os resultados cobrem um sinal escalar, coeficientes inteiros e escolha pelo maior escore. As fronteiras descartam as probabilidades. Os mesmos contextos e regras de trajetória estão presentes no treino e na avaliação, com novos pares de entrada. Houve duas divisões e cinco inicializações por divisão. A seção de código cresceu 232 bytes frente ao controle esparso. Não houve ganho demonstrado no treino ou em conversa. A tarefa da rodada anterior tinha apenas duas classes e fim, portanto seus tamanhos de arquivo não são diretamente comparáveis.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
