[Mini Cabs](../../README.md) / Rodada PT12 · Memória

# Recuperação de definições em pesos persistentes por perfil

**Ganho.** O modelo recuperou dez palavras e as oito definições extraídas após a reabertura. Não houve ativações nos vinte controles. As 45 revisões passaram. O acervo ocupou 94.208 bytes, dos quais 86.282 foram pacotes de pesos e 7.926 foram índice e estrutura. As medianas de CPU foram 23,13 ms por ajuste e 1,43 ms por leitura positiva.

## O que testamos

O N1 leu dez verbetes públicos. Uma regra extraiu um predicado curto quando o texto permitia. A camada associativa recebeu uma palavra e, quando disponível, a relação. Reabrimos os pesos e o índice em outro processo com conexões externas bloqueadas, títulos embaralhados e vinte controles. Conferimos também todas as associações anteriores após cada ajuste.

## Modelo e cálculo

A saída de cada bloco de até oito temas é particionada em sequências de até 96 bytes. A matriz numérica de cada parte prevê os bits do conteúdo. Uma gravação transacional só entra em vigor após a recuperação do conjunto afetado com os pesos serializados.

![Equação testada na rodada PT12](equacao.svg)

O índice escolhe o bloco b do tema i. A entrada x ativa uma camada W por parte. A montagem recupera a sequência prevista. Cada ajuste exige igualdade exata em todo o conjunto B afetado.

<details>
<summary>Expressão em LaTeX</summary>

```tex
\hat y_i=\mathop{\mathrm{concat}}_{k=1}^{m_i} f_{W_{b(i),k}}(x_i),\qquad \mathrm{aceitar}=\prod_{i\in B}\mathbf{1}[\hat y_i=y_i]
```

</details>

## Até onde vai o resultado

A extração usa a primeira oração e pode simplificar ou distorcer o sentido. Dois verbetes produziram apenas uma associação. O índice roteia pelo título normalizado e guarda origem e assinaturas. O ensaio mede retenção literal, sem testar paráfrases livres nem veracidade. A camada acrescenta espaço em disco. Os pesos gerais do N1 ficaram intactos.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
