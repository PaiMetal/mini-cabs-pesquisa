[Mini Cabs](../../README.md) / Rodada 0013 · Memória

# Um bit que alterna ou permanece ligado

**Sem ganho.** Sem repetições no treino, as duas regras produziram arquivos idênticos nas cinco inicializações. Quando a repetição indicava inversão, alternar acertou em média 46,8 de 48 quartetos e ligar acertou zero. Quando indicava confirmação, alternar acertou zero e ligar acertou 47,2 de 48.

## O que testamos

Treinamos duas regras com até uma ocorrência da pista por trecho. Depois repetimos a pista e avaliamos as mesmas entradas sob duas convenções. Em uma, cada repetição inverte a escolha. Na outra, ela confirma a escolha anterior.

## Modelo e cálculo

O treino escolhe as palavras que funcionam como pistas. A regra de atualização do bit é fixa em cada variante. No ponto de escolha, o bit ligado seleciona o vizinho à esquerda e o desligado seleciona o da direita. A escolha zera o bit.

![Equação testada na rodada 0013](equacao.svg)

h é o estado de um bit antes de ler uma pista. Cada função dá o estado imediatamente após essa leitura.

<details>
<summary>Expressão em LaTeX</summary>

```tex
f_{\mathrm{alternar}}(h)=1-h,\quad f_{\mathrm{ligar}}(h)=1
```

</details>

## Até onde vai o resultado

Cada quarteto exige quatro respostas completas corretas. As duas convenções têm respostas incompatíveis. Os exemplos de treino não distinguiam as regras, e a réplica confirmou a inversão do resultado.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
