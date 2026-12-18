[Mini Cabs](../../README.md) / Rodada PT11 · Saída

# Separação entre perguntas de estudo e iniciativas na conversa

**Inconclusivo.** O gerador reproduziu 72 de 72 realizações esperadas com substituição dos conceitos. Nas 320 combinações reservadas da voz interna, as 320 saídas coincidiram com os alvos. A política não iniciou uma segunda intervenção durante os 48 passos sem resposta. O pacote de fala ocupa 76.477 bytes.

## O que testamos

Treinamos um N1 auxiliar em 2.824 exemplos. Testamos a realização de doze atos de diálogo em três estilos com dois pares de conceitos. Também simulamos uma iniciativa sem resposta, seguida por 48 passos do ciclo, e verificamos a pausa no navegador.

## Modelo e cálculo

A pergunta de estudo permanece no painel. O gerador pode apresentar uma definição recuperada ou perguntar sobre interesses mencionados na conversa. A abertura diminui com o silêncio. A resposta a uma iniciativa ajusta a abertura conforme a intenção estimada.

![Equação testada na rodada PT11](equacao.svg)

a representa a abertura. O silêncio aplica um único desconto após vinte segundos. r vale um para interesse, explicação ou dúvida e zero para as demais classes. Recusa e desinteresse acionam uma pausa adicional.

<details>
<summary>Expressão em LaTeX</summary>

```tex
a_{t+1}=0{,}35a_t\quad(\mathrm{sem~resposta}),\qquad a_{t+1}=0{,}72a_t+0{,}28r_t\quad(\mathrm{resposta})
```

</details>

## Até onde vai o resultado

A realização verbal usa estruturas vistas no treino e papéis de cópia. O número de realizações corretas não mede conversa espontânea, compreensão nem satisfação de quem usa o chat. A pausa e o limite de uma iniciativa em aberto são regras de projeto.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
