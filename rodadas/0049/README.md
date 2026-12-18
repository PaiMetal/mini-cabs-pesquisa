[Mini Cabs](../../README.md) / Rodada 0049 · Neurônio

# SiLU vetorial com recálculo em decisões ambíguas

**Ganho.** A economia média por consulta individual de 15 bits foi de 18,74% e 18,06%. Na réplica, o intervalo descritivo de 95% foi de 16,62% a 19,50%. A economia até o primeiro símbolo foi de 6,68%. Na cópia do gerador, a resposta completa poupou 13,97%. As 49.152 sequências e os indicadores de ordem coincidiram com o leitor integral de 15 bits. Mantivemos 45.000 bytes de pesos e 204 de estado. A pilha própria máxima caiu de 1.184 para 1.168 bytes.

## O que testamos

Medimos o custo de CPU desde os identificadores até a escolha de até 24 símbolos. Usamos cinco redes e uma cópia do gerador avaliada em separado. A referência de 15 bits foi a mais rápida entre as duas vias calibradas da rodada 48 para cada rede. Também aplicamos a técnica aos controles de 32 e 16 bits. Selecionamos a variante na primeira série e repetimos em outro processo com novas entradas sintéticas. Cada série teve 40 blocos de 64 consultas por condição.

## Modelo e cálculo

A ativação provisória usa redução por potência de dois, polinômio de grau cinco e divisão vetorial. A verificação local cobriu todos os padrões de 32 bits em ponto flutuante com módulo até 32. Fora desse domínio usamos a ativação original. Com as normas dos pesos validadas, a margem da rodada 48 passa de duas para três unidades além da parcela de quantização. Se mais de uma opção puder vencer, o motor relê a linha, refaz a SiLU original e calcula os escores completos dos candidatos restantes.

![Equação testada na rodada 0049](equacao.svg)

A expressão descreve a aproximação antes dos arredondamentos de máquina. A pré-ativação é p. O inteiro k fixa a potência de dois e r é o resto. A última linha resume o limite observado na verificação numérica local para a SiLU provisória em relação à referência y. Esse limite precisa ser revalidado em outro ambiente.

<details>
<summary>Expressão em LaTeX</summary>

```tex
\begin{aligned}k&=\operatorname{round}(-p\log_2 e),\qquad r=-p-k\ln 2\\ \widetilde y&=\frac{p}{1+2^k\displaystyle\sum_{i=0}^{5}r^i/i!}\\ \lvert y-\widetilde y\rvert&\le 2^{-18}\max(\lvert\widetilde y\rvert,2^{-40})\end{aligned}
```

</details>

## Até onde vai o resultado

Na réplica, os leitores de 32 e 16 bits pouparam 34,67% e 32,77% sobre seus controles anteriores. O leitor de 15 bits ainda usou 60,85% mais CPU que o novo de 32 bits. O recálculo ocorreu em 23,76% dos passos de 15 bits e em 0,09% dos de 32. Houve 16 sequências diferentes entre essas precisões. A seção de instruções cresceu 1.620 bytes na cópia do gerador. O tamanho do arquivo da biblioteca se manteve. O teste local mede escolha pelo maior escore, sem avaliar amostragem, treino ou qualidade de linguagem.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
