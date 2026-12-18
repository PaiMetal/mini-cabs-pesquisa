[Mini Cabs](../../README.md) / Rodada 0053 · Neurônio

# Limite da pré-ativação do N1

**Sem ganho.** A variante selecionada preservou as escolhas e o indicador de ordem da referência de 15 bits em 49.152 trajetórias. Frente ao melhor controle de 15 bits por rede, consumiu 1,78% menos CPU por resposta na primeira série e 0,89% mais na réplica. Os limites superiores dos intervalos descritivos de 95% para a economia foram 2,24% e 4,41%. No mesmo formato de entrada, a estimativa de pilha mais cursor caiu de 892 para 812 bytes. Os pesos continuaram ocupando 45.000 bytes.

## O que testamos

Testamos se um limite matemático da pré-ativação permite retirar duas verificações por símbolo. Também combinamos o cálculo da pré-ativação, da SiLU e do máximo absoluto. Medimos oito variantes de 15 bits contra cinco controles em fluxo, além de referências de 16 e 32 bits. Usamos cinco redes e uma cópia separada do gerador em duas séries de 60 blocos de 64 consultas.

## Modelo e cálculo

A regra do N1 permanece igual. A cada atualização, a parcela anterior da área orientada recebe fator de um meio. Ao somar a série geométrica e considerar a normalização da área, obtemos um limite para cada coordenada. Ele permite verificar a faixa na validação do pacote sob as condições estudadas. O máximo efetivo ainda é necessário para escolher a escala de saída.

![Equação testada na rodada 0053](equacao.svg)

A variável p representa uma coordenada antes da SiLU e t conta as atualizações do estado. A constante C inclui margem de arredondamento. A desigualdade pressupõe estado inicial zerado, linhas de entrada e realimentação com valores de módulo até 3,001, no máximo 64 entradas e 24 emissões, com a sequência de operações de 32 bits verificada localmente.

<details>
<summary>Expressão em LaTeX</summary>

```tex
\lvert p_t\rvert \le C(1+\sqrt{t})+C^2\min\left(1,\frac{4}{t}\right)\lt 31{,}42,\qquad C=3{,}002,\quad 1\le t\le87
```

</details>

## Até onde vai o resultado

O teste não confirmou a meta de 5% de economia de CPU. A réplica teve maior dispersão entre redes. A variante consumiu entre 22,67% e 24,94% mais CPU por resposta que o melhor controle de 32 bits. As referências de 15 e 32 bits divergiram em 14 trajetórias. A redução de pilha não demonstrou economia de memória total. Medimos o núcleo local com entradas já codificadas. Treino, qualidade linguística e entrega pela rede ficaram fora deste teste.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
