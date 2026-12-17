[Mini Cabs](../../README.md) / Rodada 0033 · Fluxo

# Antecipar a primeira escolha com margem de segurança numérica

**Ganho.** Na confirmação, o núcleo com operações fundidas e fundo habitual consumiu de 8,99% a 12,46% menos CPU até o primeiro símbolo. A economia na resposta completa ficou entre 0,79% e 2,07%. Com o mesmo validador de arquivo nos dois leitores, a economia inicial ficou entre 7,65% e 11,30%. O arquivo de pesos e o estado do fluxo mantiveram o tamanho. As sequências coincidiram com a referência em 48 mil avaliações pela maior pontuação e outras 48 mil por amostragem. A amostragem conserva o cálculo serial.

## O que testamos

Comparamos a soma serial da rodada 0032 com quatro somas independentes na primeira escolha de maior pontuação. Cruzamos o uso de multiplicação e adição fundidas com o adiamento do cálculo de fundo. Após vinte redes iniciais, a confirmação usou vinte redes novas com dois símbolos iniciais possíveis. Cada série reuniu cinco inicializações e quarenta blocos pareados por rede. Também medimos o fluxo em Python e HTTP local.

## Modelo e cálculo

Na primeira emissão com oito colunas ativas e máscara inicial zero, cada coluna é calculada em quatro somas intercaladas. A margem cobre o erro numérico da nova ordem em relação à original. A seleção só é antecipada se um único candidato permanecer na faixa de dúvida. Em caso de empate ou ambiguidade, o leitor serial decide. As próximas emissões conservam o cálculo anterior.

![Equação testada na rodada 0033](equacao.svg)

As pontuações com acento são as da projeção em quatro somas. As demais são seriais. O conjunto C inclui o fundo quando ele concorre e fica na faixa. RN indica arredondamento ao mais próximo em 32 bits. A margem de meio ponto vale para 32 parcelas com módulos limitados a 10 na entrada, 32 na linha local inicial e 8 no painel de projeção. Esses limites restringem as ativações a 256 em módulo. A fórmula pressupõe pesos finitos de 16 bits, somas de 32 bits e subnormais graduais.

<details>
<summary>Expressão em LaTeX</summary>

```tex
\begin{aligned} M&=\max_j \widehat s_j,\quad C=\{i:\widehat s_i\geq \mathrm{RN}_{32}(M-0.5)\}\\ i^\star&=\begin{cases}\min C&\mathrm{card}(C)=1\\ \min\arg\max_i s_i&\mathrm{card}(C)\ne 1\end{cases}\end{aligned}
```

</details>

## Até onde vai o resultado

A primeira decisão exigiu o cálculo original em 681 das 24 mil avaliações de confirmação. Com empate forçado em todas as entradas, o custo inicial aumentou de 12,77% a 13,15%. Não se confirmou ganho de velocidade na interface Python ou no HTTP local. O seletor acrescentou 508 bytes de código frente ao controle com o mesmo validador. A validação integrada e o seletor juntos acrescentaram 2.228 bytes de código frente à rodada 0032. As séries sintéticas repetem consultas entre inicializações numa única máquina. O teste não mede inteligência geral.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
