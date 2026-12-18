[Mini Cabs](../../README.md) / Rodada PT07 · Treino

# Perguntas e intenções de estudo com um segundo N1

**Inconclusivo.** O gerador reproduziu 1.600 de 1.600 formulações com temas novos e 320 de 320 com combinações também reservadas. O arquivo auxiliar ocupa 68.379 bytes. O leitor mantém 127.048 bytes adicionais de pesos residentes. O tempo mediano de geração foi 0,411 ms em um M1.

## O que testamos

Treinamos um N1 de 96 dimensões com 1.600 exemplos sintéticos, em 12 épocas de treino e 5 de ajuste compacto. Reservamos 20 temas e 16 das 96 combinações de modo, estilo, foco e número de conceitos. Comparamos cada saída com a formulação esperada.

## Modelo e cálculo

O N1 auxiliar usa controles de intenção e ponteiros para os conceitos. Cada apontamento restitui o trecho completo. O modelo de conversa original permanece separado. A nova função de cópia muda a unidade selecionada.

![Equação testada na rodada PT07](equacao.svg)

Para um passo válido antes do fim, s indica as pontuações do N1, V contém símbolos do vocabulário e C contém conceitos disponíveis nas posições de cópia. O leitor verifica a ordem das cópias.

<details>
<summary>Expressão em LaTeX</summary>

```tex
z_t=\arg\max_j s_{t,j},\qquad y_t=\begin{cases}V_{z_t}&z_t\in\mathcal V\\C_{z_t}&z_t\in\mathcal P\end{cases}
```

</details>

## Até onde vai o resultado

Os resultados medem composição em um domínio controlado e cópia de conceitos. Ainda faltam evidências de melhora em diálogo livre. A medição de tempo exclui consultas externas e inicialização.

[Voltar aos resultados](../../README.md#resultados-por-rodada)
