[Mini Cabs](../../README.md) / Rodada PT10 · Treino

# Intenção de resposta com oito classes e contexto de diálogo

**Inconclusivo.** O classificador acertou 78 de 80 casos de desenvolvimento e 67 de 96 no teste independente. O F1 macro foi de 0,701 no teste independente. O modelo ocupou 85.814 bytes em disco e 192.436 bytes em buffers de pesos residentes. A mediana de inferência na avaliação de desenvolvimento foi de 0,123 ms.

## O que testamos

Treinamos o codificador N1 em 7.025 exemplos sintéticos com três contextos de fala. Uma avaliação independente, preparada antes de congelar os pesos, reservou quatro casos por combinação de classe e contexto. Nenhum dos 96 textos coincidiu literalmente com o material de treino.

## Modelo e cálculo

O codificador soma sinais de palavra, fragmentos e pares vizinhos. Uma projeção treinada de oito linhas estima a intenção a partir do estado final. A política pode se abster de propor ensino em caso de ambiguidade.

![Equação testada na rodada PT10](equacao.svg)

h é a representação do N1 condicionada ao tipo de conversa. Cada linha w pontua uma classe. A temperatura ajusta a distribuição das pontuações. A probabilidade estimada pode errar.

<details>
<summary>Expressão em LaTeX</summary>

```tex
p_k=\frac{\exp(w_k^\top h/\tau)}{\sum_{j=1}^8\exp(w_j^\top h/\tau)},\qquad \tau=1{,}25
```

</details>

## Até onde vai o resultado

O contexto é uma marca de conversa livre, pergunta ou descoberta. O classificador não recebe a frase anterior completa. A ironia teve cinco acertos em doze. O ensaio é pequeno e não mede a utilidade do diálogo em situações reais.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
