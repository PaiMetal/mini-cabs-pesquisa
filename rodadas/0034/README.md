[Mini Cabs](../../README.md) / Rodada 0034 · Saída

# Escolher o próximo símbolo com os dois maiores escores e uma margem numérica

**Ganho.** A nova versão consumiu em média 24,12% menos CPU por resposta no núcleo frente à 0033. Na réplica isolada, a economia foi de 23,09% a 25,04% por série e de 8,61% a 10,64% frente ao controle especializado em um grupo. As escolhas coincidiram em 2.174.164 casos isolados por variante. Houve igualdade nas 36 mil sequências geradas por maior pontuação e em 36 mil por amostragem, que mantém a rotina serial. O arquivo de pesos e o estado do fluxo conservaram o tamanho. No confronto histórico com a base da 0001, a CPU caiu 84,81% por resposta, 81,33% por passo e 87,65% até o primeiro símbolo. Os arquivos ficaram de 47,11% a 47,17% menores. Os acertos exatos com término passaram de 43 para 16.653 em 24 mil avaliações históricas. As três últimas gerações testadas empataram em acertos.

## O que testamos

Comparamos a seleção por maior pontuação da rodada 0033 com uma versão que também acelera as escolhas seguintes. Usamos trinta redes sintéticas em seis séries de cinco inicializações e quatro tamanhos de vocabulário. Medimos quarenta blocos pareados por rede, repetimos em processos separados e incluímos controles que só aceleram um grupo de oito colunas. Em outro ensaio, recompilamos quatro gerações do núcleo e repetimos a comparação histórica em vinte pares de redes.

## Modelo e cálculo

Na continuação, cada grupo de colunas conserva os dois maiores escores com multiplicidade. Combinamos os grupos incluindo uma única vez o fundo comum. A margem entre primeiro e segundo permite aceitar o líder sem repetir a soma serial. Na dúvida, usamos uma margem mais estreita para máscaras diferentes de zero, reaproveitando os escores. Se o teste ainda falhar, a soma serial escolhe o símbolo.

![Equação testada na rodada 0034](equacao.svg)

M e S são o maior e o segundo maior escore, incluindo empates, e y é a ativação. A última linha é o teste de aceitação com arredondamento ao mais próximo em 32 bits. A primeira margem se aplica sempre e a segunda só em caso de dúvida com máscara não nula. As margens pressupõem 32 parcelas, pesos finitos de 16 bits, entradas e linhas locais de módulo até 10, projeção de módulo até 8, no máximo 64 entradas e 24 emissões, quatro somas fundidas intercaladas em 32 bits e subnormais graduais.

<details>
<summary>Expressão em LaTeX</summary>

```tex
\begin{aligned} M_{A\cup B}&=\max(M_A,M_B)\\ S_{A\cup B}&=\max\!\left(S_A,S_B,\min(M_A,M_B)\right)\\ \tau_1&=\tfrac12,\qquad \tau_2=\frac{\max(2^{-80},\lVert y\rVert_\infty)}{512}\\ \mathrm{RN}_{32}(M-\tau)&\gt S\end{aligned}
```

</details>

## Até onde vai o resultado

Foram 127 retornos ao cálculo serial em 455.810 passos de continuação. Com empate forçado em todos esses passos de uma resposta, o custo subiu até 39,61%. A seção de código cresceu 128 bytes frente à 0033. Não houve ganho consistente de RAM, na interface Python ou no cliente HTTP local. A vantagem de adiar o segundo teste de margem ficou abaixo de 5% frente ao controle que sempre calcula a margem variável dentro da mesma operação. O resultado do núcleo começa com entradas já codificadas. As redes antigas e atuais produzem sequências de comprimentos diferentes. O ensaio usa tarefas sintéticas em uma máquina, com casos repetidos entre inicializações. Não mede inteligência geral.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
