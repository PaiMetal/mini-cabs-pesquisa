[Mini Cabs](../../README.md) / Rodada PT06 · Treino

# Correções supervisionadas em pesos separados por perfil

**Inconclusivo.** O primeiro ganho numérico saturou na 11ª associação. Ao reduzi-lo de 12 para 6, foram recuperadas 16 de 16 associações originais e 16 de 16 variações de caixa e pontuação. Nenhuma das 16 paráfrases recuperou a resposta ensinada. As 15 outras associações foram preservadas após uma correção. Não houve ativação nas 480 consultas externas. O perfil do ensaio ocupou 20.613 bytes adicionais. O ajuste consumiu 4,32 ms de CPU na mediana das 16 escritas locais no M1.

## O que testamos

Em um perfil descartável ensinamos 16 associações sintéticas em sequência. Testamos as perguntas originais sem histórico, mudanças de caixa e pontuação e 16 reformulações com palavras diferentes. Fizemos uma nova correção na primeira associação, verificamos as outras 15 e medimos ativações em 480 consultas externas, com 311 perguntas distintas. Em teste separado, dois perfis deram respostas diferentes à mesma pergunta depois de reiniciar o serviço.

## Modelo e cálculo

O N1 compartilhado permanece congelado. Combinamos sua representação da pergunta com projeções de palavras e pares de palavras para gerar 64 sinais binários. A camada de saída do perfil aprende a prever os bits da correção. Usa uma atualização de posto um, com uma matriz simétrica de controle de interferência. Em caso de ativação fraca ou erro de integridade, o gerador original responde.

![Equação testada na rodada PT06](equacao.svg)

P parte da identidade. O vetor x contém os sinais de entrada. A saída alvo y é bipolar, com magnitude seis vezes a dimensão D. W recebe a atualização inteira de oito bits apenas nas linhas do alvo. O passo usa 0,84 para ensino e reforço e 1 para substituir uma associação já reconhecida.

<details>
<summary>Expressão em LaTeX</summary>

```tex
\begin{aligned}u&=Px,\quad d=x^\top u\\W'&=Q_8\!\left(W+\eta\,\frac{(y-Wx)u^\top}{d}\right)\\P'&=P-\frac{uu^\top}{d+0.07\,D},\quad D=64\end{aligned}
```

</details>

## Até onde vai o resultado

Esta camada é uma memória associativa experimental. Ela testa a pergunta atual e valida a resposta completa antes de exibi-la. Ainda não há evidência de aprendizado de gramática ou regras por essa via. O perfil ocupa espaço e tem custo de consulta. Interferência, capacidade e privacidade precisam ser consideradas. As medições do leitor de base excluem a camada pessoal.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
