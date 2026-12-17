[Mini Cabs](../../README.md) / Rodada 0021 · Neurônio

# Cancelar só a decisão imediata

**Ganho.** Nas duas novas tarefas de cancelamento, o melhor controle acertou zero grupos de oito respostas. O filtro acertou em média 5,2 e 4,8 grupos em 30. Nas réplicas, acertou 7,4 e 4,2. Nas três regras anteriores, reproduziu as previsões das referências em 120 conjuntos avaliados.

## O que testamos

Testamos uma instrução que cancela a escolha mais próxima e conserva a seguinte. Comparamos o filtro a oito controles em cinco regras sintéticas e repetimos o teste com novas combinações e vocabulários.

## Modelo e cálculo

A instrução de cancelamento zera apenas o bit da decisão imediata no filtro de entrada. O gerador N1 manteve a mesma equação.

![Equação testada na rodada 0021](equacao.svg)

Os bits p e s representam a decisão imediata e a seguinte. O estado h passa a h′ quando o filtro recebe a instrução de cancelamento.

<details>
<summary>Expressão em LaTeX</summary>

```tex
h=p+2s,\qquad h'=2s
```

</details>

## Até onde vai o resultado

A maioria dos grupos novos ainda teve erros. O treino consumiu de 0,61% a 3,45% mais CPU. A variação média na geração ficou abaixo de 2% em módulo por cenário.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
