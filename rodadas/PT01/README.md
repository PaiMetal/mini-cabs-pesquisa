[Mini Cabs](../../README.md) / Rodada PT01 · Pesos

# Pesos de dois bits e calibração do N1 para português

**Inconclusivo.** O pacote ajustado ocupou 294.486 bytes, contra 4.266.717 bytes da referência, uma redução de 93,1% no arquivo. A calibração elevou de 29 para 31 as respostas idênticas à referência em 48 perguntas. Nas 32 questões de gramática, o número de respostas que continham o termo esperado caiu de 26 para 23. A referência acertou 25 por esse critério.

## O que testamos

Treinamos do zero uma rede de 1.051.297 parâmetros em precisão de 32 bits. A primeira etapa usou 9.995 exemplos durante 32 épocas. A segunda usou 12.766 exemplos durante 12 épocas, incluindo variações sintéticas e diálogos com histórico. Comparamos a rede de referência, a conversão direta e a conversão com sete épocas de calibração. O conjunto reservado continha 32 perguntas de gramática e 16 de conversa livre. A avaliação literal comparou as respostas das três versões às mesmas 48 perguntas.

## Modelo e cálculo

Aplicamos a grade de quatro níveis do ajuste B do OP25 à entrada e ao retorno e adaptamos a escala para as demais matrizes. Cada bloco escolhe o ganho que minimiza o erro quadrático de reconstrução. A entrada usa 16 coeficientes por bloco, o retorno usa oito e as demais matrizes usam 16. Na calibração, uma cópia em precisão maior recebe o gradiente aproximado dos pesos projetados. A perda combina os alvos do treino e as distribuições de saída da própria rede de referência.

![Equação testada na rodada PT01](equacao.svg)

B é um bloco de pesos w. Cada índice q usa dois bits e o índice k da escala também usa dois por bloco. A entrada usa a igual a 5 e o retorno usa a igual a 6, ambos com u igual a 1 dividido por 32. Nas demais matrizes, a vale 5 e u é a raiz da média dos quadrados da matriz de referência dividida por 16. CE mede a entropia cruzada entre o alvo y e a previsão compacta P. KL mede a divergência da distribuição de referência R em relação a P, ambas calculadas com temperatura T.

<details>
<summary>Expressão em LaTeX</summary>

```tex
\begin{aligned}s_k&=u(a+3k),\qquad k,q_i\in\{0,1,2,3\}\\(k^*,q^*)&=\arg\min_{k,q}\sum_{i\in B}\big[w_i-s_k(2q_i-3)\big]^2\\\widehat w_i&=s_{k^*}(2q_i^*-3)\\\mathcal L&=0.55\,\mathrm{CE}(y,P_1)+0.45\,T^2\,\mathrm{KL}(R_T\Vert P_T),\qquad T=2\end{aligned}
```

</details>

## Até onde vai o resultado

A presença do termo esperado pode esconder erros no restante da frase. As 16 respostas livres entraram apenas na comparação literal. O conjunto reservado é pequeno e a calibração não mostrou vantagem consistente de qualidade. O leitor expande os pesos para 32 bits na abertura. A economia no arquivo não estabelece economia equivalente de memória, tempo de geração ou custo de treino.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
