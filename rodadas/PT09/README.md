[Mini Cabs](../../README.md) / Rodada PT09 · Memória

# Recuperação de palavras após leitura e ajuste local

**Ganho.** A recuperação passou de 0 para 10 acertos em 10 títulos. Em outro processo, os pesos recuperaram as 10 palavras sem ativação nos 20 controles. As 45 revisões de associações anteriores passaram. A camada serializada ocupou 13.445 bytes. As fichas retiveram outros 3.925 bytes de conteúdo. A mediana por ajuste foi de 7,61 ms de CPU.

## O que testamos

Em dez leituras públicas ocultamos uma palavra por trecho, ajustamos uma camada independente por título e conferimos as associações anteriores após cada passo. Em outro processo, o N1 e a camada restaurada receberam apenas os títulos embaralhados com vinte controles, sem texto de apoio. Testamos em separado o custo de atendimento com o estudo local ligado e desligado.

## Modelo e cálculo

A regra de posto um da PT06 recebe o vetor do título e aprende a emitir os bits de uma palavra omitida. Uma assinatura confere a previsão antes da recomposição do trecho. O estudo da sessão preserva os pesos do N1 principal. A recompensa indica se a recuperação mudou de incorreta para correta.

![Equação testada na rodada PT09](equacao.svg)

Para o título i, o N1 participa da construção do vetor x. A camada W prevê uma palavra. H calcula sua assinatura e h é a assinatura da palavra ocultada. Uma previsão ausente conta como erro.

<details>
<summary>Expressão em LaTeX</summary>

```tex
r_i=(1-a_i^{\rm antes})\,a_i^{\rm depois},\qquad a_i=\mathbf{1}\!\left[H(f_W(x_i))=h_i\right]
```

</details>

## Até onde vai o resultado

A prova mede memória associativa. A resposta completa precisa do restante do texto da fonte. Uma palavra isolada pode induzir interpretações erradas. Em 120 pares de consultas locais curtas, a mediana até o primeiro evento passou de 0,445 para 0,483 ms com o estudo ligado, sem rede e com passos de estudo intercalados. Os tempos excluem o navegador. A mediana de espera pela fonte externa em dez leituras foi de 522,47 ms.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
