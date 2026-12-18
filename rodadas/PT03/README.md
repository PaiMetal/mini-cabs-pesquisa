[Mini Cabs](../../README.md) / Rodada PT03 · Pesos

# Compactação reversível por bloco e por coluna

**Ganho.** O pacote passou de 294.486 para 266.736 bytes, redução de 9,42%. São 2,030 bits por parâmetro em média. Com compressão DEFLATE por matriz obtivemos 280.822 bytes. Com a distribuição por bloco chegamos a 273.726. Ao separar as colunas da projeção de saída chegamos a 270.039. A escrita por prefixos e um cabeçalho binário completaram a redução.

## O que testamos

Mantivemos todos os coeficientes da rede calibrada da PT01. Medimos o arquivo inteiro, incluindo tabelas de probabilidades, vetores, dicionários, metadados e verificação de integridade. Cada versão foi reaberta e comparada byte a byte nos dados de pesos, com igualdade de todos os metadados decodificados e vocabulários.

## Modelo e cálculo

A codificação rANS usa a frequência dos quatro códigos de cada matriz. Na projeção de saída usamos uma distribuição por coluna. Para cada ganho, contamos quantos coeficientes do bloco têm magnitude três. O decodificador refaz essa contagem antes de ler o ganho. No vocabulário, prefixos comuns e variantes compartilhadas de entrada e saída são registrados uma vez.

![Equação testada na rodada PT03](equacao.svg)

O número de amplitudes grandes é m. O código de nível é q e o da escala do bloco é k. A classe c identifica a coluna na projeção, ou a matriz nos demais casos. L estima o custo em bits. As medições usam os arquivos reais.

<details>
<summary>Expressão em LaTeX</summary>

```tex
\begin{aligned}m_B&=\sum_{i\in B}\mathbf{1}\{q_i\in\{0,3\}\}\\P(q_B,k_B)&\approx P(k_B\mid m_B)\prod_{i\in B}P(q_i\mid c_i)\\L&\approx-\sum_B\log_2 P(q_B,k_B)+L_{\mathrm{tabelas}}\end{aligned}
```

</details>

## Até onde vai o resultado

Em 371 configurações de agrupamento por matriz, inclusive os controles, nenhuma superou a escolha final. O resultado é local a essa família de códigos. Não estabelece um mínimo teórico. A codificação mantém dois bits por índice depois da abertura e tem custo de descompressão.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
